# pipeline

Scope: the vms of a checkout that share a role, such as the vms made for tickets. A pipeline puts the idle ones to sleep, wakes them on demand within a limit of how many are awake at once, and (Unreleased) gives each of its vms the settings of the role: its `vm` block. (Unreleased) Its input is a feed, the board or a task that lists items, which it tells to its vms' agent. It creates and deletes nothing.

Status: Unreleased (nightly).

Documentation: [pipeline](https://runy.dev/kinds/pipeline/). Related: [vm-instance.md](vm-instance.md#sleep), [task.md](task.md), [cli.md](../cli.md#runy-vm), [workspaces.md](../workspaces.md#a-tickets-vm).

```yaml
kind: pipeline
name: tickets
spec:
  template: devbox
  vm: { memory: 8192, cpus: 4 }
  awake: 2
  sleep:
    after: 30m
    how: pause
    wake: [routes, ssh]
    hold: 20s
  agent: orchestrator
---
kind: vm.instance
name: dsk-57
spec:
  template: devbox
  pipeline: tickets
```

## Spec

| field | default | meaning |
|---|---|---|
| `template` | required | the `vm.template` a new vm for a ticket is made from, `<name>` in the pipeline's namespace or `<namespace>/<name>`. (Unreleased) A vm that names the pipeline and nothing its machine is made from takes it too, see [Which vms take them](#which-vms-take-them) |
| `vm` | `{}` | (Unreleased) the settings of the role, which every vm of the pipeline made from a template takes, see [Its vm settings](#its-vm-settings). Before, instance keys that were copied once into a new vm for a ticket where it did not set them |
| `awake` | `2` | how many of its vms may be awake at once. A whole number, 1 or more |
| `sleep.after` | `30m` | how long a vm is idle before it sleeps: a number with `s`, `m`, `h` or `d`, or `never`, which turns sleeping for idleness off |
| `sleep.how` | `pause` | `pause` or `stop`. A pause falls back to a stop when the driver cannot pause or the pause fails |
| `sleep.wake` | `[feed, routes, ssh]` | what wakes its sleeping vms: `feed` (a change its agent is to be told, of one of its tickets or of an item of a task feed, see [Its agent](#its-agent) and [Its feed](#its-feed)), `routes` (a page opened on one of its names) and `ssh` (a `CONNECT` to one of its names). `runy -m`, `runy vm wake`, `runy vm keep` and the console's Wake always wake. (Unreleased) `feed` is new; `tickets`, the name it had and the default's first entry before, stays as another name for it |
| `sleep.hold` | `20s` | how long a page opened on a sleeping vm's name is held for the wake before it gets the page that reloads |
| `agent` | none | the `agent.instance` in each of its vms, in the vm's first workspace, that is told about the vm's tickets (Unreleased): `<name>` for one at the top level, or (Unreleased) `<namespace>/<name>` for one in a namespace, the form `runy agent send` takes. Each part is 1 to 63 ASCII letters, digits, `-` and `_`. Without it nothing is told |
| `feed` | `{ board: true }` | (Unreleased) the pipeline's input: the board, or a task whose runs list the items, see [Its feed](#its-feed) |

A key that is not in the table, a `template` that is empty, `awake: 0` and a duration that does not parse are errors when the spec is checked. (Unreleased) So are a `feed` that is not a mapping, a key of it the [feed table](#its-feed) does not have, both `board: true` and `task`, a `task` that is not one reference to a task, `args` the task refuses, an `every` that does not parse or is under `30s`, a task feed without `agent`, and a task feed that more than one declared vm names. So is an `agent` of another form: `` `agent: a/b/c` names the agent.instance in each vm, as `<name>` or `<namespace>/<name>` ``. Where the pipeline names the agent, in its status, its journal and the note it writes on a ticket, it writes the form it was given (`integrator/integrator`). An agent in a namespace that is disabled in the guest is not found, and the vm's status says `no agent`. The workspace is not a key: a pipeline belongs to its checkout, as its vms do.

## Its vm settings

Unreleased (nightly). A pipeline's `vm` block holds the settings of a role: what its vms load, what they are granted, their environment and the hooks that set each one up. A template keeps what makes the image, a pipeline says what its vms are for, and a vm's own document says what is particular to one vm.

```yaml
kind: pipeline
name: integrator
namespace: integrator
spec:
  template: _/devbox
  agent: integrator/integrator
  awake: 1
  sleep: { after: 15m }
  vm:
    cpus: 6
    memory: 12288
    contexts: [integrator]
    namespaces: [integrator]
    env:
      FORGE_REPO: acme/app
    secrets:
      - secret: ${ ns._.secret.forge }
        proxy: true
    hooks:
      create:
        - git -C /work/app remote set-url origin "http://${ ns._.secret.forge.status.host }/$FORGE_REPO.git"
---
kind: vm.instance
name: integrator
spec:
  pipeline: integrator/integrator
  machine: integrator
```

| key | from a pipeline |
|---|---|
| `memory`, `cpus` | as an instance's |
| `env` | merged key by key, see [The layers](#the-layers) |
| `secrets`, `tasks` | merged entry by entry |
| `contexts` | the contexts the guest daemon loads, replacing the template's list |
| `namespaces` | the namespaces the guest daemon enables, see [vm-instance.md](vm-instance.md#daemon) |
| `hooks.create` | run once per vm, see [vm-instance.md](vm-instance.md#create-hooks-of-a-pipeline) |
| `hooks.start`, `hooks.remove` | run after the template's |
| `routes`, `metrics`, `journal`, `egress`, `branchable`, `persistent` | as an instance's |

- `template`, `pipeline`, `branch`, `from` and `pack` are refused, an error that makes the pipeline invalid: `` `vm.<key>` is not for a pipeline to set: it makes a vm a pipeline's, or another kind of vm; a pipeline's vm sets `memory`, `cpus`, ... ``.
- A key of a vm that only a template or a single vm gives (`driver`, `image`, `cmd`, `user`, `workdir`, `net`, `ports`, `volumes`, `storage`, `stop_timeout`, `runy`, `ssh`, `daemon`, `workspaces`, `machine`, `smolvm`, `smolcloud`) is ignored with a warning on the pipeline: `` `vm.volumes` is ignored: it comes from the template devbox; a pipeline's vm sets `memory`, `cpus`, `env`, ... ``, and for `machine` `` `vm.machine` is ignored: each vm names its own machine ``.
- Any other key is an error that makes the pipeline invalid: `` `vm.hook` is not a key of a vm ``.
- A literal value of the wrong type in a key it takes is an error on the pipeline with the key's path (`vm.secrets[1] (must be a mapping, found 3)`). The rules a value has to meet once rendered (a namespace name, a grant entry) are reported by each vm that takes it.

These diagnostics are the pipeline's (`` `pipeline/tickets`: ... ``), in the daemon and in `runy check`.

### Which vms take them

A `vm.instance` made from a template whose `pipeline` names a declared pipeline takes its settings, however it was made: declared in a resource file, applied by `runy apply`, or made for a ticket. A vm that names a pipeline and none of `template`, `branch`, `from`, `image`, `smolvm.smolfile` and `driver` is made from the pipeline's `template`, read in the pipeline's namespace, so a declared vm does not repeat it.

- A branch takes its role through its source, whose spec already holds the source's template and pipeline layers. A branch's own `pipeline` gives it the pipeline's sleep and nothing else. When that pipeline has a `vm`, the branch shows ``a branch takes its role from its source; pipeline tickets gives it only its sleep``.
- A vm made from an image or a pack that names a pipeline takes only its sleep, and shows ``pipeline tickets gives its vm settings only to vms of a template; this vm takes only its sleep`` when the pipeline's `vm` is not empty.
- The template is pinned, see [vm-instance.md](vm-instance.md#the-template-is-pinned).

### The layers

A vm's spec is made of three layers, in order: the template, the pipeline, the vm's own document. A branch has two: its source's spec and its own. Each later layer goes over the earlier ones:

| key | rule |
|---|---|
| a scalar or a block taken whole (`memory`, `cpus`, `routes`, `metrics`, `journal`, `persistent`, `branchable`, `egress`) | the latest layer that sets it wins |
| `env` | key by key; the latest layer's value for a key wins |
| `secrets`, `tasks` | entry by entry, by the resource an entry names; a later layer's entry for the same secret or task replaces the earlier one, the others are kept |
| `contexts`, `namespaces` | the latest layer that sets the list replaces it whole |
| `hooks.create` | the pipeline's alone: a template's create hooks are its build's, and an instance does not set hooks |
| `hooks.start`, `hooks.remove` | appended: the template's, then the pipeline's |

Grant entries are matched by the resource they name once each is read in its own layer's namespace, not by how they are written. No layer takes away a grant of an earlier one: a grant that not every vm of a template should have belongs on the pipeline or the vm.

### Expressions in `vm`

A pipeline's `vm` is rendered for each of its vms, not with the pipeline. Its names of other resources (`<kind>.<name>`, `ns.<namespace>.<kind>.<name>`) are read in the pipeline's namespace, whatever namespace the vm is in: `${ secret.forge }` in a pipeline of namespace `integrator` names `integrator/secret/forge`, and a top-level secret is `${ ns._.secret.forge }`. `self` is the vm, `child.<kind>.<name>` a child of the vm cloned from its template, `workspace` the vm's checkout and `env` the daemon's environment. See [expressions.md](../expressions.md#a-pipelines-vm). References in it are checked through the vms that take it.

`runy check` and the daemon warn about a hook of it that uses a secret's `status.url`, the gateway's address on the hub, whose port need not be the machine's (``vm.hooks.create[0] uses the gateway's url on the hub, whose port need not be the machine's; use `http://${ ns._.secret.forge.status.host }` ``), and about a hook that holds a secret's placeholder, which stays a placeholder in the machine (``vm.hooks.create[0] holds the placeholder of secret forge, which stays a placeholder in the machine; grant it under `secrets` with `proxy: true` and use its gateway``).

### When the pipeline cannot give its settings

A vm takes the settings the pipeline's document renders to, whether the pipeline runs or not: a pipeline that is stopped still gives them. When they cannot be rendered, nothing is applied and nothing is taken away:

| the pipeline | the vm |
|---|---|
| removed or never declared | `Pending`: ``pipeline integrator/integrator is not declared: the vm keeps its last applied settings; declare it, or remove `pipeline` from the vm's document`` |
| invalid (an error of its `vm`, no `template`) | `Error`: ``pipeline integrator/integrator is invalid (<its error>): the vm keeps its last applied settings`` |
| in a disabled namespace | `Pending`: ``pipeline integrator/integrator is in the disabled namespace integrator: the vm keeps its last applied settings`` |

The vm's messages name the pipeline as its `pipeline` key writes it. Meanwhile a running vm goes on as it was applied, and it sleeps and wakes. A new vm, and one started after it was idle, wait until the pipeline gives its settings again or the vm's document no longer names it. This holds for a vm with its own `template` too.

A change of the pipeline's `vm` reaches the vms that exist when each is idle, see [vm-instance.md](vm-instance.md#held-changes).

## Its vms

Its vms are the running `vm.instance` resources of its checkout whose spec says `pipeline: <name>`, read at each decision. The pipeline keeps no list and no state of its own. A vm without the key, one that names another pipeline and one that is idle (`runy stop`) are not its vms: they never sleep by its decision and do not count against its limit. A branch does not inherit its source's `pipeline`.

## Idleness

A vm is idle when, for `sleep.after`, none of these happened: an ssh session through the proxy was open, a `runy -m` connection was open, a page was opened on one of its names, or a metrics sample was over 5 % of the vm's cpu capacity (100 % per cpu; 30 % for 6 cpus, at least 10 %). When a vm has been idle that long, is ready, and no person keeps it awake (`runy vm keep`), the pipeline puts it to sleep the way `sleep.how` says. A vm that is starting, being set up or updated is not put to sleep.

## Its agent

Unreleased (nightly). A vm's tickets are those whose `vm` link names it on this daemon. With `agent`, the pipeline compares each vm's tickets with what the vm's agent was told and sends the difference as one message, through the `send` signal over the vm's link:

```
[tickets of dsk-57@desk] 1 ticket changed.

DSK-57 "Make the icons the same size" (Backlog, branch dsk-57) was assigned to this vm.
Description:
  > The list view is the reference.
Read: runy ticket show DSK-57 -w <workspace>
```

| event | when |
|---|---|
| assigned | a ticket comes to name the vm, or is opened again (taken out of a done column or the archive); it comes with its description and comments. A ticket that is archived or in a done column then is not told |
| comment | a comment the agent was not told, written by someone other than the vm |
| moved | its column differs from the one told, and the last move since was not the vm's (a move records who made it) |
| unassigned | a ticket that named the vm no longer does: its link was changed or cleared, it was deleted, or its workspace was removed. It does not wake a sleeping vm |
| artifact attached | an artifact is attached to one of its tickets by someone other than the vm (Unreleased): its name, latest version and review state |
| artifact version | a new version of an artifact attached to its tickets, by someone other than the vm, with its note (Unreleased). The vm's own version, which asks for a review, is not told |
| artifact review | a verdict on such an artifact, `approved` or `changes requested`, or a change of it, with the version it is on and who gave it (Unreleased) |
| artifact comment | a comment on such an artifact by someone other than the vm or the pipeline, with the version and passage it is on (Unreleased) |
| artifact removed, restored | such an artifact is removed or brought back by someone other than the vm (Unreleased). Neither wakes a sleeping vm |

A ticket's artifacts are those it has attached. An assigned ticket lists the ones that are not removed, each with its latest version, its review state and the command that reads it, and an artifact that is new to the agent is told by its attachment, with its latest version. An artifact attached to several of the vm's tickets is told once per change, naming each of them. Each artifact event ends with the command that reads it (`runy artifact get <id> -o - -w <workspace>`; for a verdict or a comment `runy artifact show`):

```
plan.md v2 (on DSK-57) was reviewed by human:ann@desk: changes requested.
Read: runy artifact show <artifact> -w <workspace>
```

A verdict given with a comment (`runy artifact review --comment`) is told as both.

- **The vm's own writes** (any author `...@<vm>.<host>`, its comments and its moves, its artifacts' versions, comments and attachments) are never told.
- **What was told** is kept on the host with the vm: the version of each workspace's board that the agent's last message was made of. The next message tells what changed since, so a change made while a message is on its way goes in the next one, and a restart or an upgrade of either daemon tells nothing twice and misses nothing. It goes with the vm: deleting the vm deletes it. When the agent's conversation is another one than the record's, or the board no longer has the version recorded (the workspace was made again), everything is told again. A workspace whose copy this daemon drops tells nothing more, not even that its tickets were taken away. A record written by an earlier nightly counts the boards as they are when it is first read as told.
- **One message at a time.** Nothing is sent while the agent has a queued message or is `done`, `failed` or `limited`; the changes add up and go in the next message. A message the agent took is recorded as told.
- **Awake.** A vm whose agent is starting, running a turn, or has queued messages is active (its status's `active` says `agent running`). It does not sleep for idleness and is not put to sleep to make room for another vm, see [The limit](#the-limit).
- **Not readable.** When the host cannot read a vm's agent (the vm's link is down, or its daemon does not answer in time), the vm counts as active for 10 minutes from the first reading that failed: its status's `active` says `agent not readable` and `feed_error` says why. After that it counts as idle again, so a vm whose daemon is gone does not hold a slot for ever. The next reading that succeeds ends it.
- **Deadlines.** Reading a vm's tickets, reaching its daemon, reading its agent and sending to it each have 10 seconds. The pipeline reads its vms apart, at most 8 at once: a vm that is slow to answer holds up only itself.
- **Asleep.** A sleeping vm with a change to tell is asked for, as a page would ask, when `sleep.wake` has `feed` (or its other name `tickets`); the pipeline wakes it within its limit, and the message is sent once it is awake. The journal says `<vm> wanted: comment on DSK-57`.
- A vm whose daemon has no agent of that name gets nothing, and its status says `no agent`.

### When its agent stops

Unreleased (nightly). An agent that is `failed` (its turns kept failing, its program cannot run) or `done` (a limit of its template) no longer works on the vm's tickets. The agent tries a failed turn again by itself first, see [agent-instance.md](agent-instance.md#when-a-turn-fails); the pipeline does not send a message again.

- **On the ticket.** Each ticket of the vm that is not archived or done gets one comment, by `agent:runy@<host>`, that says so, why, and what a person can do. It is written once while the agent stays stopped, also over a restart of either daemon:

  ```
  The agent orchestrator in the vm dsk-57 stopped working on this ticket: it failed (the turn failed: overloaded (4 turns in a row); `restart` tries again). Comment on this ticket to start it again with your comment, or restart it with `runy signal agent.instance/orchestrator restart -m dsk-57`.
  ```

  For `done` it names the limit and says to raise `limits.turns` or `limits.budget_usd` in the template; a comment does not start it again.
- **Starting again.** A comment on such a ticket after the note, by anyone but the vm and the pipeline, sends a failed agent `restart`, and the comment is told to it in the next message. A `restart` by hand, or a raised limit, does the same without a comment. Should it stop again, the tickets get a new note.
- **Not told.** The pipeline's notes are never told to the agent.
- The pipeline's status says it per vm in `stuck`, and the journal has `<vm>: the agent <agent> is failed: <reason>; said on DSK-57` once.

The journal has `<vm> sent to <agent>: DSK-57 assigned, comment on DSK-57` per message and `<vm>: sending to <agent> failed: <reason>` once per reason.

## Its feed

Unreleased (nightly). A pipeline's input is its `feed`: the board, which tells each vm's agent about the vm's tickets (see [Its agent](#its-agent)), or a [task](task.md) that the pipeline runs on the hub and whose program prints the current items, one JSON line each. The pipeline compares each good run with what its vm's agent was told and tells it what is new, changed or gone.

```yaml
kind: task
name: ready_requests
namespace: integrator
spec:
  description: List the open requests labelled ready-to-merge, one JSON line each
  cmd: forge-ready
  args: [--label, ready-to-merge]
  env:
    FORGE_URL: ${ ns._.secret.forge.status.url }
    FORGE_REPO: acme/app
  timeout: 60
---
kind: pipeline
name: integrator
namespace: integrator
spec:
  template: _/devbox
  agent: integrator/integrator
  awake: 1
  sleep: { after: 15m }
  feed:
    task: ${ task.ready_requests }
    every: 5m
```

`feed` is a mapping with one input:

| field | default | meaning |
|---|---|---|
| `board` | `true` when there is no `task` | the board's tickets |
| `task` | none | the task whose runs list the items: `${ task.<name> }` or `${ ns.<namespace>.task.<name> }`, read in the pipeline's namespace |
| `args` | `{}` | with `task`, the parameter values of each run, strings, as the task's `run` signal takes them |
| `every` | `5m` | with `task`, how long after a run ends the next one starts: a number with `s`, `m` or `h`, at least `30s` |

- A pipeline has one input. `feed: { board: true }` and a pipeline without `feed` are the same. `board: true` together with `task` is an error: `` `feed` has one input: `board` or `task` ``.
- A task feed needs `agent`: ``a task feed needs `agent`, the agent its items are told to``.
- `args` that the task refuses (an unknown parameter, a value outside its `enum` or `pattern`) are an error of the pipeline in `runy check`, checked as the task checks a run's values. A daemon that runs such a pipeline finds it at the run, which fails as `not started`.
- `task` is one whole reference, `${ task.<name> }` or `${ ns.<namespace>.task.<name> }`, with nothing around it. A `feed` that is not a mapping, and a key the table does not have, are reported as any spec key of the wrong shape is (``unknown spec field `feed.cmd` ``).
- A changed `feed` applies from the next run. Switching between the board and a task forgets what each agent was told, so the first delivery after the switch tells the whole list.

### A run

Each run is a run of the task, started by the pipeline, and everything [task.md](task.md) says about a run holds: the program runs on the hub, in the task's `cwd`, with its `env`, its `timeout` and its run history. The run's caller is `pipeline:<namespace>/<name>`.

- The first run starts when the pipeline runs; each later one `every` after the previous one ended. A run the task refuses as busy is tried again after `every`, with no backoff.
- The pipeline reads the program's standard output as the list, whatever the task's `output` says. The items are not written to the task's journal line by line: a feed's run journals its standard error and one summary line, `feed run 4f1c2a9b03de: 2 items, 1840 ms`.
- `runy task run <task>` by hand is not the feed's run and changes nothing. `runy task cancel` ends a feed's run, which counts as failed.
- A pipeline that is stopped or idle, or whose namespace is disabled, starts no run. A task that is idle or in a disabled namespace cannot run: `feed.state` is `blocked`, `feed.error` says ``task integrator/ready_requests is idle``, the journal says ``feed: task integrator/ready_requests is idle``, and nothing is compared. The pipeline looks again every 2 seconds, so the first run starts when the task does.
- A run that is `interrupted` (a daemon stop or upgrade, the task stopped) is no failure: nothing is compared, the next run starts when the pipeline and the task run again, and the backoff does not grow.
- Nothing in a vm can start a feed's run. A vm that is granted the feed's task may run it, and such a run is not the feed's. Granting the feed's task to a vm is NOT RECOMMENDED: the vm could keep it busy.

### Items

Each line of standard output is one JSON object; an empty line is skipped.

| key | required | meaning |
|---|---|---|
| `id` | yes | what the item is, stable across runs: 1 to 128 ASCII letters, digits and `.`, `_`, `:`, `/`, `#`, `-`, not starting with `-` |
| `version` | no | a string that changes when the item changes, at most 128 characters, no whitespace or control character. Without it the version is derived from `title` and `text` |
| `title` | no | one line, at most 200 characters, no control character |
| `text` | no | what the agent is told about it, at most 16 KiB. Newlines and tabs are allowed, other control characters are not |
| `url` | no | an `http` or `https` URL, at most 2048 characters |

- A run is good when the program exits 0 and every line is a valid item. The list is its items, in the order printed.
- An empty output from a run that exits 0 is a good run with no items: everything is gone. A program MUST exit non-zero when it cannot read its source, and MUST NOT print an empty list for it.
- At most 500 items, 4 MiB of output and 32 KiB per line.
- A run is invalid, and its list is not used, when a line is not a JSON object, an item lacks `id`, has a key the table does not have, a value of the wrong type or over a limit, or a character the table refuses, or two items have the same `id`. Its error names the first problem with the line's number: ``feed run 4f1c2a9b03de: line 3: `id` is required``, ``feed run 4f1c2a9b03de: line 7: unknown key `vm` ``, ``feed run 4f1c2a9b03de: line 9: id pr-5 is printed twice``, ``feed run 4f1c2a9b03de: line 4: `url` is not an http or https URL``.

### What is told

A task feed tells one vm. While the pipeline has more than one vm, its status's `feed.error` says ``a task feed tells one vm, and 2 vms name this pipeline``, `feed.state` is `blocked` and nothing is sent. `runy check` refuses a pipeline with a task feed that more than one declared vm names.

For its vm, the pipeline compares the last good list with what the vm's agent was told:

| event | when |
|---|---|
| new | an id the agent was not told, or was told and then lost |
| changed | an id it was told with another version |
| gone | an id it was told that the list no longer has. It does not wake a sleeping vm |

An id that a good run no longer lists is taken out of the agent's record at that run, and its gone is owed to the agent until a message tells it. When the id comes back before that, the gone is dropped and only `new` is told; when it comes back after, it is `new` as well. Either way it comes with its whole text, even at the version it had.

Delivery follows the rules of [Its agent](#its-agent):

- **One message for the difference.** Each delivery is one message with every event since the last. An item that changed twice is told once with its latest version; an item that came and went between two deliveries is not told.
- **One message at a time.** Nothing is sent while the agent has a queued message or is `done`, `failed` or `limited`. A message the agent took is recorded as told. A vm that is not ready is told nothing; the changes add up.
- **Awake.** A sleeping vm with a new or changed item is asked for when `sleep.wake` has `feed`; the pipeline wakes it within its limit and sends once it is awake. The journal says `integrator wanted: pr-5 new`.
- **A stopped agent.** A new or changed item sends a `failed` agent `restart` and is told to it in the next message. Each item id at each version restarts it at most once. A `done` agent is not restarted. A task feed has no tickets to write a note on, so a stopped agent is in the pipeline's status (`stuck`), its journal once, and `runy ps`: the summary ends with `· integrator: agent failed`.

### The message

```
[feed integrator of integrator@desk] 3 items: 1 new, 1 changed, 1 gone.

pr-9 "Bump the parser" is new (version 1c2d3e4).
  > Labelled by ann.

pr-5 "Make the icons the same size" changed (version 3f9c2a1, was 0b7e2d9).
  > Labelled by ann. Head 3f9c2a1 on branch icons.
Link: https://forge.example.com/acme/app/pulls/5

pr-8 is gone.

Read the list: runy feed
```

- The message begins with `[feed <pipeline> of <vm>@<host>]`, then the counts, then one block per event.
- A block is the id, the `title` in quotes when there is one, the event, and the version in parentheses when the item has a `version`. An item whose version is derived shows none: `pr-5 "Make the icons the same size" changed.`
- `text` is always quoted: every line of it is prefixed with `  > `, so no line of an item reads as a line of runy's own. `url` follows as `Link: <url>`.
- A message holds at most 64 KiB. When the events do not fit, texts are cut from the last event back, each cut one ending with `  > [cut: runy feed <id> prints the whole text]`, and the events that still do not fit are named in one line: `and 12 more: pr-31 new, pr-32 new, ...`. Every event is recorded as told all the same.
- The first delivery to an agent that was told nothing is the whole list, said so: `[feed integrator of integrator@desk] the whole list, 2 items.`, each item `is in the list`.

`runy feed` reads the list, in a vm and on the hub, see [cli.md](../cli.md#runy-feed).

### Signals

| signal | meaning |
|---|---|
| `{"feed":{"run":true}}` | starts a feed run now, unless one is going. It starts the backoff of a failing feed again; `feed.failures` and `feed.error` stay until a good run. On a board pipeline it is refused: ``run: pipeline tickets is fed by the board, which has no runs`` |
| `{"feed":{"retell":true}}` | tells the agent of each vm of the pipeline the whole current list again in its next message, as a first delivery is told |
| `{"feed":{"retell":{"vm":"integrator"}}}` | tells only that vm's agent |
| `{"feed":{"retell":{"vm":"integrator","ids":["pr-5"]}}}` | with a task feed, tells only those items again, as in the list |

A retell works for the board too, where it tells the vm's tickets again as assigned. `ids` on a board pipeline is refused: ``retell: `ids` is for a task feed; the board tells a vm's tickets again as a whole``. A retell that names a vm the pipeline does not have running is refused: ``retell: pipeline integrator has no running vm sandbox``. A retell does not wake a sleeping vm, though an item that is new or changed since still does. A retell is not kept: one asked for just before a daemon restart is lost. Any other signal is ignored.

### What is kept

- **The last good list** is kept in the hub's state with the pipeline, with the run it came from. After a daemon restart or upgrade it is the list, shown by `runy feed` and the status, and it is compared with each agent's record at once, so what was owed before the restart is told without waiting for a run.
- **What each agent was told** is kept on the hub with the vm: the id and version of each item, and the agent's conversation they were told to. A restart or an upgrade of either daemon tells nothing twice and misses nothing.
- When the record has a conversation and the agent has another or none, the agent is told the whole list. Deleting the vm deletes the record. A pipeline that switches inputs forgets it, and so does a vm that joins another pipeline; a vm that only leaves its pipeline is told nothing more, and its record goes when it joins one again or is deleted. Removing the pipeline forgets its last list.
- The task's program keeps no state.

### Failures

A run fails when the program exits non-zero, is killed at its timeout, is cancelled, cannot be started, or prints an invalid list. A failed run:

- keeps the last good list. Nothing is told and nothing is gone because of it;
- is a journal line of the pipeline, `feed run 4f1c2a9b03de failed: exit status 1: <the last line of standard error>`, once per reason;
- puts the next run off: after `every`, then twice as long each time it fails again, up to the larger of `every` and one hour. A good run, a changed `feed` and `{"feed":{"run":true}}` start the count again.

The pipeline stays running and goes on putting its vm to sleep and waking it. Its status's `feed.state` is `failing`, and `runy ps` shows it in the summary.

## The limit

`awake` counts its vms that are awake or waking. A request for a sleeping vm (a page, ssh, `runy -m`, `runy vm wake`, Keep awake) is granted at once below the limit. At the limit the vm idle longest that is ready, not kept awake and not active (an open session, its agent at work, a busy cpu) is put to sleep for it, even within `sleep.after`; the journal says `<vm> put to sleep for <waker> (idle 12m)`. When every awake vm is active or kept, the waker waits: its status's `wanted.waits` says `waits for a slot: <vm> and <vm> are working`, a page that waits says the same, and the journal has `<waker> waits: 2 of 2 awake and active` once. It is granted as soon as a slot frees. `runy vm wake --force` goes over the limit.

When `awake` is lowered, or a new vm joins at the limit, the idle vms over the limit are put to sleep, idlest first, once they have been idle for two minutes. A working vm is never interrupted: it sleeps once it is idle.

## Status

```json
{
  "state": "running", "template": "devbox", "summary": "2 of 2 awake, 1 asleep, 1 waiting",
  "awake": { "limit": 2, "now": 2 },
  "feed": { "input": "board" },
  "vms": [
    { "vm": "dsk-57", "resource": "_/vm.instance/dsk-57", "state": "awake", "active": "ssh", "idle_since": null, "sleeps_at": null, "kept": null },
    { "vm": "dsk-41", "resource": "_/vm.instance/dsk-41", "state": "asleep", "since": 1797260000000, "how": "pause", "by": "idle 30m" },
    { "vm": "dsk-59", "resource": "_/vm.instance/dsk-59", "state": "waiting", "wanted_by": "a page on web.dsk-59.desk.localhost", "waits": "waits for a slot: dsk-57 and dsk-58 are working" }
  ]
}
```

| field | meaning |
|---|---|
| `summary` | what `runy ps` shows: `<n> of <limit> awake`, then how many are asleep and waiting, and `sleep off` with `sleep.after: never`. (Unreleased) With a task feed it adds the feed, `1 of 1 awake · feed 2 items, 3m ago` (`just now` under a minute), `feed failing: exit status 1 (3 runs)`, `feed blocked: <why>`, or `feed running` and `feed waiting` before a first good run, and a stopped agent, `· integrator: agent failed` |
| `feed` | (Unreleased) `{ "input": "board" }`, or the task feed's state, see below |
| `awake` | `{ limit, now }` |
| `vms[].state` | `awake`, `sleeping` (being put to sleep), `asleep`, `waiting` (asked for, no slot yet) or `waking` |
| `vms[].active` | what keeps an awake vm active now (`ssh`, `runy -m`, `cpu 34%`, `agent running`, `agent idle, 1 queued`, `agent not readable`), else `null` |
| `vms[].idle_since`, `vms[].sleeps_at` | unix ms of an idle vm's last activity and of when it sleeps, else `null` |
| `vms[].kept` | `{ until }` while a person keeps it awake |
| `vms[].since`, `how`, `by` | of a sleeping vm |
| `vms[].wanted_by`, `waits` | who asked for a sleeping vm and why it waits |
| `vms[].told` | with a task feed, `<n> of <m> items` the vm's agent was told at their current version (Unreleased) |
| `vms[].tickets` | the ids of its tickets, comma-separated (Unreleased) |
| `vms[].agent` | its agent's state as last read, `no agent`, or `null` while it sleeps or without `agent` (Unreleased) |
| `vms[].pending` | the changes not told yet (Unreleased) |
| `vms[].delivered` | unix ms of the last message the agent took (Unreleased) |
| `vms[].feed_error` | why the last reading or sending failed (Unreleased) |
| `vms[].stuck` | why its agent no longer works on its tickets and on which tickets that was said: `the agent orchestrator is failed: <reason>; said on DSK-57`, else `null` (Unreleased) |

(Unreleased) With a task feed, `feed` is:

```json
{
  "feed": {
    "input": "task", "task": "integrator/task/ready_requests", "state": "ok",
    "items": [
      { "id": "pr-5", "version": "3f9c2a1", "title": "Make the icons the same size" },
      { "id": "pr-8", "version": "77aa01c", "title": "Fix the login redirect" }
    ],
    "last_run": { "id": "4f1c2a9b03de", "at": 1797260000000, "took": 1840, "result": "ok", "items": 2 },
    "last_good": 1797260000000, "next": 1797260300000, "failures": 0, "error": null
  }
}
```

| field | meaning |
|---|---|
| `feed.input` | `board` or `task` |
| `feed.task` | the task's id, `<namespace>/task/<name>` (`_` for the top level) |
| `feed.state` | `ok`, `running`, `failing` (the last run failed), `waiting` (no good run since the start) or `blocked` (the task cannot run, or the pipeline has more than one vm) |
| `feed.items` | the last good list without `text`: `{ id, version, title }`, `version` being `null` when derived. `runy feed` prints the texts |
| `feed.last_run` | `{ id, at, took, result, items }`; `id` is the task's run id, twelve hex digits; `result` is `ok`, `exit <n>`, `signal <n>`, `timed out`, `cancelled`, `interrupted`, `busy`, `invalid` or `not started` |
| `feed.last_good`, `feed.next` | unix ms of the last good run and of the next run |
| `feed.failures`, `feed.error` | failed runs in a row and the last one's error, or why the feed is blocked |

`${ pipeline.<name> }` has no default value. (Unreleased) A pipeline takes the `feed` signals, see [Signals](#signals), and ignores any other. Before, it ignored all.

The journal has one line per decision: `<vm> asleep after 30m idle (pause, 3s)`, `<vm> woken: a page on <name>`, `<vm> put to sleep for <waker> (idle 12m)`, `<waker> waits: 2 of 2 awake and active`, and `putting <vm> to sleep failed: <reason>`.

## Its life

| the pipeline | its vms |
|---|---|
| is stopped (`runy stop`) or its namespace is disabled | stay as they are, and no vm is put to sleep. (Unreleased) No feed run starts. A sleeper that is asked for wakes without a limit, and its journal says why. Each vm's `pipeline` status says `stopped` with the note `pipeline <name> is stopped: never sleeps` |
| is removed, or was never declared | the same, with the state `missing` and the note `pipeline <name> is not declared: never sleeps` |
| `awake` is lowered | idle vms are put to sleep down to the limit, see [The limit](#the-limit) |
| `sleep` changes | from the next decision. A sleeper stays as it sleeps |
| `feed` changes | (Unreleased) from the next run. A switch between the board and a task forgets what each agent was told |
| `template` or `vm` changes | (Unreleased) `vm` reaches each vm that takes it when the vm is idle, see [vm-instance.md](vm-instance.md#held-changes). `template` applies to new vms; a vm stays with the template it was made from. Before, both applied to new vms only |
| the daemon restarts or is upgraded | it rebuilds its view from its vms. Sleepers stay asleep with their names served, and idleness is counted again from the start |

## New vms for tickets

`runy vm run --ticket` and the console's New VM… on a ticket join the checkout's pipeline: the vm's spec gets `pipeline: <name>` and its `template` when the request names none. (Unreleased) The pipeline's `vm` keys are no longer copied into the document: the vm reads them from the pipeline at each render. A vm made before holds the copied keys as its own, which win over the pipeline's. With several pipelines in the checkout the command needs `--pipeline <name>`; `--no-pipeline` joins none. See [cli.md](../cli.md#runy-vm).

(Unreleased) A pipeline that a `vm.instance` declared in a resource file names in its `pipeline` key is that vm's home, such as an integrator's that holds one long-lived vm, and not a default for a ticket's vm: without `--pipeline` the command chooses among the other pipelines, and with exactly one it joins that one. When several remain, the refusal names only them (`this checkout has the pipelines <names>: name one with --pipeline, or none with --no-pipeline`). When every pipeline is such a home, the rule is the one above over all of them. A vm made for a ticket is an applied document and makes no pipeline a home. A home is still joined when named. The console's New VM… picks the first pipeline that is no home, else the first.

(Unreleased) A pipeline with a task feed tells its vm no tickets, so a ticket's vm never joins it: without `--pipeline` it is not chosen, and `--pipeline integrator` is refused with ``pipeline integrator is fed by a task, so it tells its vm no tickets; name another pipeline, or none with --no-pipeline``.
