# 0009: A pipeline's vm settings give its vms their role

## Summary

A pipeline's `vm` block becomes the settings of a role: the contexts its vms load, the namespaces their daemons enable, the secrets and tasks they are granted or denied, their environment, the hooks that set each vm up once and those that run on every start. Every vm that names the pipeline takes them, a vm declared in a file as well as one made for a ticket, and a change to them reaches the vms that exist. A template keeps what makes the image, a pipeline says what its vms are for, and an instance says what is particular to one vm. A vm made by a pipeline, or declared with one, needs no setup by hand.

## Motivation

A hub `desk` runs two kinds of vm from one template `devbox`. The pipeline `tickets` makes a vm for each ticket, with a coding agent that works on it. One long-lived vm, the integrator, lands pull requests: it fetches from the forge at `forge.example.com`, runs the checks, and pushes `main` through the secrets gateway. Both start from the same build, and they differ in what they load, what they may use and what they run.

Today the template carries most of that, because a pipeline's `vm` holds only a size in practice. The grants the product stacks need, such as the API keys of `web`, are on the template, so every vm of the template gets them, the integrator included, which never runs those stacks. The integrator is a separate `vm.instance` that repeats what a pipeline vm would get and overrides what it must not have. It names its own pipeline, which puts it to sleep, but takes none of that pipeline's settings: a pipeline's `vm` keys are copied only into a vm made for a ticket, once, when it is made.

A freshly made integrator then needed steps by hand before it worked:

1. Its clone's `origin` had to point at the forge through the gateway: `git remote set-url origin http://forge.secret.localhost/acme/app.git`. A hook could do it, but an instance of a template cannot add hooks, and the template's hooks belong to every vm of it.
2. Its agent lives in the namespace `integrator`, loaded in the guest through a context. A namespace is never enabled implicitly, so `runy ns enable integrator -m integrator` had to be run once. Nothing in the vm's spec can say it.
3. A process on the hub that tells the agent about new pull requests had to be told the agent was new. That process is the repository's own and outside runy, and this proposal does not address it.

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
    hooks:
      create:
        - git -C /work/app remote set-url origin "${ ns._.secret.forge.status.url }/$FORGE_REPO.git"
---
kind: vm.instance
name: integrator
spec:
  pipeline: integrator/integrator
