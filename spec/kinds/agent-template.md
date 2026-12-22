# agent.template

Scope: what a group of coding agents has in common: the program that runs them, the model, the standing instructions, the permissions and the limits.

Status: Unreleased (nightly). Proposal: [0004](../../proposals/0004-agents.md).

Documentation: [agent.template](https://runy.dev/kinds/agent-template/). Related: [agent-instance.md](agent-instance.md).

A template runs nothing. Its spec is put under the spec of every instance that names it.

(Unreleased) A pipeline whose `agent` is a mapping names a template of the hub, of its own namespace or of another, which the hub renders in the template's namespace and delivers into each vm of the pipeline with one instance of it, see [pipeline.md](pipeline.md#an-agent-the-hub-delivers). In the vm it is an `agent.template` like any other, except that only the hub changes it.

## Spec

`harness` and `model` are required. Unknown keys are rejected.

| field | type | default | meaning |
|---|---|---|---|
| `harness` | string | required | the program that runs the agent. `claude` is the only one. Another name is an error |
| `model` | string | required | the model, as the harness names it. A model the harness does not set makes the start fail |
| `prompt` | string | none | standing instructions, added to the harness's own |
| `permissions.mode` | string | `none` | `none`, `edits`, `plan` or `all` (Unreleased), see [Permissions](#permissions) |
| `permissions.allow` | list of strings | `[]` | what the agent may do, as rules of the harness. An error with `mode: all` (Unreleased), which allows everything |
| `permissions.deny` | list of strings | `[]` | what it may not do, as rules of the harness |
| `limits.turns` | integer from 1 | none | turns an instance may take |
| `limits.budget_usd` | number above 0 | none | what an instance may cost, in US dollars |
| `limits.turn_time` | duration, or `never` | `1h` | how long one turn may run (Unreleased): `30s`, `45m`, `2h`, or a number of seconds. A turn over it is ended and tried again, see [agent-instance.md](agent-instance.md#when-a-turn-fails) |
| `env` | map of strings | `{}` | environment variables of the harness. A `${ secret.<name> }` is put in when the harness starts and is neither stored nor shown |
| `claude.settings_from` | list of `user`, `project`, `local` | `[]` | the settings files Claude loads. None unless said, since their rules and hooks would add to the template's |
| `claude.executable` | string | the one that comes with the adapter | another `claude` program, relative to the workspace root |

```yaml
kind: agent.template
name: builder
spec:
  harness: claude
  model: sonnet
  prompt: Run the tests before you say that you are done.
  permissions:
    mode: edits
    allow: [Read, Grep, Glob, "Bash(npm test *)"]
    deny: ["Bash(git push *)"]
  limits: { turns: 20, budget_usd: 5 }
```

## Permissions

Nobody is asked. What the rules and the mode do not cover is refused at once, the agent is told so and goes on, and the refusal is a line of the instance's journal.

| mode | without a rule |
|---|---|
| `none` | the agent reads in its folder and changes nothing |
| `edits` | changes of files are allowed |
| `plan` | the agent reads and plans and changes nothing |
| `all` (Unreleased) | everything is allowed but what `deny` names |

In each mode Claude reads files in the agent's folder, and runs commands there that it knows to only read (`git log`), without a rule. To read outside the folder, to change something in `none`, and to use the network need a rule.

`mode: ask` is an error: it is not supported yet. The harness's mode without any check is never used.

### Every tool, in a vm (Unreleased)

With `mode: all` the agent runs every tool without being asked or refused: each request is allowed at once, so a tool has no rule to match and a command may have pipes or change folders. `deny` still applies: the harness refuses what it names before anyone is asked. `allow` has nothing to add and is an error.

The mode is for an agent in a vm, where the machine is the boundary: a vm holds no secret value, reaches no private address unless it is given one, and leaves through what its host grants. On a host an agent can do what its user can, so there the mode is refused.

A template may say `mode: all` anywhere. Where an instance runs decides:

- In a vm's daemon whose host, asked over the vm's link, says that the machine is its vm, the instance runs.
- In a vm made from a template or a pack whose link is not up yet, it waits with `state: starting` and a `reason`, and looks again.
- In any other daemon (a host, a machine reached over ssh), it does not start: `state: failed`, with the reason and the modes to use instead as its `reason` and error condition, and a message to it is refused. The daemon looks again about once a minute, and at once on `restart` or a changed spec.

A running agent takes the mode when its harness starts again: after its turn when the spec changed, or on `restart`. The conversation goes on.

## Status

```json
{ "instances": ["_/agent.instance/icons"] }
```

`instances` has the ids of the instances with a conversation, also of those that do not run. `${ agent.template.<name> }` has no default value.

## Changes

A changed template reaches its instances. One with a running turn takes it when the turn is over: its harness is started again, with the same conversation. `limits` count at once. A changed `prompt` is for new conversations: an instance keeps the one its conversation began with and says `template.stale`.

## Signals

None. Any signal is an error.

## Open questions

- Unspecified: which rules a harness understands in `allow` and `deny`. They are passed on as they are.
