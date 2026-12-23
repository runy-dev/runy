# 0012: The pipeline's agent

## Summary

A pipeline's `agent` may be a mapping that names an [agent.template](../spec/kinds/agent-template.md) of the hub. The hub then gives each vm of the role its agent: it renders the template and one instance of it, and puts both into the vm's daemon when it registers the vm's workspaces, beside the contexts and the namespaces. The agent a pipeline tells its items to is so declared where the pipeline is, with the role, and no longer in a file of the repository that every vm clones. The string form of [0009](0009-pipeline-vm-settings.md) stays: it names an agent the vm declares itself.

This proposal is stacked on 0009, [0010](0010-pipeline-feeds.md) and [0011](0011-pipeline-routing.md).

## Motivation

A hub `desk` has the pipeline `tickets` of 0011. Its vms are made from the template `devbox`, whose build clones the repository, and each vm loads the context `devbox` of that clone, which declares the agent `orchestrator` and its template. Four things follow:

- The agent is the role's, but it is not declared with the role. The pipeline says `agent: orchestrator` and trusts that every clone declares an agent of that name. A clone made before the agent was renamed, or a branch that removed it, has none, and its vm says `no agent`.
- The agent's instructions are in the clone. A change of the prompt reaches a vm when its clone is updated, each at another time, and a vm that works on a branch runs the prompt of that branch. Nothing on the hub says which vm runs which instructions.
- The instructions cannot hold what only the hub knows: the host name of the secrets gateway, the id of the workspace, the name of the pipeline. A file in the repository is the same on every computer, so these are worked around with environment variables and with text that says "ask the hub".
- An agent that runs every tool (`permissions.mode: all`) is declared by the very files it can edit.

A role that brings its own agent needs none of that: the pipeline names a template on the hub, and every vm of the role runs it.

## Behaviour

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
  limits: { turn_time: 2h }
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
  feed:
    board:
      labels: [agent]
  group:
    by: item.parent ?? item.key
  max_vms: 6
```

Each vm of `tickets` runs the agent `orchestrator`, with the prompt as the hub rendered it, and the pipeline tells it the vm's tickets. No file of the clone declares it.

### The two forms of `agent`

| `agent` | meaning |
|---|---|
| `<name>` or `<namespace>/<name>` | as in 0009: the `agent.instance` of that name that the vm declares itself, in its first workspace |
| `{ template, model, limits, env }` | new: the hub delivers the agent, see below |

The mapping's keys:

| key | default | meaning |
|---|---|---|
| `template` | required | the name of an `agent.template` of the hub, in the pipeline's namespace |
| `model` | the template's | another model, as an instance's `model` |
| `limits` | the template's | over the template's `limits`, key by key, as an instance's |
| `env` | `{}` | over the template's `env`, key by key, as an instance's |

Any other key is an error of the pipeline: ``pipeline tickets: `agent.task` is not a key of a pipeline's agent (keys: template, model, limits, env)``. An instance's `task`, `cwd` and `labels` are not set: the agent has no first message, since the pipeline tells it its work, and it works in the root of the vm's first workspace.

`agent` stays optional: a pipeline without one only puts its vms to sleep and wakes them. A task feed (0010) and `group` (0011) need an `agent`, in either form.

**The pipeline's agent id.** Where the pipeline reads, tells and restarts its agent, and where it names it (its status, its journal, the note on a ticket), it uses one id: for the string form the name as written, as in 0009; for the mapping the template's name at the top level of the vm's first workspace, `orchestrator` above. Everything 0010 and 0011 say about the agent (sending, the record of what was told, restarting a failed one, the note when it stops) holds for both forms.

### What the hub delivers

For each vm that takes the pipeline's settings (a vm made from a template that names the pipeline, see [0009](0009-pipeline-vm-settings.md#which-vms-take-them)) the hub delivers two documents into the vm's first workspace, at the top level:

- the `agent.template` named `<template's name>`, with the template's spec as rendered on the hub;
- the `agent.instance` named `<template's name>`, with `template: <template's name>` and the mapping's `model`, `limits` and `env`.

They are applied documents of the guest's workspace, marked as delivered by the hub, as 0009 marks the namespaces the hub enables. The vm needs `daemon: true`; without it the vm has the warning ``the agent of pipeline tickets needs `daemon: true` ``.