```

The integrator's document names its pipeline and nothing else. Its template, size, contexts, grants, tasks and the hook that points its clone at the forge come from the pipeline, and its daemon enables `integrator` when the hub registers its workspace. A vm made for a ticket gets the stacks' grants from `tickets`, and the integrator does not.

### What a pipeline's `vm` sets

A pipeline's `vm` takes the keys an instance of a template sets, `namespaces` and the hooks:

| key | from a pipeline |
|---|---|
| `memory`, `cpus` | as an instance's |
| `env` | merged key by key, see [The layers](#the-layers) |
| `secrets`, `tasks` | merged entry by entry; an entry can also take away an earlier layer's grant, see [Taking a grant away](#taking-a-grant-away) |
| `contexts` | the contexts the guest daemon loads, replacing the template's list |
| `namespaces` | new, the namespaces the guest daemon enables, see [Namespaces the hub enables](#namespaces-the-hub-enables) |
| `hooks.create` | run once per vm, see [Create hooks of a pipeline](#create-hooks-of-a-pipeline) |
| `hooks.start`, `hooks.remove` | run after the template's |
| `routes`, `metrics`, `journal`, `egress`, `branchable`, `persistent` | as an instance's |

`template`, `pipeline`, `branch`, `from` and `pack` stay refused, as today: they make a vm a pipeline's, or another kind of vm. Every other key is ignored with a warning on the pipeline that names it and says where it comes from (``pipeline tickets: `vm.volumes` is ignored: it comes from the template devbox; a pipeline's vm sets `memory`, `cpus`, `env`, ...``). `machine` is ignored with ``pipeline tickets: `vm.machine` is ignored: each vm names its own machine``.

`runy check` reports these warnings, and the errors of the keys it takes, on the pipeline, with the key's path (`pipeline tickets: vm.secrets[1] (...)`), the same errors a vm reports for its own keys.

### Which vms take them

A `vm.instance` whose `pipeline` names a declared pipeline takes its settings, however it was made: declared in a resource file, applied by `runy apply`, or made for a ticket by `runy vm run --ticket` or New VM… on a ticket. A vm that names a pipeline and no `template`, `branch` or `from` is made from the pipeline's `template`, so a declared vm no longer repeats it. A branch that names a pipeline in its own document takes the pipeline's settings between its source's and its own; a branch still does not inherit its source's `pipeline`.

A vm made for a ticket no longer gets a copy of the pipeline's keys in its document. The document holds what the request set (`pipeline`, the ticket's `env`, a `template` the request named), and the rest is read from the pipeline each time the vm's spec is rendered.

The settings are read from the pipeline's document, whether the pipeline runs or not. A pipeline that is stopped (`runy stop`) or whose namespace is disabled still gives its settings; only its sleeping decisions stop, as today. A pipeline that is removed or never declared gives none: the vm runs on its template's and its own settings, and carries the diagnostic `pipeline integrator/integrator is not declared: its vm settings are not applied`.

### The layers

A vm's spec is made of three layers, in order: the template (the image and its build), the pipeline (the role), the instance (one vm). Each later layer goes over the earlier ones by the rules that already hold between a template and an instance:

| key | rule |
|---|---|
| a scalar or a block taken whole (`memory`, `cpus`, `routes`, `metrics`, `journal`, `persistent`, `branchable`, `egress`) | the latest layer that sets it wins |
| `env` | key by key; the latest layer's value for a key wins |
| `secrets`, `tasks` | entry by entry, by the resource an entry names; a later layer's entry for the same secret or task replaces the earlier one, or with `drop: true` takes it away; the others are kept |
| `contexts`, `namespaces` | the latest layer that sets the list replaces it whole |
| `hooks.create` | the pipeline's alone: a template's create hooks are its build's, and an instance does not set hooks |
| `hooks.start`, `hooks.remove` | appended: the template's, then the pipeline's. An instance does not set hooks, as today |

Lists of names replace, so a role can drop what the template loads: the integrator loads `[integrator]` and not the template's `devbox` and `stacks`. Hooks append, so a role cannot drop the template's upkeep of its image by adding a hook of its own. Grants merge, and a layer takes one away only by naming it.

Expressions in a pipeline's `vm` are read in the pipeline's namespace, as everything else in the pipeline's document is, whatever namespace its vms are in. `${ secret.forge }` in a pipeline of namespace `integrator` names `integrator/secret/forge`; a top-level secret is `${ ns._.secret.forge }`. A template follows another rule: its expressions are read in the namespace of the instance that uses it, so a template that reads other resources may be used only by instances of its own namespace. The two differ on purpose: a template is an image that any vm may be made from, and a pipeline is one role written in one place, often in a namespace of its own that is switched on and off as a whole.

The start hooks are numbered from 1 across the combined list, and an error names the layer the hook came from: ``start hook 3 (pipeline integrator/integrator) failed: exit status 128``. The journal tags each hook's lines with `{ "hook": "start", "index": N, "from": "pipeline" }`.

### Taking a grant away

An entry of `secrets` or `tasks` with `drop: true` takes away the grant that an earlier layer has for the same resource. It is keyed like any entry, by the resource it names, and carries nothing else:

```yaml
kind: vm.instance
name: review
spec:
  pipeline: tickets
  secrets:
    - secret: ${ secret.web_smtp_password }
      drop: true
  tasks:
    - task: ${ task.deploy }
      drop: true
