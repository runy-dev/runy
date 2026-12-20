# 0010: Pipeline feeds

## Summary

A pipeline's input becomes its `feed`. The board, which tells each vm's agent about the tickets assigned to the vm, stays the default, `feed: { board: true }`. A new input is a [task](../spec/kinds/task.md) that the pipeline runs on the hub every few minutes and whose program prints the current items, one JSON line each. runy compares each good run with the last, tells the pipeline's agent what is new, changed or gone, wakes its sleeping vm to tell it, and records what each agent was told, so a new agent gets the whole list and nothing is told twice. A poller that lists work somewhere else shrinks to a task that prints a list.

This proposal is stacked on [0009](0009-pipeline-vm-settings.md): it uses the pipeline's `agent` as 0009 defines it, `<name>` or `<namespace>/<name>`, and its integrator pipeline is 0009's with `feed` added.

## Motivation

A hub `desk` runs an integrator: one vm whose agent lands the pull requests that are labelled for merging on the forge at `forge.example.com`. Something has to tell the agent when a request is labelled, or when its head moves. Today that is a process of the repository's own, outside runy, that runs on the hub for good. Every five minutes it lists the open requests through the secrets gateway, compares them with what it told before, kept in a state file of its own, wakes the vm, and sends the agent a message with `runy agent send -m`.

All of that except the listing is what a pipeline already does for tickets: it knows what the agent was told, sends only the difference, sends one message at a time, wakes a sleeping vm within its limit and keeps it awake while the agent works. The poller does it again, and less well:

- Its state file says what was told, but not to which agent. When the vm or its agent is made again, the new agent has been told nothing, and the poller, which believes it told everything, tells it nothing until a request changes. A person has to nudge it.
- It has to know the vm's machine name, the agent's id and how to wake the vm, and it has its own retries, backoff and log.
- Its failures are lines of a process's journal, and nothing on the pipeline says that the integrator's input is broken.

The board is one source of work; a forge's pull requests, a queue, an issue tracker or a folder of reports are others. A pipeline that could read any of them from a task would need only the program that lists them.

## Behaviour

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

As in 0009, the pipeline is in the hub's namespace `integrator`, which has to be enabled on the hub (`runy ns enable integrator`); the task is there too.

`forge-ready` lists the open requests with the label through the gateway and prints one line for each:

```json
{"id": "pr-5", "version": "3f9c2a1", "title": "Make the icons the same size", "text": "Labelled by ann. Head 3f9c2a1 on branch icons."}
{"id": "pr-8", "version": "77aa01c", "title": "Fix the login redirect", "url": "https://forge.example.com/acme/app/pulls/8"}
```

The agent `integrator/integrator` in the pipeline's vm is then sent:

```
[feed integrator of integrator@desk] 2 items: 2 new.

pr-5 "Make the icons the same size" is new (version 3f9c2a1).
  > Labelled by ann. Head 3f9c2a1 on branch icons.

pr-8 "Fix the login redirect" is new (version 77aa01c).
Link: https://forge.example.com/acme/app/pulls/8

Read the list: runy feed
```

### The feed

`feed` is a mapping with one input:

| field | default | meaning |
|---|---|---|
| `board` | `true` when there is no `task` | the board's tickets, as pipelines tell them today |
| `task` | none | the task whose runs list the items: `${ task.<name> }` or `${ ns.<namespace>.task.<name> }`, read in the pipeline's namespace |
| `args` | `{}` | with `task`, the parameter values of each run, strings, as the task's `run` signal takes them |
| `every` | `5m` | with `task`, how long after a run ends the next one starts: a number with `s`, `m` or `h`, at least `30s` |