- **When.** With every registration of the vm's workspaces, after the contexts and the namespaces, so the order of 0009 holds: the agent starts after the create and start hooks have passed. A change of what is delivered is sent again when it happens, without closing the link.
- **Exactly these.** The documents the hub delivers to a workspace become exactly the two of the vm's pipeline. A vm whose pipeline has no `agent` mapping is delivered none.
- **In the guest.** The instance runs in the guest's daemon as any `agent.instance`: where it may run with `permissions.mode: all`, its program, its conversation, its limits and its signals are as [agent-instance.md](../spec/kinds/agent-instance.md) says. `runy ps` shows it with `(delivered by the hub)` where an applied document has `(applied)`, and `runy get` says `Source: delivered by the hub` with what delivers it.
- **Not editable there.** A delivered document cannot be changed or deleted in the guest, by `runy apply`, `runy delete`, an agent, or from the hub with `-m`: ``agent.instance/orchestrator is delivered by the hub (the `agent` of pipeline tickets on desk); change it there``. Its signals (`send`, `interrupt`, `restart`) and `runy stop` work as for any instance.

### Rendered on the hub

The template's spec and the mapping are rendered on the hub, in the namespace of the document each is written in, when they are delivered. The guest gets literal values and evaluates nothing in them again: a `${` that is left in a rendered text is text.

- An expression may read what the hub knows: a secret's `status.host` or `status.url`, `workspace`, another resource's status, `env` of the hub's daemon. `self` is the vm the agent is delivered to, so `${ self.name }` is that vm's name.
- A secret's value is refused, in the prompt, in `env` and anywhere else: ``pipeline tickets: agent.env.FORGE_TOKEN reads the value of secret forge, which a vm never holds; grant the secret to the vm under `secrets` and use its gateway``. An `agent.template` of the hub whose `env` reads a secret's value can still be used by agents on the hub. Only its delivery is refused.
- While an expression waits for a status the vm is Pending and says what it waits for, as with any expression of its role. Nothing new is delivered, and what was delivered stays.

### Changes

