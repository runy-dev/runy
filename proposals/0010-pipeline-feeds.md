# 0010: Pipeline feeds

## Summary

A pipeline's input becomes its `feed`. The board, which tells each vm's agent about the tickets assigned to the vm, stays the default, `feed: board`. A new kind of feed is a command that the hub runs every few minutes and that prints the current items, one JSON line each. runy compares each run with the last, tells the agent of each vm what is new, changed or gone, wakes a sleeping vm to tell it, and records what each agent was told, so a new agent gets the whole list and nothing is told twice. A poller that lists work somewhere else shrinks to a command that prints a list.

## Motivation

A hub `desk` runs an integrator: one vm whose agent lands the pull requests that are labelled for merging on the forge at `forge.example.com`. Something has to tell the agent when a request is labelled, or when its head moves. Today that is a process of the repository's own, outside runy, that runs on the hub for good. Every five minutes it lists the open requests through the secrets gateway, compares them with what it told before, kept in a state file of its own, wakes the vm, and sends the agent a message with `runy agent send -m`.

All of that except the listing is what a pipeline already does for tickets: it knows what the agent was told, sends only the difference, sends one message at a time, wakes a sleeping vm within its limit and keeps it awake while the agent works. The poller does it again, and less well:

- Its state file says what was told, but not to which agent. When the vm or its agent is made again, the new agent has been told nothing, and the poller, which believes it told everything, tells it nothing until a request changes. A person has to nudge it.
- It has to know the vm's machine name, the agent's id and how to wake the vm, and it has its own retries, backoff and log.
- Its failures are lines of a process's journal, and nothing on the pipeline says that the integrator's input is broken.

The board is one source of work; a forge's pull requests, a queue, an issue tracker or a folder of reports are others. A pipeline that could read any of them from a command would need only the command.

## Behaviour

```yaml
kind: pipeline
name: integrator
namespace: integrator
spec:
  template: _/devbox
  awake: 1
  sleep: { after: 15m }
  agent: integrator
  feed:
    cmd: forge-ready
    args: [--label, ready-to-merge]
    env:
      FORGE_URL: ${ ns._.secret.forge.status.url }
      FORGE_REPO: acme/app
    every: 5m
    timeout: 60
```

`forge-ready` lists the open requests with the label through the gateway and prints one line for each:

```json
{"id": "pr-5", "version": "3f9c2a1", "title": "Make the icons the same size", "text": "Labelled by ann. Head 3f9c2a1 on branch icons."}
{"id": "pr-8", "version": "77aa01c", "title": "Fix the login redirect", "url": "https://forge.example.com/acme/app/pulls/8"}
```

The agent `integrator` in the pipeline's vm is then sent:

```
[feed integrator of integrator@desk] 2 items: 2 new.

pr-5 "Make the icons the same size" is new (version 3f9c2a1).
  > Labelled by ann. Head 3f9c2a1 on branch icons.

pr-8 "Fix the login redirect" is new (version 77aa01c).
Link: https://forge.example.com/acme/app/pulls/8
```

### The feed

`feed` is `board` (the default) or a mapping that describes a command:

| field | default | meaning |
|---|---|---|
| `cmd` | required | the program, run directly with no shell, as a task's |
| `args` | `[]` | literal strings |
| `env` | `{}` | environment variables of the program. A secret placeholder is swapped for its value at each run, as for a task |
| `cwd` | the workspace root | the working directory, relative to the workspace root or absolute |
| `every` | `5m` | how long after a run ends the next one starts: a number with `s`, `m` or `h`, at least `30s` |
| `timeout` | `60` | seconds a run may take, a positive number at most 3600 |

- A pipeline has one feed. `feed: board` and a pipeline without `feed` behave as pipelines do today.
- The command runs on the daemon that holds the pipeline, the hub, in the pipeline's checkout. It runs as a task's program does: in its own process group, stdin on `/dev/null`, with the daemon's environment, the spec's `env`, then `RUNY_PIPELINE` (the pipeline's id) and `RUNY_FEED_RUN` (the run's id). A run past its `timeout` gets `SIGTERM` to its process group and `SIGKILL` 10 seconds later.
- The command reaches a service through the gateway as any process on the hub does: `${ secret.<name>.status.url }` in `env` names the gateway's address, and the command never holds the value. It needs no grant: grants are for machines. A secret's placeholder in `env` is swapped for the value, as for a task, for a program that has to hold it.
- Expressions in `feed` are read in the pipeline's namespace.
- The first run starts when the pipeline runs; each later one `every` after the previous one ended. Runs never overlap. The `feed` signal (`runy signal pipeline/integrator feed`) starts one now, unless one is going.
- A pipeline that is stopped or idle, or whose namespace is disabled, runs no feed. The items of its last good run are kept, and told when it runs again.
- The feed runs whether or not the pipeline has vms, and whether they sleep. With no vm, the items are listed in the status and told to nobody.
- A changed `feed` applies from the next run. Switching between `board` and a command forgets what each agent was told, so the first delivery after the switch tells the whole list.
- Without `agent` a command feed tells nobody, and `runy check` warns: ``pipeline integrator: `feed` has no `agent` to tell``.

