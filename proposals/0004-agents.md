# 0004: Agents

## Summary

A coding agent becomes a resource. An `agent.template` says what a group of agents has in common: the program, the model, the instructions, what they may do and what they may cost. An `agent.instance` is one conversation made from it. runy starts the agent's program, sends it messages, keeps those that wait, and goes on with the conversation after a crash, a restart of the daemon, an upgrade or a reboot. `runy agent run|ls|show|log|send|interrupt|rm` are the commands.

## Motivation

A person who lets several agents work in one repository keeps a terminal for each of them. Which one waits and which one is at its limit has to be looked up in every terminal, an agent ends with its terminal, and what it may do is set by hand each time. A script that wants to start an agent and tell it something later has no name to call it by.

The services of a workspace already have what is missing: a name, a state, a journal, and somebody that starts them again.

## Behaviour

```yaml
kind: agent.template
name: builder
spec:
  harness: claude
  model: sonnet
  permissions: { mode: edits, allow: [Read, "Bash(npm test *)"] }
  limits: { turns: 20, budget_usd: 5 }
```

```sh
runy agent run builder --name icons --task "Draw the two missing icons" --worktree icons --label ticket=DSK-12
# worktree/icons.tree created
# agent.instance/icons created
runy agent log icons -f
runy agent send icons "Use the colours of the old ones"
runy agent interrupt icons
runy agent rm icons
```

- **The template is reviewed once.** An instance sets its task, folder, environment, labels, model and limits. The instructions and the permissions are the template's alone.
- **Nobody is asked.** What the template does not allow is refused at once, and the refusal is in the journal. Nothing waits for an answer.
- **Messages are kept.** `send` returns once the message is stored. It goes into the running turn, or opens the next one. An interrupt ends the turn and not the queue.
- **The conversation stays until its document is removed.** `runy stop` ends the turn and keeps the rest. A turn that was cut off by a crash or a restart goes on.
- **Costs have an end.** A template and an instance can limit turns and money. An instance at a limit is `done`. A program that keeps crashing is given up.
- **The account's plan has a limit too.** An instance that meets it is `limited`, says until when, and goes on by itself.
- **runy chooses the program.** Each release of runy names one version of the program that runs the agent, with its checksum, and downloads it on first use.

The kinds are described in [spec/kinds/agent-template.md](../spec/kinds/agent-template.md) and [spec/kinds/agent-instance.md](../spec/kinds/agent-instance.md), the commands in [spec/cli.md](../spec/cli.md#runy-agent).

## Compatibility

- Nothing changes for a workspace without agents. Both kinds are new, and nothing is downloaded before the first instance runs.
- An older runy does not know the kinds. It reports `unknown kind` for such a document and runs the others.
- The kind that was called `agent` in earlier nightly builds is `box`. `kind: agent` is an error that names the two new kinds and is not read as one of them.

## Alternatives

- **One kind with everything in it.** Each instance would repeat the permissions, and a person would have to review every one of them.
- **A process with a terminal.** It works for a person who looks at it. Nothing can tell from the outside whether the agent waits, was refused something or is at a limit, or put a message into a running turn.
- **Any version of the program that is installed.** What an agent does when it is told to stop, or is started again, differs between versions. One that was not tested can lose a message or cost money in a loop.
- **Waiting for a person at a permission.** This needs a place to ask and to answer. It comes later. Until then a refusal is better than an agent that waits for nobody.

## Open questions

1. **Asking.** How a person is asked for a permission and answers, in the console and on the command line.
2. **Other programs.** The key `harness` is made for more than one. Which comes next is open.
3. **Waiting in a script.** A command that returns when an agent is idle.
4. **Agents in a vm.** The same document should work there, with a sign in that does not leave the host.

## Status

Accepted (2026-12-14). Both kinds and the commands are in the nightly channel.