A change of the delivered agent follows the rules of [agent.template](../spec/kinds/agent-template.md#changes), not the hold of 0009: it is delivered at once, an instance with a running turn takes it when the turn is over, `limits` count at once, and a changed `prompt` is for new conversations, so an instance whose conversation began with another prompt says `template.stale`. The rendered text is what is compared: a value an expression reads that changes, such as a host name, is a changed prompt.

One prompt serves every vm of the pipeline. A changed prompt can no longer be tried in one vm or on one branch of the repository first. It reaches all of them. To try one, a second pipeline with another template takes the tickets it is given.

### When it is taken away

The conversation of a delivered agent lives as long as its vm has it.

- A vm that leaves the pipeline (its `pipeline` is removed or names another), a pipeline that drops `agent` or changes it to the string form, and a mapping that names another template take the delivered documents away. The hub does so only when the vm is idle in the sense of [0009](0009-pipeline-vm-settings.md#a-change-reaches-a-vm): no turn runs, no message waits, no session is open, and it has been quiet for two minutes, or it is not running. Until then the change is held as 0009 holds one: the vm's `status.held` lists `agent`, `runy ps` shows `held: agent (until idle)`, and `restart` takes it at once.
- Taking the instance's document away deletes its conversation and the messages that wait, as removing any `agent.instance` does. The harness's own record in the vm is not touched. Another template is a new instance with a new conversation, and the pipeline tells it the whole list (0010) or its tickets as assigned.
- A pipeline that is stopped still gives its role, and its agent with it. A pipeline that is removed, or whose namespace is disabled, leaves its vms on their last applied settings (0009), the agent among them: nothing is taken away.
- Deleting the vm deletes the conversation with the machine.

### An agent the vm declares in its files

A workspace's files win over applied documents, and so here: when a source of the guest's workspace declares an `agent.instance` or an `agent.template` with the id of a delivered one, the file's document is the resource and the delivered one is not used. The pipeline tells that agent, since it has the pipeline's agent id, and the vm's status has `agent.note`: ``agent declared in the vm's files``. Vms whose clones still declare the agent keep working with it until the clone drops the file, and then run the delivered one, with a new conversation.

### Branches

A branch starts from its source's disk, which holds the source's delivered documents and its agent's conversation. It keeps them as a copy, still marked as delivered by the hub, and the hub delivers nothing to it: a branch takes its role from its source (0009). The copy does not follow later changes of the pipeline's agent.

### Status

The pipeline's status gains, per vm, `vms[].agent_from`:

| value | meaning |
|---|---|
| `delivered` | the vm runs the agent the hub delivered |
| `stale` | it does, and its conversation began with an earlier prompt |
| `files` | the vm's files declare an agent of that id, and it is the one told |
| `waiting` | the hub has not delivered it yet: the vm is not registered, or an expression waits |
| `null` | the string form, or no `agent` |

and at the top `agent`, the pipeline's agent id, and `agent_template`, the hub's template as `<namespace>/<name>`, for the mapping. A vm's status gains `agent`, `{ id, pipeline, note }`, for a vm that is delivered one. `runy ps` shows the pipeline's summary as before, with `· 1 stale agent` when a vm's is.

### Checks

`runy check` and the daemon refuse, on the pipeline: an `agent` that is neither a string nor a mapping, a mapping without `template` or with a key the table does not have, a `template` that names no `agent.template` in the pipeline's namespace (``pipeline tickets: no agent.template `_/orchestrator` ``), a template that is invalid, a `model` that is not a string, `limits` or `env` that is not a mapping, and a reference to a secret's value in what is delivered.

## Compatibility

A pipeline whose `agent` is a string, or that has none, behaves as before.

A pipeline that changes from the string `orchestrator` to a mapping whose template is named `orchestrator` keeps its agent id. Vms whose clones still declare that agent go on with it and its conversation (`files`). A vm whose clone no longer declares it gets the delivered one with a new conversation, and is told its tickets again.

An older hub refuses `agent` as a mapping. A guest follows the hub's build. A guest of an older build ignores the documents sent with a registration, and its vm says `no agent`.

`runy apply` and `runy delete` in a vm now refuse the ids the hub delivers.

## Alternatives

- **Keeping the agent in the clone.** It is what this proposal replaces: the role's agent is declared by the files the agent edits, differs by clone, and cannot hold the hub's values.
- **Rendering in the guest.** The guest does not have the hub's resources, and a prompt that reads a secret's host would wait for ever, or read a guest's resource of the same name.
- **Delivering through a context** that the hub writes into the clone. A context is a folder of files of the workspace. The hub would write into a repository's working tree, and the files would be the agent's to edit.
- **Holding a changed agent until the vm is idle,** as 0009 holds a changed `env`. The template's own rule is already safe: a turn is never cut, and a prompt applies to new conversations only.
- **A new conversation for a changed prompt.** It would throw away the work of every running agent for a reworded sentence. `template.stale` says which ones run an earlier prompt, and deleting the vm or its agent's conversation is the way to start anew.
- **Letting one vm override the prompt.** It is what made vms differ. A second pipeline tries another prompt on the tickets it is given.
- **An agent on the hub that discovers work** and writes tickets or items for the pipelines. Rejected: a lister that is a language model does not print the same list twice, and under 0011 a list that flaps makes and retires vms; it costs on every poll, while a task that lists costs nothing; and an agent on the hub would read untrusted text with the hub's powers, and the tickets it writes would pass the rule of 0011 that keeps a vm from handing work to the pipelines. Discovery by an agent may come as a pipeline of its own, in a vm.

## Open questions

None. Later, outside this proposal:

- **A first message** (`task`) for a delivered agent.
- **Several agents per vm.** A role has one addressed agent, as in 0009.
- **Following the source** for a branch's copy.
- **A template of another namespace** than the pipeline's.

## Status

Accepted (2026-12-20). In the nightly channel.

Where the text above is no longer what runy does (2026-12-22):

- `agent.template` also takes `<namespace>/<name>`, with `_` for the top level. A bare name is still one of the pipeline's namespace. So the template need not be in the pipeline's namespace, as the key table and [Checks](#checks) say, and a template of another namespace is no longer left for later: `runy check` refuses a name that no document of the namespace it names has. The template's expressions are read in the template's own namespace, and the pipeline's `agent.env` in the pipeline's. The vm gets the template under its bare name at its top level, as before. See [pipeline.md](../spec/kinds/pipeline.md#an-agent-the-hub-delivers).
