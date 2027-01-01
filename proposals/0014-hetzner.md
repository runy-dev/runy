# 0014: Machines on Hetzner Cloud

## Summary

A `vm.instance` with `driver: hetzner` runs its machine as a server on Hetzner Cloud, in one Hetzner project whose API token is a secret the vm names. It is a machine of the local daemon like a smolvm or smolcloud one: the same hooks, runy binary, link, routed names, console, secrets, `reach` and mesh announcement. The hub reaches the server over ssh with a key it generates and registers in the project, pins the server's host key, which it hands the server itself, and runs the guest daemon's bridge over that ssh connection. A template builds in a builder server that is snapshotted and deleted; its instances are created from the snapshot. Servers are arm64 by default. A Hetzner server is billed by the started hour for as long as it exists, powered on or off, and cannot be paused, so a hetzner vm never sleeps: a pipeline counts it as awake until it is retired or removed, and deleting the server is what stops its bill. The vm's status shows the hourly price and what it has cost so far. The hetzner vms of one pipeline may share a private network that runy creates for the pipeline, so a cache or a database in one of them is reachable from the others without the hub.

## Motivation

The ticket vms and the integrator of a hub `desk` are smol cloud machines today ([0005](0005-cloud-machines.md)). The smol machines cloud bills by the second and pauses idle machines, which suits vms that wait most of the day. A vm whose agent is at work most of the time pays a busy hour there at many times the price of a server of the same size on Hetzner Cloud: a 4 vCPU, 8 GB arm64 server (`cax21`) costs a little under two cents an hour there, and never more than its monthly cap. For vms that work in long stretches and are retired when their ticket is done, the per-second billing and the pause buy little, and the hourly price decides.

Hetzner Cloud has an HTTP API that creates, starts, stops, resizes, snapshots and deletes servers, but it differs from the smol machines cloud in what runy relies on:

- **No exec, no file upload, no tunnel.** A server is a whole Linux system with a public address. The way in is ssh, which the hub has to authenticate and whose host key it has to trust.
- **No pause, and a stopped server is billed.** A server is billed from its creation to its deletion, by the started hour, whether it runs or not. Sleeping by a pause or a stop saves nothing.
- **Sizes are server types.** A server has a type with a fixed number of cores, memory and disk. `cpus`, `memory` and `storage` are not set one by one.
- **Packs are snapshots.** A snapshot of a server's disk is an image of the project, billed by the gigabyte per month, from which servers are created.
- **A rate limit per project**, 3600 requests per hour by default, refilled by one a second.

Nothing in runy can declare such a machine today. A `box` reaches a server someone made by hand, but runy does not create it, build it from a template, size it, delete it or count its cost.

## Behaviour

```yaml
kind: secret
name: hcloud
spec:
  encrypted: |
    -----BEGIN AGE ENCRYPTED FILE-----
    ...
---
kind: vm.instance
name: worker
spec:
  driver: hetzner
  image: ubuntu-24.04
  cpus: 4
  memory: 8192
  daemon: true
  hetzner:
    token: ${ secret.hcloud }
```

The hub `desk` creates a server `worker` in the project the token belongs to, of the cheapest arm64 type with at least 4 cores and 8 GB that is offered (`cax21`), installs runy in it over ssh, runs the hooks and links to the daemon inside.

### The hetzner block

