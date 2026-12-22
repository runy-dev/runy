# 0015: Private networks shared by vms

## Summary

A new kind, `network`, declares a Hetzner Cloud private network that outlives the vms on it and is shared by vms of several pipelines and by single vms. A vm joins it by naming it: a vm that publishes a service on it with the new key `publish`, or that reaches one with a new form of `reach` ([0013](0013-reach.md)), `reach: [{ network: ${ network.build }, service: cache, alias: bazel-cache }]`. A process in the reaching vm calls `http://bazel-cache.localhost`, as for a port of the hub; the daemon inside sends the request over the private network, straight to the publishing vm, never through the hub. The grant is enforced in the publishing vm: its daemon runs a guard on the vm's private address that checks each request's source address against the vms that reach the service and the HTTP methods each is granted, and forwards it to the service on loopback. Hetzner does not filter traffic inside a private network, so runy also keeps a packet filter on each member's interface of the network, letting in only the guards. The first use is a build cache: one long-lived vm runs it and uploads to it, the short-lived vms of another pipeline read it, all in one network zone, while the hub is on another continent.

## Motivation

A hub `desk` sits behind NAT, far from Hetzner's European locations. It runs two pipelines on Hetzner Cloud ([0014](0014-hetzner.md)), both made from one x86 template `worker`: `land`, whose one vm `lander` checks pull requests and lands them on `main`, and `tickets`, which makes one short-lived vm per ticket. A Bazel remote cache would save each ticket vm most of its build. The natural place for it is `lander`: a hetzner vm never sleeps, `lander` lives as long as its pipeline, it builds `main` after every landing, and its results are the ones every ticket vm wants. The ticket vms should read the cache and never write it: they run coding agents on unreviewed changes, and a wrong action result written by one would be served to every other.

Today runy cannot express this:

