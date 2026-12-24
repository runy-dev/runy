# 0018: The history of a pipeline

## Summary

Every decision of a pipeline is written to its journal with fields: what happened, to which vm, for which tickets or items, and why. The line a person reads stays. A client asks the journal for the history of a pipeline, of one vm or of one ticket, and `runy events` prints it. The journal of a pipeline keeps ten times as many lines as before.

This proposal is one of three. [0019](0019-ask-a-person.md) lets an agent ask a person, and [0020](0020-live-activity.md) shows what an agent is doing now. They divide the subject so:

| | is | kept |
|---|---|---|
| activity (0020) | what an agent does now | nowhere, except the last report of each vm |
| an event (this proposal) | what happened, once | in the pipeline's journal, on the computer that runs the pipeline |
| a question (0019) | a state of a ticket, until it is answered | in the workspace's document, on every computer |

## Motivation

The pipeline `tickets` on `desk` worked through the night. In the morning a person wants to know which tickets were closed, how long `DSK-57` waited for a vm, and why `dsk-41` was deleted. The journal has some of it as sentences, such as `dsk-41 asleep after 30m idle (pause, 3s)`. A program that wants a list has to take sentences apart, and searching for `DSK-5` also finds `DSK-57`.

Some of it is not there at all. A group that waits for a vm is only in the status, and gone from there once it has one. A ticket that its agent closes leaves no line until the vm is retired. When a turn ran is known only in the vm, whose journal cannot be read while it sleeps and goes with it.

## Behaviour

### The lines

A line of a pipeline's journal has these fields:

| field | value |
|---|---|
| `event` | one name of the table below |
| `at` | when it happened, unix ms |
| `vm` | the vm's name. Left out when the event is of no vm |
| `items` | the identifiers of the tickets (`DSK-57`), or the ids of the feed's items (`pr-5`), a list |
| `tickets` | for tickets, their stable keys in the same order. An identifier can change after a sync, a key does not |
| `group` | the group, in a pipeline that routes |
| `reason` | why, for people: at most 1 KiB |

and those the event adds:

| event | when | adds |
|---|---|---|
| `queued` | a group waits for a vm. Again when `cause` changes, not when only the text does | `cause`: `max_vms`, `awake` or `failed` |
| `conflict` | several pipelines select a ticket, so none takes it | `pipelines` |
| `unrouted` | an item's group could not be read | |
| `vm_made`, `vm_failed` | the pipeline made a group's vm, or could not | `next`: when it tries again |
| `taken`, `take_failed` | a ticket was claimed for the vm | |
| `wanted` | something asks for a sleeping vm | `by`: `feed`, `routes`, `ssh` or `person` |
| `waits` | it cannot be woken yet | `cause`: `awake` |
| `woken` | it is being woken | `by`, `forced` |
| `sleeping` | it is being put to sleep | `cause`: `idle`, `room` or `limit`; `for`: the vm that gets its place; `idle_ms` |
| `slept`, `sleep_failed` | it sleeps, or could not | `how`: `pause` or `stop`; `took_ms` |
| `told`, `tell_failed` | a message to the agent was sent, or could not be | `agent`; `changes`: a list of `{ item, what }` |
| `turn_ended` | a turn of the agent ended | `agent`, `turn`, `started_at`, `ended_at`, `outcome`, `turns`, `cost_usd` |
| `agent_stopped` | the agent is `failed`, `done` or `limited` | `agent`, `state`, `until` |
| `agent_restarted` | the pipeline started it again | `agent`, `by`: the author of the comment that did it, left out for an item of a feed |
| `agent_new` | the agent has another conversation, so everything is told again | `agent` |
| `asked` | an agent asked a person ([0019](0019-ask-a-person.md)) | `question`: the comment's id |
| `answered` | the question was answered, or ended without an answer | `question`, `by`, `how`: `answered`, `withdrawn`, `replaced` or `ended`. `ended` is a ticket that was closed and an agent that works on it no more; of a vm that was deleted nothing is written |
| `left` | an item is no longer the vm's | `how`: `done`, `cancelled`, `duplicate`, `archived`, `released`, `taken_over`, `regrouped`, `gone` or `unrouted`; `by`; `of`: the original of a duplicate |
| `retained` | the vm would be retired and something holds it. Once per reason | |
| `retired`, `retire_failed` | the pipeline deleted the vm, or could not | `cause`: `closed`, `empty` or `room` |
| `assigned` | a slot of a [pool](0021-vm-pool.md) serves a group from now on | |
| `releasing`, `released` | a slot's group is over and its release hooks run; it is clean and waits for a group | |
| `unclean` | its release hooks failed, and it waits for a person | |
| `vm_gone` | the vm is no longer the pipeline's, by someone else's hand | |
| `feed_read` | a feed run listed something else than the last good one, or was the first good one after a failure | `run`, `count`, `took_ms` |
| `feed_failed`, `feed_blocked` | a feed run failed, or cannot start. Once per reason | `run` |
| `problem` | anything else that went wrong, such as a board that cannot be read | |