| field | default | meaning |
|---|---|---|
| `token` | required | the project's API token, as a secret: `${ secret.<name> }`. A token written into the file is an error (`` `token` must name a secret (`${ secret.<name> }`), never the token itself ``). The value is read when each request is made and never stored, logged, shown in the status or part of an error. A token with read access only is refused at the first call that writes, with Hetzner's answer |
| `arch` | `arm64` | `arm64` or `amd64`: the server's architecture, which picks the server types considered and the guest runy binary |
| `server_type` | chosen, see [Sizes](#sizes) | a server type by name (`cax21`, `cpx31`). With it, `cpus`, `memory` and `storage` are checked against the type, not used to choose |
| `location` | none: Hetzner places the server | a location name (`fsn1`), or a list tried in order when a location cannot take the server, see [Creating a server](#creating-a-server) |
| `ipv4` | `true` | give the server a public IPv4 address. `false` makes an IPv6-only server, which the hub must reach over IPv6 and whose processes reach only hosts with IPv6 addresses |
| `ssh_from` | `[0.0.0.0/0, ::/0]` | the source addresses, as CIDRs, the server's firewall lets reach its port 22, see [The firewall](#the-firewall) |
| `network` | `false` | `true`: the server joins the private network of the vm's pipeline, see [The private network](#the-private-network) |
| `builder` | chosen, see [Templates](#templates) | for a template: the server type its builder uses, instead of the smallest type of `arch` whose disk holds the build. Ignored by a vm |
| `url` | `https://api.hetzner.cloud/v1` | the API's base URL |

The block is a driver block like `smolvm` and `smolcloud`: a block for another driver than the selected one is an error, and a pipeline's `vm` ignores `hetzner` with a warning, as it ignores `smolcloud`.

### The common keys

- `image` names a Hetzner image of the server's architecture, a system image such as `ubuntu-24.04` or `debian-12`, and defaults to `ubuntu-24.04`. The default is pinned: it changes only with a runy release that says so, never because Hetzner offers a newer system, so two vms of one spec are made from the same image. An OCI reference is an error: ``driver `hetzner` creates servers from Hetzner images (`ubuntu-24.04`, `debian-12`); `debian:bookworm-slim` is an OCI image``. An image that does not exist for the architecture is the resource's `Error` with Hetzner's answer. A server made from a pack or a template is created from a snapshot instead, see [Templates](#templates).
- The image must run cloud-init, as Hetzner's system images do: runy hands the server its ssh host key through it. A snapshot whose build removed cloud-init cannot start instances that runy can reach (``machine worker did not answer on ssh within 10m: its image may not run cloud-init``).
- `cmd` is an error: a server runs a whole system, not one workload (``driver `hetzner` runs a full system and has no workload command; run it from a hook or as a `process` in the daemon inside``). The resource's journal has no workload output.
- `user` is the user the commands runy runs in the server (hooks, build steps) run as, and `workdir` their working directory (`/root` by default). `env` is set for those commands and for the bridge, so a daemon the bridge starts inherits it. None of the three touches the server: a change applies to the next command, and a change of `env` closes and opens the link again.
- `ports`, `volumes`, `branch`, `branchable` and `egress` are errors naming the driver, as for smolcloud. `daemon: true` is required (``driver `hetzner` needs `daemon: true`: its servers have no host ports, so ssh and the services in them are reached through the daemon's link``). `net: false` is an error: a server needs its network for the hub to reach it.
- A `credential` entry of `secrets` is an error: Hetzner has no way to put a value on a server's requests without the server holding it (``driver `hetzner` cannot keep a credential out of the machine; grant the secret with `proxy: true` and use the gateway``). `proxy` and `resource` entries, `tasks` and `reach` work over the link as for any vm.
- `stop_timeout` (60 seconds by default) is how long a stop waits for the server to shut down before it cuts the power.
- `machine` must be a valid host name, see [Ownership](#ownership).

### Sizes

A server's cores, memory and disk come from its type. A vm without `server_type` gets the type chosen from what it asks for:

- the types of `arch` that Hetzner offers, not deprecated, and available in `location` (in the first location of a list that has one; anywhere without `location`);
- with at least `cpus` cores, `memory` MiB and `storage` GiB of disk (each left out asks for nothing);
- the cheapest by hourly price in that location; of equal prices, the one with fewer cores, then less memory, then the name.

Without any of the three keys the vm asks for 2 cores and 4096 MiB, the smallest arm64 type. The type is chosen when the server is created and recorded with the machine. It is chosen again only when `cpus`, `memory`, `storage`, `arch`, `server_type` or `location` changes, never because a price changed, so a vm does not move by itself. The status shows the type and what it gives (`cax21: 4 vCPU, 8 GB, 80 GB disk`), which may be more than the spec asked for.

A size no type of the architecture offers is an `Error` before Hetzner is asked: ``hetzner: no arm64 server type has 64 cores (the largest is cax41: 16 cores, 32 GB, 320 GB); lower `cpus` or set `arch: amd64` ``. A `server_type` that does not fit the keys is an `Error` too: ``hetzner: server_type cax11 has 2 cores, the spec asks for cpus: 4``. A type of the other architecture than `arch` is an `Error`.

A change that picks another type is made on the stopped server, see [In-place updates](#in-place-updates).

### Creating a server

1. runy chooses the type and checks it against the project: the type exists, is offered where the server goes, and its disk holds the snapshot the server is made from.
2. It creates the server with `start_after_create`, its labels, the daemon's ssh key, the firewall and the user data that carries its host key, and follows Hetzner's action until it succeeds or fails, then waits until the server runs and answers on ssh (cloud-init done), for up to 10 minutes from a system image and 20 from a snapshot, which Hetzner deploys more slowly. While it waits, the journal says so every 30 seconds (`hetzner: machine worker is initializing, 1m so far`).
3. Then the kind goes on as for every driver: the runy binary, the create hooks, the link.

Which locations support a type, and whether it is available or deprecated in each, is read from the server types themselves (their `locations`); a location of the list that does not support the chosen type, or has it unavailable now, is skipped without asking. When a location cannot take the server (Hetzner answers that the type is unavailable there, or the placement fails), runy deletes what the failed create left, if anything, and tries the next location of the list. When none can, the resource is `Error`: ``hetzner: no location of fsn1, nbg1 could take a cax21 server: fsn1: resource_unavailable (server type unavailable), nbg1: placement_error (...)``, and it is tried again after a minute, then twice as long each time up to 30 minutes. Types that fit but are out of stock wherever the server may go wait the same way, with an error that says so: ``hetzner: no arm64 server type with 2 cores and 4 GB of memory is available now in fsn1, nbg1, hel1 (cax11 and larger are out of stock); try again later, add a location or set `arch: amd64` ``. A failure Hetzner does not mark as one of capacity (an invalid image, the project's limit of servers) is not tried elsewhere: ``hetzner: POST /servers: 403 resource_limit_exceeded: server limit exceeded (the project's limits are raised in the Hetzner console)``.

A create whose answer is lost (a dropped connection, a timeout) is not sent twice: the server name is unique in a project, so runy looks for the server by name, and one with its labels is the one it asked for.

### Ownership

A server is created with labels, and runy acts only on servers that carry them:

| label | value |
|---|---|
| `runy.daemon` | the daemon's id, so two daemons that share a project never touch each other's servers |
| `runy.workspace` | the workspace's id |
| `runy.resource` | a hash of the resource's id (Hetzner label values cannot hold `/`); the machine record maps it back |
| `runy.spec` | the identity hash, as for every driver |
| `runy.role` | `vm`, or `builder` for a template's builder |

Snapshots carry `runy.daemon`, `runy.workspace`, `runy.resource` (the template's) and `runy.role: build`; firewalls, private networks and the daemon's ssh key carry `runy.daemon` and their own `runy.role` (`firewall`, `network`, `key`).

A server of the vm's name without these labels, or with another daemon's or another resource's, is never touched, and the resource is `Error`: ``machine `worker` exists in the Hetzner project and runy does not own it``. runy never lists, changes or deletes servers, ssh keys, firewalls, networks or snapshots without its labels.

The machine name must be a valid host name, as Hetzner requires of a server's name: letters, digits and `-`, at most 63 characters. Another name is an error that says so before the server is created.

### Reaching the server

The hub reaches a hetzner server only over ssh, and only with its own key:

- **The daemon's key.** Each daemon generates an id and an ed25519 key for this driver once and keeps them in its state folder; the id is what `runy.daemon` holds. It registers the public key in each project it uses as an ssh key named `runy-<daemon id>` with the `runy.daemon` label, and creates servers with it, so Hetzner sets no root password. A key of that name already registered with the same public key is used as it is.
- **The host key.** For each server runy generates an ssh host key and passes it in the server's cloud-init user data, so the hub knows the server's key before its first connection and never trusts a key it is shown. The hub keeps its own list of known hosts for these servers, apart from the user's `~/.ssh`, and refuses a server that shows another key (``machine worker shows another ssh host key than runy gave it; it is not connected``). Any process in the server can read its user data from Hetzner's metadata service, so the host key is the server's, not a secret from it; it protects the hub from another host at the server's address.
- **Commands and files.** Hooks, build steps and the commands the kind runs go over ssh as `root`, running as `user` when it is set. A command whose output is journaled (a hook, a build step) runs detached in the server with its output and exit status kept there, and runy follows it, connecting again when the connection drops, for up to 6 hours, so a hub that loses its network for a while does not fail a long build step. The runy binary is copied through ssh's input and tried before it replaces the one in place, as for a `box`.
- **The link.** The link is `runy daemon bridge` run over ssh, as for a `box`: the bridge speaks over the ssh connection's input and output, with no port opened in the server and no token, since ssh authenticated both ends. `runy -m worker`, the machine's routed names and `ssh root@ssh.worker.localhost` go through it ([names.md](../spec/names.md)). ssh keepalives close a dead connection within a minute, and the link connects again.
- **Addresses.** The hub connects to the server's public IPv4 address, or its IPv6 address when `ipv4: false`. An address that changes (a server made again) is read from Hetzner on each connection, never from the server.

### The firewall

Every server of a daemon gets a Hetzner firewall that runy owns, named `runy-<daemon id>-<hash of the rules>` and labelled, applied to the server when it is created:

- inbound, TCP port 22 from `ssh_from`, and nothing else. A service in the server listening on all addresses is not reachable from the internet; it is reached through the link by its routed name.
- outbound, no rule, which Hetzner reads as everything allowed.

Servers with the same `ssh_from` share one firewall. A change of `ssh_from` moves the server to the firewall of the new rules at once, without touching the server, and a firewall no server uses any more is deleted.

The default lets any address reach port 22. sshd accepts only keys there: the daemon's key, and the keys of `ssh` when the vm sets it. A hub behind NAT, whose public address changes, can always reach its servers that way. `ssh_from` narrows it for a hub with a fixed address, such as a hub with a static address or one that reaches the internet through a fixed gateway: `ssh_from: [203.0.113.7/32]`. A hub whose address then changes cannot reach its servers until `ssh_from` is changed, and its vms show `daemon: disconnected` with ``ssh to machine worker (198.51.100.4) timed out; its firewall lets only 203.0.113.7/32 reach port 22``.

Hetzner's firewalls allow outbound traffic by an allow list only, so the `egress` policies (`deny`, `block_private`) cannot be enforced on a server. A hetzner vm is open, as a machine whose driver cannot enforce a policy is ([vm-instance.md](../spec/kinds/vm-instance.md#private-destinations)): `status.private` is `open`, and its journal says once per daemon start that its processes reach Hetzner's metadata service and any address on the internet. The hub is not on the server's network, so its own ports are not among them: a vm reaches the hub only through its link.

### The private network

`network: true` puts the server on the private network of the vm's pipeline. A vm without `pipeline` that sets it is an error (``hetzner: `network: true` needs `pipeline`: the network is the pipeline's``).

- **One network per pipeline and project.** runy creates it when the first server that joins it is created, named `runy-<daemon id>-<hash of the pipeline>` and labelled as runy's (`runy.role: network`, `runy.pipeline` with a hash of the pipeline's id), with the range `10.0.0.0/16` and one subnet for each network zone its servers are in (`10.0.1.0/24` for `eu-central`, others in order). A server joins it when it is created; the server's private address is in its status (`hetzner.network`).
- **Names.** Each member finds the others by name: runy keeps a block of the server's `/etc/hosts` that maps `<machine>.internal` to the private address of every member, written when the server is prepared and again when a member comes or goes. `curl http://dsk-57.internal:8080` in `dsk-58` reaches a service of `dsk-57` that listens on its private address or on all addresses.
- **The grant.** Hetzner does not filter traffic between the servers of a private network, and the firewall applies to public addresses only. So joining is the grant: every port a member listens on outside loopback is reachable by every other member, and a vm of the pipeline that does not set `network: true` is not on the network and reaches none of them. Nothing on the network reaches the hub, which is not on it: a member reaches the hub only through its link, as without the network.
- **Its zone.** A network's subnets live in network zones, so a member without `location` is placed in the `eu-central` zone instead of anywhere, and a member with `location` gets the subnet of its location's zone.
- **Its life.** The network is deleted with the last server on it, when that server is deleted (retired, removed, made again). `runy gc` lists a network of this daemon that no server is on, and `--apply` deletes it.
- **Changes.** `network` is part of the server's identity: a change makes the server again. A vm that moves to another pipeline keeps the network it joined until it is made again.

### States

| Hetzner | `state` |
|---|---|
| `initializing`, `starting` | `starting` |
| `running` | `running` |
| `stopping`, `off` | `stopped` |
| `migrating`, `rebuilding` | `updating` |
| `deleting` | `stopped` with `reason: "the server is being deleted"` |
| `unknown` | `unreachable` |

A server deleted outside runy reads as `stopped` with `reason: "the machine is gone"`, as for every driver. `created_at` is the server's creation time.

### In-place updates

| class | keys | on a change |
|---|---|---|
| identity | `driver`, `image`, `arch`, `location` when the server's own location leaves the list, `ipv4`, `network`, `machine` | the server is deleted and created again, or the resource is `Error` with `persistent: true` |
| stopped | `cpus`, `memory`, `storage`, `server_type`, when they pick another type | the server is shut down, changed to the new type, and started. Its disk and the work of the create hooks survive |
| live | `ssh_from` | the server moves to the firewall of the new rules |
| prepare | `token`, `builder`, `user`, `workdir`, `env`, `stop_timeout`, and every key of the kind's prepare class | the server is not touched. `env` reopens the link |

- A type change keeps the server's disk at its size, so the server can move to a smaller type later. A change that needs a larger disk, a `storage` over the current disk, grows it, and the journal says that from then on the server cannot move to a type with a smaller disk. A type whose disk is smaller than the server's is refused: ``storage cannot shrink (160 → 80 GB): the server's disk was grown to 160 GB, and Hetzner never shrinks a disk; make the vm again (`runy vm recreate worker`) to use cax21``.
- A type change takes a few minutes and is journaled: ``changing machine worker to cax31 (8 vCPU, 16 GB): cpus 4 -> 8``.

### A hetzner vm never sleeps

A Hetzner server is billed while it exists, and has no pause. A stopped server costs what a running one does, so runy never puts a hetzner vm to sleep, and its bill ends when the server is deleted: when the vm's document is removed, when `runy vm rm` deletes it, or when its pipeline retires it.

- **`runy vm sleep`** is refused: ``worker: driver `hetzner` does not sleep: a stopped server is billed like a running one; `runy vm rm worker` deletes it``. `runy vm wake` and `runy vm keep` behave as for any vm that is awake.
- **A pipeline** never puts a hetzner vm to sleep, for idleness or to make room. `sleep.after`, `sleep.how`, `sleep.wake` and `sleep.hold` do not apply to it, and its status's `pipeline.note` says ``driver hetzner never sleeps: its server is billed until it is deleted``. A request for the vm (a page, ssh, the feed) is served at once.
- **The limit.** A hetzner vm is always awake and counts against the pipeline's `awake`. It is never the vm put to sleep for a waker. When the pipeline is at its limit and every awake vm is a hetzner vm or active, a waker waits, and a routing pipeline's new group waits for a slot, until a vm is retired or removed. For a pipeline of hetzner vms, `awake` is the most servers it keeps billed at once, and `max_vms` keeps its meaning. Its status counts them as awake (`2 of 2 awake`), and a waiting group says ``no awake slot: dsk-57 and dsk-58 never sleep (hetzner)``.
- **Retiring** works as for every vm: a vm the pipeline made is deleted once its items closed and it is idle, or after `retire` once its last item left open. A retired vm's server is deleted, so its bill stops at the end of the hour it was in.
- **Checks.** `runy check` and the daemon warn on a pipeline whose `template` uses `driver: hetzner` and whose spec sets `sleep`: ``pipeline tickets: `sleep` does not apply to the vms of template devbox: driver hetzner never sleeps``. A routing pipeline of such a template with `retire: never` is warned of too: ``pipeline tickets: with retire: never, a vm of template devbox whose items left stays billed until it is removed``.
- **Stop.** `runy stop`, the console's Stop, a disabled namespace or a stopped daemon shut the server down and keep it, as the kind does for every driver ([vm-instance.md](../spec/kinds/vm-instance.md#stop-keeps-the-machine)). Stopping is not refused and not asked about. The server is still billed, and the journal says so: ``machine worker is stopped and still billed (cax21, €0.0168/h); remove the vm to stop its bill``, and so does the status (`hetzner.note`). A `persistent` vm whose document is removed leaves its server stopped and billed, with the same line.

### Cost

A hetzner vm's status gains `hetzner`:

```json
{
  "hetzner": {
    "server": 51234567, "server_type": "cax21", "cores": 4, "memory_gb": 8, "disk_gb": 80,
    "arch": "arm64", "location": "fsn1", "ipv4": "203.0.113.20", "ipv6": "2001:db8:1:2::1",
    "price": { "hourly": "0.0168", "monthly": "10.49", "ipv4_hourly": "0.0008", "currency": "EUR", "vat": false },
    "billed": { "since": 1797260000000, "hours": 7, "amount": "0.1232" }
  }
}
```

| field | meaning |
|---|---|
| `server`, `server_type`, `cores`, `memory_gb`, `disk_gb`, `arch`, `location`, `ipv4`, `ipv6` | the server as Hetzner reports it |
| `price` | the type's hourly price and monthly cap in the server's location, and the hourly price of its IPv4 address, from Hetzner's prices, read once an hour, in the project's currency. They are what is paid net of VAT (`vat: false`), for every project, as Hetzner states them before tax |
| `billed` | since the server was created: the hours started, and their price (the server's and its IPv4 address's), capped at the monthly price for each month. An estimate from the prices runy last read, not Hetzner's invoice |
| `network` | with `network: true`: the network's name and the server's private address |
| `note` | while the server is stopped: ``stopped and still billed; remove the vm to stop its bill`` |

`runy ps` shows it after the state: `running · cax21 fsn1 · €0.0168/h, 7h (€0.12)`. A template's builder is a vm of the same driver, and its status while a build runs is the template's journal and the builder's own lines. A price runy could not read leaves the amounts `null` and says why in the journal; it never fails the vm.

### Templates

A hetzner template's pack is a snapshot of the builder's disk in the project. A stopped builder is billed, so the builder never outlives its build: each build creates one and deletes it.

- **The builder's type.** A snapshot's disk is the builder's, and an instance's disk must be at least as large, so the builder uses the smallest type of `arch` whose disk holds the build: at least `storage` GiB when the template sets it, any otherwise (`cax11`, 40 GB, for arm64). The template's `cpus` and `memory` choose its instances' type, not the builder's. `builder: <type>` in the hetzner block names the builder's type instead, for a build that needs more cores or memory; its instances then need a disk at least as large as that type's.
- **A clean build** creates the builder `runy-build-<namespace>-<name>` from `image`, runs the `build` steps, then `stamp`.
- **A refresh build** creates the builder from the current build's snapshot, installs runy in it again, runs `hooks.start` and the `refresh` steps, then `stamp`. The rule that a build without a kept builder is clean does not apply to this driver: its refresh starts from the current build. A template without a build yet, or whose current build was adopted from a pack of another driver, builds clean.
- **The pack.** After `stamp` runy removes the builder's ssh host keys, the hub's key from root's authorized keys (and from runy's own file of it, see below) and cloud-init's record of the instance, so each server made from the snapshot starts as a new machine and takes its own host key. It shuts the builder down and asks Hetzner for a snapshot, labelled with the template and the build, and follows it until the image is `available`, for up to 60 minutes; the journal says so every 30 seconds. A snapshot takes minutes, more for a disk with more data. Then it deletes the builder.
- **A failed build** deletes the builder at once. Nothing is kept running to look into, and there is no flag to keep it: what is left is the template's journal, which holds the output of every step, each line written as the step prints it and the failing step's last lines before the builder is deleted, and the build's error. A build the daemon stopped in the middle (a restart, an upgrade) deletes the builder it left and runs again once, as for every driver.
- **The pack file** runy writes for a build, or for the `pack` signal of a vm, is a small JSON record naming the snapshot: `format: runy.hetzner.pack/1`, `image` (the snapshot's id), `arch`, `disk_gb`, `size_gb` (the compressed size Hetzner bills), `server_type` and `created`. A file another driver wrote is an `Error` (`<path> is not a pack of a Hetzner server`).
- **Instances** are created from the snapshot named by the build. A snapshot is usable in every location of the project, and only on servers of its architecture whose disk is at least the snapshot's disk: a builder of type `cax21` (80 GB) makes instances of `cax21` or larger. An instance whose type's disk is smaller is an `Error` before the server is created: `hetzner: the build has a 80 GB disk; cax11 has 40 GB: give the vm at least storage: 80, or build on a smaller type`.
- **Pruning** deletes the snapshots of the builds the template no longer keeps, through the API, as the template's own pruning deletes pack files. Removing the template's document deletes its snapshots except those instances were created from. `runy gc` lists snapshots that carry this daemon's labels and that no template keeps, and `--apply` deletes them.
- **What a build costs:** the builder's hours, each started hour in full (a ten-minute build pays one hour), and the snapshots by the gigabyte each month. Hetzner bills a snapshot's compressed size.
- **`adopt`** takes a pack file of this driver that names a snapshot of the project, as for any driver.

### Metrics

Every `interval`, runy reads the server's cpu, memory and disk with one command over ssh (`/proc/stat`, `/proc/meminfo` and `df` of `/`), as for smolvm; the cpu share is counted between two samples. Metrics never use the Hetzner API, whose requests are kept for the servers' life.

### The API's limits

A Hetzner project answers 3600 requests an hour by default, refilled by one a second, shared by everything that uses the project. runy keeps within it:

- The servers of one token are read together, all of a daemon's servers in one listing filtered by its labels, at most every 10 seconds, however many vms there are. The kind's 5-second poll of a hetzner vm reads that shared view. Actions are followed with every running action of the daemon in one request, every 2 seconds for the first 30 seconds and every 10 seconds afterwards.
- runy reads the remaining requests from each answer. Below a quarter of the hour's budget it reads servers every minute and follows actions every 30 seconds, and the journal says so once: ``hetzner: 812 of 3600 API requests left this hour: reading servers every minute``.
- A `429` waits until the time the answer gives, and the calls go on then. A call that waits is journaled, never an `Error` by itself.
- Answers Hetzner marks as worth retrying (`409 conflict`, `423 locked` while another action runs on the server, `502`, `503`, `504`) are tried again three times, 5 seconds apart. Any other refusal is the resource's `Error` with the call and Hetzner's code and message: ``hetzner: POST /servers/51234567/actions/change_type: 422 server_not_stopped: ...``. A token never appears in one.

### Servers left behind

A server can outlive what runy knows of it: a daemon that lost its state, a create that was cut off before runy recorded it, a vm removed while the token had no value.

- `runy gc` lists the servers of the project that carry this daemon's `runy.daemon` label and that no resource holds, with their type and how long they have run, and `--apply` deletes them. It lists firewalls and networks of this daemon that no server uses, and snapshots whose pack file is gone, the same way. It looks at the projects this daemon used since it started (the tokens of its hetzner vms and templates), since a token's value is only known through a resource that names it.
- The daemon journals such a server once a day on each vm of the same token: ``hetzner: server runy-build-devbox (cax21, 3d) carries this daemon's labels and no resource holds it; `runy gc --apply` deletes it``.
- runy never deletes a server it did not label, and never one of another daemon.

### Restarts and upgrades

The server's id, its type, its host key, its labels and the daemon's key are recorded in the daemon's state folder, so a daemon that restarts or is upgraded finds its servers by their labels and records and adopts them, as for every driver: a running server keeps running, and the link connects again. A token with no value after an upgrade makes the vm `Error` naming the secret until it has one, and nothing is created or deleted meanwhile.

### Testing

- **A fake Hetzner API.** The driver's integration tests run against an API served by the test: servers are folders, actions finish after a delay the test sets, and an action can be made to fail with a placement error, a type out of capacity, the project's limit, or a `429` with a reset time. A snapshot copies the server's folder, a server from a snapshot starts from the copy. The fake checks every request's labels, refuses a second server of one name, and records the user data it was given.
- **A fake ssh.** `RUNY_SSH` names a stand-in for `ssh` that runs the command in the server's folder, as the fake smolvm does. It refuses a connection whose key is in none of root's authorized keys files as sshd reads them (root's own, or the ones an sshd drop-in names), or whose known-hosts entry does not match the host key the fake read from the user data, so the tests prove the hub pins the key runy gave.
- **What the tests cover:** a vm made, linked, updated to another type and removed; labels and the refusal of a server runy does not own; a create that fails half-way, cleaned up and tried in the next location; a lost create answer that finds the server by name; the rate limit followed; adoption after a daemon restart; a clean build, a refresh build from the snapshot and an instance from it, with pruning; `runy vm sleep` refused and a pipeline counting a hetzner vm as awake; the cost in the status; `runy gc` listing a server left behind.
- **A live test,** not run by the suite, against a real project the developer names: its token comes from an environment variable of the developer's shell, never from a file in the repository. It creates the smallest arm64 server, links to it, builds a template of a few megabytes, makes an instance from the snapshot, deletes all of it, and fails when anything with its labels is left in the project. It costs one started hour of two small servers and a snapshot.

## Compatibility

- A new driver and a new block. Existing resource files are unchanged. The messages that list the known drivers name `hetzner` too.
- A pipeline gains vms that never sleep. Its status counts them as awake, and a waker waits for them as for active vms. Pipelines without hetzner vms behave as before.
- The template rule that a build without a kept builder is clean gains an exception for this driver, whose refresh starts from the current build.
- The kind's status gains `hetzner` for these vms, and `runy ps` its cost.
- A daemon of an older version reading a resource file with `driver: hetzner` reports an unknown driver, and creates nothing.

## Alternatives

- **Sleeping by snapshot.** A vm could sleep by being shut down, snapshotted and deleted, and wake by being created again from the snapshot. It would stop the bill while it sleeps. A sleep and a wake take minutes each, lose the memory and the running processes, change the server's address and pay a started hour each time. Set aside for now: the vms this driver is for work in long stretches and are retired when done. It may come later as `sleep.how: snapshot`, in a proposal of its own once the cost of idle hetzner vms is known.
- **Stopping a hetzner vm to sleep, as the kind does for a driver without pause.** It saves nothing and loses the running processes.
- **A bridge on a public port with a token,** as the smolcloud driver's. The server is on the internet, where a port with a token is one more listener to defend. ssh is already there, authenticated and encrypted, and a `box` links over it today.
- **The guest calling the hub.** The hub may be behind NAT with no public address, and the reverse channel stays the link the hub opens.
- **Trusting the host key on first use.** A first connection would accept whatever answers at the address. Handing the server its host key through its user data costs nothing and leaves no first connection to trust.
- **Firewall rules only for the hub's address.** The hub would have to learn its public address from a service outside runy, and would lose every server when its address changes, which a home or office connection does. The default opens port 22 to keys alone, and `ssh_from` narrows it for a hub with a fixed address.
- **`cpus`, `memory` and `storage` as an error, with `server_type` required.** A pipeline's `vm` sets `cpus` and `memory` for its role ([pipeline.md](../spec/kinds/pipeline.md#its-vm-settings)). Choosing a type from them lets one template serve pipelines of several sizes. `server_type` stays for a vm that wants one type whatever it costs.
- **Keeping the builder stopped between builds,** as smolvm and smolcloud do. It would be billed every hour between two builds, for a refresh that a snapshot already allows.
- **Running smolvm inside a Hetzner server.** Hetzner does not document nested virtualization on its cloud servers, and a snapshot already is the pack.
- **A bound on what a server may cost,** such as a `max_age` after which an idle server is deleted, or a monthly amount per token beyond which the hub creates no server. A daemon that dies or loses its state leaves its servers billed until someone runs `runy gc` on a daemon with the same id or deletes them by hand. Set aside for now: `runy gc` and the daily journal line on the vms of the same token say what is left, and a pipeline's `awake` is the most servers it keeps.
- **A separate `build_type` for templates.** The builder uses the smallest type whose disk holds the build, and `builder:` in the hetzner block overrides it, which covers a build that needs a larger machine without a new top-level key.
- **`ssh_from: hub`,** runy learning its public address from its servers' ssh connections and rewriting the firewall when it changes. Every change of the hub's address would cut its servers off until runy noticed. The default stays open to every address, with sshd accepting keys only, and `ssh_from` narrows it for a hub with a fixed address.
- **Private networks opened per port.** Hetzner does not filter traffic inside a private network, so a grant narrower than joining could not be enforced there; runy would have to run a firewall in each server. Joining is the grant.
- **Prices with VAT.** VAT depends on who the project belongs to and where; the status shows what Hetzner charges before tax.
- **The newest system image by default.** Two vms of one spec made a month apart would run different systems. The default is a pinned `ubuntu-24.04`.
- **Keeping a failed build's builder** (`runy build --keep-failed`). A builder kept running is billed until a person removes it, and the template's journal already holds every step's output.
- **Refusing `runy stop` of a hetzner vm, or asking first.** Stopping is how every vm is stopped, and a stopped server keeps its disk for the next start. The journal and the status say that it is still billed.

## Status

Accepted (2026-12-22). In the nightly channel.

Approved (2026-12-21), with its open questions decided as written above.

Built (Unreleased, nightly), as written above, and folded into the spec ([vm-instance.md](../spec/kinds/vm-instance.md#the-hetzner-driver), [vm-template.md](../spec/kinds/vm-template.md#hetzner-builds), [pipeline.md](../spec/kinds/pipeline.md#the-limit)). Where the build differs from the first draft of this text:

- Out of stock and out of capacity are told apart from a size no type is sold in: the first two make the vm try again after a minute, then twice as long each time up to 30 minutes, a retry the kind gained for any driver that says a failure will pass by itself. The availability is read from the server types' `locations`, read again after each such failure rather than once an hour.
- A template's status does not show the monthly price of its snapshots.
- A member of a private network without `location` is placed in the `eu-central` zone.
- `runy gc` sees only the projects the daemon used since it started.
- `runy vm wake` and `runy vm keep` are unchanged for a hetzner vm.
- `server_type` and `builder` also take a list in order of preference, added once types started selling out within the hour: each type is tried across the locations before the next, types whose disk cannot hold the snapshot are left out with a journal line, and a list of two architectures is refused when the spec is read. A vm running a type that is not the first of its list (without a list: not the cheapest that fits) gets `hetzner.cheaper` and a journal line when a type it would rather have is back in stock, checked each time the catalog is read again. `hetzner.stock` lists the types that fit with their prices and where they are in stock, and `runy vm stock` shows them for the daemon's vms. A vm without a list that is made from a snapshot takes the cheapest type whose disk holds it, where the first draft refused a type too small.
- A vm moves itself to that cheaper type by default (`move: cheapest`; `move: never` keeps the hint only), decided after the user found the hint alone left vms on dear types. It is made again as `runy vm recreate` makes it, its disk lost, and only when the price is lower, the vm idle as a held change counts it, not `persistent`, in the last 10 minutes of its started hour (an earlier move pays two started hours) and not moved in the last 6 hours. A create that finds the cheaper type gone goes back on the type the vm had. A vm others reach by its address gets a new one; keeping its private address waits for proposal 0015.
- (Unreleased) `network` also takes the name of a network made by hand in the project (`network: build`, or `[true, build]` for both it and the pipeline's), decided as the simple form of sharing a network across pipelines and with single vms: runy looks it up by name, at most once an hour, and never creates, changes or deletes it, and `runy gc` never lists it. A network the project lacks is an error naming it, not a wait. The server is placed only in the network zones of the network's subnets (the cheaper-stock hint and moves too), an error naming the zone and the vm's locations when none of them is in it. A vm made again (a recreate, a move) asks for the private address it had on that network, created powered off and attached at that address before it starts, and gets another with a warning when the address is taken; the address is remembered while the daemon runs. The status's `hetzner.joined` has the network's name, the address and the zone, and `runy ps` shows them after the location. A template's builder joins no such network.
- (Unreleased) The daemon's key is also in a file of runy's own, `/etc/ssh/runy_authorized_keys_root`, written by the user data with an sshd drop-in, `/etc/ssh/sshd_config.d/00-runy.conf`, that adds it to `AuthorizedKeysFile` (as `/etc/ssh/runy_authorized_keys_%u`, so it lets in only root). The first build relied on root's `authorized_keys` alone, and a vm with `ssh: true`, which rewrites that file with the users' keys after every start, locked the hub out right after its first start: every later command was refused (`Permission denied (publickey,password)`). The drop-in is read before the image's and cloud-init's, and sshd keeps the first value it reads; cloud-init writes both files before sshd starts, and again at the first boot of a server made from a snapshot, one taken before this change included. The pack takes the daemon's key out of both files and leaves the drop-in. The key stays in root's `authorized_keys` too, where the project's ssh key puts it.
- (Unreleased) A template's builder is only ever a type of its `builder` list, in the locations of `location`; when none is in stock there the build waits and tries again naming the list, as a vm does (the first build failed instead). The first build kept the `hetzner` block a template was first loaded with until the daemon restarted, so a changed `builder` list was not used and a builder was made of a type of the old list. A builder whose disk is larger than a type of `server_type` is journaled as ruling that type out for the instances, since a server is made from a snapshot only on a disk at least the snapshot's.
- (Unreleased) A vm can be rebuilt on the server it has (`runy vm rebuild`), added because a cheap type that is out of stock cannot be had again once its server is released, which `runy vm recreate` does. It is a command of its own and never falls back to a new server; `recreate` stays the way to another type. Hetzner's rebuild takes user data, so the new disk gets a new host key as a new server does.

Not covered by the tests yet: a whole daemon running a hetzner vm or template against the fake API (the driver's tests drive it directly, and the kind's tests use an in-process driver that never sleeps), and a pipeline's slot accounting with such vms beyond the wait text. The live test exists and has not been run.
