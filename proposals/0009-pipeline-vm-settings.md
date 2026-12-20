# 0009: A pipeline's vm settings give its vms their role

## Summary

A pipeline's `vm` block becomes the settings of a role: the contexts its vms load, the namespaces their daemons enable, the secrets and tasks they are granted, their environment, the hooks that set each vm up once and those that run on every start. Every vm made from a template that names the pipeline takes them, a vm declared in a file as well as one made for a ticket, and a change to them reaches the vms that exist when each is idle. A template keeps what makes the image, a pipeline says what its vms are for, and an instance says what is particular to one vm. A pipeline's `agent` may also name an agent in a namespace of the guest. A vm made by a pipeline, or declared with one, needs no setup by hand.

## Motivation

A hub `desk` runs two kinds of vm from one template `devbox`. The pipeline `tickets` makes a vm for each ticket, with a coding agent that works on it. One long-lived vm, the integrator, lands pull requests: it fetches from the forge at `forge.example.com`, runs the checks, and pushes `main` through the secrets gateway. Both start from the same build, and they differ in what they load, what they may use and what they run.

Today the template carries most of that, because a pipeline's `vm` holds only a size in practice. The grants the product stacks need, such as the API keys of `web`, are on the template, so every vm of the template gets them, the integrator included, which never runs those stacks. The integrator is a separate `vm.instance` that repeats what a pipeline vm would get and overrides what it must not have. It names its own pipeline, which puts it to sleep, but takes none of that pipeline's settings: a pipeline's `vm` keys are copied only into a vm made for a ticket, once, when it is made.

A freshly made integrator then needed steps by hand before it worked:

1. Its clone's `origin` had to point at the forge through the gateway: `git remote set-url origin http://forge.secret.localhost/acme/app.git`. A hook could do it, but an instance of a template cannot add hooks, and the template's hooks belong to every vm of it.
2. Its agent lives in the namespace `integrator`, loaded in the guest through a context. A namespace is never enabled implicitly, so `runy ns enable integrator -m integrator` had to be run once. Nothing in the vm's spec can say it.
3. A process on the hub that tells the agent about new pull requests had to be told the agent was new. That process is the repository's own and outside runy, and this proposal does not address it.

The integrator's agent could not be its pipeline's `agent` either: `agent` takes a bare name, and the pipeline reads and tells only an agent at the top level of the vm's workspace, while the integrator's agent is in the namespace `integrator`.

A pipeline's `vm` has two more surprises. A vm made for a ticket gets `RUNY_TICKET` and its siblings in `env`, so the document already has `env` when the pipeline's keys are copied, and a pipeline's `vm.env` never reaches it. And a change to the pipeline's `vm` reaches only vms made afterwards: a grant added to the role has to be added to every existing vm by hand.

## Behaviour

