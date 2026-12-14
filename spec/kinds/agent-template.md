# agent.template

Scope: what a group of coding agents has in common: the program that runs them, the model, the standing instructions, the permissions and the limits.

Status: Unreleased (nightly). Proposal: [0004](../../proposals/0004-agents.md).

Related: [agent-instance.md](agent-instance.md).

A template runs nothing. Its spec is put under the spec of every instance that names it.

## Spec

`harness` and `model` are required. Unknown keys are rejected.

| field | type | default | meaning |
|---|---|---|---|
| `harness` | string | required | the program that runs the agent. `claude` is the only one. Another name is an error |
| `model` | string | required | the model, as the harness names it. A model the harness does not set makes the start fail |
| `prompt` | string | none | standing instructions, added to the harness's own |
| `permissions.mode` | string | `none` | `none`, `edits` or `plan`, see [Permissions](#permissions) |
| `permissions.allow` | list of strings | `[]` | what the agent may do, as rules of the harness |
| `permissions.deny` | list of strings | `[]` | what it may not do, as rules of the harness |
| `limits.turns` | integer from 1 | none | turns an instance may take |
| `limits.budget_usd` | number above 0 | none | what an instance may cost, in US dollars |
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

In each mode Claude reads files in the agent's folder, and runs commands there that it knows to only read (`git log`), without a rule. To read outside the folder, to change something in `none`, and to use the network need a rule.

`mode: ask` is an error: it is not supported yet. The harness's mode without any check is never used.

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