- A pipeline has one input. `feed: { board: true }` and a pipeline without `feed` behave as pipelines do today. `board: true` together with `task` is an error: ``pipeline integrator: `feed` has one input: `board` or `task` ``. The mapping leaves room for several inputs later.
- A `task` feed needs `agent`: without it the pipeline is invalid (``pipeline integrator: a task feed needs `agent`, the agent its items are told to``). `agent` is the role's one addressed agent, in each vm's first workspace, as [0009](0009-pipeline-vm-settings.md#the-pipelines-agent) defines it.
- `args` that the task refuses (an unknown parameter, a value outside its `enum` or `pattern`) are an error of the pipeline, checked as the task checks a run's values.
- A changed `feed` applies from the next run. Switching between the board and a task forgets what each agent was told, so the first delivery after the switch tells the whole list.

### A run

Each run is a run of the task, started by the pipeline. Everything the task kind says about a run holds: the program runs on the hub, in the task's `cwd`, with its `env` and its secret placeholders swapped for their values, its `timeout`, its journal and its run history. A run's caller is `pipeline:<namespace>/<name>`, in `RUNY_TASK_CALLER` and in the task's `runs`.

- The first run starts when the pipeline runs; each later one `every` after the previous one ended. A run the task refuses as busy (it is at its `concurrency`, a person runs it) is tried again after `every`, with no backoff.
- The pipeline reads the program's standard output as the list, whatever the task's `output` says. The items are not written to the task's journal line by line: a feed's run journals its standard error and one summary line, `feed run 4f1c: 2 items, 1840 ms`.
- `runy task run ready_requests` runs it by hand, to see what it prints; such a run is not the feed's and changes nothing. `runy task cancel` ends a feed's run, which counts as failed.
- `{"feed":{"run":true}}` (`runy signal pipeline/integrator '{"feed":{"run":true}}'`) starts a feed run now, unless one is going.
- A pipeline that is stopped or idle, or whose namespace is disabled, starts no run. A task that is idle or in a disabled namespace cannot run: the pipeline's status says ``feed: task integrator/ready_requests is idle`` and nothing is compared.
- A run that is `interrupted` (a daemon stop or upgrade, the task stopped) is no failure: nothing is compared, the next run starts when the pipeline and the task run again, and the backoff does not grow.

The feed's task runs on the hub unasked, every `every`, as a process does. Whoever writes the pipeline's and the task's files decides what runs there; nothing in a vm can start a feed's run. A task that a vm is granted (its `tasks`) may also be run by that vm, and such a run is not the feed's. Granting the feed's task to a vm is not advised: the vm could keep it busy, and its runs print the list the feed reads.

A feed's task lists; it does nothing else. The integrator's poller also fast-forwards the hub's checkout on each tick. That side effect belongs in a task or process of its own, not in the listing, which may run at any time, by hand too.

### Items

Each line of standard output is one JSON object; an empty line is skipped.

| key | required | meaning |
|---|---|---|
| `id` | yes | what the item is, stable across runs: 1 to 128 ASCII letters, digits and `.`, `_`, `:`, `/`, `#`, `-`, not starting with `-` |
| `version` | no | a string that changes when the item changes (a head commit, an updated-at time), at most 128 characters, no whitespace or control character. Without it the version is derived from `title` and `text` |
| `title` | no | one line, at most 200 characters, no control character (a newline included) |
| `text` | no | what the agent is told about it, at most 16 KiB. Newlines and tabs are allowed, other control characters are not |
| `url` | no | an `http` or `https` URL, at most 2048 characters, which the message carries |

- A run is good when the program exits 0 and every line is a valid item. The list is its items, in the order printed.
- An empty output from a run that exits 0 is a good run with no items: everything is gone. A program MUST exit non-zero when it cannot read its source (the forge does not answer, a request is refused), and never print an empty list for it.
- At most 500 items, at most 4 MiB of output and 32 KiB per line.
- A run is invalid, and its list is not used, when a line is not a JSON object, an item lacks `id`, has a key the table does not have, a value of the wrong type or over a limit, or a character the table refuses, or two items have the same `id`. Its error names the first problem with the line's number: ``feed run 4f1c: line 3: `id` is required``, ``feed run 4f1c: line 7: unknown key `vm` ``, ``feed run 4f1c: line 9: id pr-5 is printed twice``, ``feed run 4f1c: line 4: `url` is not an http or https URL``.

### What is told

A task feed tells one vm. A pipeline with a task feed and more than one vm tells none of them: `runy check` refuses a pipeline that more than one declared vm names (``pipeline integrator: a task feed tells one vm, and 2 vms name this pipeline``), and while the pipeline has more than one vm at run time, its status's `feed.error` says the same and nothing is sent. Items addressed to a vm are left for later.

`runy vm run --ticket` never joins a pipeline with a task feed: its vm's ticket would never be told. Without `--pipeline` such a pipeline is not chosen, and `--pipeline integrator` is refused: ``pipeline integrator is fed by a task, so it tells its vm no tickets; name another pipeline, or none with --no-pipeline``.

For its vm, runy compares the last good list with what the vm's agent was told:

| event | when |
|---|---|
| new | an id the agent was not told, or was told and then lost (see below) |
| changed | an id it was told with another version |
| gone | an id it was told that the list no longer has. It does not wake a sleeping vm |

An id that a good run no longer lists is taken out of the agent's record at that run, and its gone is owed to the agent until a message tells it. When the id comes back before that, the gone is dropped and only `new` is told; when it comes back after, it is `new` as well. Either way it comes with its whole text, even at the version it had. Taking a label off a request and putting it back so tells it again.

Delivery follows the board's rules (see [pipeline.md](../spec/kinds/pipeline.md#its-agent)):

- **One message for the difference.** Each delivery is one message with every event since the last, through the `send` signal over the vm's link. An item that changed twice is told once with its latest version; an item that came and went between two deliveries is told as nothing.
- **One message at a time.** Nothing is sent while the agent has a queued message or is `done`, `failed` or `limited`. A message the agent took is recorded as told.
- **Awake.** A sleeping vm with a new or changed item is asked for when `sleep.wake` has `feed`; the pipeline wakes it within its limit and sends once it is awake. The journal says `integrator wanted: pr-5 new`. A vm whose agent is at work counts as active and does not sleep, as today.
- **A stopped agent.** A new or changed item sends a `failed` agent `restart`, as a person's comment on a ticket does, and is told to it in the next message. Each item id at each version restarts it at most once: an item the agent keeps failing on does not restart it again until the item changes, so a feed cannot restart an agent in a loop. A `done` agent is not restarted: its limits are the template's. A task feed has no tickets to write a note on, so a stopped agent, named as `agent` names it (`integrator/integrator`), is in the pipeline's status (`stuck`), its journal once, and `runy ps`: the pipeline's summary ends with `· integrator: agent failed`.

`sleep.wake` gains the value `feed`, a change its agent is to be told from either input. `tickets` stays as another name for it, and the default is `[feed, routes, ssh]`.

### The message

The message begins with `[feed <pipeline> of <vm>@<host>]`, then the counts, then one block per event:

```
[feed integrator of integrator@desk] 3 items: 1 new, 1 changed, 1 gone.

pr-9 "Bump the parser" is new (version 1c2d3e4).
  > Labelled by ann.

pr-5 "Make the icons the same size" changed (version 3f9c2a1, was 0b7e2d9).
  > Labelled by ann. Head 3f9c2a1 on branch icons.

pr-8 is gone.

Read the list: runy feed
```

- A block is the id, the `title` in quotes when there is one, the event, and the version in parentheses when the item has a `version`. An item whose version is derived from its title and text shows none: `pr-5 "Make the icons the same size" changed.`
- `text` is always quoted: every line of it is prefixed with `  > `, so no line of an item reads as a line of runy's own. The `id`, `title` and `version` hold no newline. `url` follows as `Link: <url>`.
- A message holds at most 64 KiB. When the events do not fit, texts are cut from the last event back, each cut one ending with `  > [cut: runy feed <id> prints the whole text]`, and the events that still do not fit are named in one line: `and 12 more: pr-31 new, pr-32 new, ...`. Every event is recorded as told all the same.
- The first delivery to an agent that was told nothing is the whole list, said so: `[feed integrator of integrator@desk] the whole list, 2 items.`, each item `is in the list`.

**Reading the list.** `runy feed` in a vm prints the current items of the vm's pipeline's feed, asked of the hub over the vm's link, one line per item (`pr-5 3f9c2a1 "Make the icons the same size"`), and `runy feed <id>` one item with its whole text; `--json` prints the items as the task printed them. The hub answers only for the pipeline whose vm the link is. On the hub, `runy feed <pipeline>` prints the same. For a pipeline fed by the board it prints nothing and says where the items are: ``pipeline tickets is fed by the board: `runy ticket ls --vm <vm>` lists its tickets``.

**Telling again.** `{"feed":{"retell":true}}` tells the agent of each vm of the pipeline the whole current list again in its next message, as a first delivery is told. `{"feed":{"retell":{"vm":"integrator"}}}` tells only that vm's agent. It works for the board too, where it tells the vm's tickets again as assigned. With a task feed, `ids` tells only those items again, as in the list: `{"feed":{"retell":{"vm":"integrator","ids":["pr-5"]}}}`. The board's record is kept per workspace, not per ticket, so `ids` on a board pipeline is refused: ``retell: `ids` is for a task feed; the board tells a vm's tickets again as a whole``. A retell does not wake a sleeping vm.

### What is kept

- **The last good list** of a pipeline is kept in the hub's state with the pipeline, with the run it came from. After a daemon restart or upgrade it is the list, shown by `runy feed` and the status, and it is compared with each agent's record at once, so what was owed before the restart is told without waiting for a run.
- **What each agent was told** is kept on the hub with the vm, as for the board: the id and version of each item, and the agent's conversation they were told to. A restart or an upgrade of either daemon tells nothing twice and misses nothing.
- When the record has a conversation and the agent has another or none (the agent is new or was made again), the agent is told the whole list. Deleting the vm deletes the record; a vm made again starts with none. A vm that leaves the pipeline, or a pipeline that switches inputs, forgets it. Removing the pipeline forgets its last list.
- The task's program keeps no state. A program that prints the current list every time is enough.

### Failures

A run fails when the program exits non-zero, is killed at its timeout, is cancelled, cannot be started, or prints an invalid list. A failed run:

- keeps the last good list. Nothing is told and nothing is gone because of it, so a task that keeps failing never empties the list;
- is a journal line of the pipeline, `feed run 4f1c failed: exit status 1: <the last line of standard error>`, once per reason;
- puts the next run off: after `every`, then twice as long each time it fails again, up to the larger of `every` and one hour. A good run, a changed `feed` and `{"feed":{"run":true}}` start the count again.

The pipeline stays running and goes on putting its vm to sleep and waking it. Its status's `feed.state` is `failing`, and `runy ps` shows it in the summary.

### Status

The pipeline's status gains `feed`:

```json
{
  "feed": {
    "input": "task", "task": "integrator/task/ready_requests", "state": "ok",
    "items": [
      { "id": "pr-5", "version": "3f9c2a1", "title": "Make the icons the same size" },
      { "id": "pr-8", "version": "77aa01c", "title": "Fix the login redirect" }
    ],
    "last_run": { "id": "4f1c", "at": 1797260000000, "took": 1840, "result": "ok", "items": 2 },
    "last_good": 1797260000000, "next": 1797260300000, "failures": 0, "error": null
  }
}
```

| field | meaning |
|---|---|
| `feed.input` | `board` or `task` |
| `feed.task` | the task's id |
| `feed.state` | `ok`, `running`, `failing` (the last run failed), `waiting` (no good run since the start) or `blocked` (the task cannot run, or the pipeline has more than one vm) |
| `feed.items` | the last good list without `text`: `{ id, version, title }`, `version` being `null` when derived. `runy feed` prints the texts |
| `feed.last_run` | `{ id, at, took, result, items }`; `result` is `ok`, `exit <n>`, `timed out`, `cancelled`, `interrupted`, `busy`, `invalid` or `not started` |
| `feed.last_good`, `feed.next` | unix ms of the last good run and of the next run |
| `feed.failures`, `feed.error` | failed runs in a row and the last one's error, or why the feed is blocked |
| `vms[].told` | `<n> of <m> items` the vm's agent was told at their current version |

With the board `feed` is `{ "input": "board" }`. `runy ps` adds the feed to the summary: `1 of 1 awake · feed 2 items, 3m ago`, or `feed failing: exit status 1 (3 runs)`. The console's pipeline page shows the items with their versions, the last runs (linked to the task's) and what the agent was told.

