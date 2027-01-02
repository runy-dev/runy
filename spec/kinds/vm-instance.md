# vm.instance

Scope: a virtual machine kept running by a driver, updated in place when its spec changes, with its state, pid and ports published. The drivers are `smolvm`, which runs an OCI image as a hardware-virtualized microVM with the smolvm CLI, and (Unreleased) `smolcloud`, which runs it on the smol machines cloud through its HTTP API (see [The smolcloud driver](#the-smolcloud-driver)), and (Unreleased) `hetzner`, which runs a whole system on a Hetzner Cloud server reached over ssh (see [The hetzner driver](#the-hetzner-driver)). Everything above the machine (hooks, the runy binary, ssh, the daemon link, proxy names, in-place updates) belongs to the kind and does not depend on the driver.

Status: Unreleased (nightly). The kind was called `vm` before, and `smolvm` before that. There is no alias: `kind: vm` is an unknown kind whose message names `vm.instance` and `vm.template`, and ids are `vm.instance/<name>`. See [Machines of the old name](#machines-of-the-old-name).

Documentation: [vm.instance](https://runy.dev/kinds/vm-instance/). Related: [vm-template.md](vm-template.md), [machines.md](../machines.md), [secrets.md](../secrets.md#secrets-in-machines), [names.md](../names.md).

## Spec

`driver` is required. Without it the resource is `Error` ("`driver` is required (known drivers: hetzner, smolcloud, smolvm)"). A name the daemon does not know is "unknown driver `x` (known drivers: hetzner, smolcloud, smolvm)". One of `image`, `smolvm.smolfile`, `from`, `template` or `branch` must be given (`smolcloud` and (Unreleased) `hetzner` have a default image), or (Unreleased) a `pipeline` whose `template` the vm is then made from. Unknown keys are rejected.

| field | default | meaning |
|---|---|---|
| `driver` | required | the machine backend, `smolvm` or (Unreleased) `smolcloud` or `hetzner` |
| `image` | required unless `smolvm.smolfile` or `from` gives one | the OCI image |
| `from` | none | a pack to create the machine from instead of an image, see [From a pack](#a-machine-from-a-pack). Exclusive with `image`, `cmd` and `smolvm.smolfile` |
| `template` | none | a template to create the machine from, see [Instances of a template](#instances-of-a-template) |
| `branch` | none | a running vm to branch the machine from, see [Branches](#branches). Exclusive with `image`, `from`, `template`, `cmd` and `smolvm.smolfile` |
| `branchable` | `false` | start the machine as a branch source |
| `pack` | none | where the `pack` signal writes a pack of this machine |
| `cmd` | the image's `ENTRYPOINT`/`CMD` | the workload command, a list |
| `machine` | `<namespace>-<name>`, `<name>` at the top level | the machine's name in the driver |
| `cpus` | smolvm's | CPU count |
| `memory` | smolvm's | memory in MiB |
| `net` | smolvm's | network on or off |
| `egress` | none, but a machine with a network refuses private destinations | `{ allow, deny, block_private }`, see [Egress](#egress). Turns `net` on |
| `ports` | `[]` | `HOST:GUEST[/udp]` entries, passed as written |
| `volumes` | `[]` | `HOST:GUEST[:ro]` entries. A host path is resolved against the workspace root |
| `env` | `{}` | a mapping of scalars like a process's |
| `workdir` | smolvm's | working directory |
| `user` | smolvm's | the user |
| `runy` | `true` | copy a Linux build of the runy binary into the machine |
| `hooks.create` | `[]` | shell commands run inside the machine once it first runs |
| `hooks.start` | `[]` | shell commands run inside the machine after every start |
| `hooks.remove` | `[]` | shell commands run inside the machine before it is deleted |
| `hooks.release` | `[]` | (Unreleased) shell commands run inside the machine when the group of a slot of a pipeline's pool is over, see [pipeline.md](pipeline.md#the-pool). In any other vm nothing runs |
| `ssh` | off | `true` or `{ user, keys }`: authorize keys and start sshd |
| `daemon` | `false` | link to the runy daemon inside the machine. Needs `runy: true` |
| `routes` | all with `daemon: true`, none without | the guest's `port` resources the proxy routes. An explicit selection needs `daemon: true` |
| `workspaces` | `[workdir]` | remote paths registered as workspaces on that daemon |
| `contexts` | `[]` | (Unreleased) the contexts of their configs that daemon loads in those workspaces. Needs `daemon: true` |
| `namespaces` | `[]` | (Unreleased) the namespaces that daemon enables in those workspaces, see [daemon](#daemon). Needs `daemon: true` |
| `metrics` | `true`, every 60 s | `true`, `false`, or `{ interval }` in seconds (5 to 3600) |
| `journal.max_lines` | `5000` | lines the resource's journal keeps, metrics samples included |
| `storage` | smolvm's | disk size in GiB |
| `stop_timeout` | smolvm's | seconds |
| `persistent` | `false` | keep the machine when the resource is removed, and report an `Error` instead of recreating it |
| `secrets` | none | the secrets the machine may use and how, see [Secrets](#secrets) |
| `tasks` | none | the host's tasks the machine may ask the hub to run: a list of `{ task: ${ task.<name> } }`. Needs `daemon: true`. A change touches neither the machine nor its link |
| `reach` | none | (Unreleased) the host's ports the machine may call over its link, with the HTTP methods it may send, see [Reach](#reach). Needs `daemon: true`. A change touches neither the machine nor its link |
| `pipeline` | none | (Unreleased) the [pipeline](pipeline.md) that puts the vm to sleep when it is idle: `<name>` in the vm's namespace or `<namespace>/<name>`. A change touches neither the machine nor its link. A vm without it never sleeps by itself, see [Sleep](#sleep). (Unreleased) A vm made from a template also takes the pipeline's `vm` settings, and a vm that names nothing else its machine is made from is made from the pipeline's `template`, see [A vm of a pipeline](#a-vm-of-a-pipeline) |
| `group` | none | (Unreleased) the group of a [routing pipeline](pipeline.md#the-vm-of-a-group) this vm serves; it also reaches the guest as `RUNY_GROUP` in `env`. It needs `pipeline`, and the pipeline must route. A change touches neither the machine nor its link |
| `pool` | none | (Unreleased) the [vm.pool](vm-pool.md) of its pipeline the vm is of: `<name>` in the vm's namespace or `<namespace>/<name>`. It needs `pipeline`, whose `pools` must list it. Without it the pool is found by the template, see [The pool of a vm](vm-pool.md#the-pool-of-a-vm). The vm takes the settings of a new pool as any change of an [inherited layer](#held-changes) |
| `smolvm` | none | options only the smolvm driver understands |
| `smolcloud` | none | (Unreleased) options only the smolcloud driver understands, see [The smolcloud driver](#the-smolcloud-driver) |
| `hetzner` | none | (Unreleased) options only the hetzner driver understands, see [The hetzner driver](#the-hetzner-driver) |

The `smolvm` block takes `smolfile` (a Smolfile in TOML, relative to the workspace, overridden by spec fields) and `overlay` (GiB). The flat keys `smolfile` and `overlay` are unknown keys. A block for a driver other than the selected one is an error. A common key the driver cannot honour is an `Error` naming the driver ("driver `x` does not support ..."). The environment variable `RUNY_SMOLVM` names the smolvm binary to run instead of `smolvm` from the `PATH`.

### The smolcloud driver

(Unreleased) `driver: smolcloud` runs the machine on the smol machines cloud. It is a machine of the local daemon like a smolvm one: the same hooks, runy binary, link, routed names, console, secrets and mesh announcement.

```yaml
kind: secret
name: smol
spec:
  encrypted: |
    -----BEGIN AGE ENCRYPTED FILE-----
    ...
---
kind: vm.instance
name: cloud
spec:
  driver: smolcloud
  cpus: 1
  memory: 256
  storage: 1
  net: true
  daemon: true
  smolcloud:
    api_key: ${ secret.smol }
```

The `smolcloud` block:

| field | default | meaning |
|---|---|---|
| `api_key` | required | the account's API key, as a secret: `${ secret.<name> }`. A key written into the file is an error (`` `api_key` must name a secret (`${ secret.<name> }`), never the key itself ``). The value is read when each request is made and never stored, logged, shown in the status or part of an error. A rotated value changes nothing on the machine |
| `url` | `https://api.smolmachines.com` | the API's base URL |
| `arch` | `amd64` | `amd64` or `arm64`: the machine's architecture, which picks the guest runy binary |
| `bridge_port` | `7001` | the guest port the link's bridge listens on |

- `image` defaults to `alpine:3.20`, and an empty `cmd` to `sleep 2147483647`: the machine runs until it is stopped. A workload that exits stops the machine.
- `cpus`, `memory` (MiB) and `storage` (GiB) are the machine's resources. `cpus` changes on the running machine; `memory` and `storage` do when they grow, and a shrink is an `Error` (`memory cannot shrink (512 → 256 MiB); smol cloud machines only grow`). (Unreleased) A size over what the account allows one machine is an `Error` before the machine is created or resized, naming the limit (``smolcloud: `cpus: 6` is over what the smol machines account allows one machine: 4 vCPUs (its plan's effective limit, `GET /v1/account`); lower `cpus` ``); the account's limits are read once per driver, and a key that may not read them leaves the check to the API. Every other key is part of the identity: a change recreates the machine. `net: true` gives the machine an open network, `net: false` blocks it. `workdir` and `env` are the machine's; the workload runs as the image's user, and `user` applies to the commands runy runs in the machine.
- The machine has no host ports and no host folders: `ports` and `volumes` are an `Error` naming the driver, and `daemon: true` is required (``driver `smolcloud` needs `daemon: true`: its machines have no host ports, so ssh and the services in them are reached through the daemon's link``). ssh and the services in the machine get their names from the link.
- `branch`, `branchable` and an `egress` policy are not supported: each is an `Error` naming the driver.
- (Unreleased) A `credential` entry of `secrets` is a credential stored in the account for this machine alone, named `runy-<machine>-` and 8 hex digits of the binding's name, with the secret's `inject.hosts`. With an `inject.header`, the API sets that header (lowercase) to the formatted value on HTTPS requests to those hosts; without one, the guest's variable holds a placeholder that the API replaces with the value on those requests. Every start and every wake stores the current value, so a rotated secret reaches the machine on its next start (or at once while it runs, when the API can hand it over); the machine binds its credentials when it first boots, and a changed binding recreates it. Deleting the machine deletes its stored credentials. A value is never logged, shown or part of an error: a refusal that echoes it is shown with `•••` in its place.
- (Unreleased) `pack`, `from` and `template`: a pack of a smolcloud machine is its filesystem exported to the account's registry (the machine stopped, for up to 30 minutes). The file runy writes at the pack's path (a template's build, the `pack` signal) is a small JSON record naming the artifact (`format: runy.smolcloud.pack/1`, `reference`, `arch`, `machine`), and a machine created `from` such a file starts from the artifact. A file another driver wrote is an `Error` (`<path> is not a pack of a smol cloud machine ...`). The artifact stays in the registry when runy removes the file.
- (Unreleased) A command whose output runy journals (the hooks, a template's build steps) runs as a resumable exec of the API, which outlives a dropped connection, for up to 6 hours; its output is read until it ends.
- (Unreleased) A start or a wake does not wait on one request: runy asks the API to start (or resume) the machine without waiting, then follows its state until it runs and its guest answers, for up to 20 minutes, since a machine from a large artifact is `creating` for minutes while it is placed and its image pulled. While it waits, the vm's journal says so every 30 seconds (`smolcloud: machine <m> is creating (being placed and pulling its image), 2m so far`). An answer that the API's gateway gave up waiting (504) is followed like any other. A machine that ends in `error` is the resource's `Error` with the platform's latest event (`smolcloud: machine <m> failed while starting: <event>`, `while resuming` for a wake). (Unreleased) A machine that holds a saved pause (paused, or in `error` after a resume that did not come back, which the platform keeps for another resume) is resumed, never started: runy remembers the machines it paused until they run or stop, and a start the API refuses with `409` saying to use resume is sent as a resume.
- The link goes through the API's tunnel to `bridge_port`, which runy publishes on the machine (a published port is reachable only with the account's key). Each time it links, runy resumes a paused machine, writes a new token into the machine (`/var/lib/runy/bridge.token`, mode 0600) and starts the bridge's listener there unless it runs; the listener serves a connection only after it sent that token, and logs to `/var/lib/runy/bridge.log`.
- A machine the platform stopped while idle reads as `stopped`, like a machine stopped by hand.
- A refused API call is the resource's `Error` with the call and the API's answer (`smolcloud: POST /v1/machines: 503 unavailable: <detail> (retryable)`). An answer that says it may be retried is tried again twice when it asks to wait 5 s or less.

### The hetzner driver

(Unreleased) `driver: hetzner` runs a whole system on a server of a Hetzner Cloud project: the hub creates the server through Hetzner's API, reaches it only over ssh with its own key, installs runy, runs the hooks and links to the daemon inside. A Hetzner server is billed while it exists, so a hetzner vm never sleeps (see [Sleep](#sleep)).

```yaml
kind: vm.instance
name: worker
spec:
  driver: hetzner
  cpus: 4
  memory: 8192
  daemon: true
  hetzner:
    token: ${ secret.hcloud }
```

The `hetzner` block:

| field | default | meaning |
|---|---|---|
| `token` | required | the project's API token, as a secret: `${ secret.<name> }`. A token written into the file is an error. The value is read when each request is made and never stored, logged, shown in the status or part of an error |
| `arch` | `arm64` | `arm64` or `amd64`: the server types considered and the guest runy binary |
| `server_type` | chosen | a server type by name (`cax21`), or a list in order of preference (`[cx33, cpx32]`). With it, `cpus`, `memory` and `storage` are checked against each type instead of choosing one. The types of a list are of one `arch` (`` `server_type` mixes arm64 types (cax21) and amd64 types (cx33): a server has one `arch`, so list types of one ``), and `arch` has to be that one: with the default, `cx` and `cpx` types are an `Error` (`` `server_type` names amd64 types (cx33), but `arch` is arm64: set `arch: amd64` or list arm64 types ``) |
| `location` | none: Hetzner places the server | a location (`fsn1`), or a list tried in order when a location cannot take the server |
| `ipv4` | `true` | a public IPv4 address; `false` makes an IPv6-only server |
| `ssh_from` | `[0.0.0.0/0, ::/0]` | the source CIDRs the server's firewall lets reach port 22 |
| `network` | `false` | `true`: the server joins the private network of the vm's `pipeline`. (Unreleased) A name (`build`): the server joins that network of the project, made outside runy (see A network made outside runy). A list joins both: `[true, build]` |
| `builder` | chosen | for a template: the server type of its builder, or a list in order of preference. Ignored by a vm |
| `move` | `cheapest` | (Unreleased) `cheapest`: the vm moves itself to a type it would rather have once that type is in stock and cheaper (see Cheaper stock); `never`: it only says so |
| `url` | `https://api.hetzner.cloud/v1` | the API's base URL |

- **The common keys.** `image` is a Hetzner image of the architecture and defaults to `ubuntu-24.04`, a default that changes only with a runy release that says so. An OCI reference is an error. The image must run cloud-init, which hands the server the ssh host key runy generated for it. `cmd` is an error (a server runs a whole system; run the work from a hook or as a `process` of the daemon inside), and so is `net: false`. `ports`, `volumes`, `branch`, `branchable`, `egress` and a `credential` entry of `secrets` are errors naming the driver; `daemon: true` is required. `user`, `workdir` (`/root`) and `env` apply to the commands runy runs in the server and to the bridge, not to the server. `stop_timeout` (60 s) is how long a stop waits for the shutdown before cutting the power. `machine` must be a host name: letters, digits and `-`, at most 63 characters.
- **Sizes.** Without `server_type` the type is the cheapest of `arch` offered in the location (the first of a list that has one) with at least `cpus` cores, `memory` MiB and `storage` GiB of disk; without any of the three the vm asks for 2 cores and 4096 MiB. The type is chosen when the server is created and again only when one of those keys, `arch`, `server_type` or `location` changes, never because a price changed. A size no type offers is an `Error` before Hetzner is asked (``hetzner: no arm64 server type has 64 cores (the largest is cax41: 16 cores, 32 GB, 320 GB); lower `cpus` or set `arch: amd64` ``), as is a `server_type` that does not fit (`hetzner: server_type cax11 has 2 cores, the spec asks for cpus: 4`).
- **A list of types.** At create, each type of the list is tried in order, in every location of `location` that has it in stock, before the next type: the list says which type is wanted most, `location` only where it may go. A type whose disk cannot hold the snapshot the vm is made from is left out, and the journal says so (`hetzner: machine worker leaves out cx23, whose 40 GB disk cannot hold 80 GB`). When none is in stock, the vm waits and tries again as below, naming every type (`hetzner: cx33 or cpx32 is available now in none of fsn1, nbg1 (out of stock); ...`).
- **Cheaper stock.** Each time runy reads the project's server types again (once an hour), a vm running a type that is not the first of its list, or without a list a type that is not the cheapest that fits, is compared with what is in stock where it may go (its `location`s, its network's zone, else every location; (Unreleased) only those in the zone of a network made outside runy that it joins). When a type it would rather have is in stock, the status's `hetzner.cheaper` and the journal (once for each new hint) say so: ``cx33 is in stock in nbg1 now (€0.0136/h against cpx32 at €0.0569/h): the vm moves to it near the end of its started hour, once it is idle, serves no open ticket and holds no unpushed work``, or with `move: never` ``...: `runy vm recreate integrator` moves the vm to it``. `runy ps` shows `· cx33 is in stock in nbg1` after the price, and `runy vm stock` lists, for the daemon's hetzner vms, each type that fits one of them with its hourly price and the locations that have it in stock now, then the vms that have a hint. (Unreleased) `runy vm stock` has each hetzner vm read the server types again first, unless they were read in the last 10 seconds (the vms of one token share them), so it lists what is in stock now. A builder, deleted after its build, is not watched.
- **A recreate reads the catalog again.** (Unreleased) When a vm is made again (`runy vm recreate`, forced or not, or a move to cheaper stock), the server types, their stock and prices are read again before the new server's type and location are chosen, instead of taken from the catalog of up to an hour before; the journal says ``hetzner: the server types, their stock and prices are read again for the new machine``.
- **Rebuilding.** (Unreleased) `runy vm rebuild <name>` gives the vm a new disk on the server it has, for a server that is hard to get again: no server is released or made, so it needs nothing in stock, and the server keeps its type, price, addresses, networks, firewall and started hour. The disk is made from the current build of the vm's template, or from `image` without one. Everything on the old disk is lost, and the vm is set up as a new one is: its hooks run as they do on a new machine. The server gets a new host key, which runy gives it. Changes [held](#held-changes) until the vm is idle are taken first; those that wait for `recreate` still wait.
  - It is refused, with nothing changed and the vm running on, when the build does not fit the server: ``not rebuilt: hetzner: the build has a 80 GB disk; the server of machine worker (cax11) has 40 GB: build on a smaller type``, or a build of another `arch`. runy never releases the server instead; `runy vm recreate` does.
  - When Hetzner refuses it, the journal says ``machine worker is not rebuilt and keeps its disk: ...`` and the vm runs on with its old disk.
  - The journal says ``rebuilding machine worker: its disk is made anew`` and the build, and the vm is `updating` meanwhile. A rebuild that was cut short (the daemon stopped, or the answer was lost) is made again when the vm next starts, by `restart` too, before anything runs in it. When that one is refused, the vm is `Error` and is not started, since its old disk may be gone.
- **Moving to cheaper stock.** (Unreleased) With `move: cheapest`, the default, a vm with such a hint is made again on the cheaper type, as `runy vm recreate` makes it: the server is deleted with its disk and a new one is made, so what the vm kept on its disk is lost and its setup and create hooks run again. It moves only when every one of these holds, checked at each poll:
  - the type's hourly price is below the current one;
  - the vm is idle as a held change counts it (no open session, no agent at work, no busy cpu, quiet for two minutes), so work in progress is never cut;
  - it is not `persistent`;
  - it serves no open ticket: none that a principal of the vm holds, and none whose `vm` link names it;
  - it holds no unpushed git work: no change that is not committed (untracked files count, ignored ones do not), no stash, and no commit that is on no remote-tracking branch. runy looks as the vm's `user`, in `workdir`, in the folders of `workspaces` and in the login's home, in the folders right in each of those when it is in no repository itself, and in every linked worktree. A clone elsewhere is not seen. No git or no repository is nothing unpushed;
  - its server is in the last 10 minutes of the hour it started: Hetzner bills each started hour, so a move earlier in the hour would pay for that hour and for the new server's first hour too;
  - it has not moved in the last 6 hours, so that a type selling out and back in does not move it to and fro.

  When a ticket or unpushed work keeps the vm, or either cannot be read, it is not moved and the journal says so once for each reason, such as `machine integrator is not moved: it serves DSK-1` or `machine integrator is not moved: /work/web has commits that are not pushed`; it is looked at again after two minutes. A change of `move` counts at once, also while the vm is busy.

  The journal says ``moving integrator from cpx32 to cx33 in nbg1 (€0.0569/h to €0.0136/h): idle, 6m left of its started hour; its disk is made anew`` before, and ``hetzner: moved machine integrator from cpx32 to cx33 in nbg1`` after. The type is tried first, then the vm's other types as at create; when the cheaper type sold out in the meantime the vm goes back on the type it had rather than staying without a server, and a warning says so (``hetzner: machine integrator could not be made on cx33 (...); it is back on cpx32``). The status's `hetzner.moved` keeps the last move. A vm others reach by its address (a service it publishes, a state others read) gets new public addresses with the new server, and a new address on its pipeline's network. (Unreleased) On a network made outside runy it asks for the address it had, see below.
- **Creating.** The server is created with its labels, the daemon's ssh key, a firewall and the user data that carries its host key, and runy waits until it runs and answers on ssh, for up to 10 minutes (20 from a snapshot), journaling the wait every 30 seconds. Which locations sell a type, and whether it is in stock there now, is read from Hetzner's server types; a location of the list that does not have the type in stock is skipped. A location that cannot take the server (capacity, placement) is cleaned up after and the next one of the list is tried. When the types that fit are out of stock wherever the server may go, or no location could take it, the resource is `Error` saying so and the vm is tried again later (see below): ``hetzner: no arm64 server type with 2 cores and 4 GB of memory is available now in fsn1, nbg1 (cax11 and larger are out of stock); try again later or set `arch: amd64` ``. A size no type is sold in is no reason to wait and stays an `Error`. A create whose answer was lost is not sent again: the server is looked up by its name and labels.
- **Ownership.** Servers, snapshots, firewalls, networks and the daemon's ssh key carry `runy.daemon` (the daemon's id), `runy.role` and, for servers and snapshots, `runy.workspace`, `runy.resource` (a hash of the resource's id) and `runy.spec`. A server of the vm's name without them, or another daemon's or resource's, is never touched: `` machine `worker` exists in the Hetzner project and runy does not own it ``. Nothing without runy's labels is listed, changed or deleted.
- **Reaching the server.** Each daemon keeps an ed25519 key for this driver in its state folder and registers it in the project as `runy-<daemon id>`. (Unreleased) The server's user data also puts that key in a file of runy's own, `/etc/ssh/runy_authorized_keys_root`, which an sshd drop-in read before any other (`/etc/ssh/sshd_config.d/00-runy.conf`) names beside root's `~/.ssh/authorized_keys`: `ssh: true`, which rewrites root's `authorized_keys` after every start, and a build step that does the same, leave the daemon's way in alone. The drop-in sets `AuthorizedKeysFile .ssh/authorized_keys .ssh/authorized_keys2 /etc/ssh/runy_authorized_keys_%u`, so the file lets in only root, and an image whose own sshd configuration sets `AuthorizedKeysFile` earlier keeps the daemon reaching it only through root's `authorized_keys`. A server made from a snapshot gets both files from its user data at its first boot, a snapshot taken before they existed included. Each server's host key is generated by runy and pinned in a list of known hosts the daemon keeps apart from the user's; a server that shows another key is not connected. Commands go over ssh as `root`, as `user` when set; a command whose output is journaled runs detached in the server and is followed, reconnecting when the connection drops, for up to 6 hours. The link is `runy daemon bridge` over ssh, as for a `box`. The hub connects to the public IPv4 address, or the IPv6 one with `ipv4: false`.
- **The firewall.** Servers of one daemon with the same `ssh_from` share a firewall that lets TCP port 22 in from those sources and nothing else in, and everything out. A change of `ssh_from` moves the server to the firewall of the new rules without touching it; a firewall no server uses is deleted. Hetzner cannot enforce `egress`, so the vm is open, and its journal says once per daemon start that its processes reach Hetzner's metadata service and any address on the internet.
- **The private network.** `network: true` needs `pipeline` (``hetzner: `network: true` needs `pipeline`: the network is the pipeline's``). runy creates one network per pipeline and project (`10.0.0.0/16`, a `/24` subnet per network zone) when its first member is created, keeps a block of each member's `/etc/hosts` mapping `<machine>.internal` to every member's private address, and deletes the network with its last member. Joining is the grant: Hetzner does not filter traffic between members, so every port a member listens on outside loopback is reachable by the others. A vm of the pipeline without `network: true` is not on it, and the hub never is. A member without `location` is placed in the `eu-central` zone.
- **A network made outside runy.** (Unreleased) `network: build` puts the server on the private network named `build` in the project, which a person made by hand (in the Hetzner console or its CLI) with a subnet in each network zone its vms may use. runy never creates, changes or deletes such a network, and `runy gc` never lists it, since it carries no runy label. It is looked up by name when a server is created and read again at most once an hour; a network the project does not have is an `Error` that waits for a new apply or `restart`: ``hetzner: network build does not exist in the Hetzner project; create it first``.
  - **Its zone.** The server is placed only in a location of the network zones of the network's subnets: without `location`, any location of those zones; with `location`, the locations of the list in them. When none of the list is, the resource is `Error`: ``hetzner: network build is in network zone eu-central, and none of the vm's locations (ash) is in it: list a location of eu-central (fsn1, nbg1)``. A network without a subnet is an error too. What is in stock, the cheaper-stock hint and a move consider only those locations.
  - **Both networks.** With `[true, build]` the server is on its pipeline's network and on `build`; Hetzner allows up to three networks per server. The two networks' ranges must not overlap: the pipeline's is `10.0.0.0/16`.
  - **Its address.** The server gets an address of the subnet when it is created, and the status's `hetzner.joined` shows it. When the vm is made again (`runy vm recreate`, a move to cheaper stock, a change of an identity key), the new server asks for the address the old one had, so other vms that reach it by address find it there: the server is created powered off, attached to the network at that address, then started, and the journal says ``hetzner: machine cache keeps its address 10.1.1.2 on network build``. When another server took the address in the meantime, it gets another and a warning says so (``hetzner: machine cache could not have its address 10.1.1.2 on network build again (...); it gets another``). The address is kept only while the daemon runs: a daemon restart between the delete and the create gives a new one.
  - **The grant.** As on a pipeline's network, Hetzner does not filter traffic inside the network: every port a member listens on outside loopback is reachable by every other server on it, runy's or not. runy writes no `/etc/hosts` entries for it.
  - **Templates.** A template's `network: build` applies to its instances. Its builder joins no network.
  - **Changes.** `network` is part of the identity: joining or leaving a network makes the server again.
- **States.** `initializing` and `starting` read `starting`, `running` `running`, `stopping` and `off` `stopped`, `migrating` and `rebuilding` `updating`, `unknown` `unreachable`.
- **In-place updates.** `image`, `arch`, `location` (when the server's location leaves the list), `ipv4`, `network` and `machine` are the identity. `cpus`, `memory`, `storage` and `server_type` change the stopped server's type when they pick another one; its disk keeps its size, a `storage` over it grows it, and a type with a smaller disk than the server's is refused (``storage cannot shrink (160 → 80 GB): the server's disk was grown to 160 GB, and Hetzner never shrinks a disk; make the vm again (`runy vm recreate worker`) to use cax21``). `ssh_from` is live. `token`, `builder`, `move`, `user`, `workdir`, `env` and `stop_timeout` do not touch the server.
- **Stop.** A stop shuts the server down and keeps it; it is still billed, and the journal says so (`machine worker is stopped and still billed (cax21, €0.0168/h); remove the vm to stop its bill`).
- **Cost.** The status gains `hetzner` (see [Status](#status)), and `runy ps` shows it after the state: `running · cax21 fsn1 · €0.0168/h, 7h (€0.12)`, and (Unreleased) a network made outside runy after the location: `running · cx33 nbg1 · build 10.1.1.2 · €0.0136/h, 7h (€0.10)`. A price runy could not read leaves the amounts `null`.
- **The API's limits.** A daemon's servers are read in one listing per token at most every 10 seconds, and its running actions in one request. Below a quarter of the hour's request budget the listing slows to once a minute, and the journal says so once. A `429` waits until the reset the answer gives; `409`, `423`, `502`, `503` and `504` are tried again three times, 5 seconds apart. Any other refusal is the resource's `Error` with the call and Hetzner's code and message.
- **Servers left behind.** A server, firewall, network, ssh key or snapshot that carries this daemon's labels and that nothing holds is journaled once a day on the vms of that token, and `runy gc --apply` deletes it. Only projects the daemon used since it started are looked at.
- **Metrics** are read over ssh (`/proc/stat`, `/proc/meminfo`, `df /`), never through the API.

### Ownership

The machine is created with the labels `runy.workspace`, `runy.resource` and `runy.spec` (a hash of the keys the driver cannot change on an existing machine: for smolvm `driver`, `image`, `cmd`, `user`, `smolvm.smolfile`, `stop_timeout` and `machine`). A machine of that name that has no `runy.resource` label, or another resource's, is never touched. The resource is `Error` with "machine `x` exists and runy does not own it". The same holds for a machine another workspace's resource of the same id owns. Changing `machine` stops and, unless `persistent`, deletes the old machine before the new one is set up. A machine deleted by hand reads as `stopped` with `reason: "the machine is gone"` until the next apply or `restart`.

## Status

```json
{
  "driver": "smolvm", "machine": "acme-sandbox", "state": "running", "pid": 11874, "image": "alpine",
  "cpus": 2, "memory": 2048,
  "ports": [{ "host": 8080, "guest": 8080, "proto": "tcp", "name": null, "domain": "8080.acme-sandbox.localhost", "url": "http://8080.acme-sandbox.localhost" }],
  "ssh": null, "restarts": 0, "reason": null, "ready": true,
  "runy": { "version": "0.7.0", "sha256": "9b1f4c0e..." }, "daemon": null,
  "metrics": { "time": 1794441600000, "cpu_percent": 4.87, "cpus": 8,
    "memory": { "used": 4294967296, "total": 16750000000, "available": 11811160064 },
    "disk": { "used": 13207470080, "total": 64424509440 } },
  "egress": null, "private": null
}
```

| field | meaning |
|---|---|
| `driver`, `machine`, `image`, `cpus`, `memory` | as configured or reported by the driver |
| `state` | the driver's (`created`, `running`, `stopped`, (Unreleased) `unreachable`), `starting` between create and the first `running` seen, `updating` while an in-place update runs, `packing` while a pack is written, `failed` when the resource is `Error`, (Unreleased) `asleep` while the vm sleeps |
| `pid`, `restarts`, `reason` | the driver's pid, restart count and state reason |
| `ready` | `true` once the runy binary is in place and the create and start hooks have passed (at once when there are none). (Unreleased) Each start of the machine, a `restart` signal's included, makes it `false` until they have passed again |
| `ports` | parsed from the spec's entries. The protocol is `tcp` unless the entry says `/udp`. A bare `PORT` is the same on both sides. `name`, `domain` and `url` are the entry's [proxy name](../names.md#machine-mappings): `name` is `null` for a mapping named by its guest port, `domain` and `url` are `null` for udp |
| `runy` | `{ version, sha256 }` of the binary copied in, `null` with `runy: false` |
| `ssh` | `{ domain, port, user, command }` with `ssh`, `null` without |
| `daemon` | `{ state, version, reason }` with `daemon`, `null` without. `state` is `connecting`, `connected`, `disconnected` or `incompatible` |
| `routes` | `[{ domain, protocol, resource, url }]`, the names the proxy routes into the machine |
| `metrics` | the latest sample, `null` before the first and while stopped. `time` is unix milliseconds, sizes are bytes, a part the driver could not read is left out |
| `pack` | `{ path, size, created }` of the last pack this daemon wrote, `null` until then |
| `template` | `{ id, build, stamp }` for an instance of a template, else `null` |
| `branchable` | `true` while the machine runs as a branch source, as runy started it |
| `branch` | `{ of, at }` for a branch: the source vm and when, else `null` |
| `egress` | `{ refused, recent }` with an egress policy (a machine with a network has one, see [Egress](#egress)), else `null` |
| `private` | `blocked` when the machine refuses private destinations, `open` when it reaches them, `null` without a network |
| `asleep` | (Unreleased) `{ since, how, by }` while the vm sleeps: since when (unix ms), `pause` or `stop`, and why (`idle 30m`, `runy vm sleep`, `making room for dsk-59`), else `null` |
| `wanted` | (Unreleased) `{ since, by, waits }` while a sleeping vm is asked for: since when, by what (`a page on <name>`, `ssh to <name>`, `runy -m`, `runy vm wake`), and why it does not wake yet (`waits for a slot: dsk-57 is working`), else `null` |
| `kept` | (Unreleased) `{ until }` while a person keeps the vm awake (`until` unix ms, `null` until released), else `null` |
| `pipeline` | (Unreleased) `{ id, state, note }` of the pipeline the spec names: `running`, `stopped` or `missing`, with `note` saying what that means for the vm (`pipeline tickets is not declared: never sleeps`), else `null` |
| `note` | (Unreleased) a remark that is no error, such as that the vm ran an earlier list of its pipeline's create hooks, else `null` |
| `blocked` | (Unreleased) `{ why, since, slot }` of a vm of a pool whose machine cannot be made now. `slot` is the `since` of the slot it was last tried for, and absent for a vm that is no slot |
| `release` | (Unreleased) `{ run, state, error }`, the last run of the release hooks: `running`, `passed` or `failed` |
| `lease` | (Unreleased) of a machine billed by the started hour: `paid_until` (unix ms) and `stand_in` (it is not of the first type of its list), each `null` when not known. Absent for a driver that does not bill so |
| `agent` | (Unreleased) `{ id, pipeline, note }` for a vm whose pipeline delivers its agent, see [pipeline.md](pipeline.md#an-agent-the-hub-delivers): the agent's id in the vm, the pipeline as `<namespace>/<name>`, and `note`, which is ``agent declared in the vm's files`` when a file of the vm's workspace declares that id and is the one that runs, else `null`. `null` for any other vm |
| `reach` | (Unreleased) the entries of `reach` with their state and counters, see [The status and the CLI](#the-status-and-the-cli); `[]` without any |
| `held` | (Unreleased) `{ keys, since, waits }` while a change of an inherited layer waits: the keys that changed, since when (unix ms), and `waits`, which is `idle`, `idle (<what keeps the vm busy>)` such as `idle (agent running)`, or `recreate` (with both kinds held, `idle` until the idle ones are taken), see [Held changes](#held-changes). Else `null` |
| `hetzner` | (Unreleased) only for a `hetzner` vm whose server exists: `server` (its id), `server_type`, `cores`, `memory_gb`, `disk_gb`, `arch`, `location`, `ipv4`, `ipv6`; `price` (`hourly`, `monthly`, `ipv4_hourly` as decimal strings, `currency`, and `vat: false`: Hetzner's prices net of VAT, read once an hour); `billed` (`since` the server's creation in unix ms, the `hours` started and their `amount`, each month capped at the monthly price: an estimate, not the invoice); `network` (`name`, `ip`) with `network: true`; (Unreleased) `joined` (`name`, `ip`, `zone`) for a network made outside runy; `note` while the server is stopped (`stopped and still billed; remove the vm to stop its bill`); `stock`, the types that fit it (its list, else the cheapest first, at most 8) each with `type`, `cores`, `memory_gb`, `disk_gb`, `hourly` and `in_stock` (the locations that have it now); `cheaper`, the hint of a type it would rather have that is in stock now, else `null`; and (Unreleased) `moved`, the last move to a cheaper type (`at` in unix ms, `from`, `to`, `location`, `from_hourly`, `to_hourly`, and `made`: the type it is on, `from` when it went back). The key is absent for other drivers |

`${ vm.instance.<name> }` reads `status.ready`.

The daemon polls the machine every 5 seconds and publishes again when `state`, `pid`, `reason` or `branchable` changed. A machine found `stopped` on its own, because the workload exited or someone stopped it by hand, is published as `stopped` and not restarted. The `restart` signal or a new apply starts it.

(Unreleased) A failure the driver says will pass by itself (a `hetzner` server type out of stock) is the resource's `Error` while it lasts, and the machine is tried again after a minute, then twice as long each time up to 30 minutes; the journal says `machine <m>: trying again in 2m`. Any other failure waits for a new apply or `restart`.

(Unreleased) A machine whose process runs but that does not answer the driver (smolvm reports one that does not answer within a few seconds as `unreachable`) is busy, not stopped. `state` is `unreachable`, and the daemon's link is left as it is and connects again once the machine answers. runy never starts, stops, updates or recreates such a machine by itself, since a start would end it and lose the work in it. An ensure that finds it (a new apply, a daemon upgrade) waits, reading the machine again every 5 seconds, and goes on with what it reads once the machine answers. A status the driver fails to read makes the resource `Error` and starts nothing either. The `stop` and `restart` signals stop such a machine, as asked.

The workload's output is streamed to the resource's journal from each start on: a restart does not replay the lines of the previous run.

(Unreleased) `agents` lists the agents the hub delivers when there are several, each with `id`, `pipeline` and `note`. `agent` is the first of them.

## Ensure

The machine is brought up in the background, never inside `apply`.

| the machine | what runy does |
|---|---|
| does not exist | create, then start |
| is ours, spec unchanged | start, unless it is running |
| is ours, spec changed in place | the driver's resize or update, then start. The machine is not recreated |
| is ours, its identity changed, not `persistent` | stop it, delete it, create and start again. The journal says "spec changed: recreating machine x" |
| is ours, its identity changed, `persistent` | the resource is `Error` |

A failing driver command makes the resource `Error` with the command and the driver's message. Without smolvm on the `PATH` the resource is `Error`, with install instructions.

## In-place updates

A changed spec does not recreate the machine unless its identity changed. The kind fixes the prepare keys and treats `driver` as an identity key. The driver classes every other key. For smolvm:

| class | keys | on a change |
|---|---|---|
| identity | `driver`, `image`, `cmd`, `user`, `smolvm.smolfile`, `stop_timeout`, `machine`, `egress.deny`, `egress.block_private` (the value in effect, the default included) | the machine is recreated, or the resource is `Error` with `persistent: true` |
| live | `cpus`, `memory`, `storage`, `smolvm.overlay` | when the value only grows, a resize on the running machine, no reboot |
| stopped | `ports`, `volumes`, `env`, `workdir`, `net`, `egress.allow`, `branchable`, and `cpus` or `memory` when they shrink | stop, one update, start. The guest reboots once, the disk and the work of the create hooks survive, and the create hooks do not run again |
| prepare | `persistent`, `hooks`, `runy`, `ssh`, `daemon`, `routes`, `workspaces`, `contexts`, (Unreleased) `namespaces`, `metrics`, `journal`, `pack`, `secrets`, `tasks`, (Unreleased) `reach`, `pipeline` | the machine is not touched, except by a `credential` entry of `secrets`: another binding recreates the machine, and a new value of its secret restarts it |
| create | `from`, `template`, `branch` | used when the machine is created, never again. A change moves only the record |

- The journal lists the change ("updating the machine in place: ports +3031:3030 -3030:3030, env +FOO", "resizing the machine: cpus 4 -> 8") and `state` is `updating` meanwhile.
- Ports are compared by mapping (`3000` and `3000:3000` are one), volumes and the allow list as sets, env by key. A reorder is no change.
- A failed resize or update makes the resource `Error` with the driver's message and leaves the machine as that step left it (stopped after a failed update). The next apply or `restart` retries. runy never recreates the machine instead.
- A disk never shrinks. Lowering `storage` or `smolvm.overlay` is an `Error` and nothing runs: `storage cannot shrink (60 → 40 GiB); smolvm disks only grow`.
- Three changes cannot be made with the driver's update and count as identity changes: removing `workdir`, removing a volume that is a bare guest path, and removing a port while the same host and guest pair stays mapped for the other protocol.
- A `cpus`, `memory`, `storage` or `smolvm.overlay` removed from the spec keeps the machine's value, with a note in the journal.

The daemon records what it last applied to each machine, because the driver cannot report labels, ports and mounts. For an existing machine it decides in this order: a record that describes the machine (same name, `runy.spec` label and creation time) compares its identity with the spec's and diffs its settings against the spec. Without one, a label equal to the hash of the whole current spec (a machine made by an earlier runy) is adopted and nothing runs. A label equal to the identity hash is adopted with a journal warning that the settings could not be verified. Any other label is an identity change. The record is removed when the machine is deleted.

## Held changes

(Unreleased) A vm made from a template has inherited layers: the template's spec and, for a vm of a pipeline, the pipeline's `vm`. A change to an inherited layer is a new render of each vm that takes it. The vm stays on its last applied render, and the whole difference is held and applied in one go once the vm is idle, or at once on `runy signal vm.instance/<name> restart`. Two kinds of change are not held:

- adding or taking away a `proxy` or `resource` entry of `secrets`, a task, or (Unreleased) an entry of `reach` or a change of one, is applied at once. The guest asks again for what it was refused, and its next request for what was taken away is refused;
- a change that the machine can only take by being made again is never applied by itself, see below.

A change to the vm's own document applies at once. While an inherited change is held, such an edit applies the whole current render at once, the held change included, as `restart` does; only what waits for `recreate` stays held. A render that differs only by a value an expression reads, such as a port's, applies at once too.

**Idle.** A vm is idle for this when it is not running (stopped, or asleep by a stop: the held change applies when it next starts, before its link), or when for two minutes none of its [activity](#sleep) happened: an ssh session through the proxy, a `runy -m` connection, a page opened on one of its names, a metrics sample over the busy threshold. When the vm's pipeline runs and has an `agent`, an agent at work (running a turn or with queued messages) counts as activity too. A vm whose pipeline is stopped is still judged. A vm asleep by a pause is not idle for this: it wakes where it was, and a held change stays held until it has run and been quiet for two minutes. The two minutes are fixed. A machine stopped with the `stop` signal keeps its held change until `restart` or an edit of the vm's own document, since applying it would start the machine. After a daemon restart nothing is held: the machines start again and the first render applies whole. A daemon upgrade in place keeps what is held.

When the held change applies, each key follows its class of [In-place updates](#in-place-updates):

| what changed | what happens |
|---|---|
| `contexts`, `namespaces` | the link is closed and opened again; the machine is not touched. A context or namespace taken away stops what runs in it, the agent included, which is why it is held |
| `agent` | the agent its pipeline delivers is taken away, or replaced by one of another template, with its conversation. Held whichever layer changed it, the vm's own `pipeline` included; a change of the same agent's template or settings is never held |
| `hooks.create` | nothing runs, see [Create hooks of a pipeline](#create-hooks-of-a-pipeline) |
| `hooks.start` | the new list runs on the running machine, without a restart |
| `hooks.remove`, `routes`, `metrics`, `journal`, `persistent` | recorded; nothing runs |
| `memory`, `cpus` | a grow is a resize in place; a shrink stops the machine, updates it and starts it |
| `env`, `egress.allow`, `branchable` | the machine is stopped, updated and started once |

**No recreate by itself.** A change from an inherited layer that makes the machine again (a `credential` entry added, changed or taken away, `egress.deny`, `egress.block_private`, a template's `driver` or other identity key) is held with `waits: recreate` until a person sends the `recreate` signal (`runy signal vm.instance/<name> recreate`, or `runy vm recreate <name>`), which makes the machine again as an identity change of the vm's own document does, or is refused on a `persistent` vm. `recreate` with nothing held makes the machine again all the same. (Unreleased) It waits, up to a minute, for a machine still being set up; `{ "recreate": { "force": true } }` (`runy vm recreate --force`) does not: the hooks that still run are stopped, and the machine is deleted with its disk and made again, see [cli.md](../cli.md#runy-vm). (Unreleased) A recreate of a machine that is stopped deletes it without starting it first. The journal says ``pipeline tickets changed credential: held until dsk-57 is made again (`runy vm recreate dsk-57`)``. Until then the machine keeps what it has: a credential taken away stays usable in it until it is made again. Vms made afterwards get the change. The rest of a held change does not wait for the recreate: it applies once the vm is idle.

(Unreleased) Another template named by the vm's pipeline is held whole: every key that differs, the template's driver, env, ports and grants included, waits with `waits: recreate`, since a machine is made from one template (see [The template is pinned](#the-template-is-pinned)). The journal says ``pipeline tickets changed driver, env, template: held until dsk-57 is made again (`runy vm recreate dsk-57`)`` and `runy ps` shows `held: driver, env, template (recreate)`. `recreate` then deletes the machine with its disk, forgets the template and build it was made from, and makes it from the new template's current build with that template's driver, as a newly applied vm is made. A `recreate` of a vm whose own document names another template than its machine was made from does the same. A delete that follows a stop waits, up to a minute, for the machine to be down.

(Unreleased) Another driver, from a template of another driver or the vm's own `driver`, is an identity change like the others: an edit of the vm's own document applies it at once, and one from an inherited layer waits for `recreate`. The spec's driver options are checked against the new driver, the machine is deleted with its disk through the driver that made it (its record keeps which, so a daemon restart in between changes nothing), and the new driver makes the new one. The journal says ``driver changed from smolvm to smolcloud: deleting machine dsk-57 of driver smolvm to make it with smolcloud``. Before, such a vm was `Error` (``invalid spec for <id>: `smolcloud` options are for driver smolcloud; this machine's driver is smolvm``), and `recreate` made its machine again with the old driver.

While a change is held, the vm's status has `held`. The journal says ``pipeline tickets changed env, contexts: held until dsk-57 is idle`` (``template devbox changed ...`` for a template's change) and ``held changes applied: env, contexts``. `runy ps` shows it after the vm's status: `running · held: env, contexts (until idle)` or `held: credential (recreate)`.

Before, a template's edit applied to its running instances at once, and an identity change an instance inherits recreated its machine.

## Sleep

(Unreleased) A running vm can sleep: its machine is paused (memory and disks saved, no process of it left on the host) or stopped, and it is woken on demand. A paused machine wakes where it was, its processes, clock and network included, in about two seconds; a stopped one boots and runs its start hooks. A [pipeline](pipeline.md) puts its idle vms to sleep; a person does it with `runy vm sleep`, on any vm.

- **Going to sleep.** The link to the guest's daemon is closed, then the machine is paused. When the driver cannot pause, or the pause fails, the machine is stopped instead and the journal says so. A vm that is not running is refused. The resource stays running: `state` is `asleep`, `asleep` says since when, how and why, and the journal has `asleep: <why> (pause, 3s)`.
- **Its names stay served.** The names its link served and its mappings keep their routes. A browser's navigation (`Sec-Fetch-Mode: navigate`) to one of them asks for the vm and is held until it is awake, at most the pipeline's `sleep.hold` (20 seconds without one); then it is answered as usual, or by a page that says why it waits and reloads by itself. Any other request (a fetch, a tab's polling, a health check, a websocket, a client without that header) is answered `503` with `Retry-After`; it does not wake the vm and is not activity. A `CONNECT` to one of its names (ssh through the proxy) and `runy -m <machine>` ask for it and wait until it answers, at most 60 seconds; `runy -m` prints `waking <machine>` meanwhile. A mapped host port reached without the proxy refuses while the machine sleeps. Reading the vm (`runy ps`, `runy get`, the console's tree) never wakes it. (Unreleased) `runy mesh ls` and the console's Mesh page list the names it keeps, marked asleep, see [mesh.md](../mesh.md).
- **Waking.** A request for a vm with a running pipeline is granted within the pipeline's limit (see [pipeline.md](pipeline.md#the-limit)); a vm without one, or whose pipeline is stopped or not declared, wakes at once, and its journal says that no limit applies. A paused machine is resumed, then the vm is ensured as after any start: its link connects again and its names come back. (Unreleased) A paused vm whose machine reads stopped (a `smolcloud` machine left in `error` by a resume that failed) is started before the vm leaves its sleep, which the driver makes a resume when the machine holds a saved pause. A failed resume is tried three more times with a backoff; then the vm sleeps on, the resource is `Error` with `could not wake machine <machine>: <reason>`, and the waiters are told `<machine> could not wake: <reason>`. The next request tries again. (Unreleased) A new wake clears the error of the one before. `runy vm wake` follows the wake it asked for: it prints `<id>: awake` once the vm is awake and ready, or the error and exits non-zero when the wake fails; a vm that is `failed` is reported so, never as awake.
- **Other signals.** `restart`, `stop`, `setup`, `sync` and `pack` are refused while the vm sleeps: ``<id>: the machine is asleep: wake it first (`runy vm wake <name>`)``.
- **`runy stop` wins.** Stopping a sleeping vm makes it idle like any vm, and nothing wakes an idle vm: not a page, ssh or `runy -m`. A paused machine stays paused, and `runy start` resumes it.
- **Daemon restarts and upgrades.** Whether a vm sleeps, how and the names it keeps are recorded in the state database. A daemon that restarts or is upgraded finds a sleeper asleep, leaves its machine as it is and serves its names. A machine found running though its record says it sleeps (resumed by hand) is awake. (Unreleased) The record alone makes it asleep: its names are served before its machine is read. When the machine cannot be read yet because a secret the vm needs (the `smolcloud` `api_key`, a `credential`) has no value after an upgrade, the resource is `Error` naming the secret while it stays asleep with its names, a wake asked for meanwhile fails with that error, and once the secret has its value the machine is read again: the vm is asleep without an error and its machine is not woken. A running vm whose machine could not be read so tries again the same way.
- **Keeping one awake.** `runy vm keep <name>` keeps a vm awake until `--off`, or for `--for <duration>`; a sleeper it is given is woken. It is recorded, so it lasts through a daemon restart.
- **Activity.** What keeps a vm from being idle: an open ssh session through the proxy, an open `runy -m` connection, a navigation to one of its names, and a metrics sample over 5 % of its cpu capacity, where each cpu is 100 % (30 % for 6 cpus, at least 10 %), for 90 seconds. A pipeline counts idleness from the last of these.
- **Changes.** A spec change while the vm sleeps is applied when it wakes. Removing the document deletes the sleeping machine as any other.
- **Drivers that never sleep.** (Unreleased) A `hetzner` vm never sleeps: a stopped server is billed like a running one. `runy vm sleep` is refused (``worker: driver `hetzner` does not sleep: a stopped server is billed like a running one; `runy vm rm worker` deletes it``), a pipeline never puts it to sleep, for idleness or to make room, and its `pipeline.note` says `driver hetzner never sleeps: its server is billed until it is deleted`. It counts as awake against its pipeline's `awake`, see [pipeline.md](pipeline.md#the-limit).

## Moving and renaming

(Unreleased) A vm whose document gets another namespace or name keeps its machine when the document says which id it had, with the key [`was`](../resources.md#moving-and-renaming-a-resource):

```yaml
kind: vm.instance
name: lander
namespace: build
was: _/vm.instance/lander
spec:
  machine: lander
  # ... unchanged
```

The machine is handed over as it is: running, stopped or asleep, with its disk and what the daemon knows of it (what was applied, which hooks ran, the template and build it was made from, a [held change](#held-changes)). It is not restarted, and its link is opened again. Hooks that run later see the new id in `RUNY_RESOURCE`.

**The machine's name** comes from the id when the document does not set `machine`, so a move changes it:

- With `driver: hetzner` the server is renamed. It is the same server, with its disk and addresses, and is not restarted. Its names under runy follow. The host name inside the server stays until it is made again. When the project has another server of the new name it is an `Error`: ``was: cannot rename server lander to build-lander: the project has a server of that name``.
- smolvm and smolcloud cannot rename a machine, so it is an `Error`: ``was: the machine would be renamed from lander to build-lander, which driver smolvm cannot do; set `machine: lander` to keep it``.
- `machine` with the name the machine has keeps it, on every driver, and does not count as a change of `machine`.

**A move never makes a machine again.** When the document also changes something that would, it is an `Error` and nothing is handed over: ``was: a changed image would make machine lander again; move the vm first and change it afterwards``. After the move, too, a machine that was taken over is not made again when its state does not fit what the daemon expects. The vm is then an `Error` that names the difference, and `runy vm recreate` makes the machine anew.

**Labels.** The label `runy.resource` is rewritten to the new id with `driver: hetzner`, and with smolvm 1.43.0 or later, on the machine as it is. A label that cannot be changed is a warning in the journal and changes nothing else, since the daemon's record of the handover decides whose the machine is. A vm that later has the old id is refused the machine: ``machine `lander` belongs to build/vm.instance/lander, which took it over from _/vm.instance/lander; set `machine:` to another name``.

**Branches** of the old id count as branches of the new one. A source that is kept because branches of it exist is handed over like any other.

**A driver that cannot be reached** never costs the machine. Before the handover, the old id keeps it and the new one is an `Error`. After it, the new id has it and is an `Error`, and the daemon tries again by itself.

## persistent

With `persistent: false` (the default) the machine is deleted, disks included, when the resource's document is removed or when its identity changes. With `persistent: true` a removed resource leaves the machine stopped with its disks, and a changed identity is an `Error` that tells the user to delete the machine by hand to have it recreated.

## Stop keeps the machine

Only removing the document destroys the machine. `runy stop vm.instance/sandbox`, disabling its namespace, stopping its parent, or an `autorun: false` resource that nothing references any more make the resource idle: the machine is stopped and kept with its disks and its record, without running the remove hooks.

- Starting the resource again finds that machine and starts it. With an unchanged spec nothing is created and the create hooks do not run again, though the start hooks do. With a changed spec the stopped machine is updated in place.
- If the document is removed while the resource is idle, the daemon deletes the stopped machine (unless `persistent`) from what it recorded.
- Stopping the daemon or a workspace stops the machine the same way, whatever `persistent` says, and the next start finds it. An in-place daemon upgrade does not stop it. A daemon that restarts while the resource is idle leaves the machine stopped.

## Hooks

Hooks are lists of shell strings. Each runs inside the machine with `sh -c`, one after the other, through the driver, and its output goes to the resource's journal. The spec's `workdir`, `user` and `env` apply. These variables are set for every hook, after the spec's `env`:

| variable | value |
|---|---|
| `RUNY_MACHINE` | the driver's machine name |
| `RUNY_RESOURCE` | the resource's id, `namespace/kind/name` |
| `RUNY_WORKSPACE` | the workspace's alias, not a path |

### Create hooks

They run after the runy binary was copied in, when the machine was newly created or the record of a finished run inside it is missing or stale. That record is `/var/lib/runy/hooks` in the machine, a hash of the hooks written once the create hooks pass. Editing the hooks makes it stale, so they run again in place on the next apply. A machine that finished them and is started again skips them. One whose hooks failed gets them again, after a daemon restart too. The `setup` signal always runs them again.

A failing create hook stops the sequence. The machine keeps running, `ready` is `false` and the resource is `Error` with "create hook N failed: ...". `state` is left alone. The journal numbers hooks from 1. The `setup` signal retries.

(Unreleased) The error of a failed hook, of any list, has what the command printed last on standard error after its exit status: ``release hook 1 failed: exit status 1: Errors during submodule fetch: spec``. These are the last 4 lines that are not empty, each cut after 200 characters, joined with `; ` (with a space after a line that ends in `:`), with secrets [masked](../journals.md#masking) as in the journal. A hook that printed nothing there has the exit status alone. The journal has the whole output.

### Create hooks of a pipeline

(Unreleased) `hooks.create` of a pipeline's `vm` runs once on each of its vms, to set it up for the role. A template's own create hooks are never run in its instances, so the pipeline's are the only create hooks a vm of a pipeline has. They SHOULD be idempotent: `setup` runs them again, and a list that failed runs again whole.

- **Order.** After the machine starts from the template's build and the runy binary is in place, before the start hooks. With [hooks that use the hub](#hooks-that-use-the-hub) the machine is linked first, and its workspaces are registered, with their contexts and namespaces, only after the create and start hooks pass.
- **Once per vm.** A vm runs the list the first time it starts as a vm of the pipeline: a new vm, and a vm that joins the pipeline or never ran a pipeline's create hooks, on its next start (a vm that joins while it runs does so at its next start, not at once). `setup` runs the current list at any time.
- **The record.** What a vm ran is recorded in the machine. For a vm of a pipeline the record is made of the written text of the pipeline's `hooks.create`, before rendering, so a change of `hooks.remove` or of a value an expression renders does not make them run again. A vm without a pipeline's settings keeps the record of [Create hooks](#create-hooks).
- **An edit does not run again.** A vm that passed an earlier list does not run the new one by itself. Its status's `note` says ``create hooks: ran an earlier list of pipeline integrator/integrator; `setup` runs the current one``. New vms, and vms that never passed any, get the current list.
- **A failure.** A failing create hook stops the list; the start hooks wait, `ready` is `false`, and the vm is `Error` with ``create hook 1 (pipeline integrator/integrator) failed: ...``. Its next start or `setup` runs the list again.
- **Leaving.** A vm that leaves the pipeline runs nothing: what the hooks did stays on its disk.
- **Branches.** A branch starts from its source's disk and record, and runs no create hooks.

### Start hooks

`hooks.start` has the same shape and environment but runs every time the machine starts, for work that has to be current each time. They run:

- after every start runy makes (a new machine, a started or restarted one, the start that ends an in-place update), once the runy binary is in place and the create hooks have passed. While the create hooks are pending or failing, the start hooks wait;
- on the `sync` signal, on a running machine, without a restart and without the create hooks;
- after `setup`, once the create hooks have run;
- when the list changes while the machine runs, and while an earlier run has not passed;
- on a cold start that finds the machine running, when the list differs from the one that last passed. A machine with no stored hash is taken as passed.

They run before sshd and, unless they use the hub (see [Hooks that use the hub](#hooks-that-use-the-hub)), before the link to the daemon inside is opened. They SHOULD be idempotent. They do not run for a machine runy only adopts across a daemon upgrade, or finds already running after a daemon restart with an unchanged list. The journal numbers them from 1 and tags their output lines with `{ "hook": "start", "index": N }`. A failing start hook stops the sequence, leaves the machine running, sets `ready` to `false` and makes the resource `Error` with "start hook N failed: ...". (Unreleased) For a vm of a pipeline the template's start hooks come first, then the pipeline's, numbered from 1 across the combined list; the journal's tag gains `"from": "template"` or `"from": "pipeline"`, and an error names a pipeline's hook: ``start hook 3 (pipeline integrator/integrator) failed: exit status 128``. `sync` runs them again. Adding or editing `hooks.start` never recreates or reboots the machine and does not make the create hooks run again.

### Hooks that use the hub

(Unreleased) With `daemon: true` and a `secrets` entry with `proxy` or `resource`, or a `tasks` entry, the create and start hooks may use what the hub grants the machine: the gateway (`http://<name>.secret.localhost` through the proxy inside the machine), the secrets resources inside read, and the hub's tasks. For those to answer, the machine is linked before the hooks run:

- once the runy binary is in place, runy writes the hold file `~/.config/runy/hold-workspaces` of the root user in the machine, links to the daemon inside (starting it when it does not run) and waits for the link to connect, for up to 180 seconds. A link that does not connect in time, or one that is `incompatible`, fails the hooks as a failing hook does, with ``the hooks use the hub through the link to machine <m>, which did not connect within 180s (<state>)``: the machine keeps running and linked, `ready` is `false`, and `sync` retries.
- while the hold file exists, a daemon that starts in the machine leaves the workspaces it has registered alone, so the stacks it runs do not start ahead of the hooks; a `runy` command a hook runs still reaches the daemon and starts its own workspace. The hub registers `workspaces` on that daemon only once the hooks passed.
- once they passed, runy removes the hold file (the daemon then starts its registered workspaces), registers `workspaces` and goes on with sshd.

A daemon the link starts runs with the vm's `env`, as one a hook starts does. Without such an entry, or without hooks to run, the machine is linked after the hooks as before.

### Remove hooks

They run before the machine is deleted, only for a machine that is not `persistent` and is running when the resource is removed. A `persistent` machine is only stopped. Renaming `machine` removes the old machine with the old spec's remove hooks. A failure is journaled and the removal goes on. Each hook is cut off after 60 seconds.

## runy inside the machine

With `runy: true`, the default, runy copies a Linux build of itself for the machine's architecture (`aarch64` or `x86_64`: the host's for smolvm, (Unreleased) the `arch` of a smolcloud or hetzner machine) to `/usr/local/bin/runy` after every start it makes, before the hooks. The binary comes from the first of these that has it:

1. the folder named by `RUNY_GUEST_BINARIES`, holding `runy-linux-<arch>` and optionally its `.sha256`. When it is set but lacks the file, the resource is `Error` with `RUNY_GUEST_BINARIES (<dir>) has no runy-linux-<arch>`, and nothing else is tried;
2. for a released runy, the release of the daemon's own version, downloaded from `https://runy.dev/cli/<version>/runy-linux-<arch>`, checked against its `.sha256` and cached in the daemon's cache folder, so it is fetched once per version. `RUNY_RELEASES_URL` replaces the base URL.

A development build never downloads a release, since it carries the version of the last release without being it. Without a guest binary it is `Error`.

- Before a new binary replaces the installed one, runy runs it in the machine. A binary that does not run is removed, the installed one and the link stay, and the resource is `Error` with `the new runy binary does not run in machine <m>: <its output>`. A `sync` looks for the binary again and retries.
- When the release is not there, the resource is `Error`: `no runy <version> release for linux/<arch> at runy.dev; set RUNY_GUEST_BINARIES to a folder with runy-linux-<arch>, or `runy: false``. A checksum mismatch is an `Error` too: `<path or url> has sha256 <actual>, but its .sha256 says <expected>`. runy never falls back to a release of another version.
- `runy: false` copies nothing.
- The binary in the machine follows the hub. When the machine is running and its copy is not the one the hub resolves, runy copies the new one without stopping the machine and without the create hooks. That happens when a hub is upgraded while the vm keeps running, when a daemon cold start finds the machine running, and on the `sync` and `setup` signals. The journal says `runy in the machine: <old sha> -> <new sha>; relinking`, and with `daemon: true` the link is closed and opened again, so the new bridge upgrades the daemon inside in place and the processes it runs keep running. A failed copy makes the resource `Error` and keeps the old link.

## Ports

A [port](port.md) resource can pick the host side of a mapping: `ports: ["${ port.web }:80"]`. Another resource reads the mapping back as `${ vm.instance.sandbox.status.ports[0].host }`. When the ports belong to the machine, they are declared as children and read as `child.port.<name>`. They are wanted with the machine and go idle with it. The names the proxy gives mappings are in [names.md](../names.md#machine-mappings).

## ssh

`ssh: true` or `ssh: { user, keys }` makes the machine reachable over ssh. It needs a mapping to guest port 22 or `daemon: true`, or the resource is `Error`: ``ssh: map a host port to guest 22, e.g. `${ port.ssh }:22`, or set `daemon: true` to reach it through the link``.

| field | default | meaning |
|---|---|---|
| `user` | the spec's `user` when it is a name, else `root` | the guest login |
| `keys` | every `~/.ssh/*.pub` of the daemon's user | public keys: a key string, or a path relative to the workspace (`~` is expanded) |

- Without `keys` and without a `.pub` file the resource is `Error`: `ssh: no public keys in ~/.ssh (*.pub); set ssh.keys`.
- After every start runy writes the keys to `authorized_keys` in the user's home (`.ssh` created with mode 700, the file mode 600). After the create and start hooks pass, on every boot and on `setup`, it checks for `/usr/sbin/sshd`, runs `ssh-keygen -A` for missing host keys and starts `sshd` detached unless it already runs.
- sshd is not installed by runy. Without it the resource is `Error` and `ready` is `false`: `ssh: /usr/sbin/sshd is not in the machine; install openssh-server in hooks.create`.
- `ready` is `true` only once sshd was started as well.
- The machine has one ssh name, `ssh.<machine>.localhost`, served by the mapping to guest 22 when there is one, else, with `daemon: true`, by the link (and `status.ssh.port` is `null`). `status.ssh.command` is for instance `ssh root@ssh.acme-sandbox.localhost`. See [names.md](../names.md#ssh).

## daemon

`daemon: true` makes the machine a [machine](../machines.md) of the hub. Once it is running and the binary, the create hooks and the start hooks are done ((Unreleased) before the hooks when they use the hub, see [Hooks that use the hub](#hooks-that-use-the-hub)), the hub links to the runy daemon inside it through the driver's stdio exec ((Unreleased) for smolcloud, the API's tunnel to the bridge's port, for hetzner, the driver's own ssh connection), with no `ssh: true` needed. (Unreleased) The bridge runs with the vm's `env`, which a daemon it starts inherits. `runy apply -m <machine>` and the other addressed commands then reach it by the machine's name. It needs `runy: true`, or the resource is `Error`.

- `workspaces` lists the paths registered as workspaces on that daemon on every connect. The first is the default. It defaults to `[workdir]`.
- (Unreleased) `contexts` names contexts of the configs at those paths (see [resources.md](../resources.md#contexts)). Every registration sends the list, and the contexts the hub loads in each workspace become exactly those: one dropped from the list stops there with its resources, and the contexts loaded inside the machine by hand stay. The daemon inside remembers them across its restarts. A name a workspace's config does not define loads nothing and is a diagnostic of that workspace. A context name that is not valid is an `Error` of the resource: `contexts: invalid context name ...`, and `contexts` without `daemon: true` is ``contexts needs daemon: true``. A change of `contexts` closes the link and opens it again, as a change of `workspaces` does, and does not touch the machine.
- (Unreleased) `namespaces` lists namespaces the daemon inside enables in those workspaces. Every registration sends the list with the contexts, an empty one included, and in each workspace the namespaces the hub enables become exactly those. A namespace enabled inside the machine (by `runy ns enable` in the guest, by an agent, or by `runy ns enable -m <vm>` from the hub) is enabled by hand and is left alone. A name taken away from the list is disabled in the guest unless it was also enabled by hand, which stops what runs in it. The guest records who enabled each namespace, across its restarts, and `runy ns` shows it, see [cli.md](../cli.md#runy-ns). `runy ns disable` refuses a namespace the hub enables and that nobody enabled by hand, in the guest or with `-m`: ``namespace integrator is enabled by the hub (the `namespaces` of vm integrator on desk); take it out of that list``. A name that no source of a workspace declares is enabled all the same, so a context loaded later finds it on; it is a warning in the guest's workspace (``namespace x is enabled by the hub but no source of this workspace declares it``) and a warning line in the vm's journal on the hub at each registration (``namespaces: x is declared by no source of workspace /work/app in the machine``). `_` in the list is an `Error` of the resource (``namespaces: the top level is always enabled``), as is a name a document's `namespace` could not be (``namespaces: invalid namespace name `a/b` ``), and `namespaces` without `daemon: true` (``namespaces needs daemon: true``). A change closes the link and opens it again, as a change of `contexts` does, and does not touch the machine. The rule that a namespace loaded through a context starts disabled is unchanged.
- (Unreleased) A vm whose pipeline has `agent` as a mapping is delivered its agent with every registration, after the contexts and the namespaces: an `agent.template` and an `agent.instance` at the top level of the first workspace, which the guest refuses to change or delete, see [pipeline.md](pipeline.md#an-agent-the-hub-delivers). A change of them is sent over the link that runs; the link is not closed and the machine is not touched. Taking them away is a [held change](#held-changes) whose key is `agent`.
- The machine is prepared in a fixed order: the binary copy, the create hooks, the start hooks, the ssh keys and sshd, then the link ((Unreleased) with hooks that use the hub: the binary copy, the link, the create and start hooks, the registered workspaces, the ssh keys and sshd).
- `restart` and `setup` close the link first and open it again after. It closes with the machine when the machine stops.
- The machine's workspaces show nested in the console, where each resource inside has its own Output. This resource's journal has only its own lines.

## routes

With `daemon: true`, the hub's proxy can serve the `port` resources the daemon inside the machine runs, with no `ports:` mapping and no host port. `routes` selects them: absent or `true` routes all, `false` routes none, and a list of `<namespace>/<port>` globs routes those that match (`*` matches any run of characters, `?` one, `_` is the top level). Without `daemon: true`, an absent `routes` routes nothing, and an explicit `true` or list makes the resource `Error` (`routes needs daemon: true`). Changing it does not touch the machine or the link. Names, limits and checks are in [machines.md](../machines.md#machine-routes).

## Metrics

While the machine runs, runy samples its CPU, memory and disk usage and writes each sample to the resource's own journal, on the daemon that holds the resource. The first sample is taken once the machine is up, then one every `interval` seconds (60 by default). Sampling stops with the machine and resumes when it starts again.

- The smolvm driver reads CPU and memory with the driver's stats command and the root filesystem with `df -B1 -P /` inside the machine. A part that cannot be read is left out. A sample with nothing in it is not written. Three failed samples in a row are one warning in the journal.
- Each sample is an info line whose message reads `cpu 4.9% · mem 4.0/15.6 GiB · disk 12.3/60.0 GiB` and whose fields hold the numbers (`stream: metrics`, `cpu_percent`, `cpus`, `memory_used`, `memory_total`, `memory_available`, `disk_used`, `disk_total`).
- Samples share the journal's cap with the other lines. At the default 5000 lines and interval a quiet machine keeps about three days. The API returns the stored samples, at most the last 1440.
- Changing `metrics` or `journal` does not touch the machine.

## Egress

`egress` limits what the guest may reach on the network. Without it the machine reaches what `net` allows, except private destinations (see [Private destinations](#private-destinations)). `egress` turns the network on, so `net` may be left out, and `egress` with `net: false` is an error.

| field | meaning |
|---|---|
| `allow` | when present, the machine reaches only what it lists. Each entry is a hostname, a `*.domain` pattern, a CIDR or an IP address |
| `deny` | CIDRs or IP addresses the machine never reaches, checked before anything is allowed |
| `block_private` | private, internal and link-local destinations are refused (the LAN, cloud metadata, CGNAT, the host's own addresses), while the public internet stays open. Left out, it is `true` for a machine with a network, see [Private destinations](#private-destinations). `false` opens them |

- A hostname (`github.com`) allows the name and its subdomains. A pattern (`*.npmjs.org`) allows the subdomains of the domain, and `*` is allowed only as a leading `*.`. A CIDR is `address/prefix`, IPv4 or IPv6. A bare address is the one address (`/32` or `/128`). Anything else is a spec error naming the entry: a URL, a port, a wildcard elsewhere, an empty entry. `deny` takes CIDRs and addresses only.
- `allow: []` allows nothing but the hosts of the machine's credentials.
- Hostnames are resolved when the machine starts. A name whose addresses change while it runs is reached at the addresses it had then. A restart resolves it again. A name that is not allowed fails to resolve in the guest, and a connection to an address that is not allowed is refused. DNS itself is not restricted: only the answer for a refused name is empty.
- When `allow` is present, the hosts of every `credential` entry of `secrets` (the secret's `inject.hosts`) are added to it as hostnames, so a credential always reaches its hosts. Without `allow` nothing is added.
- A changed `allow` is applied to the stopped machine (stop, one update with the whole new list, start). Removing `allow` opens the network again. A changed `deny` or `block_private` recreates the machine, and is an `Error` with `persistent: true`.
- While the machine runs and has a policy, the daemon reads what the policy refused every 5 seconds. Each new refusal is a warning in the resource's journal with the fields `{ "stream": "egress", "operation", "dest", "count" }`. `operation` is `resolve` for a name and `connect` for an address and port. `status.egress` is `{ refused, recent }`: `refused` counts the refusals read since the machine last started, and `recent` lists the 20 latest distinct ones, newest first, as `{ at, operation, dest, count }`. More than 200 refusals between two reads lose the oldest. Refusals from before a start, or from while the daemon was down, are not journaled.
- A driver that cannot enforce a policy reports `egress` as an `Error` naming the driver. The default of `block_private` and `block_private: false` alone are not a policy it has to enforce: such a machine reaches private destinations, with no error.

A template may set `egress` too: its builder machine gets the policy (with the hosts of its `credential` entries, (Unreleased) which the builder now gets) and its instances inherit it. An instance's own `egress` replaces the template's whole key, so an instance that writes `egress` without `block_private` gets the default even when the template opened private destinations.

### Private destinations

A machine with a network (`net: true`, or any `egress`) refuses private destinations unless its spec says `egress: { block_private: false }`. Without that, any process in the machine could reach the host at its address on the machine's network, where the daemon's API answers and can run commands on the host, along with the daemon's proxy and every other port the host serves.

- Refused: the LAN, cloud metadata, CGNAT and link-local addresses, and the host's own addresses, so the daemon's API, its proxy and the host's other ports.
- Kept: the public internet (as `allow` and `deny` say), the secrets gateway and the daemon link (board, tickets, tasks), which do not go over the machine's network, mounted folders and port mappings.
- `block_private: false` opens private destinations. Like any `egress` it turns the network on. A machine without a network has nothing to block.
- The default needs no `egress` key, and combines with `allow` and `deny`: `egress: { allow: [github.com] }` reaches only `github.com` and refuses private destinations.
- A machine created before this default was created open. The upgrade leaves it running as it is: no recreate, no restart and no `Error`, also when its daemon is on another computer. Such a vm stays open while its spec leaves `block_private` out, also when its machine is recreated for another reason. `status.private` is `open`, and its journal says once per daemon start that the machine reaches private destinations and how to close it. `egress: { block_private: true }` closes it, which recreates the machine once (an `Error` with `persistent: true`, as for any identity change), and after that, removing the key keeps it closed.
- A branch whose spec leaves the key out has its source's: a branch of an open source is open.
- A machine whose driver cannot enforce a policy is open, with `status.private` `open` and the same note in its journal.

## Secrets

A machine gets no secret unless its spec lists it. `secrets` is a list of entries, each naming a secret and how the machine may use it.

```yaml
secrets:
  - secret: ${ secret.github }
    credential: GITHUB_TOKEN
  - secret: ${ ns.api.secret.db }
    resource: true
  - secret: ${ secret.anthropic }
    proxy: true
```

| field | meaning |
|---|---|
| `secret` | an expression naming the secret, `${ secret.<name> }` or `${ ns.<namespace>.secret.<name> }`. A plain name is an error |
| `credential` | a variable the guest gets. The driver puts the value on the guest's HTTPS requests to the secret's `inject.hosts` |
| `resource` | `true`: resources in the machine may use the secret. The runy daemon inside reads the value from this daemon |
| `proxy` | `true`: processes in the machine may send requests through this daemon's gateway for the secret |

An entry needs at least one of `credential`, `resource` and `proxy`, and they combine. A secret may appear in one entry only. The vm waits until every secret it names has a value, and an unknown secret is an `Error`. The vm's errors name the entry (`secrets[1] (...)`): an entry with no flag, a secret named by two entries, a `secret` that is not exactly one placeholder, a `credential` that is not a variable name or is also a key of `env` or of another entry, two secrets with the same credential name, and `credential` or `proxy` on a secret that has no `inject`. A driver that cannot substitute credentials reports a `credential` entry as an error.

Only `credential` entries touch the machine: a changed binding recreates it (an `Error` with `persistent: true`), and a rotated value or a changed value format restarts it. A change to `proxy` or `resource` is applied in place. What each flag allows is in [secrets.md](../secrets.md#secrets-in-machines).

## Reach

(Unreleased) A machine reaches none of its host's services unless its spec grants them. `reach` is a list of entries, each naming a `port` resource of the checkout that declares the vm and the HTTP methods the machine may send to it. The requests go over the daemon link, never over the machine's network, so `egress` does not apply to them and a machine with no network path to its host reaches them too.

```yaml
reach:
  - port: ${ port.cache }
    alias: build-cache
    methods: [GET, HEAD, PUT]
  - port: ${ ns.docs.port.mirror }
    alias: mirror
```

| field | default | meaning |
|---|---|---|
| `port` | required | the port resource, exactly one whole reference: `${ port.<name> }` or `${ ns.<namespace>.port.<name> }` |
| `alias` | required | one DNS label: the machine reaches the port at `http://<alias>.localhost` |
| `methods` | `[GET, HEAD]` | the methods the machine may send: a list of HTTP method tokens, or `all` |
| `journal` | `false` | `true` writes every request to the vm's journal, not only refusals |
| `build` | none | on a [template](vm-template.md#reach-in-builds) only: what its builder may send |

`reach` needs `daemon: true` (``reach needs daemon: true``). The errors name the entry, as those of `secrets` do:

- `port` must name a port resource. A literal number names nothing the host declares: ``reach[0] (port must name a port resource, `${ port.<name> }`, found 9092)``. A port that is not declared is an `Error` of the vm; one that is declared but does not run is not (the machine's requests for it are answered `503`), and the vm does not wait for it.
- A port that is a child of a `vm.instance` or `vm.template` maps into a machine: ``reach[0] (port _/port/sandbox.ssh is mapped into machine sandbox; reach serves the host's own ports)``. A port with `routes: false` has no name: ``reach[0] (port _/port/cache has routes: false, so it has no name to reach it at)``.
- An entry without `port` or `alias`, an unknown key, an empty `methods`, a method that is not an HTTP token, two entries naming one port (``reach[0] and reach[1] both name port _/cache: one entry per port``), `build` on an entry of an instance, a pipeline or a box (``reach[0].build is for a template's entries: a builder is the template's``).
- `alias` is one DNS label (lowercase letters, digits, `-`) and none of the reserved labels `ssh`, `api`, `secret`, `runy` and `localhost` ([names.md](../names.md#reserved-labels)): ``reach[0] (alias `runy` is reserved: in the machine runy.localhost is its daemon's console)``. After the layers are merged, two entries with one alias are an error: ``reach: alias build-cache is given to port _/cache and to port _/mirror``.

### The names a machine calls

- **The alias**, `http://<alias>.localhost` (and `<alias>.<base>` when the guest's base is another). It never changes with the host's label, base or checkout label, so it is what a hook, a build step or a config file should write. The hub tells the daemon inside the aliases (the labels alone) with every registration and whenever the entries change. The guest serves an alias only to its own loopback clients; it is no route of the host and mesh peers are not told of it. A route of the guest's own wins over an alias of the same name.
- **The port's default name on the host**, `<port>[.<namespace>].<workspace>.<host>.<base>`, which the port's `status.host` shows ([port.md](port.md#status)). The daemon inside carries a request for any name under its hub's host label and base that none of its own routes holds. The host reads the name against the default names, as they are when the request arrives, of the ports the machine's entries grant: any other name (another port, a port of another checkout, a machine's port, the API's name) is `404`, and the host's API is never reached this way.
- `CONNECT` to either name is an unknown host, as before.

The daemon inside makes these names resolve to its proxy for every program in the machine, also one that asks the system's resolver: it writes each alias and each granted port's default name in a block of the machine's `/etc/hosts`, between the lines `# runy reach: begin` and `# runy reach: end`, and rewrites the block when the entries or the names change, leaving the rest of the file as it is. A machine whose `/etc/hosts` cannot be written gets one line in the daemon's log, and only programs that resolve `*.localhost` themselves find the names.

### A request

The host finds the calling machine's entries by its link, never by anything the request carries. When the method is granted it sends the request to `127.0.0.1:<the port's value>` with `Host: localhost:<value>`, following the port when its value moves. Bodies stream both ways, hop-by-hop headers are removed, no `Forwarded` or `X-Forwarded-*` header is added, and redirects are returned, not followed. A request from a browser (one with an `Origin` or a `Sec-Fetch-*` header) and one with `Upgrade` are refused with `403`. At most 64 requests of one machine are in flight on the host; a request beyond that waits up to 10 seconds for a slot. Each request is checked against the grant as it is then: a change of `reach` applies to the next request.

| answer | when | body |
|---|---|---|
| `403` | the method is not granted | ``port _/cache: machine sandbox may not PUT (granted: GET, HEAD)`` |
| `403` | a browser's request, or an upgrade | the reason, without the grant |
| `404` | the name is no port the machine is granted | ``cache.app.desk.localhost is not a port of desk that this machine is granted`` |
| `503` | a granted port does not run | ``port _/cache is idle`` (or `is in the disabled namespace ci`, `is not allocated yet`) |
| `503` | the machine is not linked to its host | ``this machine is not linked to its host (disconnected)`` |
| `503` | no slot within 10 seconds, with `Retry-After: 1` | ``64 requests of this machine in flight`` |
| `502` | nothing answers on the port | ``port _/cache (9092): connection refused`` |
| `502` | the host does not answer within 15 seconds | ``the host did not answer within 15s`` |
| `400` | a bad request target | |

The vm's journal on the host has each refusal once per machine, port (or name), method and answer, until the vm's `reach` changes:

```
machine sandbox asked to PUT on port _/cache over the hub: refused, the vm grants GET, HEAD
machine sandbox asked for port _/cache over the hub: unavailable, the port is idle
machine sandbox asked for web.app.desk.localhost over the hub: no granted port of that name
```

A granted request is counted in the status, not written, unless its entry has `journal: true`: then each is written with its method, its path without the query, its status, the bytes each way and the time it took. A header, the query and a body are never written.

### The status and the CLI

`status.reach` has one object per entry:

```json
{ "port": "_/port/cache", "value": 9092, "methods": ["GET", "HEAD", "PUT"],
  "alias": "build-cache", "url": "http://build-cache.localhost", "name": "cache.app.desk.localhost",
  "state": "ready", "requests": 1842, "refused": 3, "bytes_in": 3221225472, "bytes_out": 1048576 }
```

`value` is the port's current value (`null` when it does not run), `methods` the methods in effect after the layers (`["*"]` for `all`), `name` the port's current default name, `state` `ready` or `unavailable` with `reason` (the link is down, the port does not run). The counters run since the machine last linked; `bytes_in` is what the machine received.

`runy get vm.instance/<name>` lists the entries under `Reach:`:

```
Reach:
  port _/cache (9092)  http://build-cache.localhost (cache.app.desk.localhost)  GET, HEAD, PUT  ready  1842 requests, 3 refused
```

`runy ps` adds to each port that resources reach how many, and how many may write (send a method other than `GET`, `HEAD` and `OPTIONS`): `9092 · reached by 7 vms (7 write)`. `runy get port/<name>` lists them under `Reached by:`.

## Signals

| signal | effect |
|---|---|
| `restart` | stops and starts the machine. It does not recreate it, and the create hooks do not run again (the start hooks do). (Unreleased) It applies a [held change](#held-changes) at once |
| `recreate` | (Unreleased) makes the machine again for a held change that waits for it, as an identity change does; refused on a `persistent` vm. A machine made from another template than the spec names now, or with another driver, is deleted with its disk and made from the new template's current build. What `runy vm recreate` sends. (Unreleased) `{ "recreate": { "force": true } }` does not wait for the machine's setup: the hooks that still run are stopped; what `runy vm recreate --force` sends |
| `rebuild` | (Unreleased) gives a `hetzner` vm a new disk from its template's current build and keeps its server, see [The hetzner driver](#the-hetzner-driver). Refused on a `persistent` vm, and with another driver: ``driver `smolvm` cannot rebuild a machine: `runy vm recreate worker` deletes it and makes it again``. What `runy vm rebuild` sends |
| `stop` | stops the machine through the driver. The next poll publishes `stopped` |
| `catalog` | (Unreleased) has a `hetzner` vm read its server types, their stock and prices again, unless they were read in the last 10 seconds, and its status's `hetzner` say what it read; nothing for another driver. What `runy vm stock` sends each hetzner vm |
| `setup` | runs the create hooks again, then the start hooks. Needs a running machine |
| `sync` | runs the start hooks on a running machine, without a restart, without the create hooks and without touching the daemon link. It also copies the runy binary if it differs. Needs a running machine |
| `pack` | writes a pack of the machine, see [From a pack](#a-machine-from-a-pack) |
| `{"sleep":{"how":"pause"\|"stop"}}`, `{"wake":{"force":true}}`, `{"keep":{"until":<unix ms>\|null\|"released"}}` | (Unreleased) put the vm to sleep, wake it, keep it awake, see [Sleep](#sleep); what `runy vm sleep\|wake\|keep` send |

`setup` and `sync` on a machine that is not running fail with "machine `x` is not running". (Unreleased) While the vm sleeps, `restart`, `stop`, `setup`, `sync` and `pack` are refused. Like `restart` and `stop`, they wait for a running ensure. Other signals are ignored.

## A machine from a pack

`from` creates the machine from a pack of another machine (smolvm: a `.smolmachine` file) instead of an image. A relative path is resolved against the workspace folder. Only a driver that can pack accepts it. The new machine starts with the packed machine's whole disk: its tools, checkout, build outputs, the runy binary, and the daemon's loaded sources and enabled namespaces. With `daemon: true` it starts the same stacks. It is its own machine, with its own name, hostname, labels, ports, link and routes.

```yaml
kind: vm.instance
name: task
spec:
  driver: smolvm
  from: packs/sandbox.smolmachine
  daemon: true
```

- `from` is read when the machine is created. Changing it, or writing a new pack to the same path, never recreates or updates a machine that exists. The journal says `from changed to PATH: machine x keeps its disk; delete it to have it created from the new pack`. A file that does not exist is an `Error` (`from: there is no pack at PATH`).
- The marker `/var/lib/runy/hooks` decides the create hooks: hooks equal to the packed machine's do not run, and different ones all run.
- The first time the machine starts, runy removes what it must not share with the packed machine: the guest daemon's mesh identity, pid file and logs, and with `ssh: true` sshd's host keys, which are generated again. It writes the machine's name to `/var/lib/runy/machine` in the guest.
- `pack` names the file the `pack` signal writes. The signal syncs the guest's disks, stops the machine, writes the pack, moves it into place and starts the machine again with its link. A machine that was stopped is packed and left stopped. `state` is `packing` meanwhile and `status.pack` holds the result. A failed pack keeps the previous file, starts the machine again and is an `Error` on the resource. The signal on a vm without `pack` is an error from the signal. Changing `pack` alone does not restart anything.
- Packing may run 30 minutes and creating from a pack 10. Other driver commands keep 60 seconds.

## Instances of a template

A vm with `template` is created from the current build of a [template](vm-template.md) instead of an image. The value is the template's name, or `<namespace>/<name>` for a template of another namespace.

```yaml
kind: vm.instance
name: task-42
spec:
  template: sandbox
  env: { TASK_REF: feature/x }
  memory: 4096
```

- An instance inherits the template's spec: its driver options, `cpus`, `memory`, `net`, `ports`, `volumes`, `env`, `workdir`, `hooks.start` and `hooks.remove`, `runy`, `ssh`, `daemon`, `workspaces`, (Unreleased) `contexts`, (Unreleased) `namespaces`, `routes`, `metrics`, `journal`, `secrets`, `tasks`, (Unreleased) `reach`, `egress` and `branchable`. It does not inherit what only the build used: `image`, `cmd`, `user`, `stop_timeout`, `smolvm.smolfile`, `hooks.create` and the `build`, `refresh` and `stamp` steps. The machine runs the disk the build left, so it runs no create hooks. The template's children are cloned under the instance, so each instance has its own ports.
- An instance sets only `memory`, `cpus`, `routes`, `metrics`, `journal`, `persistent`, `machine`, `env`, `secrets`, `tasks`, `egress`, `branchable` and (Unreleased) `pipeline`, `group`, `contexts`, `namespaces` and `reach`. `env` is merged over the template's key by key, `secrets`, `tasks` and `reach` entry by entry (an instance's entry for a secret replaces the template's, its entry for a port the template's entry for that port), and the others replace. Any other key is ignored with a diagnostic naming it.
- The instance is `Pending` until the template has a build.
- A new build never touches an instance that exists: the machine keeps its disk, and only vms created afterwards use the new build. Edits to the template that apply to a running vm, such as `ports` or `hooks.start`, are applied to its instances in place, (Unreleased) once each is idle, see [Held changes](#held-changes).
- `runy vm run` applies such a document and `runy vm rm` deletes it, see [cli.md](../cli.md#runy-vm). Instances made this way are applied documents.
- (Unreleased) A vm made for a ticket (`runy vm run --ticket`, or New VM… on a ticket's page) also gets `RUNY_TICKET` (the ticket's stable key), `RUNY_TICKET_ID` (its identifier) and `RUNY_TICKET_BRANCH` (the branch it is for) in `env`, unless the document sets them, and the ticket's `vm` link names it, see [workspaces.md](../workspaces.md#a-tickets-vm). Deleting it clears the links of its tickets.

### A vm of a pipeline

(Unreleased) An instance whose `pipeline` names a declared pipeline takes the pipeline's `vm` settings as a layer between the template and its own document, by the rules in [pipeline.md](pipeline.md#the-layers): its own keys win, the pipeline's go over the template's. The settings of its [vm.pool](vm-pool.md#a-vms-settings), if it has one, are between those two. While the pipeline is not declared, invalid or in a disabled namespace, the vm is `Pending` or `Error` and keeps its last applied settings, see [pipeline.md](pipeline.md#when-the-pipeline-cannot-give-its-settings). Removing `pipeline` from the vm's document takes the pipeline's layer away, by the rules of [Held changes](#held-changes) for the vm's own document.

A vm that names a pipeline and none of `template`, `branch`, `from`, `image`, `smolvm.smolfile` and `driver` is made from the pipeline's `template`:

```yaml
kind: vm.instance
name: integrator
spec:
  pipeline: integrator/integrator
  machine: integrator
```

#### The vm of a group

(Unreleased) A vm of a routing pipeline states its group in `group`. The pipeline finds a group's vm by that key, never by its name, and makes no vm for a group a declared vm states:

```yaml
kind: vm.instance
name: integrator
spec:
  pipeline: integrator/integrator
  group: landing
  machine: integrator
```

- `group` without `pipeline` is an error, as is one that names a pipeline without `group`: ``group: pipeline tickets has no `group`, so its vms have none``. Two vms with the same group of one pipeline are an error of both.
- A vm the pipeline makes is an applied document with `pipeline`, `group` and `template` written into it, `RUNY_GROUP` and, when it is made for a ticket, `RUNY_TICKET`, `RUNY_TICKET_ID` and `RUNY_TICKET_BRANCH` in `env`. It records that the pipeline made it, `runy ps` shows ``made by pipeline tickets``, and only such a vm is ever retired, see [pipeline.md](pipeline.md#retiring). When its pipeline is removed or no longer routes it stays, shown as ``made by pipeline tickets, which no longer routes``.
- A vm made for a ticket by `runy vm run --ticket` in a routing pipeline has no group, counts against the pipeline's `max_vms` and is never retired.

#### The template is pinned

A template gives a vm more than its disk: its driver, env, ports, volumes, start hooks and children are read at every render. A vm is therefore made from one template and stays with it:

- a vm made for a ticket keeps the `template` written into its document when it was made, so a change of the pipeline's `template` never moves it;
- a vm that takes its template from the pipeline records the template its machine was made from. (Unreleased) When the pipeline names another one later, a running vm holds the whole change for `recreate` and keeps running on its last applied spec, see [Held changes](#held-changes); `runy vm recreate <name>` makes it from the new template. A vm that starts (a daemon restart, or its document added again while its machine could not be deleted) with its machine made from the other template starts nothing and is `Error`: ``made from template devbox, and pipeline tickets now names devbox-large: `runy vm recreate sandbox` makes it from devbox-large, or write `template: devbox` in its document``. Until then every other signal is refused with that message. A render that names the old template again starts it as it was.
- (Unreleased) what a vm's machine was made from lasts as long as the machine. Removing the vm's document deletes the machine and forgets it, also when the machine was already gone, so the document added again makes a new vm from the template its pipeline names then. Only a machine that could not be deleted keeps it, since that machine still holds the old template's disk.

Before, a vm whose pipeline named another template was `Error` while it ran, and `recreate` made its machine again from the old template's build.

## Branches

A branch is a second machine made from a running one, with its memory and disks copied copy-on-write, so the processes that ran in the source keep running in the branch.

The source runs with `branchable: true`, which starts its machine as a branch source. It applies at a start, so changing it stops the machine and starts it again with or without the flag. `status.branchable` is `true` while the machine runs and runy last started it with the flag. A daemon restart or upgrade keeps it. A machine runy finds running without it is stopped and started once with the flag.

A vm with `branch` is made by branching that vm. The value is the source's name, or `<namespace>/<name>` for a vm of another namespace.

```yaml
kind: vm.instance
name: try-fix
spec:
  branch: sandbox
  env: { FEATURE: fix }
```

- It is exclusive with `image`, `from`, `template`, `cmd` and `smolvm.smolfile`. A source without `branchable: true` is an `Error` ("vm `ns/sandbox` is not a branch source: set `branchable: true` on it").
- The branch takes the source's spec the way an instance takes its template's, without `image`, `cmd`, `user`, `stop_timeout`, `machine`, `persistent`, `pack`, `branchable`, (Unreleased) `pipeline` and `hooks.create`, and sets the keys an instance sets. Its own `branchable: true` makes it a branch source in turn. The source's children are cloned under the branch.
- The branch is `Pending` ("waiting for vm.instance/sandbox to run as a branch source") until the source runs as a branch source. Its create hooks do not run. Its start hooks do. `cpus`, `memory`, `storage` or `smolvm.overlay` larger than the source's are applied after the branch. Any other setting that differs from the source's machine (a smaller size, `volumes`, `net`, `egress`) is an `Error` on the branch before anything runs, naming the key.
- The source's guest daemon keeps running in the branch. Before the runy binary, the hooks and the daemon link, runy removes the guest daemon's mesh identity and the copied hub socket and writes the branch's machine name. The guest daemon's processes, workspaces and logs stay. When the branch's `secrets` differ from the source's, runy also stops the guest daemon, which asks the hub anew, so its processes start again.
- A branch's identity does not include its source: a later change to the source never branches it again. A branch is branched again when its own identity changes or its machine is gone, from the source as it is at that moment, and what the old branch had is lost.
- A source cannot be deleted while branches of it exist. When the source's document is removed and branch documents remain, the source's resource stays, running, with the `Error` "vm.instance/try-fix was branched from it: remove them first", and is removed once the branches are gone. `runy stop` of a source with running branches leaves it running.

Limits:

- A mapping with a literal host port collides with the source's own. Give the source's ports `port` children, which a branch clones.
- A smaller size, other volumes, another `net` or `egress` cannot be given to a new branch.
- A persistent branch keeps its machine when its document is removed, and the source's machine then cannot be deleted either. Both are removed by hand.
- Memory and disks are shared with the source until either side writes.
- A source kept for its branches after its document was removed is kept by the running daemon only. After a daemon restart its machine stays, stopped, and is removed by hand.

## Machines of the old name

Nothing made under the old names `vm` and `template` is migrated. What an older daemon left is of an unknown kind to a newer one:

- Its machine stays as it is, running or stopped. The daemon does not start, stop, update, link to or delete it by itself.
- Its applied document is a diagnostic. The rest of the workspace runs.
- `runy gc` lists the machine among those in use and says that the kind is unknown. `--apply` does not delete it.
- A `vm.instance` whose machine has the same name is an `Error` that names the old resource and how to remove it. The machine is never taken over.
- `runy delete vm/<name>` removes what the daemon remembers of the resource and leaves the machine. From then on it is an orphan, which `runy gc --apply` deletes, also when it runs or was `persistent`.
- The same holds for `runy delete template/<name>` and the builder machine. The builds of the old template stay on disk and `runy gc` does not list them.

## Open questions

- Unspecified: the contract a driver has to meet.
- Unspecified: the exact limits and defaults that are "smolvm's" (cpus, memory, storage, stop timeout), since they depend on the smolvm version.
- Unspecified: the behaviour when two resources in different workspaces name the same `machine`, beyond the ownership rule above.
