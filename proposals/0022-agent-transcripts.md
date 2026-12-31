# 0022: Transcripts of agents on their tickets

## Summary

A pipeline with `transcripts: true` puts what its agents did on a ticket on that ticket, as an [artifact](0003-artifacts.md) that asks for no review. Its top says where the time went: the turns, the longest steps, and the tools that ran again and again. It stays when the vm is deleted.

## Motivation

An agent took four hours for a small ticket. Whether it waited for a build, ran the same failing test twenty times or sat in a tool that never ended is in its journal, in its vm. The vm is deleted soon after the ticket is done, and with a [pool](0021-vm-pool.md) its agent is taken away between two tickets. What an agent does now is shown on the ticket ([0020](0020-live-activity.md)), and is not kept.

## Behaviour

```yaml
kind: pipeline
name: tickets
spec:
  template: devbox
  agent: { template: coder }
  transcripts: true
```

Each time a turn of an agent ended, however it ended, its conversation is added to the tickets it had in that turn, as `transcript-<agent>.txt`: a new artifact the first time, then its next version. Each version has the whole conversation since the agent first had the ticket. Several agents of a vm have a transcript each.

```
Transcript of coder in dsk-57@desk on DSK-57
2026-01-01 00:00:00 to 2026-01-01 01:08:20 UTC: 1h 08m, 1h 06m of it in 2 turns

Turns
  4m 38s  turn 1 at 00:00:02, 3 tools: the turn ended
  1h 01m  turn 2 at 00:06:40, 1 tool: the turn was ended

Longest steps
  1h 01m  at 00:06:41 in turn 2: npm test (did not end)
  3m 15s  at 00:00:05 in turn 1: npm test (failed)
     45s  at 00:03:50 in turn 1: no tool ran, until: The test needs a port.

Repeated tools
      3x  1h 04m together: npm test

Conversation
-- 2026-01-01
00:00:02 user      DSK-57 was routed to this vm.
00:00:05 tool      [failed, 3m 15s] npm test
```

- It has the messages, the texts of the agent, and the title, outcome and duration of each tool. The input and output of a tool and the agent's reasoning are left out.
- Live secret values are masked, by the vm and again by the host. A secret that runy does not know is not masked in a title or a text.
- A log, such as a transcript, has the review state `none`. It marks no card and waits for nobody. A person can still comment on it and give a verdict.

## Compatibility

Nothing changes for a pipeline without the key. A computer on an older runy shows a transcript as `requested`. A vm on an older runy needs no change.

## Alternatives

- **On without a key.** A transcript goes to every paired computer that has the workspace. That is for the owner of the pipeline to decide.
- **Only when the ticket is closed.** An agent that is stuck does not close its ticket, and the vm may be gone by then.
- **The agent adds it itself.** One that is stuck does not.
- **The whole journal with inputs and outputs.** It is many times larger, and has the contents of files and the output of commands.

## Open questions

- A turn that never ends has no transcript until somebody interrupts it or its time limit ends it. Should a long turn be added while it runs?
- Every version is kept. Should old versions of a log be dropped?

## Status

Discussion (2026-12-31).
