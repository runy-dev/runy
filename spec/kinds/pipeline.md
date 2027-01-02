# pipeline

Scope: the vms of a checkout that share a role, such as the vms made for tickets. A pipeline puts the idle ones to sleep, wakes them on demand within a limit of how many are awake at once, and (Unreleased) gives each of its vms the settings of the role: its `vm` block. (Unreleased) Its input is a feed, the board or a task that lists items, which it tells to its vms' agent. Without `group` it creates and deletes nothing. (Unreleased) With `group` it routes: it takes the ready tickets or the feed's items group by group, makes a vm for each group and retires the ones it made, see [Routing](#routing).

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
| `pools` | none | (Unreleased) the [vm.pool](vm-pool.md)s its vms come from, in order of preference, each with the labels of the tickets it is for. It takes the place of `template`, `max_vms`, `awake`, `sleep`, `retire` and `pool`, which are then keys of each pool. See [`pools` of a pipeline](vm-pool.md#pools-of-a-pipeline) |
| `template` | required without `pools` | the `vm.template` a new vm for a ticket is made from, `<name>` in the pipeline's namespace or `<namespace>/<name>`. (Unreleased) A vm that names the pipeline and nothing its machine is made from takes it too, see [Which vms take them](#which-vms-take-them) |
| `vm` | `{}` | (Unreleased) the settings of the role, which every vm of the pipeline made from a template takes, see [Its vm settings](#its-vm-settings). Before, instance keys that were copied once into a new vm for a ticket where it did not set them |
| `awake` | `2` | how many of its vms may be awake at once. A whole number, 1 or more |
| `sleep.after` | `30m` | how long a vm is idle before it sleeps: a number with `s`, `m`, `h` or `d`, or `never`, which turns sleeping for idleness off |
| `sleep.how` | `pause` | `pause` or `stop`. A pause falls back to a stop when the driver cannot pause or the pause fails |
| `sleep.wake` | `[feed, routes, ssh]` | what wakes its sleeping vms: `feed` (a change its agent is to be told, of one of its tickets or of an item of a task feed, see [Its agent](#its-agent) and [Its feed](#its-feed)), `routes` (a page opened on one of its names) and `ssh` (a `CONNECT` to one of its names). `runy -m`, `runy vm wake`, `runy vm keep` and the console's Wake always wake. (Unreleased) `feed` is new; `tickets`, the name it had and the default's first entry before, stays as another name for it |
| `sleep.hold` | `20s` | how long a page opened on a sleeping vm's name is held for the wake before it gets the page that reloads |
| `agent` | none | the `agent.instance` in each of its vms, in the vm's first workspace, that is told about the vm's tickets (Unreleased): `<name>` for one at the top level, or (Unreleased) `<namespace>/<name>` for one in a namespace, the form `runy agent send` takes. Each part is 1 to 63 ASCII letters, digits, `-` and `_`. (Unreleased) Or a mapping, `{ template, model, limits, env }`: the hub delivers the agent into each vm, see [An agent the hub delivers](#an-agent-the-hub-delivers). Without it nothing is told |
| `stages` | none | (Unreleased) the steps a ticket of this pipeline goes through, see [Stages](#stages). It needs `group` and a feed from the board, and replaces `agent` |
| `feed` | `{ board: true }` | (Unreleased) the pipeline's input: the board, or a task whose runs list the items, see [Its feed](#its-feed). With `group`, `board` may be a filter, see [Selecting tickets](#selecting-tickets) |
| `group` | none | (Unreleased) a constant group, or `{ by: <expression> }`: the pipeline routes, see [Routing](#routing). It needs `agent` |
| `max_vms` | required with `group` | (Unreleased) the most vms a routing pipeline keeps. A whole number, 1 or more |
| `retire` | `1d` | (Unreleased) with `group`, how long a vm the pipeline made may have no item, once its last item left while still open, before it is deleted: a number with `s`, `m`, `h` or `d`, or `never`. A vm whose last items closed does not wait for it, see [Retiring](#retiring) |
| `pool` | none | (Unreleased) the vms the pipeline makes serve one group after another, see [The pool](#the-pool). `{ min }`. It needs `group: { by }` and an `agent` the hub delivers |
| `pool.min` | `0` | (Unreleased) how many machines it keeps without work. A whole number, 0 to `max_vms` |
| `transcripts` | `false` | (Unreleased) what its agents did on a ticket is put on the ticket, see [Transcripts](#transcripts). It needs an agent and a feed from the board |

A key that is not in the table, a `template` that is empty, `awake: 0` and a duration that does not parse are errors when the spec is checked. (Unreleased) So are a `feed` that is not a mapping, a key of it the [feed table](#its-feed) does not have, both `board: true` and `task`, a `task` that is not one reference to a task, `args` the task refuses, an `every` that does not parse or is under `30s`, a task feed without `agent`, and, without `group`, a task feed that more than one declared vm names. (Unreleased) For routing: a `group` that is neither a string nor `{ by }`, an expression that does not parse, holds `${` or throws a `ReferenceError` on sample items (a ticket with a parent, one without, and a task item when the feed is a task), `feed.board` keys not in the [filter table](#selecting-tickets), a `columns` entry that names a column of a kind other than `ready`, `group` without `max_vms` (``pipeline tickets: `group` needs `max_vms`, the most vms it keeps (for instance `max_vms: 4`, twice `awake: 2`)``), `max_vms` or `retire` without `group`, a `max_vms` that is not a whole number of 1 or more, a `retire` that does not parse, and a template or `vm` that gives `persistent: true` (``pipeline tickets: a vm it makes would be persistent and could never be retired; drop `persistent` from the template devbox or the pipeline's vm``). Another exception of the expression is a warning, as is reading a field the item does not have (``group: `item.id` is not a field of a ticket; route by `item.key` ``) and a workspace or column the board does not have. So is an `agent` of another form: `` `agent: a/b/c` names the agent.instance in each vm, as `<name>` or `<namespace>/<name>` ``. Where the pipeline names the agent, in its status, its journal and the note it writes on a ticket, it writes the form it was given (`integrator/integrator`). An agent in a namespace that is disabled in the guest is not found, and the vm's status says `no agent`. (Unreleased) For `agent` as a mapping the errors are those of [its checks](#checks-of-a-delivered-agent). The workspace is not a key: a pipeline belongs to its checkout, as its vms do. (Unreleased) So are, for `pool`: a `pool` with a constant `group` (`` `pool` needs `group: { by: <expression> }`: with a constant group the pipeline has one vm, which nothing else could use ``), one without `agent: { template }` (`` `pool` needs `agent: { template: <name> }`: an agent of the vm's own files keeps its conversation from one group to the next ``), a key of it other than `min`, and a `min` that is no whole number from 0 to `max_vms`.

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
| `secrets`, `tasks`, (Unreleased) `reach` | merged entry by entry |
| `contexts` | the contexts the guest daemon loads, replacing the template's list |
| `namespaces` | the namespaces the guest daemon enables, see [vm-instance.md](vm-instance.md#daemon) |
| `hooks.create` | run once per vm, see [vm-instance.md](vm-instance.md#create-hooks-of-a-pipeline) |
| `hooks.start`, `hooks.remove` | run after the template's |
| `hooks.release` | (Unreleased) run in a vm of [the pool](#the-pool) when its group is over, after the template's |
| `hetzner.server_type` | (Unreleased) the server types of its vms, over the template's `hetzner` block, whose other keys stay. Nothing to a vm of another driver |
| `routes`, `metrics`, `journal`, `egress`, `branchable`, `persistent` | as an instance's |

- `template`, `pipeline`, `branch`, `from` and `pack` are refused, an error that makes the pipeline invalid: `` `vm.<key>` is not for a pipeline to set: it makes a vm a pipeline's, or another kind of vm; a pipeline's vm sets `memory`, `cpus`, ... ``.
- A key of a vm that only a template or a single vm gives (`driver`, `image`, `cmd`, `user`, `workdir`, `net`, `ports`, `volumes`, `storage`, `stop_timeout`, `runy`, `ssh`, `daemon`, `workspaces`, `machine`, `smolvm`, `smolcloud`) is ignored with a warning on the pipeline: `` `vm.volumes` is ignored: it comes from the template devbox; a pipeline's vm sets `memory`, `cpus`, `env`, ... ``, and for `machine` `` `vm.machine` is ignored: each vm names its own machine ``.
- (Unreleased) Another key of `hetzner` is ignored with a warning: `` `vm.hetzner.location` is ignored: it comes from the template devbox; a pipeline's vm sets `hetzner.server_type` alone ``.
- Any other key is an error that makes the pipeline invalid: `` `vm.hook` is not a key of a vm ``.
- A literal value of the wrong type in a key it takes is an error on the pipeline with the key's path (`vm.secrets[1] (must be a mapping, found 3)`). The rules a value has to meet once rendered (a namespace name, a grant entry) are reported by each vm that takes it.

These diagnostics are the pipeline's (`` `pipeline/tickets`: ... ``), in the daemon and in `runy check`.

### Which vms take them

A `vm.instance` made from a template whose `pipeline` names a declared pipeline takes its settings, however it was made: declared in a resource file, applied by `runy apply`, or made for a ticket. A vm that names a pipeline and none of `template`, `branch`, `from`, `image`, `smolvm.smolfile` and `driver` is made from the pipeline's `template`, read in the pipeline's namespace, so a declared vm does not repeat it.

- A branch takes its role through its source, whose spec already holds the source's template and pipeline layers. A branch's own `pipeline` gives it the pipeline's sleep and nothing else. When that pipeline has a `vm`, the branch shows ``a branch takes its role from its source; pipeline tickets gives it only its sleep``.
- A vm made from an image or a pack that names a pipeline takes only its sleep, and shows ``pipeline tickets gives its vm settings only to vms of a template; this vm takes only its sleep`` when the pipeline's `vm` is not empty.
- The template is pinned, see [vm-instance.md](vm-instance.md#the-template-is-pinned).

### The layers

A vm's spec is made of three layers, in order: the template, the pipeline, the vm's own document. With `pools` the vm's [pool](vm-pool.md#a-vms-settings) is a layer between the template and the pipeline. A branch has two: its source's spec and its own. Each later layer goes over the earlier ones:

| key | rule |
|---|---|
| a scalar or a block taken whole (`memory`, `cpus`, `routes`, `metrics`, `journal`, `persistent`, `branchable`, `egress`) | the latest layer that sets it wins |
| `env` | key by key; the latest layer's value for a key wins |
| `secrets`, `tasks`, (Unreleased) `reach` | entry by entry, by the resource an entry names; a later layer's entry for the same secret, task or port replaces the earlier one whole, the others are kept. An instance that should only read a port its template lets it write writes an entry for that port with `methods: [GET, HEAD]`. Aliases are checked for clashes after the merge |
| `contexts`, `namespaces` | the latest layer that sets the list replaces it whole |
| `hooks.create` | the pipeline's alone: a template's create hooks are its build's, and an instance does not set hooks |
| `hooks.start`, `hooks.remove`, (Unreleased) `hooks.release` | appended: the template's, then the pipeline's |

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
| assigned | a ticket comes to name the vm, or is opened again (taken out of a column of kind `done` or `cancelled`, or the archive); it comes with its description and comments. A ticket that is closed then is not told |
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
- **Awake.** A vm whose agent is starting, running a turn, or has queued messages is active (its status's `active` says `agent running`). (Unreleased) So is one whose agent waits for work it started in the background (`agent waiting`). Messages queued for an agent that takes none now, one that is `limited`, `failed` or `done`, do not count. It does not sleep for idleness and is not put to sleep to make room for another vm, see [The limit](#the-limit).
- **Not readable.** When the host cannot read a vm's agent (the vm's link is down, or its daemon does not answer in time), the vm counts as active for 10 minutes from the first reading that failed: its status's `active` says `agent not readable` and `feed_error` says why. After that it counts as idle again, so a vm whose daemon is gone does not hold a slot for ever. The next reading that succeeds ends it.
- **Deadlines.** Reading a vm's tickets, reaching its daemon, reading its agent and sending to it each have 10 seconds. The pipeline reads its vms apart, at most 8 at once: a vm that is slow to answer holds up only itself.
- **Asleep.** A sleeping vm with a change to tell is asked for, as a page would ask, when `sleep.wake` has `feed` (or its other name `tickets`); the pipeline wakes it within its limit, and the message is sent once it is awake. The journal says `<vm> wanted: comment on DSK-57`.
- A vm whose daemon has no agent of that name gets nothing, and its status says `no agent`.

### An agent the hub delivers

Unreleased (nightly). Proposal: [0012](../../proposals/0012-pipeline-agent.md). With `agent` as a mapping the pipeline names an [agent.template](agent-template.md) of the hub, and the hub gives each vm of the role its agent. The agent is declared where the pipeline is, and no file of the vm's clone has to declare it.

```yaml
kind: agent.template
name: orchestrator
spec:
  harness: claude
  model: opus
  prompt: |
    You work on the tickets of the workspace ${ workspace.name } that this vm is told about.
    Push through http://${ secret.forge.status.host }/acme/app.git and open a pull request.
  permissions: { mode: all }
---
kind: pipeline
name: tickets
spec:
  template: devbox
  agent:
    template: orchestrator
    model: sonnet
    limits: { budget_usd: 40 }
    env:
      FORGE_REPO: acme/app
```

| key | default | meaning |
|---|---|---|
| `template` | required | the `agent.template` of the hub, `<name>` in the pipeline's namespace or `<namespace>/<name>`, with `_` for the top level. Each part is 1 to 63 ASCII letters, digits, `-` and `_`. Pipelines of several namespaces can so share one template |
| `model` | the template's | another model, as an instance's `model` |
| `limits` | the template's | over the template's `limits`, key by key, as an instance's |
| `env` | `{}` | over the template's `env`, key by key, as an instance's |

An instance's `task`, `cwd` and `labels` are not set: the agent has no first message, since the pipeline tells it its work, and it works in the root of the vm's first workspace.

**The pipeline's agent id.** Where the pipeline reads, tells and restarts its agent, and where it names it (its status, its journal, the note on a ticket), it uses one id: for the string form the name as written, for the mapping the template's name at the top level of the vm's first workspace, `orchestrator` above, also for a template written `<namespace>/orchestrator`. Everything this page says about the agent holds for both forms.

**What is delivered.** For each vm that takes the pipeline's settings (see [Which vms take them](#which-vms-take-them)) the hub delivers two documents into the vm's first workspace, at the top level: the `agent.template` named after the template, with the template's spec, and the `agent.instance` of the same name, with `template` and the mapping's `model`, `limits` and `env`. Neither depends on the namespace of the template or of the pipeline on the hub.

- They are applied documents of the guest's workspace, marked as delivered by the hub. `runy ps` in the vm shows them with `(delivered by the hub)` where an applied document has `(applied)`, and `runy get` says `Source: delivered by the hub` with what delivers it.
- They are sent with every registration of the vm's workspaces, after the contexts and the namespaces, so the agent starts after the create and start hooks have passed. A change of what is delivered is sent when it happens, without closing the link.
- The documents the hub delivers to a workspace become exactly these two. A vm whose pipeline has no `agent` mapping is delivered none. An applied document of the same id is replaced.
- The vm needs `daemon: true`; without it the vm has the warning ``the agent of pipeline tickets needs `daemon: true` ``.
- The instance runs in the guest's daemon as any [agent.instance](agent-instance.md): its program, its conversation, its limits and its signals are the same.
- A delivered document cannot be changed or deleted in the guest, by `runy apply`, `runy delete`, an agent, or from the hub with `-m`: ``agent.instance/orchestrator is delivered by the hub (the `agent` of pipeline tickets on desk); change it there``. Its signals (`send`, `interrupt`, `restart`) and `runy stop` work as for any instance.
- A vm's document cannot set what is delivered: `agent` is not a key of `vm.instance`.

**Rendered on the hub.** The template's spec and the mapping are rendered on the hub, each in the namespace of the document it is written in, when they are delivered: `${ secret.forge.status.host }` in a template of namespace `shared` reads `shared/secret/forge`, and in the mapping of a pipeline of namespace `integrator` it reads `integrator/secret/forge`. The guest gets literal values and evaluates nothing in them again: a `${` that is left in a rendered text is text.

- An expression may read what the hub knows: a secret's `status.host` or `status.url`, `workspace`, another resource's status. `self` is the vm the agent is delivered to, so `${ self.name }` is that vm's name.
- A secret's value is refused, in the prompt, in `env` and anywhere else, see [the checks](#checks-of-a-delivered-agent). A template whose `env` reads a secret's value can still be used by agents on the hub; only its delivery is refused.
- While an expression waits for a status the vm is `Pending` and says what it waits for, as with any expression of its role. Nothing new is delivered, and what was delivered stays.
- A template runs nothing, so one in a disabled namespace can be named and is delivered. When it reads the status of a resource of that namespace, the vm waits: ``shared/secret/forge.status (namespace `shared` is not enabled)``.

**Changes.** A change of the delivered agent follows the rules of [agent.template](agent-template.md#changes), not the hold of the pipeline's `vm`: it is delivered at once, an instance with a running turn takes it when the turn is over, `limits` count at once, and a changed `prompt` is for new conversations, so an instance whose conversation began with another prompt says `template.stale`. The rendered text is what is compared: a value an expression reads that changes, such as a host name, is a changed prompt. One prompt serves every vm of the pipeline: a changed prompt cannot be tried in one vm or on one branch of the repository first. To try one, a second pipeline with another template takes the tickets it is given.

**When it is taken away.** The conversation of a delivered agent lives as long as its vm has it.

- A vm that leaves the pipeline, a pipeline that drops `agent` or changes it to the string form, and a mapping that names a template of another name take the delivered documents away. The hub does so only when the vm is idle in the sense of [held changes](vm-instance.md#held-changes). Until then the change is held: the vm's `status.held` lists `agent`, and `restart` takes it at once.
- Taking the instance's document away deletes its conversation and the messages that wait, as removing any `agent.instance` does. A template of another name is a new instance with a new conversation, and the pipeline tells it the whole list or its tickets as assigned. A template of the same name in another namespace is a changed template: the instance and its conversation stay.
- A pipeline that is stopped still gives its role, and its agent with it. A pipeline that is removed, or whose namespace is disabled, leaves its vms on their last applied settings, the agent among them.
- Deleting the vm deletes the conversation with the machine.

**An agent the vm declares in its files.** A workspace's files win over applied documents: when a source of the guest's workspace declares an `agent.instance` or an `agent.template` with the id of a delivered one, the file's document is the resource and the delivered one is not used. The pipeline tells that agent, since it has the pipeline's agent id, the vm's status has `agent.note`, ``agent declared in the vm's files``, and the pipeline's has `agent_from: files` for the vm. A pipeline that changes from the string `orchestrator` to a mapping whose template is named `orchestrator` so keeps its agent in the vms whose clones still declare it, until the clone drops the file; then the vm runs the delivered one, with a new conversation.

**Branches.** A branch starts from its source's disk, which holds the source's delivered documents and its agent's conversation. It keeps them as a copy, still marked as delivered by the hub, and the hub delivers nothing to it. The copy does not follow later changes of the pipeline's agent.

#### Checks of a delivered agent

`runy check` and the daemon refuse, on the pipeline:

| what | message |
|---|---|
| a key the table does not have | ``pipeline tickets: `agent.task` is not a key of a pipeline's agent (keys: template, model, limits, env)`` |
| no `template` | ``pipeline tickets: `agent.template` is required: the name of an agent.template, as `<name>` or `<namespace>/<name>` `` |
| a `template` of another form | ``pipeline tickets: `agent.template: a/b/c` must be `<name>` or `<namespace>/<name>` `` |
| a `template` that names no `agent.template` | ``pipeline tickets: no agent.template `_/orchestrator` ``, with the namespace it was looked for in |
| a `model` that is not a string, `limits` or `env` that is not a mapping | ``pipeline tickets: `agent.model` is a string``, ``pipeline tickets: `agent.env` is a mapping`` |
| a secret's value in the mapping | ``pipeline tickets: agent.env.FORGE_TOKEN reads the value of secret forge, which a vm never holds; grant the secret to the vm under `secrets` and use its gateway`` |
| a secret's value in the template | ``pipeline tickets: `env.FORGE_TOKEN` of agent.template orchestrator reads the value of secret forge, which a vm never holds; grant the secret to the vm under `secrets` and use its gateway``, with the template as `<namespace>/<name>` when it is of another namespace than the pipeline |

and on a vm whose document sets `agent`: `` `agent` is written by runy and cannot be set: a vm gets its agent from its pipeline's `agent` ``.

### When its agent stops

Unreleased (nightly). An agent that is `failed` (its turns kept failing, its program cannot run) or `done` (a limit of its template) no longer works on the vm's tickets. The agent tries a failed turn again by itself first, see [agent-instance.md](agent-instance.md#when-a-turn-fails); the pipeline does not send a message again.

- **On the ticket.** Each ticket of the vm that is not closed gets one comment, by `agent:runy@<host>`, that says so, why, and what a person can do. It is written once while the agent stays stopped, also over a restart of either daemon:

  ```
  The agent orchestrator in the vm dsk-57 stopped working on this ticket: it failed (the turn failed: overloaded (4 turns in a row); `restart` tries again). Comment on this ticket to start it again with your comment, or restart it with `runy signal agent.instance/orchestrator restart -m dsk-57`.
  ```

  For `done` it names the limit and says to raise `limits.turns` or `limits.budget_usd` in the template; a comment does not start it again.
- **Starting again.** A comment on such a ticket after the note, by anyone but the vm and the pipeline, sends a failed agent `restart`, and the comment is told to it in the next message. A `restart` by hand, or a raised limit, does the same without a comment. Should it stop again, the tickets get a new note.
- **Not told.** The pipeline's notes are never told to the agent.
- The pipeline's status says it per vm in `stuck`, and the journal has `<vm>: the agent <agent> is failed: <reason>; said on DSK-57` once.

The journal has `<vm> sent to <agent>: DSK-57 assigned, comment on DSK-57` per message and `<vm>: sending to <agent> failed: <reason>` once per reason.

### Transcripts

Unreleased (nightly). See [0022](../../proposals/0022-agent-transcripts.md).

With `transcripts: true`, each time a turn of an agent ended, however it ended, its conversation is added to the board's tickets it had in that turn, by `agent:runy@<host>`.

- **The artifact** is a [log](../workspaces.md#the-review) called `transcript-<agent>.txt`, a `/` in the agent's name being a `-`. The first turn makes it and each later one adds a version, with a note such as `turn 3 ended after 4m 38s`. Each agent of a vm has its own.
- **A version** has the conversation since the agent first had the ticket, as far as the agent's [journal](agent-instance.md#journal) goes back, with what it did for other tickets in between. A ticket that goes to another vm gets that vm's conversation as the next version. Of a conversation over 2 MiB the end is kept.
- **Its top** lists the turns with how long they took, how many tools ran and how they ended; the 15 longest steps of 10 seconds or more, a step being a tool or a while in a turn in which no tool ran; and up to 5 tools that ran 3 times or more under the same title. Times are UTC.
- **Left out** are the input and output of tools and the agent's reasoning. A text is cut at 4 KiB. Live secret values are masked by the vm and by the host.
- **A failure** is tried again up to 5 times. Then the pipeline's journal says `<vm>: the transcript of <agent> is not on DSK-57: <reason>`, and the next turn's version has what is missing.
- A turn that still runs is in no transcript.

`transcripts` without an agent, with a task feed, or with another value than `true` and `false` is an error when the spec is checked.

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

Without `group`, a task feed tells one vm (with it, see [Routing](#what-a-routed-vm-is-told)). While such a pipeline has more than one vm, its status's `feed.error` says ``a task feed tells one vm, and 2 vms name this pipeline``, `feed.state` is `blocked` and nothing is sent. `runy check` refuses a pipeline with a task feed and no `group` that more than one declared vm names.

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

## Routing

Unreleased (nightly). A pipeline routes when its spec has `group`: each item of its feed falls into a group, each group has one vm, and the pipeline makes a group's vm when the group has its first item and deletes it when its items are closed, or when it has had no item for a while after its last item left open. Without `group` the pipeline's vms are the ones that name it, a vm is told the tickets whose `vm` link names it, and the pipeline creates and deletes nothing.

```yaml
kind: pipeline
name: tickets
spec:
  template: devbox
  agent: orchestrator
  feed:
    board:
      labels: [agent]
  group:
    by: item.parent ?? item.key
  max_vms: 6
  awake: 2
  retire: 1d
  vm:
    memory: 8192
    cpus: 4
```

Every ready ticket of the checkout's workspace labelled `agent` is routed to `tickets`. A ticket and the other parts of its feature share a group, the parent's stable key. For the first such ticket the pipeline makes a vm named after the ticket, `dsk-57`, claims the ticket for it and tells its agent.

### Groups

`group` is one of:

- a plain string, a constant group: every item is in it, and the pipeline has one vm (`group: landing`);
- `{ by: <expression> }`: a JavaScript expression evaluated for each item, with `item` in scope, whose value is the item's group, see [expressions.md](../expressions.md#a-pipelines-group). It is written without `${ }`; a `${` in it is an error.

The value is a group: a string of 1 to 128 characters, a number being turned into its string. `null` puts the item in no group: it is not routed, not taken and in no conflict, so an expression may filter too. Any other value, an exception, or an evaluation that takes more than 10 milliseconds leaves the item unrouted, listed in the status's `unrouted` with why (``group: DSK-57: the value is an object, not a string``). The expression is evaluated again when the item changes. A group is not a ticket's stable key and not the workspace key in a ticket's identifier.

`item` is, for a ticket:

| field | value |
|---|---|
| `key` | the ticket's stable key |
| `parent` | the parent's stable key, or `null` |
| `labels` | its labels, a list |
| `column`, `kind` | its column's id and kind |
| `priority` | 0 to 3 |
| `links` | its links, `{ branch, pr, worktree, vm, pipeline }`, each a string or `null` |

and for an item of a task feed `{ id, title, url }`. A ticket's identifier and title and a task item's `version` are left out: they change while the item lives, and a group must not move for that.

| `group` | vms |
|---|---|
| `{ by: item.key }` | one per ticket |
| `{ by: item.parent ?? item.key }` | one per feature: a ticket shares its parent's vm |
| `{ by: 'item.labels.includes("docs") ? "docs" : item.key' }` | one vm for the tickets labelled `docs`, one per ticket otherwise |
| `landing` | one vm for every item |

### Selecting tickets

A board pipeline with `group` selects the tickets it routes. `feed.board` is `true` (the default) or a filter:

| field | default | meaning |
|---|---|---|
| `workspaces` | the workspace of the pipeline's checkout | (Unreleased) the workspaces whose boards are read, a list of names or ids as `-w` takes them, see [Several boards](#several-boards). It replaces `workspace`, which named one and is refused now: `` `feed.board.workspace` is `feed.board.workspaces` now, a list: write `workspaces: [<id>]` ``. Which hub takes a ticket is decided by claims, see [Taking a ticket](#taking-a-ticket) |
| `labels` | `[]` | labels a ticket must all have |
| `columns` | every column of kind `ready` | the columns a ticket must be in, by id or title. A column of another kind is refused |
| `assigned` | `false` | (Unreleased) `true`: only the tickets whose `pipeline` link names this pipeline. Refused together with `labels` |

A ticket is selected when the board calls it ready (in a column of kind `ready`, not archived, no holder, no open blocker), it is in one of `columns`, it has every label, and its group is not `null`. A ticket that a vm's principal created is not selected until a principal that is not a vm's has moved it, changed its labels or named its pipeline: a vm does not hand work to the pipelines. With `pools`, a ticket that does not name the pipeline is selected only when an entry of the list [is open to it](vm-pool.md#which-tickets-are-selected).

A ticket's `pipeline` link (see [workspaces.md](../workspaces.md#a-tickets-pipeline)) only selects: a ticket that names a pipeline is selected by that pipeline without its labels, and by no other, and it obeys the same column rule.

(Unreleased) With `assigned: true` the pipeline selects no ticket that names no pipeline, so it is in no conflict with another over one. `columns` and `workspaces` keep their meaning. `runy check` reports `assigned` with `labels` as ``` `feed.board.assigned` takes only the tickets that name the pipeline, so `feed.board.labels` selects none: keep one of the two ```.

```yaml
feed:
  board: { assigned: true }
```

#### Several boards

(Unreleased) A pipeline takes tickets from every board that `workspaces` lists, and from no other: the board of its own checkout is read when it is in the list. An empty list and a name written twice are errors.

```yaml
feed:
  board:
    workspaces: [ws_k3v9q2m7xw4p, ws_b6t2n8r5yc3h]
    assigned: true
```

- `labels`, `columns` and `assigned` hold for all the boards.
- The boards share one queue: the more urgent priority first, then the group that has waited longest, then the order of the list. `max_vms`, `awake` and the pool's `min` and `max` count over all of them.
- A board needs no checkout on the hub. The pipeline and its stages are published on each board it reads, with that board's columns.
- A board is skipped, and the others go on, when it is not found, not synced to this computer yet, cannot be read or is in the trash, when it lacks a column that a stage or `columns` names, when it is in the list already under another name, or when an earlier board of the list has its ticket key. Nothing new is taken from it. The tickets the pipeline holds there keep their vms, and what is published there stays. It is read again once the reason is gone.
- The status lists `boards`, each with its `name`, `workspace`, `title`, `key`, `state` (`read` or `skipped`) and `why`. A skipped board is a warning of the pipeline; when all are skipped it is its error.
- A board that is taken out of the list gives no more tickets. Those the pipeline holds there stay with their vms until they end.

### Taking a ticket

The pipeline takes a selected ticket by claiming it for its group's vm. The claim is an ordinary [claim](../workspaces.md#claims): its principal is `agent:runy@<vm>.<host>`, its custodian is the hub, and its note is `routed by pipeline tickets`. The take is written when the group's vm exists; a group still waiting for its vm has taken nothing. (Unreleased) With the claim, in one write, the hub writes the ticket's `pipeline` link when it has none. A ticket that came to name another pipeline in the meantime is not taken.

- **First wins.** On one hub a ticket held already cannot be taken. Two hubs that take one ticket before they meet both succeed locally; after they sync the earlier claim holds, and the other hub removes its own as `yielded`. Two hubs never both keep a ticket.
- **The vm works under it.** The vm may edit, move, link and finish the ticket, and any principal of the vm may release or finish the take (`runy ticket release`, `runy ticket done`).
- **A person takes over.** A steal ends the take as `stolen`.
- **A vm that is deleted** loses its takes: they are released as `abandoned`. One that is made again keeps them.
- **A ticket that was dropped comes back.** A ticket that is open, that nobody holds and whose last attempt was a take of this computer's pipelines, or by one of the pipeline's vms, that ended as `abandoned` is taken again whatever open column it is in, by the vm of its group. Its labels, its links and its blockers count as for a new one. Outside the columns the pipeline takes tickets from no vm is made for it: when the group has none, a person moves the ticket to a column of kind `ready` to get one. A take that ended as `done` is not taken back, so work handed over for review is not done again, unless the ticket was closed after it and opened again; that one may get a new vm, except in a column of kind `backlog`. A ticket that was released, stolen or handed over stays where it is.
- **Done.** The pipeline releases a take of a ticket that is archived or moved to a column of kind `done` as `done`, and of one that is cancelled or a duplicate as `cancelled` or `duplicate`.

**Routing follows the holder.** A ticket held by a principal of one of the pipeline's vms is that vm's item until the claim ends, whatever column it is in and whatever its group is now. A ticket held by anyone else is not routed and makes no vm; the status lists it under `held_elsewhere` with its holder. A ticket that comes back to ready with no holder is selected afresh.

**Several pipelines.** A ticket that two or more routing pipelines of one hub select, and that names none of them, is taken by none: each pipeline's status lists it under `conflicts`, and `runy ticket show` says ``selected by the pipelines tickets and review on desk: name one with `runy ticket link DSK-57 --pipeline <name>` ``. A hub counts the routing pipelines of a workspace across all its checkouts: when two checkouts of one workspace declare a routing pipeline of the same name, the one in the checkout registered first routes, and the other shows ``pipeline tickets does not route: checkout <name> on this hub routes this workspace with a pipeline of the same name``.

**When the pipeline stops.** A pipeline that is stopped, or whose namespace is disabled, keeps the takes it made: its vms go on working. It takes nothing new, makes no vm and retires none. A pipeline that is removed, or loses its `group`, releases its takes with the outcome `unrouted`. The vms it made stay, shown as ``made by pipeline tickets, which no longer routes``, until a person deletes them. (Unreleased) The tickets it took keep their `pipeline` link, whether it is stopped, loses its `group` or is removed. While it is so, a ready ticket that names it is taken by no pipeline, and the console says why.

**When `group` changes.** A held ticket stays with the vm that holds it. Only tickets not yet taken fall into their new groups.

**A ticket's vm wins.** A ticket whose `vm` link is set is pinned: it is told to that vm as without routing and is not selected, whatever its `pipeline` link says. `runy vm run --ticket` and New VM… keep working; in a routing pipeline such a vm counts against `max_vms`, has no group and is never retired. Clearing the `vm` link lets the ticket be selected again.

### The vm of a group

A group's vm is a `vm.instance` that names the pipeline and states its group in its `group` key (see [vm-instance.md](vm-instance.md#a-vm-of-a-pipeline)). The pipeline finds a group's vm by that key, never by the vm's name. A declared vm that gives `group` itself is its group's vm, and the pipeline makes none for that group.

When a group with an item has no vm, the pipeline makes one:

- an applied document in the pipeline's namespace with `pipeline`, `group` and the pipeline's `template` written into it, as `runy vm run --ticket` makes one. The document records that the pipeline made it: `runy ps` shows ``made by pipeline tickets``, and only such a vm is ever retired;
- named, once, after the identifier of the ticket it is made for (`DSK-57` makes `dsk-57`), the item's `id` for a task item, or the group for a constant group: in lower case, every run of characters that is not a letter or a digit made one `-`, leading and trailing `-` removed, at most 63 characters. A name that a `vm.instance` of the namespace or a machine of the driver already has becomes `<pipeline>-<name>`, cut to 63 characters, then `-2`, `-3` and so on;
- with `RUNY_GROUP`, and with `RUNY_TICKET`, `RUNY_TICKET_ID` and `RUNY_TICKET_BRANCH` of the ticket it is made for. Another ticket of the same group comes later through the feed;
- as a waker: making a vm takes an awake slot within `awake`, and waits for one as a wake does.

### How many vms

`max_vms` is required with `group`: a whole number, 1 or more, of the vms the pipeline keeps, made, declared and made by `runy vm run --ticket` alike. `awake` keeps its meaning. With `pools` both are limits of each [pool](vm-pool.md), a queued group has a reason for each pool that is open to it, and a pool whose provider cannot make a machine is passed over, see [Which pool a group gets](vm-pool.md#which-pool-a-group-gets).

A group with an item and no vm is queued. The status's `queued` lists it with its items, since when, and why: `max_vms (6 of 6)`, `no awake slot`, `the name dsk-57 and tickets-dsk-57 are taken`, or `making the vm failed: <error> (next try in 4m)`, a failure being tried again after a minute, then twice as long each time up to an hour. On the hub that queues it, `runy ticket show` says ``queued for pipeline tickets on desk: max_vms (6 of 6)``. A queue is not written to the board. Queued groups are served in the order of `runy ticket next`, by each group's most urgent ticket: priority 1, 2, 3, then none, then column order, position and id.

When a group is queued at `max_vms` and one of the vms the pipeline made has no item, is idle and would not be retained, the one whose last item left longest ago is retired at once: `retire` is a grace period only while slots are free. A vm whose last items closed goes as soon as it is idle anyway.

### Retiring

A vm the pipeline made is deleted once its group has no item: at once when its items closed, after `retire` when its last item left while still open.

- A group has an item while a ticket held by a principal of its vm is not closed (archived, or in a column of kind `done` or `cancelled`), while a selected ticket falls into it and waits to be taken, or while a task feed's last good list has an item in it.
- An item closes when its ticket is closed: done, cancelled, a duplicate or archived, or, of a task feed, when it is gone from the feed's last good list. When the vm's last items closed, the vm is retired as soon as it is idle, whatever `retire` says. A vm's last items are the tickets whose claims by a principal of the vm ended last, or have not ended: a claim that one of its agents keeps on a ticket that is closed makes that ticket one of them, and closed.
- An item leaves open when its ticket's claim ends while the ticket is not closed (released, taken over by a person, moved out of the selected tickets and released, regrouped), or when a task item falls into another group. When the vm's last item left open, the vm may have no item for `retire` before it is deleted. The time counts from the moment the last item left, and an item that comes back stops it. After a daemon restart the time counts afresh, and a vm of a task feed whose items left before the restart waits `retire`.
- Only a vm the pipeline made is retired. A declared vm, or one made by `runy vm run`, is never deleted by the pipeline.
- A vm is retired only when it is idle in the sense of [held changes](vm-instance.md#held-changes), or asleep. A sleeping vm is never woken to be retired.
- A vm is retained, and its status says why, while a ticket that is not closed names it: its `vm` link (``retained: DSK-60 is linked to it``), or a claim a principal of it holds (``retained: agent:orchestrator@dsk-57.desk holds DSK-57``). A claim or a link on a closed ticket keeps nothing. What the vm's disk holds is not read: commits that no remote has, uncommitted changes and stashes are deleted with it.
- Claims and links are read from the board, without waking the vm.
- To retire, the pipeline stops delivering to the vm, checks that it is still idle, its group, why its items left and the claims once more, and deletes it if all still allow. Retiring is a `runy vm rm` of the vm: its remove hooks run and its disk is deleted. The journal says why: `retired dsk-57: DSK-57 is done`, `retired dsk-57: DSK-57 archived`, `retired dsk-57: DSK-57 is cancelled`, `retired dsk-57: DSK-57 is a duplicate of DSK-12`, `retired pr-5: pr-5 left the feed`, or `retired dsk-57: no item for 1d`.
- A vm retained for more than a week is listed first in the status and in `runy ps`: `1 retained for 9d`.

`runy vm rm --purge` of a vm whose group still has items deletes it all the same: its takes are released as `abandoned`, those in a column the pipeline takes tickets from are selected again, and the group gets a new vm when a slot is free. The others wait for a person to move them there. Without `--purge` it is refused while it holds a ticket that is not closed.

### The pool

Unreleased (nightly). See [0021](../../proposals/0021-vm-pool.md).

With `pool`, the vms the pipeline makes are slots: `<pipeline>-<n>`, the lowest number that is free. A slot serves one group at a time and is not deleted when that is over. Declared vms, vms of `runy vm run --ticket` and vms the pipeline made without a `pool` are no slots and keep the rules above. All of them count towards `max_vms`.

| `slot.state` | meaning |
|---|---|
| `idle` | clean, without a group. Only such a slot gets one |
| `starting` | it has a group. Its machine is started again, and its start hooks run with the group's env |
| `serving` | its agent is told its items |
| `releasing` | its group is over. The release hooks run |
| `clearing` | they passed. Its agent is taken away, with its conversation |
| `unclean` | they failed. It waits for a person |

- **Release.** Where the pipeline would [retire](#retiring) the vm, it releases the slot. `hooks.release` run in the machine with the vm's env, `RUNY_RELEASE` (`closed`: its last items closed; `left`: its last item left open) and `RUNY_RELEASE_WHY`, within 10 minutes in all. Then the agent is taken away, and the vm loses its `group`, `RUNY_GROUP`, `RUNY_TICKET`, `RUNY_TICKET_ID` and `RUNY_TICKET_BRANCH`.
- **Again.** Hooks that were cut short, by a stopped or upgraded daemon, run again from the first one, possibly while the earlier run still ends in the machine.
- **Assignment.** A waiting group gets an idle slot before a vm is made for it, and before a slot whose machine cannot be made yet: a machine that is ready first, one of the first server type before another.
- **Unclean.** Hooks that fail or do not end in time leave the slot `unclean`: it keeps its env and its agent, has no group, gets none, and is never deleted by the pipeline, also when `pool` is taken out. `runy signal pipeline/<name> '{"pool":{"retry":"<vm>"}}'` runs the hooks again, `'{"pool":{"clear":"<vm>"}}'` takes it as clean, and `runy vm rm` deletes it. Each is refused for a vm that is no unclean slot: `pool: tickets-1 is serving, not unclean`.
- **The floor.** `pool.min` machines are kept, whatever the feed selects. Busy, idle and unclean slots count. A machine that cannot be made is tried again about once a minute, and the wait does not grow. This holds for the machine of every slot, also of one a group waits for.
- **Above it.** An idle slot above `min` is deleted after `retire`; one whose machine is billed by the started hour, in the last 10 minutes of an hour.
- **Server types.** Of a list, the first type is the preferred one: `min` counts and is filled with it alone. A machine of a later type is made only for a group that waits. It serves group after group, and is deleted when it is idle in the last 10 minutes of its paid hour, whatever `retire` says. A slot that does not serve is not moved to another type.
- **Without `pool` again.** A slot is a vm the pipeline made, and is retired as one.

### What a routed vm is told

A routing board pipeline tells each of its vms the tickets that are its items: those a principal of the vm holds, and those whose `vm` link names it. A routed ticket is told as `DSK-57 "..." (Ready, branch dsk-57) was routed to this vm.` A ticket that stops being the vm's item (released, stolen, closed) is told as unassigned. In every pipeline fed by the board, a ticket that is cancelled or a duplicate is told as that, so that the agent drops the work: `DSK-57 is cancelled, not done: stop working on it.` or `DSK-57 is a duplicate of DSK-12, not done: stop working on it.`

With `group`, a task feed may have several vms: each is told the items of its group. A task item whose group changes is gone to the old vm and new, with its whole text, to the new one. `runy feed` in a vm of a routing pipeline prints that vm's items, see [cli.md](../cli.md#runy-feed). `vms[].told` counts the vm's items its agent was told at their current state.

(Unreleased) In a pipeline with `stages` the message about a ticket names the stage in place of the column and says whether the agent is to act:

- `It is yours to work on. When it is ready to go on (to Human Review): runy ticket mv DSK-57 next -w ws_...`
- `It is not yours to act on in Human Review: a person has to approve change.diff.`

A change of stage is told when the stage it left or the one it came to has the agent: `DSK-57 "..." was sent back from Human Review to Work by human:ann@desk.` It starts a turn only when the ticket came to the agent's stage. The agent's own moves are not told to it.

## Stages

(Unreleased) `stages` is a list of 1 to 20 steps in the order a ticket goes through them. Each has a column of the board, so that the board still shows where a ticket is, and says who acts there.

```yaml
kind: pipeline
name: tickets
spec:
  template: devbox
  group: { by: item.key }
  max_vms: 4
  feed: { board: { assigned: true } }
  stages:
    - { name: work, title: Work, status: doing, agent: { template: coder } }
    - { name: approval, title: Human Review, status: review, approve: change.diff, back: { to: work } }
    - { name: merge, title: Ready to Merge, status: review, waits: landing, back: { to: work } }
```

| key | default | meaning |
|---|---|---|
| `name` | required | what the document and the commands call the stage: 1 to 63 ASCII letters, digits, `-` and `_`, unique in the pipeline. `next` and `back` are refused |
| `title` | the name | what people read |
| `status` | required | the column its tickets are in: `doing`, `review`, or the id or the title of a column of one of these kinds |
| `agent` | none | the agent that works in it, `{ template: <name> }` with the keys of [an agent the hub delivers](#an-agent-the-hub-delivers) and `fresh` |
| `agent.fresh` | `false` | `true` begins a new conversation each time a ticket comes into the stage, see [Several agents](#several-agents) |
| `approve` | none | the name of an artifact of the ticket. A person has to approve its latest version before the ticket goes on |
| `back.to` | none | the name of an earlier stage, where a ticket goes when it is sent back |
| `back.rounds` | none | how often the stage's agent may send a ticket back before a person decides, 1 to 100. Only for a stage with an `agent` |
| `waits` | none | the pipeline whose turn it is there, `<name>` or `<namespace>/<name>`, see [Handing a ticket to another pipeline](#handing-a-ticket-to-another-pipeline) |

A stage has at most one of `agent`, `approve` and `waits`. A stage with none of them is one where a person acts.

At least one stage of a pipeline has an `agent`, and each stage has an agent of its own: two stages with the same agent are an error. `agent` beside `stages` is an error.

The stages of one column follow each other: a stage of another column cannot be between them, because a ticket that is moved by hand to a column goes into the first stage of that column.

`runy check` reports all of this. Whether the board has the column of a stage is known only to the daemon: the pipeline's status then has `route_error`, such as ``stages: the board has no column `Checks`, the status of the stage review``. Until it is repaired the pipeline takes no new ticket, moves none, and leaves its last published stages in the document.

A pipeline without `stages` works as described in the other sections.

### How a ticket moves

The daemon of the pipeline moves the tickets that its vms hold for it. It reads the document and compares, so a daemon that was away does the same as one that was not.

1. A ticket the pipeline takes goes into the first stage and its column, in the write that takes it.
2. In a stage with `approve`, once a person approved the artifact, the ticket goes to the next stage. After the last stage it goes to the first column of kind `done`. An approval by an agent does not count.
3. When changes are requested on that artifact, the ticket goes to the stage `back.to` names. One request sends a ticket back once: when the agent hands it on again, it stays in the approval until a person says something new. Without `back` it stays.
4. A ticket behind an approval that no longer holds, because a new version was added, goes back to the stage of the approval.
5. A ticket that was moved to another column goes into the first stage of that column. A ticket that is moved to a column no stage has is in no stage.

An artifact with that name must be attached to the ticket. When several have it, all have to be approved.

A stopped pipeline moves nothing. Its stages stay published, and people can still move its tickets by them.

### Several agents

(Unreleased) When several stages have an `agent`, the hub delivers all of them into the ticket's vm, into the same first workspace. They share its files, so what one agent left there is what the next one finds.

```yaml
stages:
  - { name: work, title: Work, status: doing, agent: { template: coder } }
  - name: agent-review
    title: Agentic Review
    status: doing
    agent: { template: reviewer, fresh: true }
    back: { to: work, rounds: 2 }
  - { name: approval, title: Human Review, status: review, approve: change.diff, back: { to: work } }
  - { name: merge, title: Ready to Merge, status: review, waits: landing, back: { to: work } }
```

**Who is told.** A message about a ticket goes to the agent of the stage the ticket is in. In a stage without an agent it goes to the agent of the stage `back` names, else to the nearest agent before it. An agent hears nothing of a ticket while it is another agent's. When the ticket comes to it again, one message says what changed since it was told last.

**Who moves it.** An agent moves a ticket with `next` and `back` only while it is in that agent's stage, or in a stage without an agent that belongs to it by the rule above. It writes under its own name, with `--as <agent>`. Another name, or none, is refused: `DSK-57 is in Agentic Review, where it is for the agent reviewer to move, not for coder: an agent writes under its own name with --as`. The board knows an agent only by the name it gives. The agents of one vm have the same rights there, so this keeps agents from moving a ticket by mistake and is no protection against one that writes under another's name.

**An agent's review is advice.** The agent writes comments and moves the ticket. It sets no review state, and nothing it does counts as the approval that `approve` asks for.

**A new conversation.** With `fresh: true` the agent remembers nothing of the ticket's earlier rounds except what is on the ticket and in the files. The new conversation begins with the message that the ticket came into the stage, and later messages of the same round go on in it. An agent that still works ends its turn first. `limits.turns` and `limits.budget_usd` count from zero in the new conversation, so they are limits for one round. The lines of the earlier conversations stay in the agent's log, before a line that says that a new one begins.

**Rounds.** The first time a ticket comes into the stage is round 1. With `rounds: 2` the agent can send a ticket back twice. The third time its `back` is refused: `DSK-57 went back from Agentic Review 2 times already: a person decides now. Comment on what is still open, and move it on with runy ticket mv DSK-57 next`. When a person sends the ticket back, from any stage, the count starts again.

**When an agent cannot go on.** An agent that failed, reached a limit, or ended its turn and left a ticket in a stage that has `back`, does not move the ticket. One that is `waiting` for work it started in the background did not stop. The vm's `stuck` says so, the pipeline comments on the ticket once, and the console counts it in `need you`. A person restarts the agent, comments, or moves the ticket on with `next`. A stopped agent does not keep the others from their work.

**The vm.** It is active while any of its agents works, and goes to sleep only when all are idle. A pool gives a vm to the next ticket once every delivered agent of the ticket before is gone, with its conversation.

(Unreleased) In a pipeline with several agents the commands in a message carry the agent's name. In a stage with `back` the message has both ways on:

- `It is yours to work on. When it is ready to go on (to Human Review): runy ticket mv DSK-57 next -w ws_... --as reviewer`
- `To send it back to Work, round 1 of 2: runy ticket mv DSK-57 back -w ws_... --as reviewer`

### Handing a ticket to another pipeline

(Unreleased) A stage with `waits` hands its tickets to another pipeline for one step, such as the one that lands approved changes. The ticket stays with its own pipeline: its `pipeline` link, its claim and its vm do not change. Only the stage says that the next move is the other pipeline's.

```yaml
kind: pipeline
name: tickets
spec:
  template: devbox
  group: { by: item.key }
  max_vms: 4
  feed: { board: { assigned: true } }
  stages:
    - { name: work, title: Work, status: doing, agent: { template: coder } }
    - { name: approval, title: Human Review, status: review, approve: change.diff, back: { to: work } }
    - { name: merge, title: Ready to Merge, status: review, waits: ops/landing, back: { to: work } }
```

**The name.** `<name>` is a pipeline of the namespace of the pipeline that writes it, `<namespace>/<name>` one of that namespace, and `_/<name>` one of the top level. It is a pipeline of the same computer. The document has the name as it was written, and every reader completes it by this rule. A stage that names its own pipeline is an error. `runy check` warns when no pipeline of that name is declared: ``stage merge: `waits: landing`: no pipeline `_/landing` is declared, so nobody asks for its tickets``.

**Asking for the tickets.** The other pipeline is not told of a ticket. It asks, for example in the task of its feed, with `runy ticket ls --waits ops/landing`. Several pipelines can wait for the same one, and their tickets are in one list. A stopped pipeline moves nothing by itself, but its tickets that wait are still in the list.

**Giving the result.** The other pipeline moves the ticket with a task of the hub:

- `runy ticket mv DSK-57 next --from merge` when it is done. After the last stage the ticket goes to the first column of kind `done`.
- `runy ticket mv DSK-57 back --from merge` when it could not do it, with a comment that says why. The ticket goes to the stage `back.to` names, and its agent is told.

With `--from` a ticket that somebody moved after the list was read stays where it is. No move goes past a missing approval, with `--from` or without.

**After a return.** The approval of the last version still stands when a ticket comes back, so `next` alone would send the same change there again. The agent in the ticket's vm can therefore move it on only when, after the return,

- there is a new version of an artifact that a stage on the way there again has in `approve`. A version that keeps the approval counts too. Or
- a person approved that artifact again.

Otherwise its `next` is refused: `DSK-57 was sent back from Ready to Merge: hand in a new version of change.diff first, or say on the ticket why nothing has to change, and a person moves it on`. This holds in every stage with an agent on the way, until a person moves the ticket on or it is in a stage with `waits` again. It holds however the ticket left the stage with `waits`, also when it was moved by its column. A person can always move the ticket on, as far as the approvals allow. Without a stage with `approve` on the way there is no such rule.

For a ticket that came back from a stage with `waits` the message also says what it needs: `It came back from Ready to Merge: it goes on only with a new version of change.diff. Where nothing has to change, say on the ticket why, and a person moves it on.` It is there until the condition is met.

### When the stages change

A ticket keeps its stage by name. When its stage has another column now, the ticket moves to that column. When its stage is gone, the ticket goes to the next stage of the old list that the new one still has.

A pipeline may go from `agent` to `stages`, and back, while its vms work. With the same agent template each vm keeps its machine, its agent and the conversation. A ticket in work gets the first stage of its column, and one in a column without a stage none. Without `stages` a ticket's stage no longer counts.

An agent that a running vm has stays with its conversation when another stage with an agent is added or taken out. A new agent is delivered at once and is told of tickets that come into its stage. An agent whose stage is gone is taken away when the vm is idle. A ticket that was in that stage goes to the next stage of the old list that the new one still has, as described above. (Unreleased) When no agent acts in that next stage, neither the agent whose stage is gone nor one that had moved the ticket on is told, whether the stages or the vm's agents change first. An agent that acts there is told that the ticket came, and one that still has another stage that its ticket left.

## The limit

`awake` counts its vms that are awake or waking. A request for a sleeping vm (a page, ssh, `runy -m`, `runy vm wake`, Keep awake) is granted at once below the limit. At the limit the vm idle longest that is ready, not kept awake and not active (an open session, its agent at work, a busy cpu) is put to sleep for it, even within `sleep.after`; the journal says `<vm> put to sleep for <waker> (idle 12m)`. When every awake vm is active or kept, the waker waits: its status's `wanted.waits` says `waits for a slot: <vm> and <vm> are working`, a page that waits says the same, and the journal has `<waker> waits: 2 of 2 awake and active` once. It is granted as soon as a slot frees. `runy vm wake --force` goes over the limit.

When `awake` is lowered, or a new vm joins at the limit, the idle vms over the limit are put to sleep, idlest first, once they have been idle for two minutes. A working vm is never interrupted: it sleeps once it is idle.

(Unreleased) A vm whose driver never sleeps (`hetzner`, whose servers are billed while they exist) is always awake and counts against `awake`. It is never put to sleep, for idleness or for a waker, and `sleep` does not apply to it. When every awake vm is active, kept or never sleeps, a waker waits, and a routing pipeline's new group waits for a slot, until a vm is retired or removed: `waits for a slot: dsk-57 and dsk-58 never sleep (hetzner)`, and for a group `no awake slot: dsk-57 and dsk-58 never sleep (hetzner)`. For a pipeline of such vms, `awake` is the most servers it keeps billed at once. `runy check` warns on a pipeline whose `template` uses `driver: hetzner` and sets `sleep` (``pipeline tickets: `sleep` does not apply to the vms of template devbox: driver hetzner never sleeps``), and on a routing one of such a template with `retire: never` (`pipeline tickets: with retire: never, a vm of template devbox whose items left stays billed until it is removed`).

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
| `summary` | what `runy ps` shows: `<n> of <limit> awake`, then how many are asleep and waiting, and `sleep off` with `sleep.after: never`. (Unreleased) With a task feed it adds the feed, `1 of 1 awake · feed 2 items, 3m ago` (`just now` under a minute), `feed failing: exit status 1 (3 runs)`, `feed blocked: <why>`, or `feed running` and `feed waiting` before a first good run, and a stopped agent, `· integrator: agent failed`. With `agent` as a mapping it adds `· 1 stale agent` when a vm's conversation began with an earlier prompt. With `group` it adds `4 of 6 vms, 1 queued, 1 retained`, the retained one first when it has been retained for more than a week (`1 retained for 9d`) (Unreleased) With `pool`, `4 of 6 vms` is followed by `1 idle` and `1 unclean`, and at the end `wants 1 more (no cx33 in stock since 14:02)`. |
| `feed` | (Unreleased) `{ "input": "board" }`, or the task feed's state, see below |
| `awake` | `{ limit, now }` |
| `vms[].state` | `awake`, `sleeping` (being put to sleep), `asleep`, `waiting` (asked for, no slot yet) or `waking` |
| `vms[].active` | what keeps an awake vm active now (`ssh`, `runy -m`, `cpu 34%`, `agent running`, `agent waiting`, `agent idle, 1 queued`, `agent not readable`), else `null` |
| `vms[].idle_since`, `vms[].sleeps_at` | unix ms of an idle vm's last activity and of when it sleeps, else `null` |
| `vms[].kept` | `{ until }` while a person keeps it awake (`until` unix ms, `null` until released), else `null` |
| `vms[].since`, `how`, `by` | of a sleeping vm |
| `vms[].wanted_by`, `waits` | who asked for a sleeping vm and why it waits |
| `group` | (Unreleased) the text of the constant group or of the expression, or `null`. The spec's `group` says which of the two it is |
| `vms[].group` | (Unreleased) the vm's group, `null` for a vm without one |
| `vms[].made` | (Unreleased) `true` for a vm the pipeline made |
| `vms[].items` | (Unreleased) with `group`, the ids of its items |
| `vms[].retires_at` | (Unreleased) unix ms of when it is retired, while its group has no item: when its last items closed, as soon as it is idle from then on, else `retire` after its last item left |
| `vms[].slot` | (Unreleased) of a slot of the pool: `state`, `since` (unix ms), `end` (`closed` or `left`) and `why` from the release on, and `help`, how a person goes on, of an unclean one. Absent for another vm |
| `vms[].retained` | (Unreleased) why it is retained past `retires_at` (a ticket that is not closed holds it), and since when, else `null` |
| `queued` | (Unreleased) `[{ group, items, since, reason }]`, the groups waiting for a vm |
| `pools`, `vms[].pool` | (Unreleased) with `pools`: each pool with its `labels`, `vms`, `max_vms` and `room`, and the pool of each vm, see [vm-pool.md](vm-pool.md#status). `template` and `pool` are then `null` |
| `pool` | (Unreleased) with `pool`: `min`, `machines` (made), `idle`, `unclean`, `queued`, and `wants`, `{ count, why, since }`: the machines it would have now and has not, or `null`. `since` is `null` when it is not waited for something outside |
| `held_elsewhere` | (Unreleased) the selected tickets held by someone else, with the holder |
| `conflicts` | (Unreleased) the tickets another routing pipeline of this hub selects too |
| `unrouted` | (Unreleased) the items whose group could not be read, with why |
| `vms[].told` | with a task feed or `group`, `<n> of <m> items` the vm's agent was told at their current version (Unreleased) |
| `vms[].tickets` | the ids of its tickets, comma-separated (Unreleased) |
| `vms[].agent` | its agent's state as last read, `no agent`, or `null` while it sleeps or without `agent` (Unreleased) |
| `agent` | (Unreleased) the pipeline's agent id, `null` without `agent` |
| `agent_template` | (Unreleased) the hub's template as `<namespace>/<name>` when `agent` is a mapping, else `null` |
| `vms[].agent_from` | (Unreleased) for a mapping, where the vm's agent comes from: `delivered` (the vm runs the agent the hub delivered), `stale` (it does, and its conversation began with an earlier prompt), `files` (the vm's files declare an agent of that id, and it is the one told), `waiting` (not read yet: the vm sleeps, is not registered, or an expression waits). `null` for the string form and without `agent` |
| `vms[].pending` | the changes not told yet (Unreleased) |
| `vms[].delivered` | unix ms of the last message the agent took (Unreleased) |
| `vms[].feed_error` | why the last reading or sending failed (Unreleased) |
| `vms[].asks` | (Unreleased) the open questions its agent asked people: `ticket`, `key`, `question` (the comment's id), `since` (unix ms) and `text`; empty without one. See [0019](../../proposals/0019-ask-a-person.md) |
| `vms[].last` | (Unreleased) the last report of its agent, also while the vm sleeps: `at` (unix ms), `state`, `text` (what it said last), `turns` and `cost_usd`; absent before the first. See [0020](../../proposals/0020-live-activity.md) |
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

(Unreleased) `spec.stages` is shown as declared. `route_error` also says what is wrong with a stage.

(Unreleased) `vms[].agents` is there for a pipeline with several agents. It has one entry per agent: `name`, `stage`, `tickets` (those that are its now), `state`, `pending`, `delivered`, `error`, `stuck` and `agent_from`. `vms[].agent`, `stuck` and the others beside it are those of the vm as a whole.

## Its life

| the pipeline | its vms |
|---|---|
| is stopped (`runy stop`) or its namespace is disabled | stay as they are, and no vm is put to sleep. (Unreleased) No feed run starts. A routing pipeline keeps its takes, takes nothing new, makes no vm and retires none. A sleeper that is asked for wakes without a limit, and its journal says why. Each vm's `pipeline` status says `stopped` with the note `pipeline <name> is stopped: never sleeps` |
| is removed, or was never declared | the same, with the state `missing` and the note `pipeline <name> is not declared: never sleeps`. (Unreleased) A routing pipeline that is removed releases its takes as `unrouted`; the vms it made stay |
| `group` is removed or changes | (Unreleased) removed: its takes are released as `unrouted` and the vms it made stay. Changed: a held ticket stays with its vm, the others fall into their new groups |
| `awake` is lowered | idle vms are put to sleep down to the limit, see [The limit](#the-limit) |
| `sleep` changes | from the next decision. A sleeper stays as it sleeps |
| `feed` changes | (Unreleased) from the next run. A switch between the board and a task forgets what each agent was told |
| `template` or `vm` changes | (Unreleased) `vm` reaches each vm that takes it when the vm is idle, see [vm-instance.md](vm-instance.md#held-changes). `template` applies to new vms; a vm stays with the template it was made from. Before, both applied to new vms only |
| the daemon restarts or is upgraded | it rebuilds its view from its vms. Sleepers stay asleep with their names served, and idleness is counted again from the start |

## New vms for tickets

`runy vm run --ticket` and the console's New VM… on a ticket join the checkout's pipeline: the vm's spec gets `pipeline: <name>` and its `template` when the request names none. (Unreleased) The pipeline's `vm` keys are no longer copied into the document: the vm reads them from the pipeline at each render. A vm made before holds the copied keys as its own, which win over the pipeline's. With several pipelines in the checkout the command needs `--pipeline <name>`; `--no-pipeline` joins none. See [cli.md](../cli.md#runy-vm). (Unreleased) In a pipeline with `pools` the vm gets a `pool`: the one the request names, else the first that is open to the ticket, whether it has room or not, else the first of the list. It is made in that pool's namespace unless the request names one.

(Unreleased) A pipeline that a `vm.instance` declared in a resource file names in its `pipeline` key is that vm's home, such as an integrator's that holds one long-lived vm, and not a default for a ticket's vm: without `--pipeline` the command chooses among the other pipelines, and with exactly one it joins that one. When several remain, the refusal names only them (`this checkout has the pipelines <names>: name one with --pipeline, or none with --no-pipeline`). When every pipeline is such a home, the rule is the one above over all of them. A vm made for a ticket is an applied document and makes no pipeline a home. A home is still joined when named. The console's New VM… picks the first pipeline that is no home, else the first.

(Unreleased) A pipeline with a task feed tells its vm no tickets, so a ticket's vm never joins it: without `--pipeline` it is not chosen, and `--pipeline integrator` is refused with ``pipeline integrator is fed by a task, so it tells its vm no tickets; name another pipeline, or none with --no-pipeline``.