```yaml
kind: vm.template
name: devbox
spec:
  driver: smolvm
  image: debian:bookworm-slim
  net: true
  daemon: true
  ssh: true
  workdir: /work/app
  contexts: [devbox, stacks]
  secrets:
    - secret: ${ secret.anthropic }
      proxy: true
  build:
    - git clone -q /host/app /work/app
---
kind: pipeline
name: tickets
spec:
  template: devbox
  agent: orchestrator
  vm:
    memory: 8192
    cpus: 4
    secrets:
      - secret: ${ secret.web_api_key }
        resource: true
      - secret: ${ secret.web_smtp_password }
        resource: true
---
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
    tasks:
      - task: ${ task.deploy_staging }
      - task: ${ task.push_docs }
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

The integrator's document names its pipeline and its machine. Its template, size, contexts, grants, tasks and the hook that points its clone at the forge come from the pipeline, its daemon enables `integrator` when the hub registers its workspace, and the pipeline tells the agent `integrator/integrator` in it. A vm made for a ticket gets the stacks' grants from `tickets`, and the integrator does not.

The pipeline `integrator` is in the hub's namespace `integrator`, which has to be enabled on the hub (`runy ns enable integrator`) for the vm to take its settings. While it is disabled the vm keeps the settings it last took, see [When the pipeline cannot give its settings](#when-the-pipeline-cannot-give-its-settings).

### What a pipeline's `vm` sets

| key | from a pipeline |
|---|---|
| `memory`, `cpus` | as an instance's |
| `env` | merged key by key, see [The layers](#the-layers) |
| `secrets`, `tasks` | merged entry by entry |
| `contexts` | the contexts the guest daemon loads, replacing the template's list |
| `namespaces` | new, the namespaces the guest daemon enables, see [Namespaces the hub enables](#namespaces-the-hub-enables) |
| `hooks.create` | run once per vm, see [Create hooks of a pipeline](#create-hooks-of-a-pipeline) |
| `hooks.start`, `hooks.remove` | run after the template's |
| `routes`, `metrics`, `journal`, `egress`, `branchable`, `persistent` | as an instance's |

- `template`, `pipeline`, `branch`, `from` and `pack` stay refused, as today: they make a vm a pipeline's, or another kind of vm.
- A key of a vm that only a template or a single vm gives (`driver`, `image`, `cmd`, `user`, `workdir`, `net`, `ports`, `volumes`, `storage`, `stop_timeout`, `runy`, `ssh`, `daemon`, `workspaces`, `machine`, `smolvm`, `smolcloud`) is ignored with a warning on the pipeline that says where it comes from: ``pipeline tickets: `vm.volumes` is ignored: it comes from the template devbox; a pipeline's vm sets `memory`, `cpus`, `env`, ...``, and for `machine` ``pipeline tickets: `vm.machine` is ignored: each vm names its own machine``.
- Any other key is an error of the pipeline: ``pipeline tickets: `vm.hook` is not a key of a vm``.

`runy check` reports these, and the errors of the keys it takes, on the pipeline, with the key's path (`pipeline tickets: vm.secrets[1] (...)`), the same errors a vm reports for its own keys.

### The pipeline's agent

`agent` names the `agent.instance` in each vm's first workspace that the pipeline tells about the vm's work: `<name>` for one at the top level, as today, or `<namespace>/<name>` for one in a namespace, the form `runy agent send` takes. Each part is 1 to 63 ASCII letters, digits, `-` and `_`. Anything else is an error of the pipeline: ``pipeline integrator: `agent: a/b/c` names the agent.instance in each vm, as `<name>` or `<namespace>/<name>` ``. Where the pipeline names the agent, in its status, its journal and the note it writes on a ticket when the agent stops, it writes the form it was given: ``The agent integrator/integrator in the vm integrator stopped working on this ticket ...``. An agent in a namespace that is disabled in the guest is not found, and the vm's status says `no agent`, as for a name the guest does not have. The proposal for pipeline feeds uses the same `agent`.

### Which vms take them

A `vm.instance` made from a template whose `pipeline` names a declared pipeline takes its settings, however it was made: declared in a resource file, applied by `runy apply`, or made for a ticket by `runy vm run --ticket` or New VM… on a ticket. A vm that names a pipeline and no `template`, `branch`, `from`, `image` or `smolvm.smolfile` is made from the pipeline's `template`, so a declared vm no longer repeats it.

A branch takes its role through its source: the source's spec, which a branch inherits, already holds the source's template and pipeline layers. A branch's own `pipeline` gives it the pipeline's sleep and nothing else, whether it names the source's pipeline or another, so the pipeline's layer is never applied twice and its start hooks never run twice. A branch still does not inherit its source's `pipeline`.

A vm made from an image or a pack (`image`, `from`, `smolvm.smolfile`) that names a pipeline takes only its sleep from it, as today, and the vm shows ``pipeline tickets gives its vm settings only to vms of a template; this vm takes only its sleep`` when the pipeline's `vm` is not empty. A branch whose own `pipeline` has a `vm` shows ``a branch takes its role from its source; pipeline tickets gives it only its sleep``.

A vm made for a ticket no longer gets a copy of the pipeline's keys in its document. The document holds what the request set (`pipeline`, the ticket's `env`) and the `template` written when it was made, as today, and the rest is read from the pipeline each time the vm's spec is rendered.

**The template is pinned.** A template gives a vm more than its disk: its driver, env, ports, volumes, start hooks and children are read at every render. A vm is therefore made from one template and stays with it:

- a vm made for a ticket keeps the `template` written into its document when it was made, so a change of the pipeline's `template` never moves it;
- a declared vm that takes its template from the pipeline records the template its machine was made from. When the pipeline names another one later, the vm is `Error` and nothing of the change is applied: ``made from template devbox, and pipeline integrator/integrator now names devbox-large: delete the vm to have it made from devbox-large, or write `template: devbox` in its document``. The vm keeps running on its last applied spec.

### When the pipeline cannot give its settings

A vm takes the settings that the pipeline's document renders to, whether the pipeline runs or not: a pipeline that is stopped (`runy stop`) still gives them, and only its sleeping decisions stop, as today. When the settings cannot be rendered, nothing is applied and nothing is taken away:

| the pipeline | the vm |
|---|---|
| removed or never declared | `Pending`: ``pipeline integrator/integrator is not declared: the vm keeps its last applied settings; declare it, or remove `pipeline` from the vm's document`` |
| invalid | `Error`: ``pipeline integrator/integrator is invalid (<its error>): the vm keeps its last applied settings`` |
| in a disabled namespace | `Pending`: ``pipeline integrator/integrator is in the disabled namespace integrator: the vm keeps its last applied settings``. Its expressions read resources there, and the secrets and tasks of a disabled namespace have no value |

Meanwhile a running vm goes on as it was applied, and it sleeps and wakes from a pause. A vm that has to be rendered to start cannot: a new vm, a vm started after it was idle and a vm woken from a stop wait `Pending` until the pipeline gives its settings again or the vm's document no longer names it. Removing `pipeline` from a vm's document takes the pipeline's layer away, by the rules of [A change reaches a vm](#a-change-reaches-a-vm).

### The layers

A vm's spec is made of three layers, in order: the template (the image and its build), the pipeline (the role), the instance (one vm). A branch has two: its source's spec, with the source's layers in it, and its own. Each later layer goes over the earlier ones by the rules that already hold between a template and an instance:

| key | rule |
|---|---|
| a scalar or a block taken whole (`memory`, `cpus`, `routes`, `metrics`, `journal`, `persistent`, `branchable`, `egress`) | the latest layer that sets it wins |
| `env` | key by key; the latest layer's value for a key wins |
| `secrets`, `tasks` | entry by entry, by the resource an entry names; a later layer's entry for the same secret or task replaces the earlier one, the others are kept |
| `contexts`, `namespaces` | the latest layer that sets the list replaces it whole |
| `hooks.create` | the pipeline's alone: a template's create hooks are its build's, and an instance does not set hooks |
| `hooks.start`, `hooks.remove` | appended: the template's, then the pipeline's. An instance does not set hooks, as today |

Lists of names replace, so a role can drop what the template loads: the integrator loads `[integrator]` and not the template's `devbox` and `stacks`. Hooks append, so a role cannot drop the template's upkeep of its image by adding a hook of its own. Grants merge, and no layer takes away a grant of an earlier one: a grant that not every vm of a template should have belongs on the pipeline or the instance, not on the template.

Grant entries are matched by the resource they name once each is read in its own layer's namespace, not by how they are written. `${ secret.forge }` in a pipeline at the top level and `${ ns._.secret.forge }` in an instance of namespace `integrator` are entries for the same secret, and the instance's replaces the pipeline's. An entry whose resource cannot be told before it renders is kept, and two entries that render to the same secret are the error they are today.

The start hooks are numbered from 1 across the combined list, and an error names the layer the hook came from: ``start hook 3 (pipeline integrator/integrator) failed: exit status 128``. The journal tags each hook's lines with `{ "hook": "start", "index": N, "from": "pipeline" }`.

### Expressions in a pipeline's `vm`

A pipeline's `vm` is rendered for each of its vms. Its names of other resources (`<kind>.<name>`, `ns.<namespace>.<kind>.<name>`) are read in the pipeline's namespace, as everything else in the pipeline's document is, whatever namespace the vm is in: `${ secret.forge }` in a pipeline of namespace `integrator` names `integrator/secret/forge`, and a top-level secret is `${ ns._.secret.forge }`. The names that stand for the resource being rendered stand for the vm:

| name | in a pipeline's `vm` |
|---|---|
| `self` | the vm: `{ kind, name, namespace, spec }`, `spec` being the vm's own document |
| `child.<kind>.<name>` | a child of the vm, cloned from its template (`child.port.ssh`) |
| `workspace` | the vm's checkout, which is the pipeline's |
| `env` | the daemon's environment, as anywhere |

A template follows another rule. Its expressions are read in the namespace of the instance that uses it, so a template that reads other resources may be used only by instances of its own namespace. The two differ on purpose: a template is an image that any vm may be made from, and a pipeline is one role written in one place, often in a namespace of its own that is switched on and off as a whole.

### Create hooks of a pipeline

`hooks.create` on a pipeline's `vm` runs once on each of its vms, to set it up for the role. A template's own create hooks are never run in its instances (`build` takes their place), so the pipeline's are the only create hooks a vm of a pipeline has. They SHOULD be idempotent: `setup` runs them again, and a list that failed runs again whole.

- **Order.** After the machine starts from the template's build and the runy binary is in place, before the start hooks. With hooks that use the hub (a `proxy` or `resource` entry, or a task), the machine is linked first, as for start hooks, and its workspaces are registered, with their contexts and namespaces, only after the create and start hooks pass. The agent therefore starts after the hooks have set up the clone.
- **Once per vm.** A vm runs the list the first time it starts as a vm of the pipeline: a new vm, and a vm that joins the pipeline or never ran a pipeline's create hooks, on its next start. `setup` runs the current list at any time.
- **The record.** What a vm ran is recorded in the machine. For a vm of a pipeline the record is the written text of the pipeline's `hooks.create`, before rendering. Today a vm's record counts its rendered hooks without the start hooks, so a change of `hooks.remove` or of a value an expression renders makes the create hooks run again; for a vm of a pipeline neither does. A vm without a pipeline layer keeps today's record.
- **An edit does not run again.** A vm that passed an earlier list does not run the new one by itself. Its status says ``create hooks: ran an earlier list of pipeline integrator/integrator; `setup` runs the current one``. New vms, and vms that never passed any, get the current list.
- **A failure.** A failing create hook stops the list; the start hooks wait, `ready` is `false`, and the vm is `Error` with ``create hook 1 (pipeline integrator/integrator) failed: ...``. Its next start or `setup` runs the list again. A vm that is not ready is told nothing by its pipeline: the changes for its agent add up and are told once it is ready.
- **Leaving.** A vm that leaves the pipeline runs nothing: what the hooks did stays on its disk.
- **Branches.** A branch starts from its source's disk and record, and runs no create hooks: its role, and what set it up, are its source's.

The hook that points a clone at the forge is a create hook: it has to run once per vm, before the agent uses the clone.

### A change reaches a vm

A change to an inherited layer, the pipeline's `vm` or the template's spec, is a new render of each vm that takes it. The vm stays on its last applied render, and the whole difference is held and applied in one go once the vm is idle, or at once on `runy signal vm.instance/<name> restart`. Two kinds of change are not held:

- adding or taking away a `proxy` or `resource` entry of `secrets`, or a task, is applied at once. The guest asks again for what it was refused, and its next request for what was taken away is refused;
- a change that the machine can only take by being made again is never applied by itself, see below.

A change to the vm's own document applies at once, as it does today. While an inherited change is held, such an edit applies the whole current render at once, the held change included, as `restart` does; only what waits for `recreate` stays held.

**Idle.** A vm is idle for this when it is not running (stopped, or asleep by a stop: the held change applies when it next starts, before its link), or when for two minutes none of the vm's activity happened: an ssh session through the proxy, a `runy -m` connection, a page opened on one of its names, a metrics sample over the busy threshold (see [vm-instance.md](../spec/kinds/vm-instance.md#sleep)). When the vm's pipeline runs and has an `agent`, an agent at work (running a turn or with queued messages) counts as activity too. The vm tracks this itself, so a vm whose pipeline is stopped is still judged. A vm asleep by a pause is not idle for this: it wakes where it was, its processes running, and a held change that needs a restart, such as `env`, stays held until it has run and been quiet for two minutes. The two minutes are fixed.

When the held change applies, each key follows the classes of [in-place updates](../spec/kinds/vm-instance.md#in-place-updates):

| what changed | what happens |
|---|---|
| `contexts`, `namespaces` | the link is closed and opened again; the machine is not touched. A context or namespace taken away stops what runs in it, the agent included, which is why it is held |
| `hooks.create` | nothing runs, see [Create hooks of a pipeline](#create-hooks-of-a-pipeline) |
| `hooks.start` | the new list runs on the running machine, without a restart |
| `hooks.remove`, `routes`, `metrics`, `journal`, `persistent` | recorded; nothing runs |
| `memory`, `cpus` | a grow is a resize in place; a shrink stops the machine, updates it and starts it |
| `env`, `egress.allow`, `branchable` | the machine is stopped, updated and started once |

**No recreate by itself.** A change from an inherited layer that makes the machine again (a `credential` entry added, changed or taken away, `egress.deny`, `egress.block_private`, a template's `driver` or other identity key) is held with `waits: recreate` until a person sends the new `recreate` signal (`runy signal vm.instance/<name> recreate`), which makes the machine again as an identity change does today, or is refused on a `persistent` vm as today. Until then the machine keeps what it has: a credential taken away stays usable in it until it is made again. Vms made afterwards get the change. The rest of a held change does not wait for the recreate: it applies once the vm is idle.

**The status.** While a change is held, the vm's status has `held: { keys, since, waits }`, `waits` being `idle` (with what keeps it busy, `agent running`) or `recreate`. The journal says ``pipeline tickets changed env, contexts: held until dsk-57 is idle`` and ``held changes applied: env, contexts``. (`held` is the vm's own; the pipeline's status keeps its `vms[].pending`, the changes not told to an agent yet.) `runy ps` shows it after the vm's status: `running · held: env, contexts (until idle)` or `held: credential (recreate)`. `runy vm recreate <name>` sends the `recreate` signal and prints `<id>: made again`, or the refusal for a `persistent` vm.

### Namespaces the hub enables

`namespaces` is a new key of `vm.instance` and `vm.template`, and of a pipeline's `vm`: a list of namespace names that the guest daemon enables in the vm's `workspaces`. It needs `daemon: true`.

- Every registration of the vm's workspaces sends the list with the contexts. In each workspace the namespaces the hub enables become exactly those. A namespace enabled inside the machine (by `runy ns enable` in the guest, by an agent, or by `runy ns enable -m <vm>` from the hub) is enabled by hand and is left alone.
- A name taken away from the list is disabled in the guest unless it was also enabled by hand, which stops what runs in it. As a change of an inherited layer it is held until the vm is idle.
- The guest records who enabled each namespace, as it records who loaded a context. `runy ns` in the guest, and `runy ns -m <vm>` from the hub, show the column ENABLED as `yes`, `by the hub` or `by hand and by the hub`.
- `runy ns disable` refuses a namespace the hub enables and that nobody enabled by hand, whether it is run in the guest or from the hub with `-m`: ``namespace integrator is enabled by the hub (the `namespaces` of vm integrator on desk); take it out of that list``. One enabled by both is left enabled by the hub alone.
- A name that no source of a workspace declares is enabled all the same, so a context loaded later finds it on. It is a warning in the guest's workspace, ``namespace x is enabled by the hub but no source of this workspace declares it``, and on the vm on the hub, ``namespaces: x is declared by no source of workspace /work/app in the machine``.
- `_` in the list is an error (``namespaces: the top level is always enabled``), as is a name that is not a valid namespace name (``namespaces: invalid namespace name `Web` ``). Without `daemon: true`: ``namespaces needs daemon: true``.

The rule that a namespace loaded through a context starts disabled is unchanged. The pipeline `tickets` above lists no namespaces, so a ticket's vm loads the stacks off and its agent enables the ones its ticket needs, as today. A role that always runs the same namespace says so with `namespaces`.

### Values that differ by hub

A hook names the hub's resources through expressions, rendered on the hub, and holds no values.

- **The gateway inside a machine.** A secret's `status.url` is the gateway's address on the hub, with `:<proxy port>` when the hub's proxy does not listen on 80, and that port is the hub's, not the machine's. A secret's status gains `host`, the gateway's host name without a scheme or a port, ending in the hub's base domain (`forge.secret.localhost` with the default base domain `localhost`), published with `url`, which does not wait for the value either. In a machine the gateway is served by the machine's own proxy, which listens on port 80 unless the vm's `env` sets `RUNY_PROXY_ADDR`. A hook writes `http://${ secret.forge.status.host }/...`, and `runy check` warns about a hook that uses `status.url`: ``pipeline integrator: vm.hooks.create[0] uses the gateway's url on the hub, whose port need not be the machine's; use `http://${ ns._.secret.forge.status.host }` ``.
- **Plain values.** A value that is not secret, such as the repository's path on the forge, is an `env` key of the pipeline, which the hooks get.
- **Secret values.** A secret's value is never put into a hook. A placeholder in a hook stays a placeholder in the machine, as in a vm's `env`, and `runy check` warns: ``pipeline integrator: vm.hooks.create[0] holds the placeholder of secret forge, which stays a placeholder in the machine; grant it under `secrets` with `proxy: true` and use its gateway``.

