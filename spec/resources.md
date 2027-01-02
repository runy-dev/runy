# Resources, namespaces, sources and workspaces

Scope: the unit runy manages (a resource, written as a YAML document), how documents are grouped (namespaces), where they come from (sources, applied documents), the folder that holds them (a checkout), how the daemon turns them into running things (conditions, reconciling), and how they are enabled, stopped and signalled. Per-kind keys are in the specs under [kinds/](kinds/). Expressions are in [expressions.md](expressions.md).

Status: Released in 0.7.0, except where a statement is marked (Unreleased). Namespaces as names (including the top level), sources, idle resources, children and applied documents are all (Unreleased). In 0.7.0 a namespace is a `.runy/` folder inside the workspace.

Documentation: [Resources](https://runy.dev/concepts/resources/), [Workspaces and namespaces](https://runy.dev/concepts/workspaces/).

## Documents

A resource file is YAML. One file holds any number of documents separated by `---`. Each document is a resource.

| field | type | meaning |
|---|---|---|
| `kind` | string | one of `process`, `port`, `folder`, `file`, `worktree`, `vm.instance`, `vm.template`, `vm.pool`, `box`, `watcher`, `secret`, `task`, `agent.template`, `agent.instance`, `pipeline`. Required. Released in 0.7.0: `process`, `port`, `folder`, `worktree` and `watcher`; the others are (Unreleased) |
| `name` | string | unique per kind within a namespace. Required |
| `namespace` | string | optional. The document's namespace. Without it the default namespace of its source applies, else the top level |
| `spec` | mapping | the kind's input. Any string in it may hold an [expression](expressions.md) |
| `needs` | list of expressions | optional. The resource is not applied until each evaluates to a truthy value |
| `autorun` | boolean | optional, default `true`. Valid on every kind. Any other type is a diagnostic. (Unreleased) |
| `was` | string or list | optional. The id the resource had before, see [Moving and renaming a resource](#moving-and-renaming-a-resource). (Unreleased) |
| `children` | list | optional. Documents this resource owns, see [Children](#children). (Unreleased) |

`status` is never written in a document. The kind publishes it at runtime, and other resources read it through expressions.

(Unreleased) A kind's name is one word, or two joined by a dot: a family and a member, such as `vm.instance` and `agent.template`. No kind is named like a family. A document whose kind starts with a family's word but names none of its members is an unknown kind whose message lists the family's kinds (``unknown kind `agent` (the kinds of the family `agent`: `agent.instance`, `agent.template`)``). In an [expression](expressions.md) the two words are read as one kind wherever a kind stands, and a family alone is an error that lists its kinds.

The `kind: smolvm` of earlier nightly builds is gone: it is an unknown kind. The kind is `vm.instance` with `driver: smolvm`.

### Ids

A resource id is `<namespace>/<kind>/<name>`. Kinds may share a name: `port/web` and `process/web` are two resources. Two namespaces may each hold a `process/web`. Wherever an id is typed, a top-level resource's id can be written `<kind>/<name>`. The full form of a top-level id is `_/<kind>/<name>`. (Unreleased)

### Diagnostics

The following are diagnostics, not fatal errors: a duplicate id, an unknown kind, a YAML parse error, an unknown key in a `spec`, a value of the wrong type in a `spec`. A diagnostic is shown per workspace by `runy ns` and in the console's workspace journal, and the file's other documents still load. A key of a document other than the ones in the table above (such as `specs:`) is ignored with a warning. `runy check` reports all of them without a daemon, see [cli.md](cli.md#runy-check).

## Conditions

Before a resource is applied, every expression in its `spec` and `needs` is evaluated. The result is the resource's condition.

| condition | meaning |
|---|---|
| `Resolved` | every expression evaluated. The rendered spec is what the kind runs |
| `Pending` | an expression read a status that is not published yet, or a `needs` entry is falsy. `waiting_on` lists what it waits for. The resource is not applied |
| `Error` | an unknown resource, a misspelled field, an evaluation error or a reference cycle. The message names it |

A resource whose condition turns `Pending` or `Error` after it was `Resolved` keeps running on its last applied spec. The new condition is shown and nothing is stopped.

`runy ps` prints the condition next to the status. The console shows it in the tree and on the resource's Overview.

## Reconciling

The daemon holds one running unit per resource id. After any change (a file saved, a status published, a namespace switched) it renders every resource again and compares each result with what that unit last received:

- a new id starts a unit;
- a changed rendered spec is applied. What a change does depends on the kind, see the kind specs. For a `process`, a changed command, args, env, cwd, restart policy, watch set or health check restarts it, and a change of only `journal.max_lines` keeps the child. A `port` keeps its value while it still fits the spec. `folder`, `worktree` and `watcher` apply again idempotently. A `file` is written again only when its content or mode differs;
- an id whose document is gone (file edited, `runy delete`, source unloaded) is removed, see [Removing a resource](#removing-a-resource);
- an id that is still declared but left the run set (namespace disabled, `runy stop`, a stopped parent, an `autorun: false` resource nothing references any more) goes idle, see [Idle resources](#autorun-idle-resources-and-startstop).

A status change renders its readers again. A reader whose rendered spec came out equal is not applied again: a port that publishes the same value twice does not touch the process that uses it.

### Removing a resource

(Unreleased) The daemon reads each [source](#sources) on its own, so a document that moves from one source to another can be gone for a moment. No resource is removed for want of a document until the daemon has read enough to know that it is gone:

- Every source of the checkout has been listed once or is missing. This matters at a start, where the sources are listed one after the other.
- The last change of any source, or of the config, is at least a second old. A change counts from when the daemon sees it. A source that was just listed for the first time counts as changed. Loading the same content again, a `runy apply`, a `runy delete` and an unloaded source do not count.
- When files keep changing, a removal waits for at most 10 seconds after the document was found gone. The first rule has no such limit.

Meanwhile the resource keeps running on its last applied spec, and so does what it references. When its document is back in time, from any source, nothing happened to it.

- This holds for every removal for want of a document: an edited or deleted file, a folder the config drops, `runy unload`, `runy delete`, a deleted namespace, a child its parent no longer declares, and what an idle resource left behind. When nothing changed in the last second, `runy delete` and `runy unload` remove at once. When something did, they answer once the removal is done. While a source is still to be listed they answer at once, and the removal follows.
- Going idle does not wait, whether by `runy stop` or because a namespace is disabled. `runy checkout rm --purge` does not wait either.
- A missing source does not stop the removals of the others. A resource whose document came from the missing source counts as declared. When the daemon does not know where the document came from, the resource counts as declared while any source is missing.
- A daemon that stops while a removal waits takes the resource idle. The next one removes what it left under the same rules, or takes it over when it is declared again.
- A new resource does not wait for the old one to be removed. One that needs what the old one still holds, such as the `preferred` value of a port, may find it taken. A resource that is in error is applied again once another of its kind was removed.

### Moving and renaming a resource

(Unreleased) An id is `<namespace>/<kind>/<name>`, so a document that gets another namespace or name is a new resource. Without more, the old one is removed and the new one starts with nothing. The document key `was` names the id the resource had before, and the daemon hands over what the old id holds:

```yaml
kind: port
name: cache
namespace: build
was: _/port/cache
spec:
  preferred: 9092
```

- `was` is one full id, `<namespace>/<kind>/<name>` with `_` for the top level, or a list of them for daemons that last saw different names. The short form is refused, and expressions are not evaluated.
- `process`, `port`, `folder`, `file`, `watcher`, `task`, `box`, `vm.instance` and `vm.template` take it. On a `worktree`, `secret`, `pipeline`, `agent.template` or `agent.instance` the resource is an `Error` (``was is not supported for kind `worktree` ``), and the old one is kept with what it made.
- A child cannot have the key. The `was` of its parent hands each child of the old id to the child of the same kind and name under the new one. A child of the old id without a counterpart is removed after the handover.
- `was` is not part of the spec: changing it does not apply a running resource again. `runy apply` refuses it: ``was is not supported in an applied document; declare the resource in a file``. The old id may be an applied document.

A problem in `was` makes the resource `Error`, and `runy check` reports the same:

| problem | message |
|---|---|
| not a full id or a list of them | ``was: `port/cache` is not a full resource id; write `<namespace>/<kind>/<name>`, with `_` for the top level`` |
| another kind | ``was: `_/port/cache` is a port; a folder takes over only a folder`` |
| a child with the key | ``was is not allowed on a child; the `was` of its parent covers it`` |
| the resource's own id | `was: names the resource itself` |
| an id two documents name (on both) | ``was: `_/folder/cache` is also named by build/folder/cache`` |
| two documents that name each other (on both) | ``was: a swap of `_/port/a` and `_/port/b` is not supported`` |

**When it happens.** The old id is handed over when it is no longer declared, by the rules of [Removing a resource](#removing-a-resource), and the new one is ready to take it: its namespace is enabled and its spec renders. Until then the old id stays as it is, and it is never removed for want of a document, whatever is wrong with the document that names it.

- While the old id is still declared, the new one is `Pending` on it: `_/port/cache, which is still declared in .runy/cache.yaml`. Adding the new document first and removing the old one later is safe, and is the way to move a document between two sources.
- An old id that stays keeps running on its last applied spec, or stays idle. `runy ps` lists it with the reason: `running · moves to build/process/cache once namespace build is enabled`. A daemon that starts meanwhile does not start it, and it is handed over idle.
- While the old id is a vm whose machine is being set up, updated or put to sleep, or a template whose build is being cancelled, the new one is `Pending`, for example on `_/vm.instance/lander, until its machine is set up`.
- In a suspended checkout nothing is handed over until it is resumed.
- When the old id has nothing on this daemon, the new one starts as any new resource.
- When both are in use, that is running or with a record of something they made, nothing is handed over: ``was: _/folder/cache and build/folder/cache are both in use here; remove `was` to drop the old one``. Two ids of a list that are both in use are an `Error` in the same way. A journal, or a `runy start` or `runy stop`, does not count as use.
- A new id that is not wanted (`autorun: false`, `runy stop`) takes over at once: the old one goes idle first.
- `runy start` and `runy stop` of the old id carry over, unless the new one has its own.
- `runy delete` and `runy unload` of the old id do not remove it while a `was` names it. `runy checkout rm --purge` removes everything.
- Each daemon records what it handed over. From then on that `was` neither waits for the old id nor protects it, so another resource may use the old id. The record goes when the resource itself is removed.
- A document that this daemon does not read, because its source is missing or its context is not loaded, protects nothing.

**What is handed over.** The records, the journal (which replaces the new id's) and what runs. Nothing restarts when the rendered spec is the same. One that differs is applied as an edit is.

| kind | what the new id has |
|---|---|
| `process` | the running child and its restart count |
| `port` | the value, when it fits the new spec. Nothing else can take it in between |
| `folder` | the directory, see below |
| `file` | the record of the file it wrote, which is not deleted and written again |
| `task` | the history of runs. A run that is going ends `interrupted` |
| `watcher`, `box` | the journal. A box's link is opened again |
| `vm.instance` | the machine with its disk, running or not, see [vm.instance](kinds/vm-instance.md#moving-and-renaming) |
| `vm.template` | the builds, see [vm.template](kinds/vm-template.md#moving-and-renaming) |

A folder with `cache: true` has its directory named after the resource's name, so a rename moves the directory. Every running resource that reads it is stopped first and starts again once its spec renders. It is an `Error`, with nothing touched, when another folder uses the directory (``was: cannot move the cache folder cache to bazel: tools/folder/cache uses it too``) or when the new directory is not empty. A directory given by `path` is never moved.

References are not redirected. One that names the old id is unknown, with a hint: `unknown resource _/port/cache (it moved to build/port/cache)`. Names without a namespace in the moved document are read in its new namespace.

**Interruptions.** The records change hands in one step, and what follows on disk can be repeated. A daemon that is stopped before that step leaves everything with the old id, and one that is stopped after it finishes the handover at its next start, before it starts any resource of the checkout. A step that fails leaves the new id in `Error` and not started; the workspace's `restart` or the next start tries again. When the step is one at a vm's driver, the daemon also tries it again by itself, after 2 seconds and then after twice as long each time, up to 5 minutes. A driver that does not answer within 10 seconds counts as failed.

An applied document is in no file that could be edited with the move. A `template:` or `branch:` in one that names the old id names the new one after the handover. Nothing else in it changes, and neither does a document that a hub delivered.

The new id's journal gets a line per handover, such as `took over from _/port/cache: 9092`, `took over from _/process/cache: pid 4242, still running`, `took over from _/vm.instance/lander: machine lander, still running` or `took over from _/vm.template/sandbox: builds 5, 6, 7 (current 7)`. Once every daemon that ran the old id has made the move, the key can be deleted.

An older daemon ignores `was` with a warning, removes the old resource and makes a new one. After a downgrade the state database still opens, and the older daemon leaves the records of handovers alone.

## Children

(Unreleased) A document may own other resources, listed under `children`. Each child is `{ kind, name, spec?, needs?, children? }`.

```yaml
kind: vm.instance
name: sandbox
autorun: false
children:
  - { kind: port, name: ssh }
  - { kind: port, name: web, spec: { preferred: 3030 } }
spec:
  driver: smolvm
  image: debian:bookworm-slim
  net: true
  ports:
    - ${ child.port.ssh }:22
    - ${ child.port.web }:3030
```

- A child is an ordinary resource of the parent's namespace. Its name is scoped by the parent's name: `ssh` under `vm.instance/sandbox` is `port/sandbox.ssh`. The scope is the parent's name, not its kind, so `vm.instance/sandbox` and `process/sandbox` share it. Children nest (`sandbox.db.data`). Journals, `runy get`, URLs and the API use the scoped id.
- Another document reads the child as `port["sandbox.ssh"]`. The parent reads it as `child.port.ssh`. The child reads its parent as `parent`. See [expressions.md](expressions.md#children-and-the-parent).
- A child runs exactly when its parent runs. It has no `autorun` and takes the parent's namespace. Setting either on a child, or a `.` in its name, is a diagnostic and the child is skipped.
- When the parent is stopped or its namespace is disabled, its children go idle with it, which frees a port's value. Starting the parent starts them again.
- `runy start` and `runy stop` on a child are refused with: "`port/sandbox.ssh` is a child of `vm.instance/sandbox`; start or stop that". Other signals such as `restart` work on a child.
- `runy apply` or `runy delete` of a child's id is refused: edit or delete the parent. `children` is accepted in `runy apply`.
- `runy get vm.instance/sandbox` prints the parent with its children. `runy get port/sandbox.ssh` prints the flattened child with `parent: vm.instance/sandbox`. A document cannot set `parent` itself.
- `runy ps` and the console list a child under its parent with its own name (`ssh`).

## Applying documents through the API

(Unreleased) A document does not have to live in a file. `runy apply` sends YAML to the daemon, which stores it with its other state and reconciles it like any resource.

```sh
cat <<EOF | runy apply -f - -n scratch --enabled
kind: process
name: sleeper
spec: { cmd: sleep, args: ["600"] }
EOF
```

- The namespace comes from the document's own `namespace:` key, else `-n`, else the top level (`-n _` is the same). A `namespace:` that contradicts `-n` is an error.
- The batch is validated as a whole (YAML, `kind` and `name`, a known kind, no `kind: namespace`, no duplicate id, no id a file declares, no unknown spec keys) and rejected on any error, with the document's index.
- Each id comes back `created`, `configured` or `unchanged`.
- Nothing is enabled unless `--enabled` is given. `--dry-run` validates and reports without storing or enabling anything.
- Applying into a namespace nobody declares creates it.
- Applied documents survive `workspace restart`, daemon restarts and daemon upgrades, and persist until `runy delete`. `runy get <id>` prints one with its source (`applied`).
- Files win. An id that a file declares cannot be applied. If a file later declares an id that was applied, the file's document is the one that runs and the namespace shows a diagnostic naming the applied document.
- A top-level resource is always enabled.
- (Unreleased) In a vm, the documents its hub delivers (the agent of the vm's pipeline, see [kinds/pipeline.md](kinds/pipeline.md#an-agent-the-hub-delivers)) are applied documents with a mark. `runy apply` and `runy delete` refuse their ids, naming what delivers them, `runy get` prints `Source: delivered by the hub (<what delivers it>)`, and `runy ps` shows `(delivered by the hub)`. A file that declares the id still wins.

## Following the files

With watchman installed, the daemon follows every source and applies every save. Without it, the files are read when the workspace starts and on `runy signal workspace restart`. Applied documents need neither.

## Signals

```sh
runy signal <namespace>/<kind>/<name> <signal>   # or <kind>/<name> for the top level
runy signal workspace restart
```

A signal is a word, or a JSON object for a signal with arguments. The signals each kind takes are in its spec. In summary:

| kind | signals |
|---|---|
| `process` | `restart`, `stop` |
| `vm.instance` | `restart`, `stop`, `setup`, `sync`, `pack` and (Unreleased) `recreate`, `catalog`, `sleep`, `wake`, `keep` |
| `vm.template` | `build`, `adopt`, `remove`, `prune` |
| `worktree` | `setup` |
| `box` | `restart`, `setup` |
| `task` | `run`, `cancel`, `restart` (accepted, does nothing) |
| `agent.instance` (Unreleased) | `send`, `interrupt`, `restart` |
| `pipeline` (Unreleased) | `feed` (`{"feed":{"run":true}}`, `{"feed":{"retell":...}}`), see [pipeline.md](kinds/pipeline.md) |
| `port`, `file`, `secret` | `restart` |

`workspace restart` re-reads the config and every resource file and re-snapshots the environment that `${ env }` reads. A signal a kind does not take is ignored, except for a template and the agent kinds, which answer it with an error.

Stopping a process sends `SIGTERM` to its process group, waits five seconds and sends `SIGKILL`. Ports release their value and their domains.

## Checkouts

A checkout is a folder on one computer that a daemon knows: a repository, a clone of it or a git worktree. It has its own resources, namespaces, journals and processes. The [workspace](workspaces.md) it belongs to, with the board and the files, is shared by all its checkouts. 0.7.0 calls a checkout a workspace, and the specs of the kinds still do in places ("the workspace root").

The root of a checkout is a folder that holds one of `.runy.yaml`, `.runy.yml`, `.runy.json` or `.runy.toml`. runy resolves the checkout of a command by walking up from the current directory to the nearest such file, else it is the current directory itself. `-w <name>` names one explicitly. (Unreleased) A name the daemon does not know fails with ``no checkout `<name>` on this daemon: `runy checkout ls` lists them`` and registers nothing.

The config keys are `sources`, `recipients` (see [secrets.md](secrets.md#recipients)), (Unreleased) `contexts` (see [Contexts](#contexts)) and (Unreleased) `id`, the shared id of the workspace the checkout belongs to (`ws_` and 12 characters), which `runy workspace create` writes and which ties every clone of the repository to one document, see [workspaces.md](workspaces.md#workspace-id). `{}` is a valid config.

```json
{
  "sources": [".runy", { "path": "services/api/.runy", "namespace": "api" }]
}
```

The daemon registers a checkout the first time a command runs in it, starts the resources its sources declare, and starts it again at every daemon start. A checkout is named `<folder>-<hash>`, the name `runy ps` prints. Where a folder part is unique among the known checkouts, `runy checkout rm` takes it in place of the name. (Unreleased) `runy checkout ls` lists them with the workspace each belongs to.

State that cannot be regenerated is in the daemon's state folder: the workspace list, the enabled namespaces, the loaded sources and the applied documents. These survive daemon restarts and upgrades. Output that can be regenerated is in the cache folder: journals, template builds, folders of `folder` resources with `cache: true`, worktrees and guest binaries. See [daemon.md](daemon.md#folders).

### Git worktrees

(Unreleased) A linked git worktree, also one made by hand with `git worktree add`, is a child of its source, the main checkout it was added from. It is registered by the first command run in it, as any folder is, and starts its own resources.

- It belongs to the workspace of its source, also when its own config has no `id`.
- `runy checkout ls` and the console show it under its source.
- It is linked only when the repository names the worktree too, so a copied folder, a submodule and a worktree of a bare repository are ordinary checkouts. So is a worktree whose config names another `id` than its source's.
- When the source is not registered, the worktree is registered without a parent. The next command in it links it once the source is.
- The source cannot be removed without `--purge` while it has worktrees.

### A checkout whose folder is gone

(Unreleased) A checkout runs in its own folder or not at all. When its folder, or the config that it had, is missing for 30 seconds, while the daemon runs, at its start or at an upgrade, its resources go [idle](#autorun-idle-resources-and-startstop): processes stop, machines are stopped and kept with their disks, worktrees and files stay. Nothing is removed for that reason.

- `runy ps` says ``<checkout>: its folder <path> is gone; what it runs goes idle until it is back, `runy checkout rm <checkout>` forgets it``, or `<path> has no runy config any more`. A command for it fails with `the checkout <checkout> runs nothing: ...`.
- When the folder and the config are back, it runs again with what it had.
- A folder that never had a config is not affected by having none.
- A git worktree that was made by hand is forgotten by itself when its folder was deleted and nothing would be lost: its source is still there, and it has no applied documents, no machines, no files a `file` resource wrote, no agent conversations, nothing that idle resources keep and no worktrees of its own. A worktree on a volume that may not be mounted stays.
- Every other checkout stays until `runy checkout rm`.

### Removing a checkout

`runy checkout rm <name> [--purge]` takes a checkout off the daemon's list. (Unreleased) The name is required.

- It forgets the checkout's state (enabled namespaces, loaded sources, applied documents, the records of what its resources keep) and deletes its folder in the cache. The checkout's own folder is not touched, apart from the `.runy/.out` (or `.runy`) link into the cache. The workspace it belongs to stays, with its board.
- Without `--purge` the command refuses to remove anything that would be lost, and lists it: resources that run, applied documents, a vm's machine kept stopped or `persistent`, a file a `file` resource wrote (with its path), what an idle vm or worktree left behind, and the checkouts of its worktrees.
- A checkout whose documents are all declared in files, with nothing running and nothing left behind, is removed without `--purge`.
- With `--purge` every resource is removed first, as when its document is deleted: processes stop, machines are deleted unless `persistent`, the worktrees of `worktree` resources are removed with their checkouts. A git worktree that was made by hand is unregistered and its folder stays. Files of `file` resources are deleted when they still have the content runy wrote.
- The checkout that a `worktree` resource made cannot be removed while its parent is known. The error names the `worktree` resource. A git worktree made by hand can.
- A removed checkout is not started at the next daemon start. Running a command in its folder registers it again under the same name, with no namespace enabled.

## Sources

(Unreleased) A workspace reads its resources from its sources: folders whose YAML files hold them.

```sh
runy load services/api/.runy                   # load a folder and watch it
runy load --ns api services/api/.runy          # its documents without a namespace: go to api
runy unload services/api/.runy
runy sources                                   # PATH, NAMESPACE, FILES, RESOURCES, ORIGIN, STATE
```

- A source holds every `*.yaml` and `*.yml` below the folder, at any depth. Symlinks are not followed. Nested workspace roots and the workspace's output folder are skipped.
- A loaded source is remembered per workspace and comes back when the daemon starts.
- A source declared in the config's `sources` is always loaded. `runy unload` refuses it and says to remove it from the config. An entry is a path or a `{ "path", "namespace" }` object, and paths are relative to the root.
- Two sources may not overlap: loading a folder inside or around an existing source is refused. Loading an already loaded folder is not an error. Loading it with another namespace is refused.
- The `resources` key of older configs is ignored, with a warning in the workspace journal.
- A source folder that goes away is shown with the state `missing: <why>`. Its resources keep running on their last documents, and the resources of the other sources are removed as usual when their documents go. (Unreleased) So is a folder that cannot be listed.
- (Unreleased) The daemon watches the config file as it watches the sources. When it changes (edited, created, replaced or deleted), the daemon reads it again about a second after the last change, as the `restart` signal does: `sources` and `contexts` take effect, and resources whose documents did not change keep running. A change of the source files that comes with it, as in a `git checkout` or `git pull`, is read after the config, so a file is not loaded through a source the new config no longer lists. Without a file watcher the config is read again only when the workspace starts, on `restart`, and on `runy load --context` and `runy unload --context`.
- (Unreleased) A config that does not parse changes nothing: the sources and contexts last read stay, and the workspace carries the diagnostic `the workspace config <path> is invalid: <error>; its sources and contexts are those last read` until it parses again. A config that is deleted changes nothing either: the sources stay as they were (see [Checkouts](#checkouts) for a checkout whose config stays missing).

### Contexts

(Unreleased) The config's `contexts` maps a name to a list of entries of the shape of `sources`. A daemon loads a context only when told to, by `runy load --context <name>` or by a vm's `contexts` (see [vm-instance.md](kinds/vm-instance.md#daemon)). Nothing loads one by itself, a reference included.

```json
{
  "sources": [".runy/workspace"],
  "contexts": {
    "desk": [".runy/desk"],
    "sandbox": [".runy/sandbox", { "path": "services/web/.runy", "namespace": "web" }]
  }
}
```

```sh
runy load --context desk      # load a context and remember it
runy unload --context desk    # stop loading it, removing its resources
```

- A context's name is a lowercase letter, then lowercase letters, digits and `-`, at most 63 characters. Another name makes the config invalid. An entry that is not a path or a `{ "path", "namespace" }` object makes it invalid too. A folder that does not exist is a warning, as for `sources`.
- The daemon remembers a loaded context by name, per workspace, across restarts. It reads the context's entries from the config each time it reads the config: when the workspace starts, when the config file changes, on the workspace's `restart` signal, and on every `runy load --context` and `runy unload --context`. An edit of a loaded context's entries applies then.
- `runy load --context` refuses a name the config does not define: ``the workspace config defines no context `x` (contexts: desk, sandbox)``. Loading a loaded context again is not an error.
- A loaded context that the config no longer defines loads nothing. The workspace carries the diagnostic ``context `x` is loaded but the workspace config does not define it; it loads nothing`` until the config defines it again or it is unloaded.
- A folder named with the same namespace by `sources` and a context, by two contexts, or by a context and `runy load`, is one source, read once and kept while any of them wants it. The same folder with another namespace, or a folder inside or around another source, overlaps: it is dropped with a warning, as for `sources`.
- `runy unload --context` stops a context, whoever loaded it, and removes the resources of the folders nothing else wants. A context that is not loaded is an error: `the context x is not loaded`. `runy unload <dir>` refuses a folder that comes from a context: ``the source <dir> comes from the context x; unload it with `runy unload --context x` ``.
- `runy sources` names where each folder comes from and lists the loaded contexts, see [cli.md](cli.md#runy-load-runy-unload-and-runy-sources).

## Namespaces

(Unreleased) A namespace is a name, not a folder. A document is in the namespace its `namespace:` key names. Without one it takes the default namespace of its source (`runy load --ns`, or the `namespace` of a `sources` entry). Without that it is at the top level.

### The top level

Documents with no namespace live at the top level, the reserved namespace `_`. Its ids are `_/kind/name`, and the `_/` can be left off wherever an id is typed. A top-level resource has no switch. It is always enabled, so it runs as soon as it is loaded unless it has `autorun: false`. `runy ns enable _` is an error. A namespaced document reads a top-level resource as `ns._.<kind>.<name>`.

### Created namespaces

A namespace exists when a document names it. It can exist before any document does:

```sh
runy ns create scratch     # an empty namespace
runy ns delete scratch     # removes its applied documents, stops them and forgets it
```

`create` fails when any namespace already has the name, and for `_`. `runy apply` into a namespace nobody declares creates it, and it stays until `runy ns delete`. A namespace that documents in files declare cannot be deleted this way: the error names the files.

### Enabled namespaces

The daemon parses every namespace it finds and lists them, with diagnostics, in `runy ns` and the console. It reconciles only the enabled ones, plus the top level.

```sh
runy ns                    # list: name, enabled, resource count, files, diagnostics
runy ns enable <NAMES>...  # names are required
runy ns disable <NAMES>... # stops its resources, frees its ports
```

- Nothing is enabled implicitly. The enabled set is persisted and restored when the daemon starts.
- A disabled namespace's documents are parsed for diagnostics only. Disabling one takes its resources idle, which stops what they run, frees their ports and clears their statuses. Resources in other namespaces that read them become `Pending` and keep running on their last applied spec.
- Disabling a namespace forgets what was started or stopped by hand in it.
- (Unreleased) In a machine, the hub enables the namespaces its vm lists under `namespaces`, beside those enabled by hand there. A namespace is enabled while either holds it, and `runy ns disable` refuses one that only the hub enables, see [kinds/vm-instance.md](kinds/vm-instance.md#daemon).

## Autorun, idle resources and start/stop

(Unreleased) An enabled namespace (or the top level) does not necessarily run everything in it. The daemon runs the documents with `autorun: true` plus every resource they reference, directly or through other references. A reference into a disabled namespace is not followed: the reader stays `Pending` until that namespace is enabled.

A resource of an enabled namespace that is not run is idle. It has no condition and no live status. `runy ps` lists it with the condition `idle`, and `runy get` prints `idle: true`. When the resource left something behind, the status column says what: `stopped` for a vm machine that is kept, `kept` for a worktree.

```sh
runy start web/process/seed   # run an idle resource and what it needs
runy stop web/process/api     # take a resource out of the run set
runy start vm.instance/sandbox # a top-level resource
```

- `stop` reports `still running` and names the resources that need the resource when something that runs references it.
- Both commands need the namespace enabled (the top level always is).
- Idle is not removed. A resource that is declared but not run keeps what it made: a `vm.instance` machine is stopped and kept with its disks, a `worktree` stays in place with its workspace, an `agent.instance` keeps its conversation (Unreleased). Only removing the document (editing it out of its file, `runy delete`, unloading its source) deletes them, even when the resource was idle.
- Stopping a worktree suspends its child workspace: its resources go idle, `runy ps` labels it `(suspended)`, and starting the worktree resumes it.
- `runy signal <id> stop` is different: it stops the process once and sets nothing.

A daemon stop leaves a `vm.instance` machine stopped and a `worktree` in place, see [daemon.md](daemon.md).

## Open questions

- Unspecified: the characters allowed in a resource name, except for secrets and children (see [kinds/secret.md](kinds/secret.md#naming) and [Children](#children)).
- Unspecified: which of the four config file names wins when a folder holds more than one.
- Unspecified: the order in which resources that have no dependency on each other are applied.