- The list is closed. A later version may add names and fields. A reader passes over those it does not know.
- `what` in `changes` is `routed`, `assigned`, `comment`, `answer`, `moved`, `unassigned`, `artifact`, `new`, `changed` or `gone`. An item listed in a first message, or when everything is told again, is `new`.
- The events of one piece of work are, in order: `queued` if it had to wait, `vm_made`, `taken`, `told`, any number of turns, sleeps and wakes, `left` and `retired`.
- `left` is written whoever ended it: the agent, a person on the board or the pipeline. It names an agent or a person in `by` when the board says who. `released` is also said of a vm that was removed while it held the ticket.
- `queued`, `conflict`, `taken`, `left`, `retired` and `vm_gone` are events of a pipeline with `group`. Without it a person links a ticket to a vm, and only `told` says so. The items of a task feed have no `taken`, since nothing is claimed.
- An event that was not seen is not made up. What changed on the board while the daemon was stopped is written when it is noticed, with `at` the time it was noticed.

```json
{ "event": "left", "at": 1797260000000, "vm": "dsk-57", "group": "0197a3c2-5e10-7b3f-9c41-2d6a8e0f4b17",
  "items": ["DSK-57"], "tickets": ["0197a3c2-5e10-7b3f-9c41-2d6a8e0f4b17"],
  "how": "done", "by": "agent:orchestrator@dsk-57.desk" }
```

### Turns

The host learns of a turn when it reads the agent's status, every few seconds while the vm is awake. The status of an [agent.instance](../spec/kinds/agent-instance.md#status) gets a field for the last turn that ended:

```json
"last_turn": { "number": 3, "started_at": 1797276460381, "ended_at": 1797276512004, "outcome": "ended" }
```

`outcome` is `ended`, `failed` (also when the agent's program ended), `limited` (the plan's limit or `limits.budget_usd`), `overran` (`limits.turn_time`) or `interrupted` (by a person, a stop or the end of its daemon). The event's `at` is when the host noticed it, and `ended_at` is the vm's own clock. When several turns ended between two readings there is one event, for the last of them, and `turns` says how many it stands for. `cost_usd` is the sum of the whole conversation, so the cost of a vm is known after it is gone. What the agent said and which tools it ran are not events: they are in the agent's journal in the vm.

### Asking for the history

The journal's [query language](../spec/journals.md#queries) gets one form: a value that begins with `=` has to be equal, where it was contained before. In a list, one entry has to be equal.

| query | matches |
|---|---|
| `vm: =dsk-5` | the events of `dsk-5`, and not those of `dsk-57` |
| `items: =DSK-57` | the events of a ticket by its identifier |
| `tickets: =0197a3c2-5e10-7b3f-9c41-2d6a8e0f4b17` | the same by its stable key |
| `event: =left event: =retired` | what was closed lately |

It works in the console's filter box, for the lines there are and for new ones, in the journal of every kind.

```
runy events [<PIPELINE>] [--ticket <TICKET>] [--vm <VM>] [--event <EVENT>]... [--since <DURATION>] [-f] [--format text|json]
```