```

- The vm's spec then has no entry for the resource, as if no layer had granted it. Taking away a `credential` entry is a changed binding, which recreates the machine, as removing it from a vm's own document does. Taking away a `proxy` or `resource` entry or a task is applied in place, and the guest's next request for it is refused.
- A later layer may grant it again with an entry of its own: an instance can grant what its pipeline took away from the template.
- `drop: true` with `credential`, `resource` or `proxy` is an error of the entry: ``secrets[0] (...): `drop: true` takes no other key than `secret` ``, and for a task ``tasks[0] (...): `drop: true` takes no other key than `task` ``.
- An entry with `drop: true` where there is no earlier layer is an error: ``secrets[0] (...): `drop: true` takes away an earlier layer's grant, and a vm.template has none`` (for a vm without a template, branch or pipeline: ``... and this vm has no template, branch or pipeline``).
- An entry with `drop: true` for a resource that no earlier layer grants is a warning, since the earlier layer may change: ``secrets[0] (...): `drop: true` for secret web_smtp_password, which no earlier layer grants; it changes nothing``.
- A resource named twice in one layer, once to grant and once to drop, is the error a secret named by two entries is today.
- A branch's source is an earlier layer: a branch can take away a grant of its source.

### Create hooks of a pipeline

`hooks.create` on a pipeline's `vm` runs once on each of its vms, to set it up for the role: after the machine starts from the template's build and the runy binary is in place, before the start hooks. A template's own create hooks are never run in its instances (`build` takes their place), so the pipeline's are the only create hooks a vm of a pipeline has.

- They are recorded in the machine, as a vm's own create hooks are: once they pass, the vm does not run them again on a start, a wake or a daemon restart. A vm whose create hooks failed runs them again on its next start or on `setup`, and is `Error` with ``create hook 1 (pipeline integrator/integrator) failed: ...`` meanwhile. Its start hooks wait for them.
- A vm that joins the pipeline after it was set up (a declared instance given `pipeline`, or a pipeline that gains `hooks.create`) runs them once, in place on the running machine, without a restart, and records them.
- Editing the pipeline's `hooks.create` runs the new list once on each of its vms, in place, as editing a vm's own create hooks does. A vm that its pipeline counts as active gets them once it is not.
- A vm that leaves the pipeline runs nothing: what the hooks did stays on its disk.
- A branch starts from its source's disk and its record: a branch that names the pipeline runs them when its source has not run the same list.
- With hooks that use the hub (a `proxy` or `resource` entry, or a task), the machine is linked before they run, as for start hooks, and its workspaces are registered after they pass.

The hook that points a clone at the forge is a create hook: it has to run once per vm, and before the agent, which a namespace in `namespaces` starts at registration, uses the clone.

### A change reaches its vms

A change to a pipeline's `vm` is a change to the spec of each of its vms, applied as an edit of the vm's own document would be, by the classes of [in-place updates](../spec/kinds/vm-instance.md#in-place-updates):

| what changed | what happens to a running vm |
|---|---|
| `contexts`, `namespaces` | the link is closed and opened again; the machine is not touched |
| `secrets` with `proxy` or `resource`, `tasks`, added or taken away | applied in place; the guest asks again for what was refused |
| `secrets` with `credential`, added, changed or taken away | another binding recreates the machine (an `Error` with `persistent: true`); a rotated value restarts it |
| `hooks.create` | the new list runs once on the running machine, without a restart, see [Create hooks of a pipeline](#create-hooks-of-a-pipeline) |
| `hooks.start` | the new list runs on the running machine, without a restart |
| `hooks.remove`, `routes`, `metrics`, `journal`, `persistent` | recorded; nothing runs |
| `memory`, `cpus` | a grow is a resize in place; a shrink stops the machine, updates it and starts it |
| `env`, `egress.allow`, `branchable` | the machine is stopped, updated and started once |
| `egress.deny`, `egress.block_private` | the machine is recreated, as for its own document |

A change that stops or recreates the machine is held for a vm that its pipeline counts as active (an open session, its agent at work, a busy cpu, see [pipeline.md](../spec/kinds/pipeline.md#idleness)) and applied once it is not. Meanwhile its status has `pending: { keys: ["env"], waits: "agent running" }` and the journal says `pipeline tickets changed env: applied when dsk-57 is idle`. `runy signal vm.instance/dsk-57 restart` applies it at once. A sleeping vm gets the change when it wakes, as today. A change that touches neither the machine nor stops it is applied at once.

A change of the pipeline's `template` still applies to new vms only: the template is read when the machine is created.

### Namespaces the hub enables

`namespaces` is a new key of `vm.instance` and `vm.template`, and of a pipeline's `vm`: a list of namespace names that the guest daemon enables in the vm's `workspaces`. It needs `daemon: true`.

- Every registration of the vm's workspaces sends the list with the contexts. In each workspace the namespaces the hub enables become exactly those: one dropped from the list is disabled there, unless it was also enabled inside the machine. A namespace enabled inside the machine (by `runy ns enable` in the guest, by an agent, by `runy ns enable -m`) is left alone.
- The guest records who enabled each namespace, as it records who loaded a context. `runy ns` in the guest shows the column ENABLED as `yes`, `by the hub` or `by hand and by the hub`.
- `runy ns disable` in the guest refuses a namespace the hub enables and that nobody enabled by hand: ``namespace integrator is enabled by the hub (vm integrator on desk); remove it from the vm's `namespaces` there``. One enabled by both is left enabled by the hub alone.
- A name that no source of a workspace declares is enabled all the same, so a context loaded later finds it on, and the workspace shows ``namespace x is enabled by the hub but no source of this workspace declares it``.
- The workspaces are registered after the create and start hooks pass when the hooks use the hub (see [Hooks that use the hub](../spec/kinds/vm-instance.md#hooks-that-use-the-hub)), so the namespaces' resources do not start before the hooks have set up the clone.
- `_` in the list is an error (``namespaces: the top level is always enabled``), as is a name that is not a valid namespace name (``namespaces: invalid namespace name `Web` ``). Without `daemon: true`: ``namespaces needs daemon: true``.

The rule that a namespace loaded through a context starts disabled is unchanged. The pipeline `tickets` above lists no namespaces, so a ticket's vm loads the stacks off and its agent enables the ones its ticket needs, as today. A role that always runs the same namespace says so with `namespaces`.

### Values that differ by hub

A hook names the hub's resources through expressions, rendered on the hub, and holds no values:

- the gateway's address of a secret is `${ secret.<name>.status.url }` (`http://forge.secret.localhost`, or with the proxy's port), which does not wait for the value and is the same address inside a vm that has the secret with `proxy: true`;
- a value that is not secret, such as the repository's path on the forge, is an `env` key of the pipeline, which the hooks get;
- a secret's value is never put into a hook. A placeholder in a hook stays a placeholder in the machine, as in a vm's `env`. `runy check` warns about one: ``pipeline integrator: vm.hooks.start[0] holds the placeholder of secret forge, which stays a placeholder in the machine; grant it under `secrets` with `proxy: true` and use `${ ns._.secret.forge.status.url }` ``.