### Checks

`runy check` and the daemon refuse, on the pipeline: a `feed` that is not a mapping, a key the table does not have, both `board: true` and `task`, a `task` that is not one reference to a task, `args` the task refuses, an `every` that does not parse or is under `30s`, a task feed without `agent`, and a task feed that more than one declared vm names.

## Compatibility

A pipeline without `feed` is a board pipeline, as before. Nothing it records changes.

`sleep.wake: [tickets]` means what it meant and is now another name for `feed`. `sleep.wake: [feed]` is an error on an older runy, which knows only `tickets`; a pipeline shared with older daemons keeps `tickets`.

An older runy reports `feed` as an unknown key of the pipeline's spec, which makes the pipeline invalid there. A guest daemon of an older build does not know `runy feed`; a guest follows the hub's build, so this happens only while one is being upgraded.

The integrator's poller migrates by being replaced. Its listing becomes a task whose program prints the current requests and exits, non-zero when the forge does not answer. Its state file, its knowledge of the vm and the agent, and its retries go. Its other work, keeping the hub's checkout up to date, becomes a task or process of its own. On the first good run the agent is told the whole list once, since the new record holds nothing.

## Alternatives

- **A command written into the pipeline** (`cmd`, `args`, `env`, `cwd`, `timeout`). It repeats the task kind without its run history, its `runy task run` for trying the program by hand, its cancel and its journal. A feed names a task instead.
- **A webhook endpoint the forge calls.** It needs the hub reachable from the forge, an authenticated route on the daemon and a way to catch up on what was missed while it was down. A listing that is run again catches up by itself, and a push can come later on top of the same items.
- **The agent polls by itself.** It spends turns and money on every poll, it cannot poll while its vm sleeps, and what it was told is in a conversation that a new agent does not have.
- **Keeping the external poller.** What it duplicates is what this proposal moves into the pipeline, and its record of what was told cannot follow the agent.
- **A program that prints only changes, keeping its own state.** That is the poller's state file again. A stateless list lets runy own what was told, per agent.
- **Telling every vm of the pipeline every item.** Several agents would each take up the same request. Until an item can name its vm, a task feed tells one.
- **Assigning items to vms by runy,** one item per vm as tickets are. It needs a rule for which vm takes an item, when a vm is made for one and when it is deleted, which is what the board already is. A feed that needs it can make tickets instead.

## Open questions

None. Decided in review:

- `every` is fixed; it does not vary with the vm's state.
- Gone items are always told, without waking a sleeping vm. There is no option.
- A failed agent is restarted by a new or changed item, at most once per item id and version.
- `runy feed` prints the list, not what an agent was told; the pipeline's `vms[].told` says that.

Later, outside this proposal:

- **Several inputs per pipeline**, for instance the board and a task, as more keys of `feed`.
- **Push instead of poll:** an input that a call to the daemon or a long-running program updates, with the same items and the same record.
- **Items addressed to a vm:** an optional `vm` key naming one of the pipeline's vms, so a task feed with several vms tells an item only to that vm, and the one-vm rule goes. Until then `vm` is an unknown key and makes a run invalid, so adding it later changes no list that works today.

## Status

Draft (2026-12-20).