### A long-lived vm of its own pipeline

A single vm with a role of its own, such as the integrator, stays a `vm.instance` declared in a file that names its pipeline. Its pipeline is then its home, as today: `runy vm run --ticket` does not choose it unless asked. The vm's document carries its life (removing it deletes the machine), and the pipeline, without the routing of [0011](0011-pipeline-routing.md), still creates and deletes nothing. What changes is that the vm takes the pipeline's template and settings, so its document holds only what is its own, such as `machine`.

### Diagnostics

| where | message |
|---|---|
| pipeline | ``pipeline tickets: `vm.<key>` is not for a pipeline to set: ...`` for `template`, `pipeline`, `branch`, `from`, `pack` (an error, as today) |
| pipeline | ``pipeline tickets: `vm.<key>` is ignored: it comes from the template devbox; a pipeline's vm sets ...`` (a warning) |
| pipeline | ``pipeline tickets: `vm.<key>` is not a key of a vm`` (an error) |
| pipeline | errors of a key it takes, with the key's path: ``pipeline tickets: vm.secrets[1] (...)``, ``pipeline integrator: vm.namespaces: invalid namespace name ...`` |
| pipeline | ``pipeline integrator: `agent: ...` names the agent.instance in each vm, as `<name>` or `<namespace>/<name>` `` |
| pipeline | warnings of hooks that use the hub's `status.url` or hold a placeholder |
| vm | `Pending` or `Error` while its pipeline is missing, invalid or in a disabled namespace, see [When the pipeline cannot give its settings](#when-the-pipeline-cannot-give-its-settings) |
| vm | ``made from template devbox, and pipeline ... now names devbox-large: ...`` (an error) |
| vm | ``pipeline tickets gives its vm settings only to vms of a template; this vm takes only its sleep``, and for a branch ``a branch takes its role from its source; pipeline tickets gives it only its sleep`` |
| vm | ``create hook 1 (pipeline integrator/integrator) failed: ...``, ``start hook 3 (pipeline integrator/integrator) failed: ...`` |
| vm | ``create hooks: ran an earlier list of pipeline integrator/integrator; `setup` runs the current one`` |
| vm status | `held: { keys, since, waits }` while a change waits for the vm to be idle or for `recreate` |
| vm | ``namespaces: x is declared by no source of workspace <path> in the machine`` (a warning) |
| guest workspace | ``namespace x is enabled by the hub but no source of this workspace declares it`` |
| `runy ns disable`, in the guest or with `-m` | ``namespace x is enabled by the hub (the `namespaces` of vm <vm> on <host>); take it out of that list`` |

## Compatibility

A pipeline whose `vm` has only `memory` and `cpus` behaves as before for the vms it makes. Those vms made for tickets before this change hold the copied keys in their applied documents; they are now the instance's own keys and win over the pipeline's, with the same values. They no longer follow a later change of the pipeline's `memory` or `cpus` until a person removes them from the vm's document.

A pipeline's `vm` that sets a key only a template or a vm gives (`image`, `volumes`, ...) got that key copied into the document and ignored with a warning on the vm. It is now ignored with a warning on the pipeline. A key that is no key of a vm at all, which was copied and then reported on the vm, is now an error of the pipeline, which is invalid until it is removed.

A pipeline's `vm.hooks.create` was copied into a ticket's vm and ignored there. It now runs once on each vm of the pipeline, those that exist included, on their next start. A pipeline that set it by mistake should remove it before upgrading.

A vm declared in a file that names a pipeline gains the pipeline's settings on the first render after the upgrade, held until it is idle like any inherited change. For a pipeline whose `vm` is empty nothing changes.

Template edits that applied at once before, such as `ports`, `hooks.start` or `env`, now wait for the vm to be quiet for two minutes. A vm with an ssh session open for good takes them only on `restart`, or with the next edit of its own document. `runy ps` shows what a vm holds from the start.

An inherited change that recreates a machine is now held for the `recreate` signal. Before, an identity change that an instance inherits from its template, such as a changed `credential` entry or `egress.deny`, recreated its machine; it now waits.

`agent` with a bare name means what it meant. `namespaces`, the `recreate` signal, `runy vm recreate` and a secret's `status.host` are new. An older hub reports `namespaces` as an unknown key of the vm's spec and refuses `agent` with a `/`. A guest daemon follows the hub's build, so the guest understands the list the hub sends.

Migrating a template's role grants is moving their entries from the template's `secrets` to the pipeline's `vm.secrets`. Entries with `resource` or `proxy` are applied at once and do not restart a vm. A `credential` entry moved this way is the same binding for the pipeline's vms, which keep their machines; the vms of the template that lose it wait for `recreate`.

## Alternatives

- **Enabling namespaces with a flag on a context entry** (`{ "path": ..., "namespace": "integrator", "enabled": true }`). The config is shared by every daemon that loads the context, including one where a person loads it by hand, and every vm that loads the context would have the namespace on. The role, not the config, knows whether a namespace should run.
- **Enabling every namespace that a context loaded by the hub brings.** It would turn the product stacks on in every ticket's vm, where they are meant to stay off until the agent enables the ones its ticket needs.
- **A pipeline that makes its one vm** (`awake: 1` with a fixed name). A pipeline without the routing of [0011](0011-pipeline-routing.md) creates and deletes nothing, and a vm whose existence depends on another resource's keys would be deleted by an edit of them. A declared document keeps the vm's life where it is read.
- **Keeping the copy at creation, and fixing only `env`.** A change to the role would still not reach the vms that exist, and declared vms would still repeat the pipeline.
- **Applying an inherited change at once.** One edit of a pipeline would restart every vm of it, or stop the agents of all of them in the middle of a turn.
- **Recreating a machine for an inherited identity change by itself.** A machine's disk holds work that is not pushed, and one edit of a template or a pipeline would delete it on every vm.
- **Following a changed pipeline `template`.** The template gives the vm its driver, ports, volumes and children at every render; a disk built by one template under another's settings is a vm nobody built.
- **Giving the pipeline's settings to vms of an image too.** It needs a fourth place in the order for the image's own keys. Vms of a pipeline are made from templates.
- **Running a pipeline's create hooks on every start.** The role's setup, such as pointing a clone at the forge, is done once per vm, and a start hook has to be written to repeat safely.
- **Running an edited `hooks.create` again on every vm.** The hooks set up a disk that has been worked on since, and a second run is not always safe. `setup` does it where a person wants it.
- **Letting an instance set hooks.** The hooks of one vm are rare; the role's are not. This is left for a later proposal.
- **Appending `contexts` across layers.** A role could not drop a context of the template, and the integrator would load the ticket agent it has no tickets for.
- **Reading a pipeline's expressions in the vm's namespace,** as a template's are. A role pipeline kept in its own namespace, switched on and off as a whole, would have to read top-level resources through a vm at the top level, and the meaning of an expression would depend on which vm it is read for.

## Open questions

None. Decided in review:

- An edit of a vm's own document stays immediate, and flushes a held change with it.
- The two minutes of quiet are fixed, not a setting.
- Held changes show in `runy ps`, and `runy vm recreate` is the command for the signal.
- A pipeline in a disabled namespace gives all its settings or none; there is no partial render.

Later, outside this proposal:

- **Taking an inherited grant away.** A later layer cannot remove a grant of an earlier one; moving grants from the template to the role covers the case known. An entry that takes a grant away may come later.
- **Shared settings between pipelines.** Two pipelines of the same role on different drivers (local and cloud) repeat the same `vm` block. The repetition is accepted for now; a way for a pipeline to take another's settings may come later.
- **The console.** Showing held changes beside a vm and offering `recreate` there.
- **Pacing.** A held change goes to each vm when that vm is idle, so idle vms take it at the same time. Sending it to one vm at a time may come later.

## Status

Accepted (2026-12-20). In the nightly channel.
