# agent.instance

Scope: one conversation with a coding agent, made from a template. It goes on over the end of the agent's program, a restart or an upgrade of the daemon, and a reboot.

Status: Unreleased (nightly). Proposal: [0004](../../proposals/0004-agents.md).

Documentation: [agent.instance](https://runy.dev/kinds/agent-instance/). Related: [agent-template.md](agent-template.md), [the command line](../cli.md#runy-agent).

(Unreleased) An instance a hub delivers into a vm for its pipeline (see [pipeline.md](pipeline.md#an-agent-the-hub-delivers)) is an instance like any other. Its document is the hub's: `runy apply` and `runy delete` refuse its id in the vm, and `runy agent rm` with them. Its signals and `runy stop` work.

## Spec

`template` is required. Unknown keys are rejected, and so is a key that only a template has (`harness`, `prompt`, `permissions`, `claude`), so that a template can be reviewed once for all its instances.

| field | type | default | meaning |
|---|---|---|---|
| `template` | string | required | `<name>` in the instance's namespace, or `<namespace>/<name>` |
| `task` | string | none | the first message. Without one the agent waits for a message |
| `cwd` | string | the workspace root | the folder the agent works in, relative to the workspace root |
| `env` | map of strings | `{}` | over the template's `env`, key by key |
| `labels` | map of strings | `{}` | names for tools to find it by. runy gives them no meaning |
| `model` | string | the template's | another model |
| `limits` | map | the template's | over the template's `limits`, key by key |

```yaml
kind: agent.instance
name: icons
spec:
  template: builder
  task: Draw the two missing icons.
  cwd: ${ child.worktree.tree }
  labels: { ticket: DSK-12 }
children:
  - { kind: worktree, name: tree, spec: { branch: icons } }
needs: ["${ child.worktree.tree.status.ready }"]
```

A template that does not exist makes the instance `Error` (``no agent.template `_/builder` ``).

- The task is sent once. Another task later is not sent, and a warning in the journal says so.
- A conversation belongs to its folder. Another `cwd` after it has begun is an error.

## The program

Claude runs through an adapter, `claude-agent-acp`, whose release holds the `claude` it was made with. Each release of runy names one version of it, with the sha256 of the archive for each platform, and uses no other. The first instance downloads it into the cache folder, which is a download of about 190 MB and takes about 400 MB unpacked. The sum is checked before anything is unpacked. An archive with another sum is not used, and the instance is `failed`. Without a network the instance stays `starting`, says why in `reason`, and tries again by itself.

The agent's program runs while there is something to do and stays for the next message. It is signed in as the user is on that computer.

(Unreleased) In a vm the program runs at a lower CPU priority than the vm's daemon, ten steps nicer, and so does every tool it runs. A build or a test suite the agent starts can then take every CPU of the vm while the vm's daemon, its link to the host and the driver's agent in the guest still answer. On a host the program runs at the daemon's priority.

Its environment is the daemon's, with the spec's `env` over it. Variables that begin with `CLAUDE` are left out, since a daemon can have been started from a Claude session and they would be that session's. `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_OAUTH_TOKEN` and `CLAUDE_CODE_USE_BEDROCK`, `_FOUNDRY` and `_VERTEX` are kept. Others can be set in `env`.

## Status

```json
{
  "state": "running", "reason": null,
  "template": { "id": "_/agent.template/builder", "stale": false },
  "harness": { "name": "claude", "adapter": "0.117.1" },
  "session": "0197a3c2-5e10-7b3f-9c41-2d6a8e0f4b17",
  "turn": { "number": 3, "started_at": 1797276460381 },
  "queued": 0,
  "last": { "at": 1797276465112, "text": "The two icons are drawn." },
  "usage": { "turns": 2, "cost_usd": 0.31, "input_tokens": 51234, "output_tokens": 2210 },
  "limit": { "status": "ok", "window": "5h", "used_percent": 40, "resets_at": "2030-01-01T12:00:00Z" },
  "labels": { "ticket": "DSK-12" }
}
```

| state | meaning |
|---|---|
| `starting` | its program is downloaded, started or resumed, or will be soon |
| `running` | a turn runs |
| `waiting` | (Unreleased) no turn runs, and work the agent started still runs in the background. It goes on by itself when some of it ends |
| `idle` | it waits for a message |
| `limited` | the usage limit of the account's plan is reached. It goes on by itself at `limit.resets_at` |
| `done` | a limit of the spec is reached |
| `failed` | its program cannot run, or its turns kept failing (Unreleased) |

- `${ agent.instance.<name> }` reads `status.state`.
- `reason` says what a person has to know about the state: which limit was reached, why it failed, what is being waited for, or that the last turn failed. While it is `waiting` it names the first piece of the work and counts the others: `runs in the background: Build the release (and 1 more)`.
- Times are in milliseconds since 1970, except `limit.resets_at`, which is as the provider says it.
- `turn` is `null` while none runs, and until the agent has taken the message that opens one. `last` is what the agent said last, at most 1 KiB of it.
- `usage` counts the whole conversation. `usage.turns` has the turns that ended.
- `limit` is the fullest limit of the account's plan that the harness reported, or `null`.

### Work in the background

Unreleased (nightly).

An agent can start a command, or another agent, that runs beside its turns, and end its turn meanwhile. The harness says what runs so and when it goes on by itself, and runy goes by that.

- While any of it runs and no turn does, the state is `waiting`. A message sent then opens a turn at once, as in `idle`.
- When some of it ends, the agent usually goes on without a message. That is a turn like any other: the state is `running`, `turn` has its number and start, and it counts in `usage.turns`, towards `limits.turns` and for `limits.turn_time`. An `interrupt` ends it. When it fails, it goes on as in [When a turn fails](#when-a-turn-fails). A message sent into it joins it.
- When the last of it ended and the agent does not go on within two seconds, the state is `idle`.
- When the agent's program ends, what it had started is waited for no more.
- Work that never ends, such as a server started in the background, keeps the agent `waiting`.
- An agent whose program was started by an earlier runy says nothing of this until its program is started again: it is `idle` meanwhile.

## Messages

`send` stores a message and answers. Each message waits until the agent has it, in the order they came.

- While a turn runs, a message goes into it, and the agent reads it after the tool that runs. When the harness cannot do that, the message opens the next turn.
- A message that the agent did not take before its turn ended is sent again. None is lost by a crash, a restart or an upgrade. When the agent's program ends in the moment between getting a message and its first sign of having read it, the message is sent again and the agent may see it twice.
- `queued` has the number of messages that wait.

## When something ends

| what | the running turn | the conversation and the messages that wait |
|---|---|---|
| `interrupt` | ends | stay. The messages are sent next |
| the agent's program ends by itself | goes on in a new one | stay |
| `runy stop` | ends | stay until `runy start` |
| the daemon stops, is killed, or the computer restarts | goes on when the workspace runs again | stay |
| the daemon is upgraded in place | goes on without a break | stay |
| the document is removed | ends | are deleted |

- A turn goes on with one message from runy that says it was cut off, that nobody interrupted it, and that the outcome of a tool that ran is unknown.
- Before the program is started again, everything the last one left running in its process group is killed.
- A program that ends by itself is started again after 1, 2, 4, 8 and 16 seconds. After the sixth end in a row without a finished turn the instance is `failed`, until a `restart` or a changed spec.
- A turn that the plan's limit ended goes on at the reset with one message that says so. Instances that were stopped by the limit go on one after another.

### When a turn fails

Unreleased (nightly).

- A turn that fails (an error of the model or of its gateway) goes on after a pause with one message from runy that says it failed and why. The pauses are 30 seconds, 1 minute and 2 minutes. While it waits the state is `starting`, the message is `queued`, and `reason` says `the turn failed: <error>; it goes on in 30s (try 1 of 3)`.
- A turn that runs longer than `limits.turn_time` (one hour unless the template says otherwise) is ended as an `interrupt` ends it, and goes on the same way, with a message that says it ran over the limit and that a tool it ran was stopped.
- After the fourth such turn in a row the instance is `failed`, its `reason` the last error with `(4 turns in a row)` and that a `restart` tries again. It stays so until a `restart` or a changed spec. A turn that ends well counts the row from zero.
- In a vm whose host cannot be reached a failed turn does not count in that row: no turn is tried until the host is back, however long that takes, and then it goes on with the same message. `reason` says that it waits for the host.
- An `interrupt` while it waits drops the message that goes on.
- Deleting the conversation deletes what runy keeps of it. The harness's own record of it, in the harness's folder, is not touched.

## Limits of the spec

- At `limits.turns` the instance takes no more turns. The last one is not cut short.
- At `limits.budget_usd` the running turn is ended. The cost is known after a request to the model, so the sum can be a little over the limit.
- A `send` or a `restart` to an instance that is `done` is refused with the limit. A higher limit in the spec lets it go on, with the messages that wait.
- The cost is what the harness reports, over all runs of its program. The harness does not say whether a new run goes on from the last sum or begins at zero. runy never counts an amount twice, and can miss a part of the cost when a run that began at zero reports more at once than an earlier run did in all.

## Signals

| signal | effect |
|---|---|
| `{ "send": { "text": <text> } }` | stores a message. Refused when the instance is `done` or `failed`, and for an empty text |
| `interrupt` | ends the running turn. Refused when none runs |
| `restart` | ends the program and starts it again, also after `failed` and `limited`. A running turn goes on |

Any other signal is an error.

(Unreleased) `{ "send": { "text": "...", "fresh": true } }` begins a new conversation with the text. Turns, cost and failures count from zero. The log keeps the lines of the conversation before.

## Journal

One line for each message, each text of the agent, each tool with its input and its outcome, each refusal, and each start and end. The field `who` is `user`, `assistant`, `tool` or `system`, and `turn` is the number of the turn. A text is cut at 8 KiB. The journal keeps the last 10 000 lines. The agent's reasoning and what its program writes to stderr are lines at the level `debug`.

The address of the account the agent is signed in with is not written anywhere.

## Open questions

- Unspecified: the text of the messages runy sends by itself.