- **`reach` goes through the hub.** A vm reaches only ports of its hub, over its link ([0013](0013-reach.md)). A cache on the hub would carry every byte from Europe across an ocean and back over a NAT'd connection. A cache in `lander` is not a port of the hub at all.
- **Private networks are per pipeline.** `hetzner.network: true` puts a vm on the network of its own pipeline, and the network is deleted with that pipeline's last server ([0014](0014-hetzner.md#the-private-network)). `lander` and the ticket vms are in different pipelines, so they are on different networks, and a ticket vm cannot join `land`'s. A plain `vm.instance` without `pipeline` cannot join any.
- **Joining is the grant.** On a pipeline's network every port a member listens on outside loopback is reachable by every other member, with every method. A cache reachable by the ticket vms is writable by them. bazel-remote has no notion of which client may write.
- **A shared password does not hold.** A token handed to the ticket vms is spent by whatever runs in them, as [0013](0013-reach.md#motivation) says of a password on the hub.

## Behaviour

### An example

```yaml
kind: secret
name: hcloud
spec:
  encrypted: |
    -----BEGIN AGE ENCRYPTED FILE-----
    ...
---
kind: network
name: build
spec:
  driver: hetzner
  hetzner:
    token: ${ secret.hcloud }
  zone: eu-central
  range: 10.1.0.0/16
---
kind: vm.template
name: worker
spec:
  driver: hetzner
  daemon: true
  hetzner:
    token: ${ secret.hcloud }
    arch: amd64
    server_type: cx33
    location: [fsn1, nbg1, hel1]
  build:
    - apt-get install -y -q git nftables
    - curl -fsSLo /usr/local/bin/bazel https://github.com/bazelbuild/bazelisk/releases/download/v1.25.0/bazelisk-linux-amd64 && chmod +x /usr/local/bin/bazel
    - git clone https://forge.example.com/acme/app /work/app
    - printf 'build --remote_cache=http://bazel-cache.localhost\nbuild --remote_max_connections=32\n' > /etc/bazel.bazelrc
  refresh:
    - git -C /work/app pull -q --ff-only
---
kind: pipeline
name: land
spec:
  template: worker
  awake: 1
  vm:
    reach:
      - network: ${ network.build }
        service: cache
        alias: bazel-cache
        methods: [GET, HEAD, PUT]
    hooks:
      create:
        - curl -fsSLo /usr/local/bin/bazel-remote https://github.com/buchgr/bazel-remote/releases/download/v2.5.1/bazel-remote-2.5.1-linux-amd64 && chmod +x /usr/local/bin/bazel-remote
        - mkdir -p /var/cache/bazel-remote
        - |
          cat > /etc/systemd/system/bazel-remote.service <<'EOF'
          [Service]
          ExecStart=/usr/local/bin/bazel-remote --dir=/var/cache/bazel-remote --max_size=60 --http_address=127.0.0.1:9092
          Restart=always
          [Install]
          WantedBy=multi-user.target
          EOF
        - systemctl daemon-reload && systemctl enable --now bazel-remote
---
kind: vm.instance
name: lander
spec:
  pipeline: land
  machine: lander
  publish:
    - network: ${ network.build }
      service: cache
      port: 9092
---
kind: pipeline
name: tickets
spec:
  template: worker
  awake: 6
  vm:
    reach:
      - network: ${ network.build }
        service: cache
        alias: bazel-cache
```

- The hub creates the network `build` in the Hetzner project of `hcloud`, in the zone `eu-central`, when the document is applied. It costs nothing on Hetzner.
- `lander` is a `cx33` in a location of `eu-central`, on the network, with the address it keeps across a recreate. bazel-remote listens on its loopback only. The daemon inside runs the guard of `cache` on `10.1.1.2:9092`, and runy's filter on that interface lets in only that port.
- Each vm of `tickets` joins `build` when it is created. A `GET` or `HEAD` of `http://bazel-cache.localhost/...` reaches bazel-remote in `lander`; a `PUT` is answered `403` by the guard in `lander`, and Bazel reports a warning and builds on.
- `lander` reaches its own service through the same alias and the same guard, with `PUT` granted, so the bazelrc that the template wrote is right for both pipelines.
- The template's builder is on no network. Its build runs without the cache.

### The `network` kind

A `network` is a private network on one cloud, made when its document is applied and deleted when its document is removed and no vm is on it.

| field | default | meaning |
|---|---|---|
| `driver` | required | the cloud the network is on. Only `hetzner` has networks: any other is an error, ``network build: driver `smolvm` has no private networks (networks are for driver hetzner)`` |
| `hetzner.token` | required | the project's API token, as a secret, as in a vm's `hetzner` block: `${ secret.<name> }`, never the token |
| `hetzner.url` | `https://api.hetzner.cloud/v1` | the API's base URL |
| `zone` | `eu-central` | the network zone: `eu-central`, `us-east`, `us-west` or `ap-southeast`. Every member is placed in a location of this zone |
| `range` | `10.1.0.0/16` | the network's addresses: a `/16` of the private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) |

- **Why a kind.** The network has a life of its own: it is there before its first member and stays while members come and go, which only a document can say. Its project, zone and range are said once instead of on every vm that joins, a misspelled reference is an error of `runy check` instead of a second network, and it has a status of its own that lists its members and services. A key on vms or templates (`hetzner.network: build`, the network made on demand) was weighed, see [Alternatives](#alternatives).
- **What runy makes.** One Hetzner network named `runy-<daemon id>-<hash of the resource>`, labelled `runy.daemon`, `runy.workspace`, `runy.resource` and `runy.role: network`, with `range` and one `cloud` subnet in `zone`, the range's second `/24` (`10.1.1.0/24` for `10.1.0.0/16`), as the pipeline networks of 0014 have. It is made when the document is applied, not with its first member, so its status shows it at once. A network of that name with runy's labels is adopted, as servers are.
- **Ready.** The resource is `Ready` once Hetzner's network exists with its subnet. Until then the vms that join it wait (`Pending`, ``network build is not ready``).
- **In-place updates.** `token` and `url` touch nothing. `zone` and `range` are the network's identity: a change is refused while a vm is on it, ``network build: zone cannot change while 7 vms are on it (lander, ...); remove them first``, and made (the network deleted and made again) when none is.
- **Stop is not remove.** A disabled namespace, `runy stop` or a stopped daemon leave the network as it is. Only removing the document deletes it.
- **Removing it.** When the document is removed, the network stays, `held`, while a server is on it: ``network build is removed and held by 3 vms on it (lander, t-12, t-13)``. The vms whose specs still name it are `Error` (``network build is not declared``) and keep their attachment until their own documents change or they are removed. runy deletes the Hetzner network once no server is on it, and never one that has servers.
- **Deleted outside runy.** A network that disappears from the project is made again with the same range, and its members join it again as in [Joining](#joining), each with a journal line: ``network build was deleted outside runy; joining it again (the vm restarts)``.
- **`runy gc`** lists a network of this daemon that no document holds and that no server is on, and `--apply` deletes it, as for 0014's networks.

Its status:

```json
{
  "network": 4812345, "name": "runy-a1b2c3-5d6e7f", "zone": "eu-central",
  "range": "10.1.0.0/16", "subnet": "10.1.1.0/24",
  "members": [
    { "vm": "land/vm.instance/lander", "machine": "lander", "address": "10.1.1.2" },
    { "vm": "_/vm.instance/t-12", "machine": "t-12", "address": "10.1.1.7" }
  ],
  "services": [
    { "service": "cache", "vm": "land/vm.instance/lander", "address": "10.1.1.2", "listen": 9092, "port": 9092,
      "state": "ready", "reached_by": 7, "write": 1 }
  ]
}
```

`runy ps` shows `build  ready · eu-central 10.1.0.0/16 · 8 vms · cache on lander (10.1.1.2:9092, 7 reach, 1 writes)`, and `runy get network/build` lists the members and services.

### Publishing a service

`publish` is a list of entries on a `vm.instance` document, each naming a network, a service name and the port in the machine the service listens on:

| field | default | meaning |
|---|---|---|
| `network` | required | the network: exactly one whole reference, `${ network.<name> }` or `${ ns.<namespace>.network.<name> }` |
| `service` | required | the service's name on the network, one DNS label. Unique on the network |
| `port` | required | the TCP port in the machine the service listens on, on its loopback. A number: it names a port inside the vm, which the hub does not declare |
| `listen` | `port` | the port the guard listens on, on the vm's address on the network |

- **Only a single vm publishes.** `publish` on a `vm.template`, a pipeline's `vm` or a `box` is an error: every vm of a template or a pipeline would publish the same name. ``publish is for a vm.instance document: every vm of template worker would publish service cache on network build``.
- **One publisher per name.** Two vms that publish one service on one network are an error of `runy check` when both are declared, ``network build: service cache is published by vm lander and by vm lander-2``, and at run time the later is `Error` and the first keeps it.
- **The service binds loopback.** The guard binds `<address>:<listen>`. A service that listens on all addresses holds that port: the guard cannot bind, and the publication is `failed` with ``service cache: port 9092 on 10.1.1.2 is taken; bind the service to 127.0.0.1 so the guard is its only way in``. A service on another `listen` than its port that listens on all addresses is still unreachable from the network, since the filter lets in only the guard's ports (see [The filter](#the-filter)).
- **Its address is kept.** A vm that publishes keeps its private address when it is made again (a recreate, a template change), when that address is free: runy creates the server off, attaches it to the network with the recorded address, and starts it. Other members take the address Hetzner gives.
- A vm that publishes joins the network, see [Joining](#joining). `publish` needs `daemon: true`, which a hetzner vm has.

### Reaching a service

An entry of `reach` takes a second form: `network` and `service` instead of `port`.

| field | default | meaning |
|---|---|---|
| `network` | required in this form | the network: exactly one whole reference, `${ network.<name> }` or `${ ns.<namespace>.network.<name> }` |
| `service` | required in this form | the service's name on that network |
| `alias` | required | as in 0013: the machine reaches the service at `http://<alias>.localhost` |
| `methods` | `[GET, HEAD]` | as in 0013: the methods the machine may send |
| `journal` | `false` | as in 0013, written in the reaching vm's journal |

- An entry has `port` or `network` with `service`, never both: ``reach[0] has port and network: one entry reaches a port of the hub or a service on a network``. `build` on an entry of this form is an error, ``reach[0].build: a template's builder joins no network``, see [Open questions](#open-questions).
- **Layers.** The entries merge entry by entry as in 0013, keyed by the network resource and the service name: a later layer's entry for the same service replaces the earlier one whole. A template, a pipeline's `vm` and a vm's own document may set them; in the example the template sets none and each pipeline grants its own methods.
- **Aliases** follow 0013's rules, and are checked for clashes after the merge across both forms: an alias given to a port of the hub and to a service is an error of the vm.
- **The name.** A service has only its alias in the vm. The full names of 0013 (`<port>.<workspace>.<host>.<base>`) are the hub's, and a service is not on the hub. `status.reach[].name` is `null` for these entries.
- **The same address.** The daemon inside writes the alias in its `# runy reach` block of `/etc/hosts`, mapped to its loopback, exactly as for a port of the hub. A config that names `http://bazel-cache.localhost` keeps working when the service moves from the hub to a vm or back: only the grant's entry changes.
- **A vm that publishes a service may reach it.** Its entry is checked by its own guard like any other caller's. This is how `lander` writes: through its own guard, with `PUT` granted. A process in it may also call `127.0.0.1:9092` directly; it is the vm the service runs in, and it is trusted with the service.

### A request

1. A process in `t-12` sends `GET http://bazel-cache.localhost/cas/<hash>`.
2. The system resolves `bazel-cache.localhost` to the loopback, from the `# runy reach` block. The daemon's proxy finds the alias, sees that its entry is a service on a network, and sends the request over the private network to the address and `listen` port the hub told it: `10.1.1.2:9092`. It removes hop-by-hop headers and adds nothing about the caller. The link to the hub is not used and need not be up.
3. In `lander`, the guard reads the connection's source address, `10.1.1.7`, and finds the vm the hub told it holds that address and the methods that vm's entry grants. When the method is granted, it sends the request to `127.0.0.1:9092` with `Host: localhost:9092` and streams the answer back; otherwise it answers itself.

The forwarding rules of 0013 apply in the guard: bodies stream both ways with no size limit, redirects are returned, a browser's request (`Origin`, `Sec-Fetch-*`) and an `Upgrade` are refused with `403`, at most 64 requests of one source are in flight, and a request beyond that waits up to 10 seconds for a slot. The grant is checked per request, against the list as the guard holds it then.

**Who enforces what.** The proxy in the reaching vm only routes: it runs in a machine that may run anything, and a process there can connect to `10.1.1.2:9092` itself. It gets the same answers, because the guard decides by the source address. The source address is the machine's: Hetzner's network drops a packet whose source is not an address assigned to the sending server (reverse path filtering at its gateways, [Hetzner's networks FAQ](https://docs.hetzner.com/networking/networks/faq)), and only runy, through the API, assigns addresses to its servers. The addresses the guard trusts come from the hub, which reads them from Hetzner, never from what a machine announces.

**How the guard learns its grants.** The hub tells the daemon inside the publishing vm, over its link, each publication with the addresses allowed to call it, the machine of each and its methods, and tells it again when a member joins, leaves, changes its `reach` or gets another address. Each reaching vm's daemon is told the address and `listen` port of each service it reaches, and the state of the service, over its own link, as 0013 tells it its aliases.

### Answers

Besides the service's own responses, the reaching vm sees:

| status | from | when | body |
|---|---|---|---|
| `403` | the guard | the method is not granted | ``service cache on network build: machine t-12 may not PUT (granted: GET, HEAD)`` |
| `403` | the guard | a browser's request, or an upgrade | the reason |
| `404` | the guard | the source address is not a vm granted the service | ``service cache on network build is not granted to 10.1.1.9`` |
| `503` | the reaching vm | the publishing vm is not running: stopped, being made, `Error` | ``service cache on network build is unavailable: machine lander is stopped`` |
| `503` | the reaching vm | no vm publishes the service | ``no vm publishes service cache on network build`` |
| `503` | the reaching vm | the machine has not been told where the service is (its link was never up since its daemon started) | ``this machine does not know where service cache is yet (its link to its host is down)`` |
| `503` | the guard | no slot within 10 seconds, with `Retry-After: 1` | ``64 requests of this machine in flight`` |
| `502` | the guard | nothing answers on the service's port | ``service cache (127.0.0.1:9092 in lander): connection refused`` |
| `502` | the reaching vm | the guard does not answer within 15 seconds, or the connection is refused | ``service cache at 10.1.1.2:9092 did not answer within 15s`` |

The guard journals a refusal once per source, method and answer in the publishing vm's journal on the hub, as 0013 does on the hub, through the link. The reaching vm's status counts its own requests.

### The firewall

Hetzner's firewalls do not filter private network traffic. Its FAQ says private networks are not secured by firewalls yet, "because we consider the private networks to be secure", and that "the Firewall only applies to packets that leave the layer 2 domain" ([Hetzner's firewall FAQ](https://docs.hetzner.com/cloud/firewalls/faq/)). The firewall of 0014 keeps applying to the public addresses only.

So runy limits access in two places:

- **The guard** decides who may call a service and with which methods, as above. It is the grant.
- **The filter** keeps everything else on a member closed to the network, so a member's other services (a web server an agent starts on all addresses, sshd) are not reachable from the other members, and a service bound to all addresses cannot be reached around its guard.

#### The filter

Every member of a `network` gets an nftables table `runy-network`, written by the hub over ssh as root when the vm joins and on every link, on the interface of each named network it is on:

- inbound, from the network's range: established and related traffic, ICMP, and TCP to the `listen` ports of the services this vm publishes on that network. Everything else is dropped.
- outbound, nothing is filtered.

The hub reads the table back on every link and writes it again when it differs, with a journal line: ``machine t-12: runy's filter on network build was changed in the machine; written again``. A process running as root in a member can still remove the filter between two checks. That opens only that member's own services to the network: it cannot widen what the guard of another vm grants. A member whose image lacks `nft` is `Error` before it joins: ``network build: machine t-12 has no nft; install nftables in the template's build``.

The networks of 0014 (`hetzner.network: true`) are unchanged and stay open between their members: joining is still their grant.

### Joining

A vm is a member of a network when its spec (after the layers) has a `publish` or `reach` entry that names it. There is no separate key to join: a member that neither publishes nor reaches anything would only be closed off by the filter.

- **At creation** the server is created on the network, or created off, attached with its kept address and started (a publisher). Without `location`, the vm is placed in a location of the network's zone; a vm whose `location` lists only locations of another zone is an error, ``network build is in eu-central; location ash is in us-east``.
- **On a running vm** (a `reach` entry naming the network added to a template, a pipeline or the vm), joining is a change of the stopped class: the server is shut down, attached, and started. Hetzner's API attaches and detaches a running server, but the system inside configures a new interface when it starts (cloud-init on Ubuntu 22.04 and later, `hc-utils` on Debian, [Hetzner's network configuration](https://docs.hetzner.com/networking/networks/server-configuration)), so runy restarts it rather than hope the interface comes up. The disk and the work of the create hooks survive. The change is held until the vm is idle, as other held changes are ([vm-instance.md](../spec/kinds/vm-instance.md#held-changes)). See [Open questions](#open-questions).
- **Leaving** (the last entry naming the network taken away) detaches the running server without a restart, and the filter's rules for that network are removed.
- **Changing grants** without joining or leaving (methods, aliases, another service on a network the vm is already on) applies at once, as 0013's changes do: the hub tells the guards and the reaching daemons, and the next request meets the new grant.
- **Limits.** A Hetzner server is on at most three networks. A vm whose entries name more, counting the pipeline network of `hetzner.network: true`, is an error: ``reach: machine t-12 would be on 4 private networks (build, mirror, db, and its pipeline's); Hetzner allows 3``. The ranges of the networks one vm is on must not overlap (the pipeline networks of 0014 use `10.0.0.0/16`): ``networks build and mirror both use 10.1.0.0/16, and vm t-12 is on both``.
- **One project.** A vm joins only networks of its own project: its `hetzner.token` and the network's must name the same secret resource, ``network build is in the project of secret hcloud; vm t-12 uses secret hcloud-eu``. The values are never compared.
- **Status.** `status.hetzner.networks` lists the vm's networks with its address on each, beside 0014's `network`.

### Other drivers and boxes

A `publish` entry, or a `reach` entry of the network form, on a vm whose driver is not `hetzner` is an error at check time: ``reach[0]: driver smolvm cannot join network build (networks are for driver hetzner)``. On a `box` both are errors: runy does not make a box's machine and cannot attach it. The 0013 form of `reach` is unchanged for every driver.

### Failure modes

- **The publishing vm is stopped, being made or `Error`.** The reaching vms answer `503` themselves, from the state the hub told them. Bazel treats a failed remote cache read as a warning and builds locally.
- **The publishing vm is recreated.** Its disk is new, so the cache is empty until it is filled again. Its address is kept when free, so the reaching vms need not be told anything. When the address was taken, the hub tells every reaching vm the new one before the publication is `ready` again; requests meanwhile are `503`.
- **The service crashed.** The guard answers `502` and journals it once.
- **Sleep.** A hetzner vm never sleeps ([0014](0014-hetzner.md#a-hetzner-vm-never-sleeps)), so a publisher is never asleep. Should a later driver with networks sleep, a request to a sleeping publisher would be `503` and would not wake it; that is for the proposal that adds such a driver.
- **The hub is unreachable.** The data path does not touch the hub: requests keep flowing between vms. Grants do not change while the publisher's link is down. A vm made meanwhile is refused (`404`) until the publisher's link is up again; a vm retired meanwhile is deleted with its server, so its address sends nothing. An address Hetzner gives a new member could be the address of a member deleted while the publisher's link was down; until the guard is told, the new member gets the old one's grant. Both were made by the same daemon; see [Open questions](#open-questions).
- **The network is deleted under its vms**, outside runy: the members lose their interface, every request is `502` or `503`, and the network resource makes it again and the members join again (each restarts once).
- **The network's document is removed** while vms name it: the vms are `Error` and stay attached; the network is held until no server is on it, then deleted.
- **A member is moved to another project's token**: the vm is `Error` before anything changes, see [Joining](#joining).

### Checks

`runy check` reports, besides the per-field errors above:

- a `network` with a driver other than `hetzner`, without `hetzner.token`, a token that is not a whole secret reference, an unknown `zone`, a `range` that is not a private `/16`;
- `publish` on a template, a pipeline's `vm` or a box; an entry without `network`, `service` or `port`; a `service` that is not one DNS label; a `port` or `listen` outside 1 to 65535; one service published by two declared vms; two publications of one vm on one `listen` of one network;
- a `reach` entry with both `port` and `network`, or `service` without `network`; `build` on an entry of the network form; an alias clash across both forms;
- for each vm, after the layers: a driver other than `hetzner`; another token secret than the network's; a `location` outside the network's zone; more than three networks; overlapping ranges;
- a warning, not an error, for a `reach` entry naming a service no declared vm publishes (the publisher may be applied later): ``reach[0]: no vm declares service cache on network build``.

### Testing

- **The fake Hetzner API** of 0014 gains networks: create, list by label and name, delete (refused while a server is on it, as runy relies on never deleting one), `add_subnet`, and the server actions `attach_to_network` (with an `ip`, refusing a taken address and a fourth network) and `detach_from_network`. A server's `private_net` is in its listing. A test can delete a network outside runy.
- **A fake guest.** The guard is tested apart with the source address given by the test. An integration test runs two fake guests whose daemons listen on two loopback addresses (`127.0.0.2`, `127.0.0.3` on Linux; the test is Linux only), as a publisher and a reader, and checks that a `GET` passes, a `PUT` from the reader is `403`, a `PUT` from the publisher passes, and an unknown source is `404`. The fake ssh records the nftables script instead of running `nft`, and a test checks its rules.
- **What the tests cover:** a network made, adopted, held while vms are on it and deleted when the last leaves; a vm joining at creation and a running vm joining by a restart; a publisher made again with its address; a grant changed while requests flow; the publisher's link down and up again; the network deleted outside runy; every check above.
- **The live test** of 0014 gains, behind its own flag, two `cx23` servers on one network: one runs a small HTTP server on loopback and publishes it, the other reaches it, and the test checks the read, the refused write, a direct connection to the service's port refused by the filter, and that nothing is left in the project.

## Compatibility

- A new kind and a new key, and a second form of `reach` entries. Existing resource files are unchanged. An older daemon refuses `kind: network` as an unknown kind and `publish` as an unknown key.
- `hetzner.network: true` keeps its meaning: the open network of the vm's pipeline. It counts against the three networks of a server.
- Guests follow the hub's build ([vm-instance.md](../spec/kinds/vm-instance.md#runy-inside-the-machine)), so a member runs a daemon with the guard and the proxy route.
- The template's builder joins no network, so builds are unchanged.

## Alternatives

- **A key only, `hetzner.network: <name>`,** with the network made on demand under that name and deleted with its last server. It is the smallest change, and `lander` is long-lived, so the network would rarely go away. Set aside: the project, zone and range would be repeated on every vm and template that names it, a typo would make a second network instead of an error, nothing would show the network apart from its members, and the network's life would be its members' rather than a document's.
- **The network on a pipeline** (`pipeline.network`), which other pipelines name. A network would die with the pipeline that owns it, and a single vm could not own one.
- **The read-only proxy in the reaching vm.** It is what routes the request, but whatever runs in that vm can connect around it. The grant has to be enforced where the service runs, as 0013 enforces it on the host.
- **Two ports on the cache vm**, a read port open to the network and the write port on loopback, guarded by the filter alone. bazel-remote has no read-only listener, so the read port would need a method filter anyway; and one read port cannot give one reader `PUT` and another not. The guard is that method filter, keyed on the caller.
- **A token checked by the guard** instead of the source address. A token in a ticket vm is spent by whatever runs there. The source address is tied to the machine by Hetzner's network, as the link is in 0013.
- **Through the hub, with 0013 as it is.** Every byte would cross an ocean twice over the hub's connection.
- **A tunnel between vms** (the mesh, WireGuard). It would work on every driver, but it adds a second network and its keys for vms that already share a free private network in one zone.
- **Hetzner firewalls for private traffic.** Hetzner does not offer them.
- **Opening the named networks like 0014's.** Every other service of the publisher, and every service a worker starts, would be reachable from every member, and a service bound to all addresses would bypass its guard.
- **Joining live, without a restart.** Hetzner's API allows it, but whether the interface comes up depends on the image; a restart is certain. See [Open questions](#open-questions).
- **Replacing 0014's per-pipeline networks with this kind.** They serve a different case (every member trusts the others) with no setup, and they are in use in the nightly channel.

## Open questions

- **Joining a running vm without a restart.** If Ubuntu's cloud-init and Debian's `hc-utils` bring up a hot-plugged interface reliably, joining could be live. Worth a live test before deciding.
- **Reverse path filtering inside one subnet.** The networks FAQ states it for Hetzner's gateways. The live test should confirm that a server cannot send from an address it was not given to another server of the same subnet, since the guard's grant rests on it.
- **Stale grants while the publisher's link is down.** Should the guard refuse every caller after some time without its link (safer, but a far hub's outage would stop the cache), or keep its last list (as written)?
- **Builders on a network.** A template's refresh build could read the cache (`build` on a network entry), which needs the builder to join the network for its build and leave it before the snapshot. Not in the first version.
- **Folding `hetzner.network: true` into the kind** later, as an implicit network per pipeline, so there is one kind of network.
- **Raw TCP and gRPC services,** as in 0013: a guard per TCP port could only grant all or nothing. bazel-remote's gRPC port is left out with them.
- **A network across checkouts.** As written, an entry names only a network of the vm's own checkout, as 0013's `port` does. Two checkouts that want one cache would need a way to share it.
- **Addresses for every member,** not only publishers, so that a caller's address never passes to another vm.

## Status

Withdrawn (2026-12-21). A review found that the guard, `publish` and the network form of `reach` rebuild access control that a service such as bazel-remote already has: it serves reads to anyone and writes only to callers with a credential. The first use, a build cache read by short-lived vms, needs only that its vms share a private network, so the hetzner driver of [0014](0014-hetzner.md) gained a `network` key that joins a network created outside runy. A `network` kind can be proposed again if networks need a lifecycle of their own.
