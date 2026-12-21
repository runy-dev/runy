# 0013: Reach a service of the host

## Summary

A vm may be granted access to services its host runs, `port` resources of the checkout that declares the vm, with a new key `reach`. A process in the vm calls such a service by the port's own name, the one the host's proxy already serves it at ([names.md](../spec/names.md#default-port-names)), such as `http://cache.app.desk.localhost`, or by the alias its entry gives it, `http://bazel-cache.localhost`, which survives renames on the host. The daemon inside sees that the name belongs to its host, carries the request over its link, and the host checks it against the vm's grant and forwards it to the port on loopback. The grant names the port and the HTTP methods the vm may send, read only by default. It is set on a template, a pipeline's `vm`, a single vm or a box, merged entry by entry like `secrets`, and a template's builder gets a grant only when its entry says so. The host enforces it by the machine the link belongs to, so nothing in the vm can widen it. The first use is a build cache on the hub that every vm, and the template's builds, read and write.

## Motivation

A hub `desk` runs a build cache, a `process` serving HTTP on a `port`. Its vms are made from the template `devbox`: the vms of the pipeline `tickets`, each running a coding agent on one ticket, and `integrator`, which checks pull requests before it lands them. Each starts from a build of the template and then builds again, from scratch, everything its branch changed and much it did not. A shared cache would save most of that. Today no vm can reach it:

- A vm refuses private destinations by default, the host's own addresses among them ([vm-instance.md](../spec/kinds/vm-instance.md#private-destinations)). Opening them with `egress: { block_private: false }` opens every port the host serves to every process in the vm, the daemon's API included, which can run commands on the host. A vm on the smol machines cloud has no network path to the host at all.
- `ports` map a host port into the guest, never the other way. Machine routes ([machines.md](../spec/machines.md#machine-routes)) go from the hub into a machine. In the guest, the name the host's proxy serves the cache at is an unknown host today: the guest's proxy answers it `404`.
- The secrets gateway is the one way out of a vm to something the host holds. It forwards only to HTTPS on port 443 of a host with a publicly trusted certificate, and only for a secret ([secrets.md](../spec/secrets.md#rules)). A service on the host's loopback is neither.

Which vm reaches which service is the host owner's decision, made per port. A cache is a clear case of the trade-off. Every vm that may write it can store a wrong action result, from a bug or from the agent code it runs, and every other vm then reuses that result as if it had built it; only content is checked against its hash, not which action produced it. An owner whose vms run their own agents on their own repository may accept that for the time it saves, and let every vm write. An owner whose template runs untrusted code, such as pull requests from outside, grants that template read only. Other services need the same choice: a package mirror that every vm reads, a staging database's HTTP API that one vm may change. A shared password does not make the choice hold, since a password in a vm's config is spent by whatever runs there. The check has to happen on the host, keyed on which machine asks.

Grants on a template reach every instance and no later layer can take one away ([pipeline.md](../spec/kinds/pipeline.md#the-layers)), and some keys can only be set on the template at all: an instance or a pipeline cannot set `volumes` ([vm-instance.md](../spec/kinds/vm-instance.md#instances-of-a-template), [pipeline.md](../spec/kinds/pipeline.md#its-vm-settings)). Mounting the cache's folder into every vm would make it writable by all of them with no way to narrow one. The grant has to be settable per instance and per pipeline, with a rule for how it meets the template's.

## Behaviour

```yaml
kind: vm.template
name: devbox
spec:
  driver: smolvm
  image: debian:bookworm-slim
  net: true
  daemon: true
  reach:
    - port: ${ port.cache }
      alias: bazel-cache
      methods: [GET, HEAD, PUT]
      build: true
```

A process in any instance of `devbox`, and a step of its builds, may `GET`, `HEAD` and `PUT` `http://bazel-cache.localhost/...`, or the port's full name on the hub `desk` in the checkout `app`, `http://cache.app.desk.localhost/...`. Any other method is answered `403` by the host.

### The key

`reach` is a list of entries, on a `vm.instance`, a `vm.template`, a pipeline's `vm` and a `box`. It needs `daemon: true` on a vm, since the requests go over the daemon link: ``reach needs daemon: true``.

| field | default | meaning |
|---|---|---|
| `port` | required | the port resource to reach: exactly one whole reference, `${ port.<name> }` or `${ ns.<namespace>.port.<name> }` |
| `alias` | required | one DNS label: the vm reaches the port at `<alias>.localhost`, see [The alias](#the-alias) |
| `methods` | `[GET, HEAD]` | the HTTP methods the vm may send: a list of method tokens, or `all` |
| `journal` | `false` | `true` writes every request to the vm's journal, not only refusals |
| `build` | none: the builder gets nothing | on a template only: `true` grants the builder the entry's `methods`, `{ methods }` grants it others, see [Builds](#builds) |

- **The port is a resource, not a number.** `port` is read as the reference it is: the entry names the port resource, and the host forwards to the port's current value. A port that moves (its `restart` signal, a `preferred` that becomes free) is followed without a change to the vm. A literal number is refused, since it names nothing the host declares and would reach whatever listens there: ``reach[0] (port must name a port resource, `${ port.<name> }`, found 9092)``.
- **Only the host's own services.** A port that is a child of a `vm.instance` or `vm.template` maps into a machine, and reaching it would reach another vm: ``reach[0] (port _/port/dsk-58.ssh is mapped into machine dsk-58; reach serves the host's own ports)``. A port with `routes: false` has no default name, so a vm has nothing to call it by: ``reach[0] (port _/port/cache has routes: false, so it has no name to reach it at)``.
- **Read only by default.** An entry without `methods` may only read. Writing is said where it is granted.
- **HTTP only.** The entry grants HTTP/1.1 requests. A request with `Upgrade` (a WebSocket) is refused with `403`. `CONNECT` to the name stays what it is in the guest today, an unknown host. See [Raw TCP](#raw-tcp-later).

The errors name the entry, as the errors of `secrets` do: an entry without `port` or `alias`, an `alias` that is not one DNS label or is reserved (see [The alias](#the-alias)), a key the table does not have, a port named by two entries, a method that is not an HTTP token, an empty `methods`, and `build` on an entry of an instance, a pipeline or a box (``reach[0].build is for a template's entries: a builder is the template's``). A port that is not declared is an `Error`; one that is declared but not running is not, see [Answers](#answers).

**Why `reach`.** The key adds no name family: its names are the ports' own and the aliases each entry chooses. A name like `host_ports` was weighed. It reads too close to `ports`, whose entries are mappings from the host into the guest, the other direction. `reach` says what the entry allows, the way `tasks` lists what a vm may ask the hub to run, and it leaves room for a TCP form later.

### The name a vm calls

The vm calls the port by its default name on the host, `<port>.<namespace>.<workspace>.<host>.<base>` (`<port>.<workspace>.<host>.<base>` for a top-level port), exactly as the port's status shows it on the host: `<host>` is the hub's host label, `<workspace>` the label of the checkout that declares the vm, `<base>` the hub's base domain. A vm may also call the entry's alias, see [The alias](#the-alias), which does not change.

- **Ports gain `status.host`.** A port's `status.url` carries `:<proxy port>` of the host's proxy when it does not listen on port 80, a port the guest's proxy need not have, as the gateway's `status.url` does ([secrets.md](../spec/secrets.md#the-url)). A port's status gains `host`, its default name alone, without a scheme or a port, `null` with `routes: false`. A command written for a vm uses `http://${ port.cache.status.host }`.
- **In the guest.** The daemon inside a linked machine knows its hub's host label (the link's greeting, [machines.md](../spec/machines.md#what-the-remote-can-ask-of-the-hub)) and base. Its proxy takes a request whose `Host` ends in `.<hub host label>.<hub base>`, the port of the `Host` header ignored, and that none of its own routes holds, and carries it over the link. Its own names win, as a local route wins everywhere ([names.md](../spec/names.md#clashes)): the guest's own ports end in its own host label, and should that label be its hub's, its own routes are served and the hub's ports of the same name are not reachable from it. Every other name (the machine's own, a mesh peer's, another machine's under its own label) is served as today.
- **The host decides.** The guest sends the name, the method, the path and the headers, never an address. The host reads the name against the default names of the ports the calling vm's entries grant, computed from the port, the vm's checkout, its host label and base as they are at that moment, not against its route table. A name that is not one of those gets `404`, whatever else it might name on the host: another port, a port of another checkout, a machine's port under the host-qualified form (`web.app.sandbox.desk.localhost`), or the host's API name `api.desk.localhost`. The API is never reached through this path.
- **One form.** A port of the host has one default name, which carries the host label; the host-qualified and short forms of [machines.md](../spec/machines.md#machine-routes) are a machine's, and both are refused here. A port's `domains` entries (`web.localhost`, `https://web.example.com`) carry no owner label and are not reached this way: a vm calls the default name.
- **The host's proxy is unchanged.** It serves those names to its own loopback clients as before, without a grant. The grant governs only requests carried over a machine's link.
- **Renames.** The name follows the host label, the base and the checkout's label (`app` becomes `app-2hx049km` when another checkout of that folder name is registered). A request is matched against the name current when it arrives; a vm that wrote the old name into a file gets `404` until it is written again. The alias does not move.
- **A base other than `localhost`.** `*.localhost` resolves to the loopback in the guest. Under another base the guest needs a DNS answer for the full name pointing at its loopback, as the host does; runy provides none. The alias needs no DNS.

### The alias

Each entry names the port once more with `alias`, one DNS label, and the vm reaches the port at `http://<alias>.localhost`, and at `<alias>.<base>` as well when the guest's own base is another. `*.localhost` resolves to the loopback without setup, so the alias works whatever the hub's base, where the full name needs DNS under another base.

- **Served only in a machine.** The hub tells the daemon inside the aliases of its vm (the labels alone, not the ports) over the link, with every registration and whenever the vm's entries change, as it tells it that its grants changed. The guest's proxy serves exactly those names, to its loopback clients, and carries their requests over the link like the full name. The host reads an alias as its entry's port and checks the same grant: answers, journals and counters are the same. An alias is not a route of the host, mesh peers are not told of it, and `CONNECT` does not reach it.
- **It never changes** with the host label, the base or the checkout's label. It is what a hook, a build step or a config file in the vm should write. The full name keeps working through the same grant: it is the name people and statuses already show, and a vm that has it from elsewhere (a link in a ticket, a page) needs no second name to call it.
- **Validation.** An alias is one DNS label (lowercase letters, digits and `-`). It may not be a reserved label, `ssh`, `api`, `secret`, `runy` or `localhost` ([names.md](../spec/names.md#reserved-labels)): ``reach[0] (alias `runy` is reserved: in the machine runy.localhost is its daemon's console)``. After the layers are merged, two entries of one vm with the same alias are an error of the vm that names both entries and the layers they come from: ``reach: alias bazel-cache is given to port _/cache (template devbox) and to port _/mirror (the vm's own document)``. An alias that is taken away stops being served, and a request already sent with it is answered `404` by the host.
- **Names the guest serves itself.** The one-label names a guest's proxy answers under its base are its console, `runy.<base>`, which is reserved, and its own `domains` entries of one label (`app.localhost`), which the hub cannot see. A guest's own route wins, as a local route wins everywhere ([names.md](../spec/names.md#clashes)): an alias that one of the guest's `domains` entries holds is not served, the vm's status on the hub shows that entry as `shadowed` with the guest's resource that holds the name, and the vm's journal says ``reach: alias app is held in the machine by port demo/web; the vm reaches port _/web only by its full name``. An alias wins over a mesh peer's route of the same name, as a local route does. Every name of two labels or more (the guest's own ports, its ssh and API names, its vms' mappings, the gateway's names, machine and mesh routes) is unaffected.
- No label is reserved by this proposal.

### Only the vm's own checkout

An entry may name only a port of the checkout that declares the vm on the host, in any of its namespaces. This is what `${ port.<name> }` reads anyway: a reference is read in the vm's workspace ([expressions.md](../spec/expressions.md#scope)). The grant sits in the files of the checkout whose services it opens, so whoever can grant a port is whoever declares it. Another checkout on the host, such as a second clone or a worktree with its own stacks, is other files whose ports their own documents decide about, and two checkouts of one repository have ports of the same name, which a vm would otherwise address by a checkout label that changes when a third is registered. A vm that needs a service of another checkout is declared in that checkout. For a pipeline's `vm`, the checkout is the pipeline's, which is the vm's.

### A request

1. A process in the vm sends `GET http://cache.app.desk.localhost/cas/<hash>`.
2. The daemon inside carries it over its link to the host, as in [The name a vm calls](#the-name-a-vm-calls).
3. The host finds the calling machine's vm, by the link, never by anything the request carries, and the entry whose port has that name.
4. When the method is granted, the host sends the request to `127.0.0.1:<the port's value>` with `Host: localhost:<value>` and streams the answer back. When it is not, it answers `403` itself and nothing reaches the service.

The rules of the forwarding:

- Request and response bodies stream both ways, with no size limit.
- Hop-by-hop headers are removed. No `X-Forwarded-*` or `Forwarded` header is added, and nothing about the caller is sent to the service.
- Redirects are returned to the client, never followed.
- A request from a browser, one with an `Origin` or a `Sec-Fetch-*` header, is refused with `403`, as by the gateway, so a web page opened in the vm cannot spend the vm's grant.
- At most 64 requests of one machine are in flight on the host at a time. A request beyond that waits up to 10 seconds for a slot, then is answered `503` with `Retry-After: 1`.
- The check is made for each request. A request already forwarded when its grant is taken away runs to its end; the next one is refused.

### Answers

Besides the service's own responses the vm sees:

| status | when | body |
|---|---|---|
| `403` | the port is granted, the method is not | ``port _/cache: machine dsk-57 may not PUT (granted: GET, HEAD)`` |
| `403` | from a browser, or an upgrade | the reason, without the entry's grant |
| `404` | the name is no port the vm is granted | ``cache.app.desk.localhost is not a port of desk that this machine is granted`` |
| `503` | a granted port is not running: idle, stopped, in a disabled namespace, not allocated yet | ``port _/cache is idle`` (or `is in the disabled namespace ci`, `is not allocated yet`) |
| `503` | the machine's link to its host is not connected | ``this machine is not linked to its host (disconnected)`` |
| `503` | no slot within 10 seconds | ``64 requests of this machine in flight`` |
| `502` | the port runs, but nothing answers on it | ``port _/cache (9092): connection refused`` |
| `502` | the host does not answer within 15 seconds | ``the host did not answer within 15s`` |
| `400` | a bad request target | |

One `404` covers a name that is no port and a port that is not granted, so a vm learns of the host's ports only what its grants and its own files tell it. A `403` names the port and its methods: the grant is the vm's own, and saying what is granted is what lets an agent stop retrying. A port in a disabled namespace is `503` only when the vm is granted it; otherwise it is the same `404`.

### Journals

The vm's journal on the host has a refusal, once per machine, port, method and answer, until the vm's grant changes:

```
machine dsk-57 asked to PUT on port _/cache over the hub: refused, the vm grants GET, HEAD
machine dsk-57 asked for port _/cache over the hub: unavailable, the port is idle
machine dsk-57 asked for web.app.desk.localhost over the hub: no granted port of that name
```

A granted request is counted in the vm's status, not written, since a build sends thousands. With `journal: true` on the entry every request is written with its method, its path without the query, the status, the bytes each way and the time it took. A header, the query and a body are never written.

### Layers

`reach` follows the layers of [pipeline.md](../spec/kinds/pipeline.md#the-layers), as `secrets` and `tasks` do:

- **Entry by entry, by port.** The template's entries, then the pipeline's `vm.reach`, then the vm's own. A later layer's entry for the same port resource (read in its own layer's namespace) replaces the earlier one whole, its `alias`, `methods` and `journal` included. The others are kept. Aliases are checked for clashes after the merge.
- **Narrowing is replacing.** An instance that should only read a port its template grants `PUT` on writes an entry for that port with `methods: [GET, HEAD]`. No layer removes an entry outright, as no layer removes a grant ([0009](0009-pipeline-vm-settings.md)): a port that not every vm of a template should reach belongs on the pipeline or the vm.
- **A pipeline's `vm`** takes `reach` like `secrets`: it is added to the keys of [Its vm settings](../spec/kinds/pipeline.md#its-vm-settings), and its references are read in the pipeline's namespace (`${ ns._.port.cache }` for a top-level port).
- **A branch** takes its source's spec, and so its source's entries, and may set its own.
- **A box** takes `reach` too: its daemon's requests come over its link and are checked against the box's entries, ports of the checkout that declares the box.

### Builds

A template's entries are for its instances. Its builder gets an entry only when the entry has `build`: `build: true` grants the builder the entry's `methods`, `build: { methods: [...] }` grants it others. The builder takes no part of an entry without `build`, as it takes no `resource` secret.

- A builder with such an entry is linked while its steps run, as a builder with a `proxy` entry of `secrets` is ([vm-template.md](../spec/kinds/vm-template.md#builds-that-use-the-gateway)): the steps can call the port's name, the builder is a machine of the hub meanwhile, and the link is closed before `stamp` and the pack. The template needs `daemon: true`. (secrets.md's section on templates still says a builder gets no secret; vm-template.md is the current text, and it is the one this follows.)
- The builder's calls are checked against its own grants, under the builder's machine name, and journalled in the template's journal.
- A change of `reach` never makes a build stale.

### Changes

A change of `reach`, in any layer, applies at once and is not held until the vm is idle ([vm-instance.md](../spec/kinds/vm-instance.md#held-changes)), as a `proxy` entry's change is not: it touches neither the machine nor its link, and since the check is the host's, the next request meets the new grant. A grant added on the host reaches a running vm without a restart. Like `secrets` and `tasks`, `reach` is a key of the prepare class ([In-place updates](../spec/kinds/vm-instance.md#in-place-updates)).

The daemon inside learns the aliases and nothing else of the entries: it carries every alias and every name under its hub's label to the host, which alone knows the grant.

### Status

A vm's status gains `reach`, one object per granted port:

```json
{
  "reach": [
    {
      "port": "_/port/cache", "value": 9092, "methods": ["GET", "HEAD", "PUT"],
      "alias": "bazel-cache", "url": "http://bazel-cache.localhost", "name": "cache.app.desk.localhost",
      "state": "ready", "requests": 1842, "refused": 3, "bytes_in": 3221225472, "bytes_out": 1048576
    }
  ]
}
```

| field | meaning |
|---|---|
| `port`, `value` | the port resource and its current value on the host |
| `methods` | the methods in effect, after the layers; `["*"]` for `all` |
| `alias`, `url` | the entry's alias and its URL in the vm, which does not change |
| `name` | the port's current default name, which a vm may call too and which follows renames |
| `state` | `ready`; `unavailable` with `reason` (the port is idle, the link is down); or `shadowed` with `reason` when a name the guest serves itself holds the alias |
| `requests`, `refused`, `bytes_in`, `bytes_out` | counted since the machine last linked; `bytes_in` is what the vm received |

While a build runs, the template's status shows the builder's grants under `builder.reach`.

`runy get vm.instance/dsk-57` lists them:

```
Reach:
  port _/cache (9092)  http://bazel-cache.localhost (cache.app.desk.localhost)  GET, HEAD, PUT  ready  1842 requests, 3 refused
```

`runy ps` shows, on each port that vms reach, how many and how many may write, a method other than `GET`, `HEAD` and `OPTIONS`: `cache  9092  ready · reached by 7 vms (7 write)`. `runy get port/cache` lists them under `Reached by:`, a template's builder counted as `vm.template/devbox (builds)`.

### Raw TCP (later)

The first version serves HTTP, because the `methods` filter is what makes read and write different grants and because an HTTP request carries the name the guest routes by. Raw TCP (a database's own protocol, a cache's gRPC) would need a listening port in the guest per entry (`listen: 5432`), since TCP carries no name, or `CONNECT` to the port's name; and its grant could only be all or nothing. It can be added as `protocol: tcp` on an entry without changing the HTTP form. gRPC over HTTP/2 is left out with it: every call is a `POST`, so the methods filter says nothing there.

### An example: a build cache on the hub

The hub `desk` runs bazel-remote in its checkout `app`:

```yaml
kind: port
name: cache
spec:
  preferred: 9092
---
kind: folder
name: cache
spec:
  cache: true
---
kind: process
name: cache
spec:
  cmd: bazel-remote
  args:
    - --dir=${ folder.cache }
    - --max_size=100
    - --http_address=127.0.0.1:${ port.cache }
  restart: always
```

Every vm of the template and its builds read and write it:

```yaml
kind: vm.template
name: devbox
spec:
  driver: smolvm
  image: debian:bookworm-slim
  net: true
  daemon: true
  reach:
    - port: ${ port.cache }
      alias: bazel-cache
      methods: [GET, HEAD, PUT]
      build: true
  build:
    - git clone https://forge.example.com/acme/app /work/app
    - printf 'build --remote_cache=http://bazel-cache.localhost\nbuild --remote_max_connections=32\n' > /etc/bazel.bazelrc
    - cd /work/app && bazel build //...
  refresh:
    - git -C /work/app pull -q --ff-only
    - cd /work/app && bazel build //...
```

- A build of `devbox` builds `main` and uploads what it built.
- Each instance, a ticket's vm of `tickets` and `integrator` alike, inherits the entry and the system bazelrc, reads the cache and uploads its own results. `integrator` and the pipelines override nothing.
- `--remote_max_connections=32` keeps a build under the 64 requests in flight that one machine may have, with room for a second build in the same vm.
- An owner who later lets the template build outside pull requests narrows it, on the template or on the pipeline that runs them: `reach: [{ port: ${ port.cache }, alias: bazel-cache }]` reads only, and Bazel reports each refused upload as a warning and builds on.
- While the cache process is stopped, a vm's requests are `503` and Bazel builds locally.
- The bazelrc is written once, at build time, with the alias: a rename of the checkout or of the host leaves every vm's copy working.

Other uses follow the same shape: a package mirror (`methods: [GET, HEAD]` on the template), a staging database's HTTP API granted `all` to one instance that runs migrations, an internal API that only the integrator may `POST` to.

### Throughput

Every request crosses the machine's link: for smolvm the driver's exec stream, for a smol machines cloud vm the API's tunnel over the internet. A cache that moves gigabytes moves them over that link, beside the link's own calls. For a cloud vm, fetching a large output from the hub may be slower than building it; Bazel's `--remote_download_minimal` keeps downloads to what a build needs. runy makes no promise of throughput, and the counters in the status are there to measure it.

A cache whose store lives elsewhere, such as bazel-remote with an S3 backend, works unchanged behind the port: what the process does with the requests is its own. Letting a cloud vm reach that store directly, instead of through the hub, is outside this proposal; the secrets gateway already serves HTTPS hosts.

## Compatibility

- A new key. A spec without `reach` behaves as before. An older hub refuses `reach` as an unknown key.
- No label is reserved and no existing name changes. A guest's own `domains` entries keep their names: an alias they hold is shadowed, not the entry. A port's status gains `host`.
- In a linked machine, a name under the hub's label that the guest answered `404` before is now carried to the hub, which answers `404` unless it is granted. A guest whose own `domains` entry ends in its hub's label keeps it: its own routes win.
- Guests follow the hub's build, so a vm runs a daemon that carries the names. A box of an older version answers `404` for them until it is upgraded.
- A host port that a vm reaches today through `block_private: false` keeps working. Moving it to `reach` and closing private destinations recreates the machine once, as any change of `block_private` does.

## Alternatives

- **Opening private destinations.** `block_private: false` and the host's address: every port of the host, the daemon's API among them, open to every process in the vm, no per-vm or per-method grant, and nothing for a cloud vm.
- **A port mapping from guest to host,** done by the driver. Each driver would need its own, the cloud driver has no network path to the host, and the host would see a connection without knowing which machine sent it.
- **A name family of its own,** `<name>.reach.localhost` in the vm, as the gateway has `*.secret.localhost`. It reserves `reach` and adds a label to every name for no gain over `<alias>.localhost`, which needs no reserved label. The port's own name is the one people and statuses already use, and the host label in it already says whose port it is.
- **No alias, or a command that prints the current names** (`runy hub ports`). Every file a vm writes would hold a name that a rename on the host breaks, and a command only tells the vm after the fact.
- **A derived alias, `<port>[.<namespace>].host.<base>`,** with `host` meaning "this machine's host". It needs no field, but it reserves `host` (a machine or host label of that name would have to be renamed), it still carries the port's namespace, and it ties the name in every vm's files to the port's name on the host. A chosen label is shorter, and the entry can keep it when the port is renamed.
- **Extending the secrets gateway to loopback services.** Its grants are keyed on secrets and its forwarding on a public certificate. A service without a credential would need a dummy secret, and the gateway's guarantees (HTTPS, a checked certificate, the header set) would no longer hold for every gateway name.
- **A password the service checks,** handed to writers as a `resource` secret. Whatever runs in a vm granted the value can spend it or leak it. The host already knows which machine asks; a second credential adds nothing.
- **Ports of any checkout of the host.** A grant written in one checkout's files would open another's services, and a vm would address them by checkout labels that change when another checkout of the same folder name is registered. See [Only the vm's own checkout](#only-the-vms-own-checkout).
- **The grant on the port,** a list of vms or templates that may reach it. It would put every service's consumers in its own document, but a pipeline makes vms by the dozen, and a vm's grants already live on the vm: `secrets` and `tasks` are there, merged by the same layers. The port's side is shown instead (`Reached by`).
- **A builder that takes the instances' entries by default.** A build's disk is the start of every instance, and a builder that reads or writes a service no one meant it to is easy to miss. It takes an entry only when `build` says so.
- **A `cache` kind** that runs the cache itself and knows its protocol (which paths write, which hash checks apply). It could refuse an action result that does not match its outputs, and offer a tiered store. Set aside for now: `port`, `process` and `reach` compose into a cache today and serve other services the same way. A cache kind could later be a shorthand that declares those three.
- **Default `methods: all`.** It reads as "reach the port", but an entry written without thinking of writes would let every vm, and every agent in one, change the service. Read only by default makes the writer the line that says so.
- **Ports as references with their own form,** as a task's `status.ref` is (`runy-task:<namespace>/<name>`). `${ port.cache }` reads the number everywhere else, and a `${ port.cache.status.ref }` in every entry would be noise. The entry reads its reference as the resource instead, which the resolver knows statically.

## Open questions

- **Paths.** Should an entry take `paths` (prefixes) beside `methods`, for a service whose reads and writes share a method? Not in the first version.

## Status

Accepted (2026-12-20). In the nightly channel.