### A long-lived vm of its own pipeline

A single vm with a role of its own, such as the integrator, stays a `vm.instance` declared in a file that names its pipeline. Its pipeline is then its home, as today: `runy vm run --ticket` does not choose it unless asked. The vm's document carries its life (removing it deletes the machine), and the pipeline still creates and deletes nothing. What changes is that the vm takes the pipeline's template and settings, so its document holds only what is its own, such as `machine`.

### Diagnostics

| where | message |
|---|---|
| pipeline | ``pipeline tickets: `vm.<key>` is not for a pipeline to set: ...`` for `template`, `pipeline`, `branch`, `from`, `pack` (an error, as today) |
| pipeline | ``pipeline tickets: `vm.<key>` is ignored: it comes from the template devbox; a pipeline's vm sets ...`` (a warning) |
| pipeline | errors of a key it takes, with the key's path: ``pipeline tickets: vm.secrets[1] (...)``, ``pipeline integrator: vm.namespaces: invalid namespace name ...`` |
| vm | ``pipeline integrator/integrator is not declared: its vm settings are not applied`` |
| vm | ``create hook 1 (pipeline integrator/integrator) failed: ...``, ``start hook 3 (pipeline integrator/integrator) failed: ...`` |
| vm, pipeline | ``secrets[0] (...): `drop: true` takes no other key than `secret` `` (`task` for `tasks`), an error |
| vm, pipeline | ``secrets[0] (...): `drop: true` takes away an earlier layer's grant, and a vm.template has none``, an error |
| vm, pipeline | ``secrets[0] (...): `drop: true` for secret <name>, which no earlier layer grants; it changes nothing``, a warning |
| vm status | `pending: { keys, waits }` while a change waits for the vm to be idle |
| guest workspace | ``namespace x is enabled by the hub but no source of this workspace declares it`` |
| guest `runy ns disable` | ``namespace x is enabled by the hub (vm <vm> on <host>); remove it from the vm's `namespaces` there`` |