The program's standard output is the list. Its standard error goes to the pipeline's journal, tagged with the run's id.

### Items

Each line of standard output is one JSON object; an empty line is skipped.

| key | required | meaning |
|---|---|---|
| `id` | yes | what the item is, stable across runs: 1 to 128 printable characters, no whitespace |
| `version` | no | a string that changes when the item changes (a head commit, an updated-at time). Without it the item's `title` and `text` are its version |
| `title` | no | one line, at most 200 characters |
| `text` | no | what the agent is told about it, at most 16 KiB |
| `url` | no | a link the message carries |

- A run is good when the program exits 0 and every line is a valid item. The list is its items, in the order printed.
- An empty output is a good run with no items: everything is gone.
- At most 500 items, at most 4 MiB of output and 32 KiB per line.
- A run is invalid, and its list is not used, when a line is not a JSON object, an item lacks `id`, has a key the table does not have, a value of the wrong type or over a limit, or two items have the same `id`. Its error names the first problem with the line's number: ``feed run 4f1c: line 3: `id` is required``, ``feed run 4f1c: line 7: unknown key `vm` ``, ``feed run 4f1c: line 9: id pr-5 is printed twice``.

### What is told

A vm of the pipeline is told about every item: a command feed has no assignment to vms. A pipeline with a command feed and several vms tells each of them the whole list, and `runy check` and the pipeline's status warn: ``pipeline integrator: the feed's items are told to each of its 2 vms``. A role with one vm, such as the integrator, is what a command feed is for.

For each vm, runy compares the last good list with what that vm's agent was told:

| event | when |
|---|---|
| new | an id the agent was not told |
| changed | an id it was told with another version |
| gone | an id it was told that the list no longer has. It does not wake a sleeping vm |

Delivery follows the board's rules (see [pipeline.md](../spec/kinds/pipeline.md#its-agent)):

- **One message for the difference.** Each delivery is one message with every event since the last, through the `send` signal over the vm's link. An item that changed twice is told once with its latest version; an item that came and went between two deliveries is not told.
- **One message at a time.** Nothing is sent while the agent has a queued message or is `done`, `failed` or `limited`. A message the agent took is recorded as told.
- **Awake.** A sleeping vm with a new or changed item is asked for, as a ticket's change asks for it, when `sleep.wake` has `tickets`; the pipeline wakes it within its limit and sends once it is awake. The journal says `integrator wanted: pr-5 new`. A vm whose agent is at work counts as active and does not sleep, as today.
- **When its agent stops.** A command feed has no tickets to write a note on. The pipeline's status says it in `stuck`, and the journal once, as for the board.

The message begins with `[feed <pipeline> of <vm>@<host>]`, then the counts:

```
[feed integrator of integrator@desk] 3 items: 1 new, 1 changed, 1 gone.

pr-9 "Bump the parser" is new (version 1c2d3e4).
  > Labelled by ann.

pr-5 "Make the icons the same size" changed (version 3f9c2a1, was 0b7e2d9).
  > Labelled by ann. Head 3f9c2a1 on branch icons.

pr-8 is gone.
```

An item is shown with its `title` when it has one, its `text` quoted and its `url` as `Link:`. The first delivery to an agent that was told nothing is the whole list, said so: `[feed integrator of integrator@desk] the whole list, 2 items.`, each item `is in the list`.

### What was told

What each vm's agent was told is kept on the hub with the vm, as for the board: the id and version of each item told, and the agent's conversation it was told to. A restart or an upgrade of either daemon tells nothing twice and misses nothing.

- A new or recreated agent, whose conversation is another one than the record's, is told the whole list.
- Deleting the vm deletes the record; a vm made again starts with none.
- A vm that leaves the pipeline, or a pipeline that switches feeds, forgets it.
- The command keeps no state. A program that prints the current list every time is enough.

### Failures

A run fails when the program exits non-zero or is killed at its timeout, cannot be started, or prints an invalid list. A failed run:

