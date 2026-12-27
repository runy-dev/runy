# vm.template

Scope: a vm spec that is built into a pack once and never runs as a machine. Vms declared with `template` are created from its current build.

Status: Unreleased (nightly). The kind was called `template` before. There is no alias: `kind: template` is an unknown kind ("did you mean `vm.template`?"), and ids are `vm.template/<name>`.

Documentation: [vm.template](https://runy.dev/kinds/vm-template/). Related: [vm-instance.md](vm-instance.md).

A template holds what a [vm](vm-instance.md) holds and turns it into a pack, a copy of a prepared machine's disk. A vm with `template: sandbox` is created from the template's current build, so it starts with the tools, checkout and build outputs the build left on the disk. A template has to use a driver that can pack a machine. `smolvm` can, and (Unreleased) `smolcloud`, whose pack is an artifact in the account's registry, and `hetzner`, whose pack is a snapshot in the project (see [Hetzner builds](#hetzner-builds)). A builder of a driver without host ports has no ssh mapping. A wanted template runs nothing by itself: a build starts with `runy build`.

```yaml
kind: vm.template
name: sandbox
spec:
  driver: smolvm
  image: debian:bookworm-slim
  net: true
  cpus: 4
  memory: 8192
  build:
    - apt-get update && apt-get install -y git build-essential
    - git clone https://github.com/example/app /work/app
  refresh:
    - git -C /work/app pull -q --ff-only
  stamp: git -C /work/app rev-parse HEAD
```

## Spec

A template takes the keys of a [vm](vm-instance.md#spec), except `from`, `pack`, `template`, `branch`, `persistent` and (Unreleased) `pipeline` and `group`. Unknown keys are rejected. It adds three:

| field | default | meaning |
|---|---|---|
| `build` | `[]` | shell commands run in the new builder machine of a clean build, one after the other |
| `refresh` | `[]` | shell commands run in the kept builder of a refresh build, after `hooks.start` |
| `stamp` | none | a command whose output is recorded with the build, such as `git rev-parse HEAD` |

- `build` takes the place of `hooks.create`. `hooks.create` is neither run in the builder nor inherited by instances.
- `hooks.start` runs in the builder of a refresh build. Instances inherit it and run it on every start.
- Children such as a `port` are declared as on a vm and are cloned under each instance.
- A template in another namespace than its instance may not read other resources through expressions. Such a template can only be used by vms of its own namespace.
- `secrets` are for the instances. Each instance gets the template's entries plus its own. An instance's entry for a secret replaces the template's. The builder machine gets no secret, since its disk is packed and every instance starts from it, and a change of `secrets` never makes a build stale. (Unreleased) The exception is a `credential` entry: the builder gets those (with `secret` and `credential` alone), since a credential's value never enters the machine, so a build step can clone over HTTPS with a token the driver sets. A changed binding makes the next build a clean one. (Unreleased) With `daemon: true`, the builder also gets the `proxy` entries (with `secret` and `proxy` alone), whose values stay on the hub: see [Builds that use the gateway](#builds-that-use-the-gateway). It never gets `resource` entries or `tasks`, since what the daemon inside reads could be written into the disk every instance starts from.
- (Unreleased) `reach` is for the instances: each gets the template's entries, merged entry by entry by port with its pipeline's and its own, see [vm-instance.md](vm-instance.md#reach). An entry takes `build` only on a template, see [Reach in builds](#reach-in-builds). A change of `reach` never makes a build stale.
- `branchable` is for the instances too. The builder never runs as a branch source.
- (Unreleased) `contexts` is for the instances too: each inherits the template's list unless its pipeline or it sets its own, which replaces it. The builder registers no workspace, so it loads none.
- (Unreleased) `namespaces` is for the instances in the same way: the namespaces their guest daemons enable, see [vm-instance.md](vm-instance.md#daemon). The builder enables none.
- (Unreleased) A vm of a [pipeline](pipeline.md#its-vm-settings) takes the pipeline's `vm` settings over the template's. A grant that not every vm of a template should have belongs on the pipeline or the vm: no later layer takes a template's grant away.
- (Unreleased) An edit of the template reaches each running instance when that instance is idle, and an edit that would make its machine again waits for the instance's `recreate` signal, see [vm-instance.md](vm-instance.md#held-changes). Before, such edits applied at once.
- `egress` applies to the builder as well as to the instances, so a build that downloads dependencies reaches only what the policy allows. The builder's credential hosts are added, as for a vm ((Unreleased) before, the builder had no credentials and so no credential hosts). An instance's own `egress` replaces the policy whole. A changed `egress.allow` is applied to the kept builder of a refresh build in place. A changed `deny` or `block_private` makes the next build clean.
- A builder with a network refuses private destinations like a vm (see [vm-instance.md](vm-instance.md#private-destinations)): a build reaches the internet, and the host only through its mounts. A build step that needs a LAN service or a port of the host needs `egress: { block_private: false }` in the template. A builder created before this default stays open and is refreshed as it is.

## Building

```sh
runy build sandbox                  # a refresh build, or a clean one when it has to be
runy build sandbox --clean          # from nothing
runy build sandbox --wait           # follow it. Non-zero exit when it fails
runy build sandbox -n dev           # the template dev/vm.template/sandbox
```

The template is `<name>`, `vm.template/<name>` or `<namespace>/vm.template/<name>`. The same request is the `build` signal, `runy signal vm.template/sandbox build` or `runy signal vm.template/sandbox '{"build":{"clean":true}}'`. A template that is idle or in a disabled namespace has to be started first. A build asked for while another runs is refused.

A build runs in the template's builder machine, `runy-build-<namespace>-<name>` (`runy-build-<name>` at the top level), which stays stopped between builds.

- A clean build deletes any builder, creates a new one from the image, runs the `build` steps and packs it.
- A refresh build starts the kept builder, applies the template's changed `cpus`, `memory`, `env` or `volumes` to it, runs `hooks.start` and the `refresh` steps, and packs it.

(Unreleased) With `daemon: true` and a `proxy` entry in `secrets`, the steps run with the builder linked (see [Builds that use the gateway](#builds-that-use-the-gateway)).

After the steps runy runs `stamp`, records its output, packs the builder and leaves it stopped. A failing `stamp` fails the build. The steps are journaled in the template's Output.

(Unreleased) The journal numbers the steps of each list from 1, `running build step N: <step>` and `running refresh step N: <step>`, and tags their output lines with `{ "step": "build", "index": N }` (`index` from 0). A failing step stops the build, which fails with `build step N failed: <the driver's message or the exit status>`, followed by the last lines of its standard error as for a [hook](vm-instance.md#create-hooks) (`refresh step N failed: ...` for a refresh step); the template's error is `build <n> failed: build step N failed: ...`. The `hooks.start` a refresh runs are hooks and are named so: `start hook N failed: ...`. Before, a step was named a hook: `build hook N failed: ...`.

A build is clean, whatever was asked for, when:

- `--clean` asks for it;
- the template is stale: its `image`, `cmd`, `user`, `smolvm.smolfile`, `stop_timeout` or `build` steps changed since the current build;
- there is no build yet, or the current one was adopted;
- there is no builder machine.

The journal says which applies. A failed refresh keeps the builder for the next build to retry on. A failed clean build deletes it. A build the daemon stopped in the middle, by a restart or an upgrade, runs again once as the kind of build it was.

### Hetzner builds

(Unreleased) A stopped Hetzner server is billed, so a `hetzner` template keeps no builder: each build creates one and deletes it, after success and after failure, and there is no flag to keep it. The template's journal keeps every step's output.

- **The builder's type** is the smallest of `arch` whose disk holds the build: at least `storage` GiB when the template sets it. `hetzner.builder` names another type, for a build that needs more cores or memory. The template's `cpus` and `memory` size its instances, not the builder. (Unreleased) A `builder` list is tried in its order, in the locations of `location`, and the builder is only ever a type of it: when none of its types is in stock where it may go, the build waits and tries again after 1 minute, then twice as long each time up to 30 minutes, as a vm does, journaling each wait with the types (``build 3: hetzner: cx23 or cx33 is available now in none of nbg1, hel1 (out of stock); try again later, add a location or list another `builder`; trying again in 1m``), and never falls back to a type of `server_type`. Cancelling the build ends the wait. A change of the `hetzner` block applies to the next build, the template's running build keeping the block it started with. The builder's disk becomes the snapshot's, and a server is made from a snapshot only on a disk at least as large, so a builder with a larger disk than a type of `server_type` rules that type out for the instances; the journal warns when the build gets such a builder (``hetzner: builder cx33 (80 GB) rules out cx23 (40 GB) for the instances: list a smaller builder first``).
- **A clean build** creates the builder from `image` and runs the `build` steps. **A refresh build** creates the builder from the current build's snapshot, installs runy, runs `hooks.start` and the `refresh` steps: the rule that a build without a builder is clean does not apply. A template without a build of this driver's own, or whose snapshot is gone, builds clean.
- **The pack.** After `stamp` runy removes the builder's ssh host keys, the daemon's key (from root's `authorized_keys` and, (Unreleased), from runy's own file of it, whose sshd drop-in stays) and cloud-init's record of the instance, so each server made from the snapshot starts as a new machine with its own host key. It shuts the builder down, asks for a snapshot labelled with the template, follows it until it is available, for up to 60 minutes, and deletes the builder. The pack file names the snapshot: `format: runy.hetzner.pack/1`, `image`, `arch`, `disk_gb`, `size_gb`, `server_type`, `created`. A file another driver wrote is an `Error` (`<path> is not a pack of a Hetzner server`).
- **Networks.** (Unreleased) A network made outside runy that the template names (`hetzner.network: build`) is joined by its instances, not by the builder, which is placed wherever its type is in stock: a build step cannot reach a service on that network.
- **Instances** are made from the snapshot, on a type of its architecture whose disk is at least the snapshot's: `hetzner: the build has a 80 GB disk; cax11 has 40 GB: give the vm at least storage: 80, or build on a smaller type`.
- **Pruning** a build, and removing the template, delete its snapshot through the API. A snapshot that cannot be deleted keeps its build, with a warning, for the next prune. `runy gc --apply` deletes the snapshots of this daemon whose pack files are gone.


### Builds that use the gateway

(Unreleased) A template with `daemon: true` and a `proxy` entry in `secrets` builds with its builder linked to the daemon inside, so a step can clone or download through the hub's gateway (`git clone http://forge.secret.localhost/org/repo.git`) with a value the machine never holds:

- once the runy binary is in place, before the `build` steps (or before `hooks.start` and the `refresh` steps), runy writes the hold file of the daemon inside (as for a vm's [hooks that use the hub](vm-instance.md#hooks-that-use-the-hub)), links to it and waits for the link to connect, for up to 180 seconds; a link that does not connect fails the build (``the build steps use the hub through the link to machine <m>, which did not connect within 180s (<state>)``).
- the builder is a machine of the hub while the steps run, held by the template, granted only those `proxy` entries; nothing in it is routed and no workspace is registered on its daemon. `runy -m runy-build-<...>` reaches its daemon meanwhile.
- after the steps the hold file is removed and the link closed, then `stamp` runs and the builder is packed.

A daemon the link starts runs with the template's `env`. Without `daemon: true` or without a `proxy` entry (or (Unreleased) an entry of `reach` with `build`) the builder is not linked.

### Reach in builds

(Unreleased) The builder gets an entry of the template's `reach` only when the entry has `build`: `build: true` grants it the entry's `methods`, `build: { methods: [...] }` grants it others. An entry without `build` gives the builder nothing, as a `resource` secret does not.

```yaml
reach:
  - port: ${ port.cache }
    alias: build-cache
    methods: [GET, HEAD]
    build: { methods: [GET, HEAD, PUT] }
```

A builder with such an entry is linked while its steps run, as for [Builds that use the gateway](#builds-that-use-the-gateway), so a step can call `http://build-cache.localhost`. Its requests are checked against its own grant under the builder's machine name, and its refusals are journaled in the template's journal.

## Status

```json
{
  "state": "built",
  "build": { "id": 3, "path": "/home/me/.cache/runy/.../builds/3.smolmachine", "size": 2147483648, "created": 1794441600000, "stamp": "9b1f4c0e", "clean": false },
  "builds": [
    { "id": 2, "size": 2097152000, "created": 1794355200000, "stamp": "77aa01c3", "clean": true, "current": false, "instances": ["_/vm.instance/task-1"] },
    { "id": 3, "size": 2147483648, "created": 1794441600000, "stamp": "9b1f4c0e", "clean": false, "current": true, "instances": [] }
  ],
  "stale": false,
  "builder": { "machine": "runy-build-sandbox", "state": "stopped" }
}
```

| field | meaning |
|---|---|
| `state` | the latest build's: `unbuilt`, `building`, `built` or `failed` |
| `build` | the current build, `null` before the first. It stays the current one while a later build runs or after it fails |
| `builds` | the builds whose packs are kept, with `current` and the ids of the `instances` created from each |
| `stale` | true when the template changed in a way that makes its next build clean |
| `builder` | the builder machine and its driver state while it exists, else `null` |
| `error` | appears when the latest build failed |

`created` is in unix milliseconds and `size` in bytes. `${ vm.template.<name> }` reads `status.build`, so `needs` waits for a first build. A vm made from the template waits on it by itself.

## Builds on disk

Builds are files in the template's folder under the daemon's cache, numbered per build. After every build runy deletes the builds that are neither the current one nor the source of an instance, so the disk holds the current build, the builds machines still depend on and nothing else. A build kept for an instance stays after the instance is gone until the next build. `runy gc` lists it and `runy gc --apply` prunes it through the template, as does the `prune` signal.

The `remove` signal removes one build: `runy signal vm.template/sandbox '{"remove":{"build":2}}'`. It is refused for the current build, for a build named by instances (the error lists them) and for the build running now.

## Adopting a pack

A pack made elsewhere becomes the template's next and current build with the `adopt` signal. The path is relative to the workspace root, and `stamp` is optional:

```sh
runy signal vm.template/sandbox '{"adopt":{"path":"packs/sandbox.smolmachine","stamp":"v1"}}'
```

No machine is involved. The next build after an adopted one is clean, since the builder does not hold the adopted disk.

## Instances

`runy vm run sandbox --name task-1` creates a vm from the current build, see [vm-instance.md](vm-instance.md#instances-of-a-template). Later builds never change an instance that exists.

## Lifecycle

Stopping the template, disabling its namespace or stopping the daemon cancels a running build and stops the builder, and keeps the builder and the builds. Removing the template's document deletes the builder and every build no instance was created from. The builds instances were created from stay, and the journal names the instances.

## Moving and renaming

(Unreleased) A template whose document gets another namespace or name keeps its builds when the document says which id it had, with the key [`was`](../resources.md#moving-and-renaming-a-resource).

- The builds keep their numbers and files, and the current one stays current. With `driver: hetzner` their snapshots are kept with them.
- The builder is deleted and not handed over, so the next build is clean. With `driver: hetzner`, which keeps no builder, a refresh starts from the current build's snapshot as usual. While the builder cannot be deleted, nothing is handed over and the new template is an `Error`.
- A build that is running is cancelled: ``build 8 cancelled: the template moved; run `runy build build/sandbox` ``.
- The vms made from the old id count as made from the new one, idle ones included. They hold no change for it, and the builds they came from are kept for them.
- A `template:` in an applied document that names the old id is rewritten, which covers the vms made for tickets. Until the handover such a vm is an `Error` for its unknown template and runs on, but a daemon that starts meanwhile does not start it. In files, change `template:` in the same commit.

## Signals

| signal | effect |
|---|---|
| `build` | starts a build. `{"build":{"clean":true}}` forces a clean one |
| `adopt` | `{"adopt":{"path":"...","stamp":"..."}}` |
| `remove` | `{"remove":{"build":N}}` |
| `prune` | the pruning a build ends with |

A template answers a signal it does not take with an error.

## Open questions

- Unspecified: the file format of a pack beyond the driver's own (`.smolmachine` for smolvm).
- Unspecified: the maximum number of builds kept for instances.
