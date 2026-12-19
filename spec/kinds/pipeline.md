# pipeline

Scope: the vms of a checkout made for tickets. A pipeline puts the idle ones to sleep, wakes them on demand within a limit of how many are awake at once, and gives a new vm for a ticket its template and size. It creates and deletes nothing.

Status: Unreleased (nightly).

Documentation: [pipeline](https://runy.dev/kinds/pipeline/). Related: [vm-instance.md](vm-instance.md#sleep), [cli.md](../cli.md#runy-vm), [workspaces.md](../workspaces.md#a-tickets-vm).

```yaml
kind: pipeline
name: tickets
spec:
  template: devbox
  vm: { memory: 8192, cpus: 4 }
  awake: 2
  sleep:
    after: 30m
    how: pause
    wake: [routes, ssh]
    hold: 20s
  agent: orchestrator
---
kind: vm.instance
name: dsk-57
spec:
  template: devbox
  pipeline: tickets
```

## Spec

| field | default | meaning |
|---|---|---|
| `template` | required | the `vm.template` a new vm for a ticket is made from, `<name>` in the pipeline's namespace or `<namespace>/<name>` |
| `vm` | `{}` | instance keys a new vm for a ticket gets where it does not set them (`memory`, `cpus`, `env`, ...). `template`, `pipeline`, `branch`, `from` and `pack` are refused |
| `awake` | `2` | how many of its vms may be awake at once. A whole number, 1 or more |
| `sleep.after` | `30m` | how long a vm is idle before it sleeps: a number with `s`, `m`, `h` or `d`, or `never`, which turns sleeping for idleness off |
| `sleep.how` | `pause` | `pause` or `stop`. A pause falls back to a stop when the driver cannot pause or the pause fails |
| `sleep.wake` | `[tickets, routes, ssh]` | what wakes its sleeping vms: `tickets` (a change of one of its tickets that its agent is to be told, see [Its agent](#its-agent)), `routes` (a page opened on one of its names) and `ssh` (a `CONNECT` to one of its names). `runy -m`, `runy vm wake`, `runy vm keep` and the console's Wake always wake |
| `sleep.hold` | `20s` | how long a page opened on a sleeping vm's name is held for the wake before it gets the page that reloads |
| `agent` | none | the name of the `agent.instance` in each of its vms (at the top level of the vm's first workspace) that is told about the vm's tickets (Unreleased): 1 to 63 ASCII letters, digits, `-` and `_`. Without it nothing is told |

A key that is not in the table, a `template` that is empty, `awake: 0` and a duration that does not parse are errors when the spec is checked. The workspace is not a key: a pipeline belongs to its checkout, as its vms do.

## Its vms

Its vms are the running `vm.instance` resources of its checkout whose spec says `pipeline: <name>`, read at each decision. The pipeline keeps no list and no state of its own. A vm without the key, one that names another pipeline and one that is idle (`runy stop`) are not its vms: they never sleep by its decision and do not count against its limit. A branch does not inherit its source's `pipeline`.

## Idleness

A vm is idle when, for `sleep.after`, none of these happened: an ssh session through the proxy was open, a `runy -m` connection was open, a page was opened on one of its names, or a metrics sample was over 5 % of the vm's cpu capacity (100 % per cpu; 30 % for 6 cpus, at least 10 %). When a vm has been idle that long, is ready, and no person keeps it awake (`runy vm keep`), the pipeline puts it to sleep the way `sleep.how` says. A vm that is starting, being set up or updated is not put to sleep.

## Its agent

Unreleased (nightly). A vm's tickets are those whose `vm` link names it on this daemon. With `agent`, the pipeline compares each vm's tickets with what the vm's agent was told and sends the difference as one message, through the `send` signal over the vm's link:

```
[tickets of dsk-57@desk] 1 ticket changed.

DSK-57 "Make the icons the same size" (Backlog, branch dsk-57) was assigned to this vm.
Description:
  > The list view is the reference.
Read: runy ticket show DSK-57 -w <workspace>
```

| event | when |
|---|---|
| assigned | a ticket comes to name the vm, or is opened again (taken out of a done column or the archive); it comes with its description and comments. A ticket that is archived or in a done column then is not told |
| comment | a comment the agent was not told, written by someone other than the vm |
| moved | its column differs from the one told, and the last move since was not the vm's (a move records who made it) |
| unassigned | a ticket that named the vm no longer does: its link was changed or cleared, it was deleted, or its workspace was removed. It does not wake a sleeping vm |
| artifact attached | an artifact is attached to one of its tickets by someone other than the vm (Unreleased): its name, latest version and review state |
| artifact version | a new version of an artifact attached to its tickets, by someone other than the vm, with its note (Unreleased). The vm's own version, which asks for a review, is not told |
| artifact review | a verdict on such an artifact, `approved` or `changes requested`, or a change of it, with the version it is on and who gave it (Unreleased) |
| artifact comment | a comment on such an artifact by someone other than the vm or the pipeline, with the version and passage it is on (Unreleased) |
| artifact removed, restored | such an artifact is removed or brought back by someone other than the vm (Unreleased). Neither wakes a sleeping vm |

A ticket's artifacts are those it has attached. An assigned ticket lists the ones that are not removed, each with its latest version, its review state and the command that reads it, and an artifact that is new to the agent is told by its attachment, with its latest version. An artifact attached to several of the vm's tickets is told once per change, naming each of them. Each artifact event ends with the command that reads it (`runy artifact get <id> -o - -w <workspace>`; for a verdict or a comment `runy artifact show`):

```
plan.md v2 (on DSK-57) was reviewed by human:ann@desk: changes requested.
Read: runy artifact show <artifact> -w <workspace>
```

A verdict given with a comment (`runy artifact review --comment`) is told as both.

- **The vm's own writes** (any author `...@<vm>.<host>`, its comments and its moves, its artifacts' versions, comments and attachments) are never told.
- **What was told** is kept on the host with the vm: the version of each workspace's board that the agent's last message was made of. The next message tells what changed since, so a change made while a message is on its way goes in the next one, and a restart or an upgrade of either daemon tells nothing twice and misses nothing. It goes with the vm: deleting the vm deletes it. When the agent's conversation is another one than the record's, or the board no longer has the version recorded (the workspace was made again), everything is told again. A workspace whose copy this daemon drops tells nothing more, not even that its tickets were taken away. A record written by an earlier nightly counts the boards as they are when it is first read as told.
- **One message at a time.** Nothing is sent while the agent has a queued message or is `done`, `failed` or `limited`; the changes add up and go in the next message. A message the agent took is recorded as told.
- **Awake.** A vm whose agent is starting, running a turn, or has queued messages is active (its status's `active` says `agent running`). It does not sleep for idleness and is not put to sleep to make room for another vm, see [The limit](#the-limit).
- **Not readable.** When the host cannot read a vm's agent (the vm's link is down, or its daemon does not answer in time), the vm counts as active for 10 minutes from the first reading that failed: its status's `active` says `agent not readable` and `feed_error` says why. After that it counts as idle again, so a vm whose daemon is gone does not hold a slot for ever. The next reading that succeeds ends it.
- **Deadlines.** Reading a vm's tickets, reaching its daemon, reading its agent and sending to it each have 10 seconds. The pipeline reads its vms apart, at most 8 at once: a vm that is slow to answer holds up only itself.
- **Asleep.** A sleeping vm with a change to tell is asked for, as a page would ask, when `sleep.wake` has `tickets`; the pipeline wakes it within its limit, and the message is sent once it is awake. The journal says `<vm> wanted: comment on DSK-57`.
- A vm whose daemon has no agent of that name gets nothing, and its status says `no agent`.

### When its agent stops

Unreleased (nightly). An agent that is `failed` (its turns kept failing, its program cannot run) or `done` (a limit of its template) no longer works on the vm's tickets. The agent tries a failed turn again by itself first, see [agent-instance.md](agent-instance.md#when-a-turn-fails); the pipeline does not send a message again.

- **On the ticket.** Each ticket of the vm that is not archived or done gets one comment, by `agent:runy@<host>`, that says so, why, and what a person can do. It is written once while the agent stays stopped, also over a restart of either daemon:

  ```
  The agent orchestrator in the vm dsk-57 stopped working on this ticket: it failed (the turn failed: overloaded (4 turns in a row); `restart` tries again). Comment on this ticket to start it again with your comment, or restart it with `runy signal agent.instance/orchestrator restart -m dsk-57`.
  ```

  For `done` it names the limit and says to raise `limits.turns` or `limits.budget_usd` in the template; a comment does not start it again.
- **Starting again.** A comment on such a ticket after the note, by anyone but the vm and the pipeline, sends a failed agent `restart`, and the comment is told to it in the next message. A `restart` by hand, or a raised limit, does the same without a comment. Should it stop again, the tickets get a new note.
- **Not told.** The pipeline's notes are never told to the agent.
- The pipeline's status says it per vm in `stuck`, and the journal has `<vm>: the agent <agent> is failed: <reason>; said on DSK-57` once.

The journal has `<vm> sent to <agent>: DSK-57 assigned, comment on DSK-57` per message and `<vm>: sending to <agent> failed: <reason>` once per reason.

## The limit

`awake` counts its vms that are awake or waking. A request for a sleeping vm (a page, ssh, `runy -m`, `runy vm wake`, Keep awake) is granted at once below the limit. At the limit the vm idle longest that is ready, not kept awake and not active (an open session, its agent at work, a busy cpu) is put to sleep for it, even within `sleep.after`; the journal says `<vm> put to sleep for <waker> (idle 12m)`. When every awake vm is active or kept, the waker waits: its status's `wanted.waits` says `waits for a slot: <vm> and <vm> are working`, a page that waits says the same, and the journal has `<waker> waits: 2 of 2 awake and active` once. It is granted as soon as a slot frees. `runy vm wake --force` goes over the limit.

When `awake` is lowered, or a new vm joins at the limit, the idle vms over the limit are put to sleep, idlest first, once they have been idle for two minutes. A working vm is never interrupted: it sleeps once it is idle.

## Status

```json
{
  "state": "running", "template": "devbox", "summary": "2 of 2 awake, 1 asleep, 1 waiting",
  "awake": { "limit": 2, "now": 2 },
  "vms": [
    { "vm": "dsk-57", "resource": "_/vm.instance/dsk-57", "state": "awake", "active": "ssh", "idle_since": null, "sleeps_at": null, "kept": null },
    { "vm": "dsk-41", "resource": "_/vm.instance/dsk-41", "state": "asleep", "since": 1797260000000, "how": "pause", "by": "idle 30m" },
    { "vm": "dsk-59", "resource": "_/vm.instance/dsk-59", "state": "waiting", "wanted_by": "a page on web.dsk-59.desk.localhost", "waits": "waits for a slot: dsk-57 and dsk-58 are working" }
  ]
}
```

| field | meaning |
|---|---|
| `summary` | what `runy ps` shows: `<n> of <limit> awake`, then how many are asleep and waiting, and `sleep off` with `sleep.after: never` |
| `awake` | `{ limit, now }` |
| `vms[].state` | `awake`, `sleeping` (being put to sleep), `asleep`, `waiting` (asked for, no slot yet) or `waking` |
| `vms[].active` | what keeps an awake vm active now (`ssh`, `runy -m`, `cpu 34%`, `agent running`, `agent idle, 1 queued`, `agent not readable`), else `null` |
| `vms[].idle_since`, `vms[].sleeps_at` | unix ms of an idle vm's last activity and of when it sleeps, else `null` |
| `vms[].kept` | `{ until }` while a person keeps it awake |
| `vms[].since`, `how`, `by` | of a sleeping vm |
| `vms[].wanted_by`, `waits` | who asked for a sleeping vm and why it waits |
| `vms[].tickets` | the ids of its tickets, comma-separated (Unreleased) |
| `vms[].agent` | its agent's state as last read, `no agent`, or `null` while it sleeps or without `agent` (Unreleased) |
| `vms[].pending` | the changes not told yet (Unreleased) |
| `vms[].delivered` | unix ms of the last message the agent took (Unreleased) |
| `vms[].feed_error` | why the last reading or sending failed (Unreleased) |
| `vms[].stuck` | why its agent no longer works on its tickets and on which tickets that was said: `the agent orchestrator is failed: <reason>; said on DSK-57`, else `null` (Unreleased) |

`${ pipeline.<name> }` has no default value. A pipeline ignores signals.

The journal has one line per decision: `<vm> asleep after 30m idle (pause, 3s)`, `<vm> woken: a page on <name>`, `<vm> put to sleep for <waker> (idle 12m)`, `<waker> waits: 2 of 2 awake and active`, and `putting <vm> to sleep failed: <reason>`.

## Its life

| the pipeline | its vms |
|---|---|
| is stopped (`runy stop`) or its namespace is disabled | stay as they are, and no vm is put to sleep. A sleeper that is asked for wakes without a limit, and its journal says why. Each vm's `pipeline` status says `stopped` with the note `pipeline <name> is stopped: never sleeps` |
| is removed, or was never declared | the same, with the state `missing` and the note `pipeline <name> is not declared: never sleeps` |
| `awake` is lowered | idle vms are put to sleep down to the limit, see [The limit](#the-limit) |
| `sleep`, `template` or `vm` changes | from the next decision. A sleeper stays as it sleeps; `template` and `vm` apply to new vms only |
| the daemon restarts or is upgraded | it rebuilds its view from its vms. Sleepers stay asleep with their names served, and idleness is counted again from the start |

## New vms for tickets

`runy vm run --ticket` and the console's New VM… on a ticket join the checkout's pipeline: the vm's spec gets `pipeline: <name>`, its `template` when the request names none, and the pipeline's `vm` keys it does not set. With several pipelines in the checkout the command needs `--pipeline <name>`; `--no-pipeline` joins none. See [cli.md](../cli.md#runy-vm).

(Unreleased) A pipeline that a `vm.instance` declared in a resource file names in its `pipeline` key is that vm's home, such as an integrator's that holds one long-lived vm, and not a default for a ticket's vm: without `--pipeline` the command chooses among the other pipelines, and with exactly one it joins that one. When several remain, the refusal names only them (`this checkout has the pipelines <names>: name one with --pipeline, or none with --no-pipeline`). When every pipeline is such a home, the rule is the one above over all of them. A vm made for a ticket is an applied document and makes no pipeline a home. A home is still joined when named. The console's New VM… picks the first pipeline that is no home, else the first.