- keeps the last good list. Nothing is told and nothing is gone because of it, so a command that keeps failing never empties the list;
- is a journal line, `feed run 4f1c failed: exit status 1: <the last line of standard error>`, once per reason;
- puts the next run off: after `every`, then twice as long each time it fails again, up to one hour. A good run, a changed `feed` and the `feed` signal start the count again.

The pipeline stays running and goes on putting vms to sleep and waking them. Its status's `feed.state` is `failing`, and `runy ps` shows it in the summary.

### Status

The pipeline's status gains `feed`:

```json
{
  "feed": {
    "kind": "command", "state": "ok", "items": 2,
    "last_run": { "id": "4f1c", "at": 1797260000000, "took": 1840, "result": "ok", "items": 2 },
    "last_good": 1797260000000, "next": 1797260300000, "failures": 0, "error": null
  }
}
```

| field | meaning |
|---|---|
| `feed.kind` | `board` or `command` |
| `feed.state` | `ok`, `running`, `failing` (the last run failed) or `waiting` (no run yet) |
| `feed.items` | the count of the last good list |
| `feed.last_run` | `{ id, at, took, result, items }`; `result` is `ok`, `exit <n>`, `timed out`, `invalid` or `not started` |
| `feed.last_good`, `feed.next` | unix ms of the last good run and of the next run |
| `feed.failures`, `feed.error` | failed runs in a row and the last one's error |
| `vms[].told` | `<n> of <m> items` the vm's agent was told at their current version |

With a board feed `feed` is `{ "kind": "board" }`. `runy ps` adds the feed to the summary: `1 of 1 awake · feed 2 items, 3m ago`, or `feed failing: exit status 1 (3 runs)`. The console's pipeline page shows the last run, the items with their versions and which vm was told what.

### Checks

`runy check` and the daemon refuse, on the pipeline: a `feed` that is neither `board` nor a mapping (``pipeline integrator: `feed` is `board` or a command (`{ cmd, args, every }`)``), a mapping without `cmd`, an unknown key, `args` that are not strings, an `every` that does not parse or is under `30s`, a `timeout` that is not a positive number or is over 3600. Warnings: a command feed without `agent`, and the count of vms told each item when there are several.

## Compatibility

A pipeline without `feed` is a board pipeline, as before. Nothing it records changes.

`sleep.wake: [tickets]` keeps its name and now means a change of the feed that its agent is to be told, from the board or a command.

An older runy reports `feed` as an unknown key of the pipeline's spec, which makes the pipeline invalid there. A guest daemon is not involved: the feed runs on the hub, and a vm's agent receives a message as it does today.

The integrator's poller migrates by being replaced. Its listing becomes the feed's command, printing the current requests and exiting. Its state file, its knowledge of the vm and the agent, and its retries go. The process that ran it is removed from the hub's resources. On the first run the agent is told the whole list once, since the new record holds nothing.

This proposal is independent of [0009](0009-pipeline-vm-settings.md). Together, one pipeline document says what its vms are (0009's `vm`) and what they are told (`feed`), and the integrator is a pipeline and a one-line `vm.instance`.

## Alternatives

- **A webhook endpoint the forge calls.** It needs the hub reachable from the forge, an authenticated route on the daemon and a way to catch up on what was missed while it was down. A listing that is run again catches up by itself, and a push can come later on top of the same items.
- **The agent polls by itself.** It spends turns and money on every poll, it cannot poll while its vm sleeps, and what it was told is in a conversation that a new agent does not have.
- **Keeping the external poller.** What it duplicates is what this proposal moves into the pipeline, and its record of what was told cannot follow the agent.
- **A command that prints only changes, keeping its own state.** That is the poller's state file again. A stateless list lets runy own what was told, per agent.
- **Several feeds per pipeline.** A role with two sources would need a rule for which feed's items go where and how they batch. One feed is enough for the cases known, see Later.
- **Assigning command items to vms by runy,** one item per vm as tickets are. It needs a rule for which vm takes an item, when a vm is made for one and when it is deleted, which is what the board already is. A feed that needs it can make tickets instead.

## Open questions

1. Whether `every` should be allowed to vary with the vms' state (polling less while every vm sleeps).
2. Whether a gone item should be told at all to an agent that was told it, or only shown in the status, as an option on the feed.

Later, outside this proposal:

- **Several feeds per pipeline**, for instance the board and a command.
- **Push instead of poll:** a feed that a call to the daemon or a long-running program updates, with the same items and the same record.
- **Items addressed to a vm:** an optional `vm` key naming one of the pipeline's vms, so a command feed with several vms tells an item only to that vm. Until then `vm` is an unknown key and makes a run invalid, so adding it later changes no list that works today.

## Status

Draft (2026-12-19).