## Compatibility

A pipeline whose `vm` has only `memory` and `cpus` behaves as before for the vms it makes. Those vms made for tickets before this change hold the copied keys in their applied documents; they are now the instance's own keys and win over the pipeline's, with the same values. They no longer follow a later change of the pipeline's `memory` or `cpus` until a person removes them from the vm's document.

A pipeline's `vm` that sets a key a vm of a template ignores (`image`, `volumes`, ...) got that key copied into the document and ignored with a warning on the vm. It is now ignored with a warning on the pipeline. Nothing that ran stops.

A vm declared in a file that names a pipeline gains the pipeline's settings on the first read after the upgrade. For a pipeline whose `vm` is empty nothing changes. For one with keys, the vm is updated by the classes above: a change of `env` restarts it once, when it is idle.

A pipeline's `vm.hooks.create` was copied into a ticket's vm and ignored there with a warning. It now runs once on each vm of the pipeline, those that exist included, on their next start or at once on a running one. A pipeline that set it by mistake should remove it before upgrading.

`namespaces` and an entry's `drop` are new keys. An older hub reports it as an unknown key of the vm's spec, and an older pipeline kind does not refuse it in `vm` but copies it into a ticket's vm, which then has the unknown key. A guest daemon follows the hub's build, so the guest understands the list the hub sends.

Migrating a template's role grants is moving their entries from the template's `secrets` to the pipeline's `vm.secrets`. Entries with `resource` or `proxy` are applied in place and do not restart a vm. A `credential` entry moved this way is the same binding for the pipeline's vms, which are not recreated; the vms of the template that lose it are.

## Alternatives

- **Enabling namespaces with a flag on a context entry** (`{ "path": ..., "namespace": "integrator", "enabled": true }`). The config is shared by every daemon that loads the context, including one where a person loads it by hand, and every vm that loads the context would have the namespace on. The role, not the config, knows whether a namespace should run.
- **Enabling every namespace that a context loaded by the hub brings.** It would turn the product stacks on in every ticket's vm, where they are meant to stay off until the agent enables the ones its ticket needs.
- **A pipeline that makes its one vm** (`awake: 1` with a fixed name). A pipeline creates and deletes nothing, and a vm whose existence depends on another resource's keys would be deleted by an edit of them. A declared document keeps the vm's life where it is read.
- **Keeping the copy at creation, and fixing only `env`.** A change to the role would still not reach the vms that exist, and declared vms would still repeat the pipeline.
- **Taking a grant away with `grant: false`, or a separate `drop:` list of resources.** `grant: false` reads as one more way to use the secret beside `credential`, `resource` and `proxy`, and a separate list would key the same resource in two places. `drop: true` on an entry keeps one entry per resource per layer.
- **Running a pipeline's create hooks on every start.** The role's setup, such as pointing a clone at the forge, is done once per vm, and a start hook has to be written to repeat safely.
- **Letting an instance set hooks.** The hooks of one vm are rare; the role's are not. This is left for a later proposal.
- **Appending `contexts` across layers.** A role could not drop a context of the template, and the integrator would load the ticket agent it has no tickets for.
- **Reading a pipeline's expressions in the vm's namespace,** as a template's are. A role pipeline kept in its own namespace, switched on and off as a whole, would have to read top-level resources through a vm at the top level, and the meaning of an expression would depend on which vm it is read for.

## Open questions

None.

Later, outside this proposal:

- **Shared settings between pipelines.** Two pipelines of the same role on different drivers (local and cloud) repeat the same `vm` block. The repetition is accepted for now; a way for a pipeline to take another's settings may come later.
- **Pacing.** A change that restarts machines waits for each vm to be idle, and goes to every idle vm at once. Sending it to one vm at a time may come later.

## Status

Draft (2026-12-19).