Without a pipeline it prints the events of all pipelines of the checkout, in order of time. It takes `-w`, `-m` and `--host`. A line of another day begins with its date, and with several pipelines each line names its own. `--format json` prints one object on each line: the event's fields with `pipeline` and `text`. A `--ticket` that no ticket has is looked up as written, so the item of a task feed and a ticket that was deleted work too; the command exits 1 when nothing is found for it. `-f` follows the pipelines there were when it began. A name that is no event is refused with exit 64: `closed is not an event of a pipeline (queued, conflict, ...)`.

```
$ runy events tickets --ticket DSK-57
09:12:04  DSK-57 queued: max_vms (6 of 6)
09:40:31  made dsk-57 for group DSK-57
09:41:10  DSK-57 routed to dsk-57
09:41:12  dsk-57 sent to orchestrator: DSK-57 routed
10:02:55  dsk-57: turn 1 of orchestrator ended after 21m
10:03:01  DSK-57 is done
10:05:07  retired dsk-57: DSK-57 is done
```

### How long it is kept

- A pipeline's journal keeps its last 10,000 lines instead of 1,000. `spec.journal.max_lines` sets another number, as for a process, and `runy check` refuses one that is not a whole number. The journal has no limit by age.
- A feed run that lists what the last one listed writes no line. A feed read every five minutes would otherwise be 288 lines a day. The status's `feed.last_run` and the task's own journal still have each run.
- The status has `history_since`, unix ms of the oldest event that is kept, so a page can say how far back its list goes.

### What it covers

- **A vm that is gone** leaves its events. They are the pipeline's and not the vm's. A name can be used again: `vm_made` begins a new vm, also of the same name.
- **A paired computer's pipeline** keeps its own history on that computer, and is asked there: `runy events --host desk`. The console asks each computer it shows. While one is offline its history cannot be read, and the page says so. No events are copied between computers.
- **A vm of no pipeline** has no events.
- **Secrets.** Fields are masked as the text of a line is: a live secret value of 8 bytes or more is `•••`. A `reason` is cut after it is masked. An event holds no title, no comment and no text of a message or an item, except in `group` when the pipeline groups by one.

## Compatibility

- **Lines from before** stay, have no `event`, and are pruned as any line. `runy events` leaves them out. Nothing is converted.
- **The texts** of the lines stay as they are, except the feed run lines that are no longer written. `queued`, `conflict`, `turn_ended`, `asked`, `answered`, `left` and `vm_gone` are new lines, and so are `wanted` for a page, ssh or a person, `sleeping` for `idle` and `limit`, and `agent_stopped` for `limited`. `left` takes the place of `DSK-57 is done: its take is released`, and of the one line for all takes a pipeline released when it stopped routing.
- **An older daemon** has no fields and no `history_since`. The console then says that this computer's runy keeps no history. It finds nothing for a value with `=`, and `runy events` against it fails with `the runy on desk keeps no history of its pipelines: upgrade it`, or `the runy on this computer ...`.
- **A vm with an older runy** reports no `last_turn`. `turn_ended` is then written from the number of turns, without `started_at`, `ended_at` and `outcome`.
- **`journal` in a pipeline's spec** is an unknown field to an older runy, which makes the pipeline invalid there. Set it once every daemon that reads the file is upgraded.
- **A query** whose value really begins with `=` is read differently. `level` takes no `=`.

## Alternatives

- **A store of its own for events.** It would need its own calls, streaming, retention, masking and handover, all of which the journal has. The journal already keeps fields and filters by them, also for new lines.
- **Events in the workspace's document.** They would sync, and stay in every computer's copy forever. A ticket already records who claimed, moved and closed it.
- **A longer status.** A status is what is true now, and is sent whole on each change.
- **A form `field=value`.** `key=value` is common in the output of programs, and a search for such a text would change its meaning.
- **Each turn's start as an event too.** A running turn is activity (0020), and the end has both times.
- **A limit by age.** Lines are few where little happens, and nobody gains by losing them there.

## Open questions

None. Settled on 2026-12-23: a pipeline keeps 10,000 lines, and there is no limit by age.

## Status

Accepted (2026-12-23). Unreleased.
