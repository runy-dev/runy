# Command line

Scope: the grammar of the `runy` command: global options, the addressing flags, each command's form and exit codes where documented. Behaviour that belongs to a resource kind is in its spec and is not repeated here.

Status: Released in 0.7.0 for `ns` (as `up` and `down`), `signal`, `daemon` and `info folder`. Every other command and flag on this page is Unreleased (nightly), including `workspace ls|show|id`, `board`, `ticket` and `artifact`.

Documentation: [CLI reference](https://runy.dev/reference/cli/).

```
runy [OPTIONS] <COMMAND>
```

## Global options

| option | meaning |
|---|---|
| `--port <PORT>` | the daemon's API port, default `4122` |
| `-w`, `--workspace <NAME>` | the checkout by its name, instead of the one enclosing the current directory. (Unreleased) `board`, `ticket`, `file`, `artifact` and `workspace` also take the id of a workspace, the start of it, or its title |
| `-m`, `--machine <NAME>` | send the call to that machine's daemon, through a tunnel the daemon this command talks to opens on its link (or through the mesh peer that holds the machine). The current directory is not consulted. `-w` defaults to the machine's default workspace |
| `--host <LABEL>` | a mesh peer's host label. Alone, send the call to that peer's own daemon (`-w` defaults to its only workspace). With `-m`, to that peer's machine, which is needed when two computers of the mesh hold a machine of that name |
| `--json` | machine-readable output |
| `--verbose` | debug logging |
| `-n`, `--no-daemon` | run the daemon inside this process instead of connecting to one |
| `--daemonize <true\|false>` | whether a daemon this command starts detaches, default `true` |

`-w`, `-m` and `--host` apply to `ns`, `apply`, `delete`, `get`, `start`, `stop`, `signal`, `build`, `vm`, `agent`, `feed`, `task`, `load`, `unload`, `sources`, `ps`, `board`, `ticket`, `artifact`, `file` and `workspace`. `checkout ls`, `checkout rm` and `gc` take `-m` and `--host`, not `-w` (`gc` refuses it: `runy gc is daemon-wide: -w names no workspace for it`).

Every command connects to the daemon and starts one when none runs. A daemon of another build is upgraded in place first, see [daemon.md](daemon.md#in-place-upgrades). `runy check`, `runy schema`, `runy ssh-config`, `runy self` and `runy app` run in the CLI alone. `runy self finish`, which `use` and `upgrade` run, contacts a daemon but never starts one.

### Ids

A resource id is `<namespace>/<kind>/<name>`, or `<kind>/<name>` for the top level.

## `runy ns`

```sh
runy ns                     # list the workspace's namespaces
runy ns enable <NAMES>...   # enable. Names are required
runy ns disable <NAMES>...  # disable, which stops their resources
runy ns create <NAME>       # a namespace with no documents yet
runy ns delete <NAME>       # remove a namespace and its applied documents
```

`enable` and `disable` have no default: they need names, whatever the current directory. The list has each namespace's name, whether it is enabled, its resource count (`4 (2 applied, 1 idle)`, zero parts omitted), its file count and its diagnostics count, followed by the diagnostics themselves and the proxy's state when its bind failed. The top level shows as `_ (top level)`, enabled `always`. `ns enable _` fails with ``the top level is always enabled; `runy stop <kind>/<name>` keeps one of its resources idle``. `up` and `down` are hidden aliases of `enable` and `disable`. See [resources.md](resources.md#namespaces).

(Unreleased) In a machine whose hub enables namespaces (the `namespaces` of its vm, see [kinds/vm-instance.md](kinds/vm-instance.md#daemon)), the Enabled column says who enabled each: `yes` (by hand), `by the hub` or `by hand and by the hub`, in the guest and with `-m <vm>` from the hub. A namespace the hub enables that no source declares is listed with no resources. `ns disable` of a namespace that only the hub enables is refused, in the guest and with `-m`: ``namespace integrator is enabled by the hub (the `namespaces` of vm integrator on desk); take it out of that list`` (after a restart of the guest's daemon and before the hub registers again: ``the `namespaces` of its vm on the hub``). For one enabled by both it prints `namespace integrator: no longer enabled by hand; the hub keeps it enabled`.

## `runy load`, `runy unload` and `runy sources`

```sh
runy load [--ns <NAME>] <DIR>...
runy load --context <NAME>...
runy unload <DIR>...
runy unload --context <NAME>...
runy sources
```

`--ns` (long form only) is the default namespace of documents that carry no `namespace:` key. A relative path is taken against the current directory (with `-m`, as given). `load` prints the file count and, for a disabled namespace, the `runy ns enable` to run. `sources` prints PATH, NAMESPACE, FILES, RESOURCES, ORIGIN (`.runy.json` or `loaded`) and STATE (`watching`, `one-shot` or `missing: <why>`). The resources of a missing source keep running on their last documents, and the workspace reports `source <dir> is missing; its N resources keep running on their last documents`. See [resources.md](resources.md#sources).

(Unreleased) `--context` (repeatable, not with folders or `--ns`) loads or unloads a context of the workspace config, see [resources.md](resources.md#contexts). `load --context` prints `loaded context <name> (<n> folders)` (`already loaded context ...` when it was) and a line per folder with its namespace, file count and state. `unload --context` prints `unloaded context <name> (<n> resources)`. ORIGIN names every origin of a folder, joined with ` + `: `.runy.json`, `context <name>, ...` and `loaded`. Under the table, `sources` prints a line per loaded context: `context <name>: loaded by hand`, `by the hub` or `by hand and by the hub`, with `; the workspace config does not define it, so it loads nothing` for one the config lacks.

## `runy check`

```sh
runy check [<DIR>...] [--source <DIR>]... [--ns <NAME>] [--context <NAME>]... [--format text|json] [--strict]
```

Checks a workspace's config and resource files without a daemon. No daemon is contacted or started, no state or cache folder is created, and no smolvm, key or network is needed. Without `<DIR>` it checks the workspace enclosing the current directory. Each `<DIR>` is checked as its own workspace root. The sources are the ones the config declares. Sources added with `runy load` are kept by the daemon, so `runy check` does not know them: `--source` adds a folder (repeatable), and `--ns` is the default namespace of the documents of every `--source` folder without a `namespace:` key. (Unreleased) `--context` (repeatable) adds the folders of a context of the config. A name the config does not define is a usage error (exit 2). A reference to a resource that only a context left out declares is an error.

It reports what the daemon reports once it reads the files (parse errors, unknown kinds, duplicate ids, unknown keys, values of the wrong type, `kind: namespace`, a template instance or branch that cannot be expanded), every expression that does not parse, every reference to a resource, field, child or namespace that does not exist, and, for a spec that renders without any status, what the kind refuses before it starts (a port's range and domains, a file's mode, a secret's source and gateway name, a vm's driver, keys, egress and `secrets` entries). It does not report what depends on running state: a `needs` that is false, a resource waiting for a status, secret values, ports in use, whether a namespace is enabled. It has warnings of its own: `<kind>.<a>-<b>` in an expression where `<a>-<b>` is a resource and `<a>` is not, an unknown key of the config, and (Unreleased) an id in `was` that is still declared. It knows no state, so it says nothing else about a handover.

Each finding is one line, grouped by file, then a summary:

```
.runy/dev.yaml:14:5: error: unknown resource web/port/api [web/process/server]
.runy/dev.yaml:23:1: warning: document 2: web/process/x: `specs` is not a key of a document and is ignored (keys: kind, name, namespace, was, needs, autorun, children, spec)

checked 12 documents in 3 files: 1 error, 1 warning
```

`--format json` prints `{ findings: [{ file, line, column, severity, message, resource }], documents, files, errors, warnings }`.

| exit code | meaning |
|---|---|
| 0 | no errors |
| 1 | errors (and warnings under `--strict`) |
| 2 | a usage error or a folder that cannot be read |

## `runy schema`

```sh
runy schema [--kind <KIND>|config] [-o <FILE>]
```

Prints the JSON Schema (draft 2020-12) of a resource document, generated from the kinds this runy knows. `--kind <KIND>` prints the schema of a document of that kind only, `--kind config` the schema of the workspace config, and `-o` writes it to a file. It needs no daemon. Every value may also be a `${ ... }` expression.

## `runy start` and `runy stop`

```sh
runy start <ID>...    # run idle resources and what they need
runy stop <ID>...     # take resources out of the run set, keeping what they made
```

One line per id: `started`, `already running`, `stopped`, `already idle`, or `still running, needed by <ids>`. An unknown id or a disabled namespace is printed as the error, the other ids are still processed, and the exit code is 1. A child is refused, see [resources.md](resources.md#children). See [Autorun, idle resources and start/stop](resources.md#autorun-idle-resources-and-startstop).

## `runy ps`

```sh
runy ps
```

Every resource of the top level and of every enabled namespace: workspace, namespace, id, condition and a one-line status (`running healthy`, `stopped (exit 0)`, `3010 -> http://web.localhost`, a folder's path). (Unreleased) A vm that tickets name in their `vm` link has ` · for DSK-1, DSK-2` after its status, with the tickets that are not archived. (Unreleased) A vm that holds a change of an inherited layer shows it after its status: `running · held: env, contexts (until idle)`, or `held: credential (recreate)` for one that waits for `runy vm recreate`, see [kinds/vm-instance.md](kinds/vm-instance.md#held-changes). (Unreleased) A routing pipeline's summary has `4 of 6 vms, 1 queued, 1 retained`, the retained one first when it has been retained for more than a week (`1 retained for 9d`), and a vm it made is listed under it, indented, and shows ``made by pipeline tickets``. (Unreleased) A pipeline with a task feed shows it in its summary: `1 of 1 awake · feed 2 items, 3m ago`, `feed failing: exit status 1 (3 runs)`, `feed blocked: <why>`, and `· integrator: agent failed` when its vm's agent stopped, see [kinds/pipeline.md](kinds/pipeline.md#its-feed). (Unreleased) A `vm.pool` shows `4 of 4 awake, 4 of 4 vms, 1 idle`, and a pipeline with `pools` only `6 of 8 vms`, over all of them, see [kinds/vm-pool.md](kinds/vm-pool.md#status). Applied resources are marked. A child is listed right under its parent, indented two spaces per level, with its own name in place of the id. An idle resource shows `idle` in the condition column and, when it left something behind, that as its status: `stopped` for a vm whose machine is kept, `kept` for a worktree (`-` otherwise). The workspace of an idle worktree is labelled `<name> (suspended)`. (Unreleased) A resource without a document that stays for the one whose `was` names it says so after its status: `running · moves to build/process/cache once namespace build is enabled`, see [resources.md](resources.md#moving-and-renaming-a-resource).

With machines, `ps` asks each connected machine's daemon for its resources and lists them with `<machine>:<workspace>` in the workspace column, and a second table follows:

```
Machine  Kind    State      Version  Held by
sandbox  vm      connected  0.7.0    app/vm.instance/sandbox
build    box     connected  0.7.0    app/box/build
```

A machine that is not connected prints `<name>: <message>` on stderr. A connected one that does not answer within 5 seconds prints `<name>: no answer in 5s`. The command still succeeds. `runy ps -m <name>` shows only that machine, also one a mesh peer holds. `runy ps --host <label>` shows a mesh peer's daemon instead of yours, with the machines it holds. `-w <name>` keeps only the checkout of that name. (Unreleased) With an unknown name it fails with ``no checkout `<name>` on this daemon: `runy checkout ls` lists them``. A checkout whose folder or config is gone has the condition `missing`, and a line on standard error says what is gone.

## `runy apply`

```sh
runy apply -f <FILE|-> [-n <NAMESPACE>] [--enabled] [--dry-run]
```

| option | meaning |
|---|---|
| `-f`, `--filename <FILE\|->` | the file to apply, `-` for stdin. May repeat |
| `-n`, `--namespace <NAMESPACE>` | the namespace for documents without a `namespace:` key. Default: the top level (`-n _` is the same). A `namespace:` that contradicts it is an error |
| `--enabled` | enable the namespaces the batch touched. Prints `namespace <name>: enabled` for each one that changed. Without it nothing is enabled |
| `--dry-run` | validate and report the outcomes without storing or enabling anything |

Each id is printed as `<id> created`, `configured` or `unchanged`. See [resources.md](resources.md#applying-documents-through-the-api). (Unreleased) In a vm, an id its hub delivers is refused and nothing of the batch is applied: ``agent.instance/orchestrator is delivered by the hub (the `agent` of pipeline tickets on desk); change it there``.

(Unreleased) A document with `was` is refused: ``was is not supported in an applied document; declare the resource in a file``.

## `runy delete`

```sh
runy delete <ID>...
runy delete -f <FILE>
```

Removes applied documents, by id or by the ids in a file, and prints `<id> deleted`. An id declared by a resource file is an error naming the file. A child cannot be deleted on its own ("`port/sandbox.ssh` is a child of `vm.instance/sandbox`; delete or edit its parent"). Deleting the parent deletes its children. (Unreleased) In a vm, an id its hub delivers is refused with the message of `runy apply`, and nothing is deleted.

## `runy get`

```sh
runy get <ID> [-o yaml|json]
```

Prints the resource's source (a file path or `applied`), its condition, its one-line status and its document. An idle resource shows `idle` in place of the condition and, when it left something behind, `Status: stopped` or `Status: kept`. A document with `autorun: false` shows that line. A document with `children` prints them under `children`. A child prints flattened, with `parent: <kind>/<name>`. `-o yaml|json` prints the whole record as one object: the id, kind, source, document, `autorun`, `idle`, condition, rendered spec, status and `summary`. (Unreleased) A resource that took over from other ids on this daemon has them under `was`: `[{ "id": "_/port/cache", "at": "2026-12-22T10:41:07Z" }]`, also after the key is deleted from its document.

## `runy log`

Unreleased (nightly).

```sh
runy log <ID> [-q <QUERY>] [-f] [--format text|json]
```

Prints the resource's [journal](journals.md), oldest line first: `10:41:07  error  fatal: no route to the forge`, the time, the level and the text. The time has the day in front when it is not today. A text of several lines is indented below its first.

- `-q` prints only the lines that match, in the journal's [query language](journals.md#queries): `runy log vm.instance/sandbox -q 'hook: release'` is what the release hooks printed. A query that cannot be read is an error, and the exit code is 1.
- `-f` goes on with new lines until it is interrupted.
- `--format json` prints an object on each line: `at` (RFC 3339, in UTC), `level`, `text` and `fields`.
- An idle resource has its journal still. An id that does not exist is an error, and so is a resource that never ran (`<id> has no journal: it never ran`); the exit code is 1.

## `runy build`

```sh
runy build <TEMPLATE> [-n <NAMESPACE>] [--clean] [--wait]
```

Builds a template's pack, see [kinds/vm-template.md](kinds/vm-template.md#building). The template must be running: an idle template, or one in a disabled namespace, is an error that says which `runy start` or `runy ns enable` to run. `--wait` follows the build, prints its state as it changes and exits 1 when it fails. Without it the command returns once the build has started.

## `runy vm`

```sh
runy vm run <TEMPLATE> --name <NAME> [-e KEY=VALUE]... [--memory <MIB>] [--cpus <N>] [--branchable] [-n <NAMESPACE>] [--wait]
runy vm run [<TEMPLATE>] --ticket <TICKET> [--name <NAME>] [-e KEY=VALUE]... [--memory <MIB>] [--cpus <N>] [-n <NAMESPACE>] [--pipeline <NAME> | --no-pipeline] [--pool <NAME>] [--as <NAME>] [--wait]
runy vm branch <SOURCE> --name <NAME> [-e KEY=VALUE]... [--memory <MIB>] [--cpus <N>] [-n <NAMESPACE>] [--wait]
runy vm rm <NAME>... [-n <NAMESPACE>] [--purge] [--as <NAME>]
runy vm sleep <NAME> [-n <NAMESPACE>] [--stop]
runy vm wake <NAME> [-n <NAMESPACE>] [--force] [--no-wait]
runy vm keep <NAME> [-n <NAMESPACE>] [--for <DURATION> | --off]
runy vm recreate <NAME> [-n <NAMESPACE>] [--force]
runy vm rebuild <NAME> [-n <NAMESPACE>]
runy vm stock
```

- `run` applies a vm document whose spec names the template, see [kinds/vm-instance.md](kinds/vm-instance.md#instances-of-a-template). `TEMPLATE` is `<name>`, `<namespace>/<name>`, `vm.template/<name>` or `<namespace>/vm.template/<name>`. `--name` is required. `-e` is repeatable and is read by the vm's start hooks. `--memory` is in MiB. `--branchable` starts the vm as a branch source whatever the template says. `-n` is the vm's namespace (default the top level). `--wait` waits until the vm is ready, exits 1 when it fails, and exits 1 with a hint when the vm is idle.
- (Unreleased) `run --ticket` makes the vm for a ticket of the current workspace (`-w` names another) and links them, see [workspaces.md](workspaces.md#a-tickets-vm). The vm is named after the ticket's identifier in lower case unless `--name` is given. Its `env` gets `RUNY_TICKET` (the stable key), `RUNY_TICKET_ID` (the identifier) and `RUNY_TICKET_BRANCH` (the ticket's `branch` link, else the identifier in lower case), unless `-e` sets them. The daemon applies the document, then writes the ticket's `vm` link as `<vm>@<host>` and, when the ticket has no `branch` link, a `branch` link to `RUNY_TICKET_BRANCH`. It prints `<id> created for <ticket>` (or `unchanged`), `<ticket> linked: vm <vm>@<host>, branch <branch>`, and the `runy get` line or, with `--wait`, the vm's progress. A ticket that has a vm already is refused before anything is made, with ``<ticket> has the vm <link> already: `runy ticket link <ticket> --vm <vm>@<computer>` moves it to another, `--vm ''` clears it``. A vm of that name with another document is refused with ``there is a vm <id> already, with another document: `runy ticket link <ticket> --vm <link>` links the ticket to it, another name makes a new one``. If the vm was created and the link could not be written, the command exits 1 with ``the vm <link> was created and <ticket> is not linked to it: <why>. Run the same again, or `runy ticket link <ticket> --vm <link>` ``; running the same again finds the vm unchanged and writes the link. The console's New VM… on a ticket's page makes the same request.
- (Unreleased) `run --ticket` in a checkout that declares a [pipeline](kinds/pipeline.md) joins it: the vm's spec gets `pipeline: <name>` and the pipeline's `template` when the command gives none, so `TEMPLATE` may be left out. (Unreleased) The pipeline's `vm` keys are not copied into the document any more: the vm takes them from the pipeline at each render, under what the command sets, see [pipeline.md](kinds/pipeline.md#its-vm-settings). With several pipelines the command is refused until `--pipeline <name>` (or `<namespace>/<name>`) picks one; `--no-pipeline` joins none. (Unreleased) A pipeline that a `vm.instance` declared in a resource file names is that vm's home and is left out of the choice (see [pipeline.md](kinds/pipeline.md#new-vms-for-tickets)): with one pipeline left the command joins it, and with several it is refused naming only those. A checkout without a pipeline needs `TEMPLATE`: ``name the vm's template (`runy vm run <template> --ticket ...`): this checkout has no pipeline to take it from``. A pipeline the command names that the checkout does not have is refused with `there is no pipeline <name>: this checkout has <names>`. The output gains `<id> joined the pipeline <name>`. (Unreleased) In a pipeline with [`pools`](kinds/vm-pool.md) the vm is of the first pool that is open to the ticket, whether it has room or not, and of the first of the list when none is; `--pool <name>` (or `<namespace>/<name>`) names one, and a `TEMPLATE` that is not the pool's is refused with `vm.pool servers does not have the template sandbox`. The vm is made in the pool's namespace unless `-n` names another. The console's New VM… on a ticket's page picks the checkout's first pipeline (Unreleased: the first that is no declared vm's home) and its template by default, and offers None.
- `branch` applies a vm document whose spec names a running vm, see [kinds/vm-instance.md](kinds/vm-instance.md#branches). `SOURCE` is `<name>`, `<namespace>/<name>`, `vm.instance/<name>` or `<namespace>/vm.instance/<name>`. A source without `branchable: true` is refused at once. `--memory` and `--cpus` may only grow the source's.
- `rm` deletes vms by name, the same as `runy delete vm.instance/<name>`. The machine is deleted unless the vm is `persistent`. (Unreleased) A vm that serves a ticket that is not [closed](workspaces.md) is not deleted, and nothing is: the command exits 1 with ``<id> serves DSK-1 (Doing). Move the tickets or finish them first, or delete the vm anyway with --purge: their links to it are cleared``. `--purge` deletes it anyway. After a deletion the links of the tickets the vm served are cleared, recorded as the caller (`--as` as for `ticket`), and a line says so: `<id> served DSK-1 (Done), DSK-2 (Backlog, archived): their links are cleared`. `runy delete` behaves the same and takes `--purge` too.
- (Unreleased) `rm --purge` of a vm of a [routing](kinds/pipeline.md#retiring) pipeline whose group still has items deletes it all the same: its takes are released as `abandoned`, the tickets in a column the pipeline takes from are selected again, and the group gets a new vm when a slot is free. A ticket in another column waits until a person moves it there.
- (Unreleased) `sleep`, `wake` and `keep` act on a running vm's sleep, see [kinds/vm-instance.md](kinds/vm-instance.md#sleep). They work on any vm, with or without a pipeline. A vm that is idle is refused with `<id> is not running: `runy start <id>` starts it`.
  - `sleep` pauses the machine, or stops it with `--stop`, and prints ``<id> is asleep (pause): a page on its names, ssh, `runy -m` or `runy vm wake <name>` wakes it``; `<id> is asleep already` when it sleeps.
  - `wake` asks for the vm. With a running pipeline the wake is granted within its `awake` limit, and `--force` goes over it. The command follows the vm until it is awake (`<id>: awake`), printing on stderr why it waits when that changes (`<id>: waking`, `<id>: waits for a slot: ...`), and exits 1 with the reason when the wake fails. `--no-wait` returns once the wake is asked for. A vm that is awake prints `<id> is awake`; one that is `failed` is not awake: it prints `<id> failed: <reason>` and exits 1.
  - `keep` keeps the vm awake: its pipeline does not put it to sleep, and a sleeper is woken. Without `--for` until `--off`; `--for` takes `30s`, `30m`, `4h` or `1d`.
- (Unreleased) `recreate` sends the vm the `recreate` signal, which makes its machine again for a held change that waits for it, see [kinds/vm-instance.md](kinds/vm-instance.md#held-changes). It prints `<id>: made again`, or the refusal for a `persistent` vm. A machine still being set up is waited for, up to a minute, and a vm that is idle is refused with `<id> is not running: `runy start <id>` starts it`.
- (Unreleased) `recreate --force` makes the machine again whatever it is doing: the create or start hooks that still run are stopped instead of waited for, and a vm that is idle (stopped with `runy stop`, or `autorun: false`) is started as `runy start` starts it, then made again; it prints `<id>: started and made again`. The vm's journal says ``recreate (forced): stopping its start hooks, then deleting machine sandbox with its disk and making it again``. A `persistent` vm is refused all the same, an idle one before it is started: ``<id>: the machine is persistent and is not made again, not even by a forced recreate; delete it to have it recreated``.
- (Unreleased) `rebuild` sends the vm the `rebuild` signal, which gives a `hetzner` vm a new disk from its template's current build and keeps its server, see [kinds/vm-instance.md](kinds/vm-instance.md#the-hetzner-driver). It prints `<id>: being rebuilt`, or why it is refused; the vm is then as it was. A machine still being set up is waited for, up to a minute, and a vm that is idle is refused as for `recreate`.
- (Unreleased) `stock` lists the Hetzner server types that fit the `hetzner` vms, with their price and where they are in stock, see [kinds/vm-instance.md](kinds/vm-instance.md#the-hetzner-driver). It covers the vms of every checkout of the daemon, whatever `-w` says; `-m` and `--host` pick the daemon. Each vm first reads its types, their stock and prices again, unless it read them in the last 10 seconds, and one that cannot keeps what it had.
  - It prints one line for each type, the cheapest first: its cores, memory and disk, its price for an hour without VAT (`-` when it is not known), the locations it is in stock in or `out of stock`, and the vms it fits.

    ```
    TYPE   CORES  MEMORY  DISK    PER HOUR  IN STOCK    FITS
    cx33   4      8 GB    80 GB   €0.0136   nbg1, fsn1  vm.instance/sandbox
    cpx32  4      8 GB    160 GB  €0.0569   hel1        vm.instance/sandbox
    ```
  - After an empty line follows one line for each vm that has a better type in stock than the one it runs, `<vm>: <hint>`, the `cheaper` of its status.
  - Without a `hetzner` vm, or before one has read its types, it prints `no hetzner vm reports its server types yet` and exits 0. A daemon or machine that cannot be reached, and a `-w` the daemon does not know, exit 1 with the message.

## `runy agent`

Unreleased (nightly).

```sh
runy agent run <TEMPLATE> --name <NAME> [--task <TEXT>|-] [--worktree <BRANCH>] [-e KEY=VALUE]... [--label KEY=VALUE]... [-n <NAMESPACE>]
runy agent ls [--label KEY=VALUE]...
runy agent show <NAME>
runy agent log <NAME> [-f]
runy agent send <NAME> <TEXT>|-
runy agent interrupt <NAME>
runy agent rm <NAME>...
```

`NAME` is `<name>`, `<namespace>/<name>` or an id. A `TEXT` of `-` is read from stdin. All take `-w`, `-m` and `--host`.

- `run` applies an [agent.instance](kinds/agent-instance.md) document whose spec names the template. `TEMPLATE` is `<name>` in the agent's namespace or `<namespace>/<name>`. `--task` is the first message, taken as it is: a `${` in it is no expression. `--worktree` gives the agent a [worktree](kinds/worktree.md) of that branch as a child and as its folder. `-e` and `--label` are repeatable.
- `ls` lists the workspace's agents, stopped ones too, with state, turns, messages that wait, cost, labels and the last thing each said. `--label` shows only those that have all the given labels.
- `show` prints the status in lines.
- `log` prints the conversation, without the lines at the level `debug`. `-f` goes on with new lines.
- `send` returns once the message is stored.
- `interrupt` ends the running turn and exits 1 when none runs.
- `rm` deletes agents with their conversations, the same as `runy delete agent.instance/<name>`. A worktree made with `--worktree` is removed with its agent, as the [worktree](kinds/worktree.md) kind removes one. `runy stop agent.instance/<name>` keeps the conversation.

## `runy feed`

Unreleased (nightly).

```sh
runy feed [<PIPELINE>] [<ID>] [--json]
```

Prints the current items of a pipeline's [feed](kinds/pipeline.md#its-feed), its last good list.

- On the hub, `PIPELINE` is `<name>` or `<namespace>/<name>` and is required: `runy feed integrator/integrator`. Without it the command says to name one and the exit code is 64. A pipeline the checkout does not declare is an error (`there is no pipeline <name>`), and so is a task feed that has no good run yet and does not run.
- In a vm, `runy feed [<ID>]` takes no pipeline: it asks the hub over the vm's link for the feed of the vm's own pipeline. The hub answers only for the pipeline whose vm the link is; a vm in no pipeline is refused with the exit code 77, and a hub that cannot be reached is the exit code 69. A command with two arguments, or with `-m` or `--host`, names a pipeline of the daemon it addresses, as on the hub.
- One line per item, in the task's order: the id, the version when the item gives one (none when it is derived), and the title in quotes when it has one: `pr-5 3f9c2a1 "Make the icons the same size"`, `pr-8 "Fix the login redirect"`.
- With `ID` it prints that one item: its line, an empty line and its whole text as the task gave it, then an empty line and `Link: <url>` when it has one. An id the list does not have is an error, `the feed of pipeline <pipeline> has no item <id>`, and the exit code is 1.
- `--json` prints the items as the task printed them, one JSON line each, and with `ID` that item's line.
- (Unreleased) In a vm of a [routing](kinds/pipeline.md#routing) pipeline it prints that vm's items: for a task feed the items of its group, and for a board pipeline its tickets, one line each (`DSK-57 Ready "Make the icons the same size"`).
- For a pipeline fed by the board, without routing, it prints nothing on standard output and says on standard error where the items are, naming the vm when the pipeline has one (in a vm, that vm): ``pipeline tickets is fed by the board: `runy ticket ls --vm <vm>` lists its tickets``. The exit code is 0.

## `runy task`

```sh
runy task ls [--format text|json]
runy task run <NAME> [-p KEY=VALUE]... [--detach] [--hub]
runy task runs [<NAME>] [--format text|json]
runy task cancel <NAME> <RUN> [--hub]
```

`NAME` is `<name>`, `task/<name>` or `<namespace>/task/<name>`. `ls` lists each task with where it runs (`here`, or `hub` for a task the hub grants this machine), its state, parameters and description. `run` prints the run's id on stderr, waits for the end and exits with the program's code. Ctrl-C cancels the run. `--detach` returns once it started. `runs` lists recent runs, newest first. `cancel` ends a run by id. In a machine of a hub, the hub's tasks that the machine's vm grants run on the hub, with `--hub` or when the machine has no task of that name. All take `-w`, `-m` and `--host` (not with `--hub`).

| exit code of `runy task run` | meaning |
|---|---|
| the program's code | the program exited |
| 128+n | the program ended by signal n |
| 64 | a bad argument |
| 69 | the hub, link or daemon was lost. The run goes on |
| 75 | busy |
| 77 | refused by the hub |
| 124 | timed out |
| 130 | cancelled |

## `runy checkout`

```sh
runy checkout ls [--format text|json]
runy checkout rm <NAME> [--purge]
```

(Unreleased) The folders on this computer that the daemon knows, see [resources.md](resources.md#checkouts).

`ls` prints one line for each: its name, its folder and the id and title of its workspace, or `no workspace`. A git worktree ends in `(worktree of <checkout>)`, and one whose folder or config is missing in `[its folder <path> is gone]`. With `--format json` it prints `{ "checkouts": [ { "name", "cwd", "workspace": { "id", "title" } or null, "id_in_config", "worktree_of", "missing" } ] }`, where the last two are null when they do not apply.

`rm` takes one off the daemon, see [resources.md](resources.md#removing-a-checkout). `NAME` is required. A file that is no longer what runy wrote is left and printed as `warning: left <path>: <reason>`. Both take `-m` and `--host`, not `-w`.

## `runy workspace`

```sh
runy workspace create [--title <TITLE>] [--no-checkout] [--key <KEY>] [--as <NAME>] [--format text|json]
runy workspace ls [--format text|json]
runy workspace show [--document] [--format text|json]
runy workspace id [--write] [--format text|json]
runy workspace sync [on|off] [--format text|json]
runy workspace key [<KEY>] [--clear] [--as <NAME>] [--format text|json]
runy workspace files host [<COMPUTER>] [--clear] [--as <NAME>] [--format text|json]
runy workspace files migrate [--from <COMPUTER>] [--dry-run] [--as <NAME>] [--format text|json]
runy workspace trash [<WORKSPACE>] [--as <NAME>] [--format text|json]
runy workspace restore [<WORKSPACE>] [--as <NAME>] [--format text|json]
```

(Unreleased) A workspace has a shared id and a document, see [workspaces.md](workspaces.md).

- `create` makes a workspace for the checkout the current directory is in, see [workspaces.md](workspaces.md#workspace-id). It prints the id, and on standard error the title, the key and the config file that holds the id now. It is refused with exit 1 in a checkout that has a workspace, and in a vm. (Unreleased) `--no-checkout` makes a workspace with no folder, wherever it is run: it needs `--title` and takes no `-w`, and says on standard error how a checkout joins it.
- `ls` lists the workspaces the daemon knows: id, title, tickets by column kind and checkouts, then the state of each peer. A line looks like `ws_4k7m2q3xpabc  proj  (1 backlog)  [laptop: current]`. It ends in `[sync off]` when sync is off here. A removed workspace shows `removed <time> by <who>, dropped in <N> days`, and `(removed, dropped here)` once this daemon's copy is gone. The workspaces of other computers are listed with no checkouts.
- `show` lists a workspace's checkouts, the size of its document and the content that could not be read. `--document` prints the whole document as JSON. It adds a line `sync: on (laptop: current)`, `sync: on` (no peers) or `sync: off (the document stays on this daemon)`. A removed workspace has a `removed:` line. For a checkout whose document has not arrived it says `document: not on this daemon yet`.
- `id` prints the id of the workspace of the checkout the current directory is in, and exits 1 when it has none. `--write` writes it as the first key, `id`, of the checkout's config file, so other clones of the repository share it, and is refused when there is none. A root with no config file gets a `.runy.json`. When the config already has an id, `--write` changes nothing: it prints the id and says `already in <file>`. A config `id` that is not a workspace id is an error. The id in a config wins over the one the daemon holds for the checkout.
- `files host` prints the workspace's file host as `<label> (<state>)`, where the state is `this computer`, `online`, `offline` or `not paired`, see [workspaces.md](workspaces.md#the-file-host). `files host <COMPUTER>` sets it: `this`, or this computer's or a paired computer's host label, mesh name or mesh id. `--clear` unsets it. An unknown computer is refused, and so is a vm. It prints the file host, and on standard error `the file host was <label> (<state>) already` or `no file host was set` when nothing changed. With none set it prints a hint that the first upload sets it. With `--format json` it prints `{ "file_host", "changed" }`, where a file host is `{ "id", "label", "state", "set_at", "set_by" }` or null, and a workspace has `"file_host"`. `show` has a `file host:` line, `file host: none (the first upload sets it)` when none is set.
- `files migrate` moves the files other computers hold to the file host, see [workspaces.md](workspaces.md#moving-files-to-a-new-file-host). It is run on the file host: elsewhere it fails with `` `runy workspace files migrate` is run on the file host of the workspace <id>, <host>, and moves the files to it ``, followed by how to run it there (`runy --host <host> workspace files migrate`) or to make this computer the file host first. It is also refused with no file host, in a vm and from the console. `--from` takes a host label, a mesh name or an identity, and `--dry-run` changes nothing and exits 0. It prints one line for each file (`moved`, `would move`, `skipped` or `failed`, with the computer it came from and whether it was fetched, taken from the cached copy or already here) and a summary, or `nothing to move: ...` with exit 0. It exits 1 when some file was skipped or failed, and says on standard error `<N> file(s) did not move: runy workspace files migrate moves what is left when run again`. With `--format json` it prints `{ "workspace", "host": { "id", "label" }, "dry_run", "files": [ { "file", "from", "from_state", "source", "outcome", "reason"? } ], "summary": { "moved", "fetched", "from_cache", "already_here", "planned", "skipped", "failed", "bytes", "fetched_bytes", "here" } }`, where `source` is `store`, `cache` or `host` and `outcome` is `moved`, `planned`, `skipped` or `failed`.
- `key` prints the workspace's key, see [workspaces.md](workspaces.md#ticket-identifiers). `key <KEY>` sets it, in any case, stored in upper case, and `--clear` removes the stored one, going back to the key the title gives. It prints the key, and on standard error `the key was <KEY> already` when nothing changed, or `from the title: ...` when a printed key is derived. `show` has a `key:` line that says `(from the title)` for a derived key. With `--format json`, `key` prints `{ "key", "derived", "changed" }` and a workspace in `show` has `"key"` and `"key_derived"`.
- `sync` with no argument prints `on` or `off` for the workspace. `sync on` and `sync off` set it and print the new value. Setting the value it already has also prints `<id> was off already` (or `on`) on standard error. A checkout whose document is not on the daemon yet fails with `... has no document on this daemon yet`, and one without a workspace names `runy workspace create`. See [workspaces.md](workspaces.md#sync).
- `trash` and `restore` remove a workspace and take it back, see [workspaces.md](workspaces.md#removing-a-workspace). Without a name they act on the workspace of the checkout the current directory is in; `-w` works; a name together with `-w` is an error. `--as <NAME>` records the change as `agent:<NAME>@<host>` instead of `human:<user>@<host>`. `trash` prints `removed <id> (<title>)`, or `<id> was removed already`, and on standard error `removed <time> by <who>: it takes no writes, and every daemon drops its copy at <time> (in 30 days) unless `runy workspace restore <id>` takes it back`. `restore` prints `restored <id> (<title>)`, or `<id> is not removed`.

All take `-w`, `-m` and `--host`. With `--format json`: `ls` prints `{ "workspaces": [...] }`, `show` prints `{ "workspace", "version", "problems", "document"? }`, `create` prints `{ "id", "title", "key", "config" }`, where `config` is null with `--no-checkout`, `id` prints `{ "id", "config"?, "written" }` with an empty `id` when there is none, `sync` prints `{ "id", "sync", "changed" }` and `trash` and `restore` print `{ "workspace": <workspace>, "changed" }`. A workspace object in `ls` and `show` has `"sync"` (a boolean), `"removed_at"`, `"removed_by"`, `"drops_at"` (RFC 3339 or null), `"dropped"` (true once this daemon's copy is gone) and `"peers": [ { "name", "state" } ]`, the states being those of [workspaces.md](workspaces.md#peer-states).

## `runy board` and `runy ticket`

(Unreleased) The board of a workspace's document, see [workspaces.md](workspaces.md#the-board).

```sh
runy board [--format text|json]
runy ticket add <TITLE> [-d <TEXT>|-d -] [--no-mentions] [--column <COLUMN>] [--label <LABEL>]... [--priority <N>]
              [--parent <TICKET>] [--blocked-by <TICKET>]... [--pipeline <PIPELINE>]
              [--top|--bottom|--before <TICKET>|--after <TICKET>]
runy ticket ls [--column <COLUMN>|--kind <KIND>] [--label <LABEL>]... [--ready] [--mine] [--vm <VM>] [--pipeline <NAME>] [--waits <PIPELINE>] [--all]
runy ticket show <TICKET> [--raw]
runy ticket edit <TICKET> [--title <TITLE>] [-d <TEXT>|-d -] [--no-mentions] [--priority <N>] [--label [+|-]<LABEL>]...
               [--parent <TICKET>] [--blocked-by [+|-]<TICKET>]...
runy ticket mv <TICKET> <COLUMN>|next|back [--top|--bottom|--before <TICKET>|--after <TICKET>]
runy ticket mv <TICKET> next|back --from <STAGE>
runy ticket mv <TICKET> --stage <NAME>
runy ticket done <TICKET> [--comment <TEXT>] [--no-mentions]
runy ticket cancel <TICKET> [--comment <TEXT>] [--no-mentions]
runy ticket duplicate <TICKET> [--of <TICKET>] [--comment <TEXT>] [--no-mentions]
runy ticket claim <TICKET> [--steal] [--note <TEXT>]
runy ticket release <TICKET> [--outcome <TEXT>] [--claim <TOKEN>]
runy ticket next [--label <LABEL>]... [--claim] [--wait] [--note <TEXT>]
runy ticket work <TICKET>|--next [--label <LABEL>]... [--wait] [--done] [--note <TEXT>] -- <COMMAND>...
runy ticket comment <TICKET> <TEXT>|- [--no-mentions]
runy ticket ask <TICKET> <TEXT> [--choice <TEXT>]... [--several]   # (Unreleased) an agent asks a person
runy ticket now <TICKET> <TEXT>|--clear                 # (Unreleased) an agent says what it does now
runy ticket mine                                        # (Unreleased) the open tickets the caller works on
runy ticket link <TICKET> [--branch <BRANCH>] [--pr <URL>] [--worktree <NAME>] [--vm <VM>@<COMPUTER>|<NAME>] [--pipeline <NAME>[@<COMPUTER>]]
runy ticket archive <TICKET> [--restore]
runy ticket rm <TICKET>
```

Every command takes `--format text|json` (default `text`) and `-w`, `-m` and `--host`. `-w` names a workspace by its id, a unique prefix of the id, its title or a checkout's name; without it the workspace is the one of the checkout the current directory is in. A ticket is named by its stable key, by its identifier in any case (`dsk-12`), by the bare number (`12`), or by the start of a stable key that only one ticket has. A column is named by its id, its title or its kind (`backlog`, `ready`, `doing`, `review`, `done`, (Unreleased) `cancelled`: the first column of that kind). Every `ticket` command that writes takes `--as <NAME>`, which records the write as `agent:<NAME>@<host>` instead of `human:<user>@<host>`.

- `board` shows the columns with their tickets. Archived tickets and hidden columns are left out. (Unreleased) Of a column of kind `cancelled` it prints only the title and the count, and nothing when it is empty; `ticket ls --kind cancelled` lists the tickets.
- `ticket add` prints `<identifier> added to <column>` and puts it in the first `backlog` column, last, unless `--column` or a place is given. `-d -` reads the description from standard input. `--priority` is 0 to 3: 1 is the highest and 0 is none. `--label` and `--blocked-by` repeat. (Unreleased) In a checkout without a workspace it is refused, as every write is, with ``<checkout> has no workspace yet: run `runy workspace create` in it first``; no ticket makes a workspace. (Unreleased) `--pipeline` sets the ticket's `pipeline` link, with the names and the refusals of `ticket link --pipeline`; a refused name adds no ticket. When the daemon that has the board is too old to know the flag, the ticket is added without the link, and the command says so on standard error and exits with 1.
- `ticket ls` lists tickets in board order: identifier, column, priority, title, labels. `--column` takes a column's id, title or kind, and is exclusive with `--kind`. Several `--label` select the tickets that have all of them. `--all` includes archived tickets. (Unreleased) `--ready` lists only ready tickets and `--mine` only those the caller holds. A row ends with the holder or what the ticket waits for. (Unreleased) `--vm` lists only the tickets whose `vm` link names that vm: `<vm>@<computer>` exactly, or a bare name for the vm of that name on any computer. The row of a ticket with a vm ends with `vm <vm>`, as `ticket show` writes it.
- (Unreleased) `ticket ls --waits <PIPELINE>` lists the open tickets that are in a stage that waits for that pipeline. `PIPELINE` is `<name>` for one of the top level or `<namespace>/<name>`, of the computer that answers, or with `@<computer>` of another. It cannot be given with `--all`. A pipeline that no stage waits for gives an empty list, exit 0, and a line on stderr: `no stage waits for the pipeline ops/lending on desk: stages wait for ops/landing@desk`. When the answer does not say which tickets wait, because no pipeline has published stages or the stage of a ticket is not among them, nothing is printed on stdout, stderr says so, and the exit code is 1. An empty list with exit 0 therefore means that no ticket waits.
- `ticket show` prints a ticket's fields, description, comments and activity, and (Unreleased) its holder, a yielding claim, its blockers, whether it is ready and its attempts. (Unreleased) A mention in the text is shown as the target's current identifier, marked `(archived)`, or `(removed)` with the label it was written with when the ticket is gone. A `mentions:` line lists the tickets mentioned with their titles, and a `Mentioned in:` section lists the tickets whose description or comments mention this one, derived from the texts and stored nowhere. An `Artifacts:` section lists the artifacts attached, each with its version, state and number of open comments, and the open comments follow under a heading of their own. JSON has `"artifacts"`, as `runy artifact` prints one, each with its open `"comments"`. `--raw` prints the text as stored, mentions as links. With `--format json` the ticket also has `"mentions": [ { "key", "id", "title", "state": "live"|"archived"|"removed" } ]` and `"mentioned_in": [ { "ticket", "key", "title", "in": "description"|"comment", "comment"? } ]`; `runy board --format json` does not.
- `ticket edit` changes only what is given. `--label` and `--blocked-by` add with `x` or `+x` and remove with `-x`. An empty `--parent` clears the parent.
- `ticket mv` moves a ticket to a column, last unless a place is given. `.` as the column means the one the ticket is in, to reorder it. (Unreleased) `next` moves a ticket to the next stage of its pipeline, from the last one to the first column of kind `done`. `back` moves it to the stage its own sends back to. `--stage` names a stage, by name or title. A place cannot be given with these. A ticket whose pipeline has no stages is refused: `DSK-57 is in no pipeline with stages: name a column`.
- (Unreleased) `ticket mv --from` names a stage, by name or title. The ticket is moved only if it is in that stage when the move is written. Its exit codes:
  - 0: it was moved
  - 75: it is not in that stage, and was not moved: `DSK-57 is not in Ready to Merge: it is in Work`
  - 77: refused, and not moved: an approval is missing, or the caller may not move it
  - 69: the daemon was lost during the move. The ticket may have been moved, and the same command then answers 75
  - 1: any other error, such as a stage the pipeline does not have, or a daemon that is too old to know `--from`. It was not moved
- `ticket done` moves a ticket to the first `done` column and adds `--comment` as a comment. (Unreleased) It also releases the caller's claim as `done`, and refuses a ticket someone else holds with exit 77 and a message naming `ticket mv <ticket> done`.
- (Unreleased) `ticket cancel` moves a ticket to the first `cancelled` column and `ticket duplicate` to the column `duplicate`, with `--comment` and the caller's claim (released as `cancelled` or `duplicate`) as `ticket done` does, and with the same refusal of a ticket someone else holds. `--of` names the ticket it duplicates, and the line printed says so: `DSK-19 moved to Duplicate, a duplicate of DSK-12`. The ticket itself is refused, with nothing changed: ``the ticket DSK-19 cannot be a duplicate of itself``. `ticket show` has `duplicate of: DSK-12` on the duplicate and `duplicates: DSK-19` on the original.
- `ticket comment -` reads the comment from standard input.
- (Unreleased) `ticket mine` prints the open tickets the caller works on, which is what an agent in a new conversation starts from. In a vm these are the tickets that any principal of the vm holds, its pipeline's takes included, or whose `vm` link names it, of every workspace of its host; elsewhere the ones the caller holds (`--as` as for `ticket claim`). Each has its id, column and title, its links, the question it waits on, the caller's last comment and what others wrote since: the last 10 comments, each cut at 1000 characters. Without a ticket it prints `you have no open ticket` and exits 0. A host whose runy is older is an error: `the host's runy is too old to say which tickets are this vm's: upgrade runy on the host`. With `--format json`: `{ "tickets": [ { "id", "key", "workspace": { "id", "title" }, "title", "column", "kind", "links", "holder", "question", "last_comment", "comments_since" } ] }`, with every comment whole.
- (Unreleased) In a vm `ticket done`, `cancel` and `duplicate` close a ticket that the vm's pipeline holds for it; before, they were refused.
- (Unreleased) `ticket ask` is described in [0019](../proposals/0019-ask-a-person.md) and `ticket now` in [0020](../proposals/0020-live-activity.md).
- (Unreleased) Mentions: `ticket add -d`, `edit -d`, `comment` and the `--comment` of `done`, `cancel` and `duplicate` turn `@DSK-12` (this workspace's key, in any case, after a space or punctuation) and `runy://ticket/DSK-12` into the link `[DSK-12](runy://ticket/<key>)`, see [References](workspaces.md#references). `runy://ticket/12` and the start of a stable key are completed too. Code spans and fenced code are left as they are, and an identifier no ticket has refuses the command before anything is written, naming it. `--no-mentions` keeps the text literal. `@12` and an identifier of another key stay text. From a vm the same rules apply, against the host's board.
- `ticket link` sets what a ticket's work lives in. An empty value clears that link. (Unreleased) `--vm` takes `<vm>@<computer>`, or the name of a vm this computer runs, which it completes with this computer's host label, see [workspaces.md](workspaces.md#a-tickets-vm).
- (Unreleased) `ticket link --pipeline <name>` sets the ticket's `pipeline` link, which names the routing pipeline that selects it (a bare name is completed with this computer's host label, `--pipeline ''` clears it), and `ticket ls --pipeline <name>` lists the tickets that name it or that a vm of it holds. `ticket show` has a line `pipeline: tickets@desk, held by its vm dsk-57`, and on the hub that runs the pipeline ``queued for pipeline tickets on desk: max_vms (6 of 6)`` (with `pools` a reason for each pool that is open to the ticket, `servers: no cx33 in stock; cloud/sandboxes: max_vms (4 of 4)`) or ``selected by the pipelines tickets and review on desk: name one with `runy ticket link DSK-57 --pipeline <name>` ``, see [workspaces.md](workspaces.md#a-tickets-pipeline).
- (Unreleased) `ticket show` has a `vm:` line for a ticket with a vm: `dsk-57 on desk, running, ready` for a vm of this computer (with `: <reason>` when there is one), `dsk-57 on desk, gone` for one it does not have, `dsk-57 on laptop` for another computer's, and `dsk-57, computer unknown` for a bare name.
- (Unreleased) `ticket show` has a line for the stage: `stage: Work (work of work, approval, merge) since 2027-01-15T12:00:00Z, sent back from Human Review`. `ticket ls` has the stage's title in parentheses after the ticket's title. With `--format json` a ticket has `stage`: `{ name, title, at, by, from }`, or `null`. The line of the stage ends with the round where the stage counts them: `stage: Agentic Review (agent-review of work, agent-review, approval) since 2027-01-15T12:00:00Z, round 2 of 2`. With `--format json` the ticket's `stage` has `round`: `{ round, of }`, or `null`. The line of the stage names the pipeline it waits for: `stage: Ready to Merge (merge of work, approval, merge) since 2027-01-15T12:00:00Z, waits for ops/landing`. With `--format json` the ticket's `stage` has `waits`: `<name>` for a pipeline of the top level, `<namespace>/<name>` for another, or `null`.
- `ticket archive` takes a ticket off the board and keeps it. `--restore` puts it back.
- `ticket rm` deletes a ticket for good. Normally its number is not used again.

With `--format json`, `board` prints `{ "workspace": { "id", "title" }, "columns": [ { "id", "title", "kind", "wip"?, "hidden", "tickets": [...] } ], "problems": [ { "ticket"?, "message" } ] }`. `ticket ls` prints `{ "tickets": [...] }`, `ticket rm` prints `{ "removed": "<id>" }`, and every other `ticket` command prints `{ "ticket": <ticket> }`. A ticket is `{ "id" (the identifier), "key" (the stable key), "number", "title", "body", "column", "kind", "priority", "labels", "parent"?, "blocked_by", "links", "created": { "at", "by" }, "archived"?: { "at", "by" }, "comments": [ { "id", "at", "by", "text" } ], "activity": [ { "at", "by", "type", "detail" } ] }`, with times in RFC 3339. (Unreleased) A ticket has `"duplicate_of"` (null when it duplicates none), and `ticket show` adds `"duplicates": [...]`. `parent`, `duplicate_of`, `duplicates`, `blocked_by` and `open_blockers` hold identifiers. The board's JSON has the workspace's `key` next to its id and title. A ticket's `holder`, `claims` and `attempts` are those of [Claims](#claims). (Unreleased) `ticket show` and `ticket ls` give a ticket with a `vm` link `"vm": { "name", "computer" (null for a bare name), "here", "state"?, "ready"?, "reason"? }`, the state fields only for a vm of this computer, `"state": "gone"` when it has none.

### Claims

(Unreleased) See [workspaces.md](workspaces.md#claims). `--as <NAME>` makes the caller the agent `agent:<NAME>@<host>`. (Unreleased) `--as runy` is refused: ``the name `runy` is runy's own: choose another for --as``.

- `ticket claim` claims a ticket and prints `<id> claimed (claim <token>)`. Claiming what the caller already holds writes nothing. A ticket held by someone else exits 75 with a message naming `--steal`. `--steal` takes it over, and ends the other claims as `stolen`. `--note` adds a one-line note.
- `ticket release` releases the caller's claims on a ticket and prints `<id> released`. It never releases another principal's claim. With no claim of the caller's it exits 77. `--outcome` gives the attempt's outcome (default `released`). `--claim` releases only the claim with that token.
- `ticket next` prints the ready ticket to take first: priority 1, 2, 3, then none, then column order, position and id. Every `--label` must match. With nothing ready it prints `no ticket is ready` and exits 75, and `--wait` waits for one instead. `--claim` claims it in the same commit that picks it.
- `ticket work <TICKET>|--next -- <COMMAND>...` claims the ticket, or with `--next` the next ready one (`--label` and `--wait` as for `next`), and runs the command with `RUNY_WORKSPACE` (the workspace id), `RUNY_TICKET` (the ticket's stable key), `RUNY_TICKET_ID` (its identifier) and `RUNY_CLAIM` (the claim's token) in its environment.
  - On exit 0 it moves the ticket to the first `review` column, or the first `done` column with `--done` or when there is no `review` column, and releases the claim as `finished`. (Unreleased) A ticket that was cancelled meanwhile stays where it is.
  - On any other exit it comments with the command and its exit code or signal, releases the claim as `failed` and exits with that code. A command that does not start exits 127.
  - If the claim stops holding the ticket, the command gets SIGTERM, and SIGKILL after 10 seconds, and `ticket work` exits 77.
  - If the board cannot be read for 30 seconds the command is stopped, the claim is kept and the exit code is 69.
  - SIGINT and SIGTERM sent to `ticket work` are passed on to the command.

Exit codes of `claim`, `release`, `next`, `work`, `done`, `cancel` and `duplicate`: 69 the daemon or host was lost, 75 the ticket is held by someone else or nothing is ready, 77 refused or the claim was lost. Older commands exit 1.

With `--format json`, a ticket has `"ready"`, `"open_blockers"`, `"holder"?`, `"yielding"` and `"claims": [ { "token", "by", "custodian", "at", "state", "supersedes", "note"? } ]`, where `state` is `holder`, `yielding` or `superseded`, and `"attempts": [ { "token", "by", "custodian", "started", "ended"?, "outcome"? } ]`. `claim` and `next --claim` print `{ "ticket", "claim": "<token>" }`, and `release` and `next` print `{ "ticket" }`.

### In a vm

(Unreleased) Inside a vm run with `daemon: true`, `runy board`, `runy search`, `runy ticket ls|show|add|edit|mv|done|cancel|duplicate|comment|link|claim|release|next|work` and `runy workspace ls|show|id` act on the host's documents, see [workspaces.md](workspaces.md#from-a-vm). `-w` names any workspace the host holds. `runy workspace create`, `trash`, `restore`, `sync` and `id --write` are refused in a vm with exit 1 and `` `runy workspace trash` is run on the host: this vm works on the host's workspaces through its link``. The host refuses a vm deleting or archiving a ticket, restoring an archived one, changing a workspace's title, and making a workspace or starting its document, with exit 1 and nothing changed. A vm may edit, move, link or finish only a ticket it holds and cannot steal a claim. A vm without a link, or with a host that does not serve documents, is told so and is not given a board of its own.

## `runy artifact`

(Unreleased) Named things with versions that people read and judge, see [workspaces.md](workspaces.md#artifacts).

```sh
runy artifact add <PATH> [--ticket <TICKET>] [--name <NAME>|--artifact <ARTIFACT>] [--note <TEXT>] [--keep-approval <WHY>] [--as <NAME>]
runy artifact add --diff <BASE>..<HEAD> [--omit <PATTERN>]... [--without-submodules] [--ticket <TICKET>] [--name <NAME>|--artifact <ARTIFACT>] [--note <TEXT>] [--keep-approval <WHY>] [--as <NAME>]
runy artifact add --stack <BASE>..<HEAD> [--omit <PATTERN>]... [--without-submodules] [--ticket <TICKET>] [--name <NAME>|--artifact <ARTIFACT>] [--note <TEXT>] [--keep-approval <WHY>] [--as <NAME>]
runy artifact diff <BASE>..<HEAD> [--stack] [--omit <PATTERN>]... [--without-submodules]
runy artifact ls [--ticket <TICKET>|--unattached] [--review] [--all]
runy artifact show <ARTIFACT> [--ticket <TICKET>]
runy artifact get <ARTIFACT> [--ticket <TICKET>] [--version <N>|--approved] [-o <PATH>|-o -]
runy artifact comments <ARTIFACT> [--ticket <TICKET>] [--open] [--version <N>]
runy artifact comment <ARTIFACT> <TEXT>|- [--quote <TEXT>] [--ticket <TICKET>] [--version <N>] [--as <NAME>]
runy artifact wait <ARTIFACT> [--ticket <TICKET>] [--timeout <DURATION>]
runy artifact review <ARTIFACT> --approve|--request-changes [--comment <TEXT>] [--version <N>] [--ticket <TICKET>] [--as <NAME>]
runy artifact attach <ARTIFACT> <TICKET> [--ticket <TICKET>] [--as <NAME>]
runy artifact detach <ARTIFACT> <TICKET> [--as <NAME>]
runy artifact rm <ARTIFACT> [--restore] [--ticket <TICKET>] [--as <NAME>]
```

All take `-w`, `-m` and `--host` as `runy ticket` does, and all but `get` take `--format text|json`. An artifact is named by its id, the start of an id that only one artifact has, or its name among those attached to a ticket. The ticket is the one given with `--ticket`, or the one in `RUNY_TICKET`, which `runy ticket work` sets. A version is named by its number (`1` or `v1`) or its id.

- `add` adds the file as a new artifact, or as the next version of the artifact of that name on the ticket, or of `--artifact`. `--name` is the name to use in place of the file's. Without a ticket the artifact is attached to none. It prints `DSK-12 plan.md v1 (<id>) review requested`, and on standard error every other ticket that has the artifact attached and who holds it: `also attached to DSK-14 Clean up, held by agent:codex@desk`.
- (Unreleased) `add --diff` adds the changes of `HEAD` since it left `BASE`, as `change.diff` unless named. It runs git in the current repository with a fixed output, whatever git is configured to: 10 lines of context, renames found, binary files by name only. The content of files marked `linguist-generated` in the head's `.gitattributes`, or matching `--omit`, is replaced by the line `Content left out (generated): 12 lines added, 3 removed`, with `(--omit)` for the latter. An empty diff, an unknown commit, a folder outside a repository and a diff over the file limit are refused.
- (Unreleased) Of a submodule that moves, the diff has git's part with the two commits, and after it the files that differ between them, named from the top of the repository. The submodule's own `.gitattributes` count, and `--omit` matches the whole path. A new submodule's files are all added, a removed one's are not listed, and a submodule in a submodule is shown the same way. A line that begins with `Submodule <path>: ` says when the new commit does not contain the old one, when the files are the same in both, when the submodule is removed, and when its content is not in the diff. Both commits have to be in the submodule's repository on this computer: nothing is fetched, and without them the command is refused, unless `--without-submodules` accepts a diff that says what it lacks.
- (Unreleased) `add --stack` adds a [stack](workspaces.md#stacks), a diff with a layer for each commit of the range; a single commit is added as `--diff` adds it. It exits 65, and adds nothing, for a merge, an empty commit, two commits of one title, more than 20 commits, and a runy that knows no stacks. `get`, `comments`, `comment` and `review` take `--layer <NUMBER|TITLE>`. `diff --stack` prints the layers, each with its title, commits and sha256, as JSON.
- (Unreleased) `diff` prints the text `add --diff` makes of the same commits and patterns, byte for byte, and adds nothing. It asks no daemon. The sha256 of `diff <base>..<head>` with a version's recorded commits is that version's `sha256`, unless `--omit` was used or the text was not made by `add --diff`.
- (Unreleased) `add --keep-approval` keeps the approval of the version before, see [workspaces.md](workspaces.md#the-review).
- `ls` lists the workspace's artifacts: id, name, latest version, state, open comments and tickets. `--review` selects those waiting for a verdict. `--all` includes removed ones.
- `show` prints the state, the tickets, the number of open comments, the versions, each with its author, time, size, note and whether it is a text or a file, and the open comments as `comments` prints them.
- `get` writes the latest version, `--version`, or with `--approved` the latest version whose last verdict was an approval, to the artifact's name in the current folder, to `-o <PATH>`, or to standard output with `-o -`.
- `comments` prints the state and the comments. `--open` selects those on the latest version, `--version` those on one version. A comment on a [passage](workspaces.md#comments-on-a-passage) is printed with its lines in the version's source and its quote, before its text:

  ```
  m-4f2k9a  plan.md v1:40-44  human:sam@desk at 2026-12-13T10:19:12Z
    > Delete the old files nightly
    > with a job of its own.
    Use the existing sweep.
  ```

  A control character in a quote or a text is printed as `U+FFFD`.
- `comment` comments on the latest version, or on `--version`. `--quote` names the passage it is about, as it is written in the version, with any whitespace for any other. It is refused when it is not in the version exactly once (`plan.md v1: the quote is not in it: quote it as it is written`, `plan.md v1: the quote is in it 2 times, on lines 6, 7: quote more of it`), for a version that is not a text, and for one over 4 MiB.
- `wait` returns when the latest version has a verdict, at once when it has one, and prints what `comments --open` prints, the verdict first. It exits 0 for either verdict. With `--timeout` (`30s`, `9m`, `1h`) it exits 75 when that time passed without one. It goes on over an upgrade of the daemon, and exits 69 when the board cannot be read for 30 seconds. An artifact that is removed ends it with exit 1.
- `review` gives the verdict on the latest version, with `--comment` as a comment in the same write (`-` reads it from standard input). With `--version` it is refused when there is a later version.
- `attach`, `detach` and `rm` say what they did. `rm` says which tickets the artifact was on, and `--restore` brings it back.

With `--format json`, `ls` prints `{ "artifacts": [ <artifact> ] }`, `comments`, `show` and `wait` print `{ "ticket"?, "artifact": <artifact>, "comments": [ <comment> ] }` (`show` and `wait` the open ones), and the others print `{ "ticket"?, "artifact": <artifact> }`. An artifact is `{ "id", "name", "state": "requested"|"approved"|"changes"|"none", "version" (the latest number), "review"?: { "state", "version"?, "at", "by" }, "open_comments", "approval"?: { "version", "version_id", "at", "by", "kept" } (while the state is `approved`), "tickets": [ { "id", "key", "title", "column", "kind", "held_by"? } ], "versions": [ { "number", "id", "kind": "text"|"file"|"newer", "file"?, "sha256", "size", "at", "by", "note"?, "diff"?: { "base", "head", "base_ref"?, "head_ref"? }, "keeps_approval"?: { "version", "version_id", "why" } } ], "created": { "at", "by" }, "removed"?: { "at", "by" } }`. A comment is `{ "id", "at", "by", "text", "open", "on"?: { "version"?, "version_id"?, "lines"?: [<first>, <last>], "quote"?: { "exact", "prefix", "suffix" } } }`.

Refusals exit 1, those of `wait` 77. Inside a vm run with `daemon: true` every command acts on the host's artifacts, see [workspaces.md](workspaces.md#from-a-vm).

## `runy search`

(Unreleased) Finds words in a workspace's tickets, comments and artifacts, see [workspaces.md](workspaces.md#search).

```
runy search <WORD>... [--open] [--label <LABEL>]... [--in tickets|comments|artifacts]... [--limit <N>] [--format text|json]
```

- A line `<id>  <column>  <title>` for each ticket, the best first, and under it where it was found: the text around it, `comment by <who>: ` before that of a comment, and `<name> v<N>: ` before that of an artifact. `and <N> more artifacts` stands for those left out after three. An artifact on no ticket has the line `<name> v<N>  on no ticket`. What was found is bold on a terminal.
- `--open` prints only what is on an open ticket. `--label` only what is on a ticket with that label, repeated with all of them. `--in` only what was found in tickets (title, description, labels), comments (on tickets and on artifacts) or artifacts (name, content), repeated in any of them.
- `--limit` is 1 to 100, by default 20. With more results stderr says `20 of 34 results: --limit`.
- It takes `-w`, `-m` and `--host` as `runy ticket` does. In a vm of a host it searches the host's board.
- It waits up to 5 seconds for the contents of artifacts that were not read yet. stderr then says `the content of 2 artifacts is still being read: search again for more`, or `the content of 2 artifacts could not be read and was not searched` when the computer that has them does not answer.
- Exit code 0, also when nothing is found, with `nothing found` on stderr. Exit code 1 for a search without a letter or a digit (`a search needs a word: a letter or a digit`), for one over 500 bytes, and for a daemon or a host of an older version, which does not search.
- JSON: `{ "hits": [ { "ticket": { "id", "key", "title", "column", "kind", "archived" } or null, "matches": [ { "in": "ticket"|"comment"|"artifact"|"artifact_comment", "artifact"?: { "id", "name", "version" }, "comment"?: { "id", "at", "by" }, "text" } ], "more_artifacts" } ], "total", "reading", "unread" }`. `total` is without the limit. `reading` and `unread` are the numbers of artifacts whose content is still being read and could not be read.

## `runy file`

(Unreleased) A workspace's files, see [workspaces.md](workspaces.md#files).

```sh
runy file add <PATH>... [--name <NAME>] [--ticket <TICKET> [--comment]] [--as <NAME>] [--format text|json]
runy file get <FILE> [-o <PATH>|-o -]
runy file ls [--all] [--format text|json]
runy file rm <FILE>... [--as <NAME>] [--format text|json]
```

All take `-w`, `-m` and `--host` as `runy ticket` does. A file is named by its id, the start of an id that only one file has, or its reference (`runy://file/<id>`, or the older `runy-file:<id>`).

- `add` stores each file and adds its record in one write (on a computer that is not the file host, the file is sent to the file host first, and the record is written once it has kept it), and prints `<id>  <reference>` for each, the reference as `![name](runy://file/<id>)` for an image and `[name](runy://file/<id>)` otherwise. When no file host is set, it sets this computer and says `this computer is now the workspace's file host` on standard error. `--name` names the file and takes one path only. `--ticket` appends the reference to the ticket's description in the same write, or posts it as a comment with `--comment`, and says which on standard error.
- `get` fetches a file held by another computer once and keeps a cached copy. It writes the file to its name in the current folder, or to `-o <PATH>`, or to standard output with `-o -`, and prints `<id> written to <path>`. A deleted file fails with `the file <id> was deleted by <who>`.
- `ls` lists the workspace's files, one per line: id, size, type, name, who added it and when. A file held by another computer ends with `on <label>`, or `on <start of its id> (not paired)` for a computer this one is not paired with. `--all` includes deleted files, marked `(deleted)`. On the file host, a live file no ticket refers to is marked `(unreferred, deleted after <time>)`, and JSON has `"deletes_at"`. A file of an artifact's version is referred to by the artifact. Other computers show nothing, because the clock lives on the file host.
- `rm` marks files deleted and prints `<id> deleted`, or `<id> was deleted already`. Whatever refers to a file keeps its reference. The bytes are removed 24 hours later unless another live record names them.

With `--format json`, each prints `{ "workspace", "files": [ <file> ] }`, and `add` also has `"ticket"` when one was given and `"host_set"`. A file is `{ "id", "name", "sha256", "size", "type", "host", "host_label", "by", "at", "deleted"?: { "at", "by" }, "reference" }`, with times in RFC 3339.

The limits are those of [workspaces.md](workspaces.md#limits). When the file host is offline, not paired or on an older runy, `add` fails with an error that names it, and nothing is queued or recorded; `get` still works for files this computer has fetched. The file host's own refusals (over the limit, a full workspace or disk) are reported in its words. A transfer fails after 60 seconds without a byte moving, see [workspaces.md](workspaces.md#between-computers). Inside a vm run with `daemon: true`, `add`, `get` and `ls` act on the host's files and `rm` is refused, see [workspaces.md](workspaces.md#files-from-a-vm): a vm adds files of at most 25 MiB and 500 MiB a day, and `add --ticket` without `--comment` works only on a ticket the vm holds.

## `runy gc`

```sh
runy gc [--apply] [--format text|json]
```

Reports what the daemon made and nothing uses any more, with its size and why, and removes it with `--apply`. Without `--apply` nothing is removed. The classes:

- template builds that the template's own pruning would remove now: not the current build, not being built, and not the build any instance was created from;
- machines that carry runy's labels and that no resource holds;
- folders in the cache of workspaces the daemon does not know;
- guest runy binaries of other versions than the daemon's;
- the vm driver's cache of unpacked packs, shown as the driver prints it;
- (Unreleased) stored files, `Files`, on the file host: what is due for deletion now (see [workspaces.md](workspaces.md#deleting-files)), the stored files of workspaces the daemon does not hold, and a list of what is deleted later with its date and reason. `--apply` deletes what is due, never before a grace has passed, and those stored files;
- (Unreleased) cached copies of files, `Cached files`: those of a workspace this computer no longer holds, and those that no live record of another computer's file names.

(Unreleased) While a handover (`was`) in a checkout is not finished, its builds and machines are left out and the driver's pack cache is not pruned. A machine of an id that a `was` names is held, and so is one that was handed over, by the new id, whatever its label says.

Each class is a table of name, size and reason, or `nothing to reclaim`. Then come the totals per class, the size of the cache, the builds each template keeps and the machines resources hold. Sizes are in binary units with one decimal, and `--format json` prints the same data with sizes in bytes.

`--apply` collects again and removes only what still qualifies. A machine is stopped if it runs and deleted, branches before the machine they were branched from. A machine that is the source of a machine that stays is kept and says so. A template's builds are pruned through the template when it runs. Folders are deleted. The driver's pack cache is pruned last, keeping what machines use. It prints what was removed and what was left and why, and exits 1 when something it reported was left. It is refused while the daemon upgrades itself. A machine without runy's labels, the state folder, a workspace's own folder and anything outside the cache and the driver's store are never touched. `runy gc` assumes this daemon is the only runy using the vm driver's machines.

## `runy signal`

```sh
runy signal <ID> <SIGNAL>
runy signal workspace restart
```

Sends a signal to a resource. The signal is a word, or a JSON object for a signal with arguments:

```sh
runy signal vm.template/sandbox '{"build":{"clean":true}}'
runy signal vm.template/sandbox '{"remove":{"build":2}}'
```

The signals each kind takes are in [resources.md](resources.md#signals) and in the kind specs.

## `runy self`

```sh
runy self upgrade [stable|nightly] [--daemon]
runy self upgrade (--host <label> | --all) [--check]
runy self use <stable|nightly> [--daemon]
runy self status [--format text|json]
runy self remove <stable|nightly>
```

See [releases.md](releases.md). `runy app install|status|remove` (Unreleased) is for [the Mac app](releases.md#the-mac-app). `runy self upgrade --host <label>` and `--all` address mesh peers (Unreleased, see [mesh.md](mesh.md#upgrading-a-peer)).

## `runy secret`

```sh
runy secret key
runy secret set <NAME> [-n <NAMESPACE>] [--file <YAML>] [--source <FOLDER>]
runy secret get <NAME> [-n <NAMESPACE>] [--file <YAML>]
runy secret rekey [--source <FOLDER>]...
runy secret ls
```

Works on the secrets of the workspace enclosing the current folder. Values are encrypted and decrypted by the CLI itself, with this machine's key and the workspace's `recipients`. No daemon call returns a value. Behaviour is in [secrets.md](secrets.md#encryption-and-recipients). `set` takes `-n` for the secret's namespace (default the top level), `--source <folder>` to choose the folder, and `--file <YAML>` to name the file, which asks the daemon nothing. `ls` lists the secrets declared in the workspace's sources in the columns SECRET, FILE, FROM and STATE.

## `runy connect`

```sh
runy connect <host> <port>
```

Tunnels stdin and stdout to a proxy route, for ssh's `ProxyCommand`. It asks the daemon where the proxy listens, sends `CONNECT <host>:<port>` and, on a `200`, copies stdin to the connection and the connection to stdout until either side ends, then exits 0. The port is ignored by the proxy: the host decides the route. When the proxy is not bound it exits 1 with `proxy: not listening on <addr>: <error>`. Any other answer exits 1 with `runy connect: <host>: <status text>` and the first text line of the proxy's page on stderr.

## `runy ssh-config`

```sh
runy ssh-config [--install [--ssh-config <FILE>] | --path]
```

The daemon keeps an ssh config file, `ssh/config` in its state folder, and rewrites it when its machines or its base domain change. It has a `Host <machine>.runy` entry per vm with `ssh` that has a machine, with `HostName` the vm's `ssh.<machine>.localhost` and `User` its login, and a `Host *.localhost` stanza (`*.<base>` under another base domain) for every other routed name. Each entry runs `runy connect` as its `ProxyCommand` with the absolute path of the daemon's binary, and turns known-hosts checking off, since host keys change whenever a machine is recreated. Machines of mesh peers have no alias entry. The wildcard reaches them.

`--install` adds `Include <that file>` at the top of `~/.ssh/config` (`--ssh-config` names another file), once, and prints what it did. runy never edits the user's ssh config unless this is run. `--path` prints the file's path.

Without a flag the command prints the wildcard stanza alone, for those who keep their ssh config by hand. No daemon is asked. The base comes from `daemon.json`.

```
# runy: ssh into machines by name (`runy ssh-config >> ~/.ssh/config`).
Host *.localhost
  ProxyCommand /path/to/runy connect %h %p
  UserKnownHostsFile /dev/null
  StrictHostKeyChecking no
  LogLevel ERROR
```

It has no `User` line. The status' `ssh.command` names the login.

## `runy daemon`

```sh
runy daemon start [--addr <ADDR>] [--proxy-addr <ADDR>] [--mesh <on|off>] [--mesh-addr <ADDR>] [--stdout <FILE>] [--stderr <FILE>] [--pidfile <FILE>] [--daemonize <true|false>]
runy daemon stop
runy daemon restart
runy daemon host [<label>]
runy daemon host --clear
runy daemon domain [<base>]
runy daemon domain --clear
```

`--addr` is the API (default `127.0.0.1:4122`). `--proxy-addr` (env `RUNY_PROXY_ADDR`) is the proxy (default `0.0.0.0:80`). `--mesh` (env `RUNY_MESH`) turns the mesh endpoint on or off (default `on`). `--mesh-addr` is the UDP address it binds (default `0.0.0.0:0`). `start --adopt <record>` is what an upgrading daemon passes to its successor and is not for hand use. `host` and `domain` are described in [names.md](names.md). Each `host` command prints `<label> (<source>)`, the source being `override`, `mesh name`, `machine name` or `host name`.

## `runy mesh`

```sh
runy mesh
runy mesh ls
runy mesh invite
runy mesh join <ticket>
runy mesh forget <name|id>
runy mesh name <name>
runy mesh relay off|n0|<url>...
```

See [mesh.md](mesh.md). `invite` prints a ticket and `on the other box: runy mesh join <ticket>`. `ls` has the alias `routes`.

## `runy info`

```sh
runy info folder
runy info host
```

`folder` prints `state <path>`, `cache <path>` and `data <path>`. `host` prints the host label and where it comes from, as `runy daemon host` does (`desk (mesh name)`).

## Open questions

- Unspecified: how `-n` is resolved where it is both the global `--no-daemon` and a command's `--namespace` (`apply`, `build`, `vm`, `secret set`). The documentation lists both.
- Unspecified: shell completion.
- Unspecified: exit codes of commands other than `check`, `start`, `stop`, `gc`, `vm`, `feed`, `task run`, `connect`, `ps`, the `ticket` commands listed under [Claims](#claims), `artifact` and `workspace files migrate`, and the machine-addressing errors (which exit 1).
- Unspecified: the output format of `--json` for each command.
