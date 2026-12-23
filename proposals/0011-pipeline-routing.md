# 0011: Pipeline routing

## Summary

A pipeline with `group` routes its items to vms it keeps. Each item falls into a group, and each group has one vm: one per ticket, one for the tickets of a feature, or one for everything. For the board, the pipeline takes a ticket that is ready by claiming it for the group's vm, with the hub as the claim's custodian, so the claims of [workspaces.md](../spec/workspaces.md#claims) decide who has a ticket, on one hub and across hubs. The pipeline makes a group's vm when the group has its first item, from the pipeline's role ([0009](0009-pipeline-vm-settings.md)), tells it its items through its feed ([0010](0010-pipeline-feeds.md)), and deletes it when it has had no item for a while and holds nothing that would be lost. A person moves tickets on the board; nobody has to make, link or delete a vm for each one.

This proposal is stacked on 0009 and 0010.

## Motivation

A hub `desk` has a pipeline `tickets` whose vms each work on one ticket. Today a person gives every ticket its vm: `runy vm run --ticket DSK-57`, New VM… on the ticket's page, or `runy ticket link --vm`. The pipeline only tells a vm about the tickets whose `vm` link names it. Three things follow:

- Work that is ready waits until a person makes its vm, though the pipeline has everything it needs to make one: a template, a role and a limit of how many vms run.
- Vms of finished tickets stay. Deleting them is a chore, and deleting one too early loses commits that were not pushed. They pile up, each with its disk.
- A team that wants one vm for a group of tickets (the parts of one feature, everything labelled `docs`) links each ticket to it by hand.

The integrator's pipeline from 0010 has the opposite shape: one long-lived vm for every item of its feed. 0010 refuses a task feed with more than one vm because nothing says which item goes to which vm. A group says it.

## Behaviour

```yaml
kind: pipeline
name: tickets
spec:
  template: devbox
  agent: orchestrator
  feed:
    board:
      labels: [agent]
  group:
    by: item.parent ?? item.key
  max_vms: 6
  awake: 2
  retire: 1d
  vm:
    memory: 8192
    cpus: 4
```

Every ready ticket of the checkout's workspace labelled `agent` is routed to `tickets` on `desk`. A ticket and its sibling parts of one feature share a group, the parent's stable key. For the first such ticket the pipeline makes a vm named after the ticket, `dsk-57`, claims the ticket for it, and tells its agent. When the ticket is done, the claim ends; once the vm's group has had no item for a day and the vm is idle with its work pushed, the vm is deleted.

The integrator, with the role of 0009 and the task feed of 0010, routes every item to one vm that is declared in a file:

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
  group: landing
  max_vms: 1
  retire: never
  vm:
    cpus: 6
    memory: 12288
    contexts: [integrator]
    namespaces: [integrator]
    env:
      FORGE_REPO: acme/app
    secrets:
      - secret: ${ ns._.secret.forge }
        proxy: true
    tasks:
      - task: ${ task.deploy_staging }
      - task: ${ task.push_docs }
    hooks:
      create:
        - git -C /work/app remote set-url origin "http://${ ns._.secret.forge.status.host }/$FORGE_REPO.git"
---
kind: vm.instance
name: integrator
spec:
  pipeline: integrator/integrator
  group: landing
  machine: integrator
```

The vm `integrator` declares that it is the vm of the group `landing`, so the pipeline makes none, and every request goes to it. As in 0009, the hub's namespace `integrator` has to be enabled.

### Groups

A pipeline routes when its spec has `group`. Without it the pipeline behaves as today: its vms are the ones that name it, and a vm is told the tickets whose `vm` link names it.

`group` is one of:

- a plain string, a constant group: every item is in it, and the pipeline has one vm. `group: landing`;
- `{ by: <expression> }`: a JavaScript expression evaluated for each item, with `item` in scope, whose value is the item's group. It is written without `${ }`, which would render it once when the document is read: a `${` in it is an error.

The value of the expression is a group: a string of 1 to 128 characters, a number being turned into its string. `null` puts the item in no group: it is not routed, not taken and in no conflict, so an expression may filter too. Any other value, an exception, or an evaluation that takes more than 10 milliseconds leaves the item unrouted with a diagnostic of the pipeline naming it (``group: DSK-57: the value is an object, not a string``). The expression has no access to time, randomness, files or the network, and is evaluated again when the item changes.

This proposal calls the value an item's group. It is not a ticket's stable key (`item.key`), and not the workspace key in a ticket's identifier (`DSK`).

`item` is, for a ticket:

| field | value |
|---|---|
| `key` | the ticket's stable key |
| `parent` | the parent's stable key, or `null` |
| `labels` | its labels, a list |
| `column`, `kind` | its column's id and kind |
| `priority` | 0 to 3 |
| `links` | its links, `{ branch, pr, worktree, vm, pipeline }`, each a string or `null` |

and for an item of a task feed `{ id, title, url }`. The ticket's identifier and title, and a task item's `version`, are left out on purpose: an identifier changes when a ticket moves to another workspace, a title is edited, and a version changes with each push, and a group must not move for those. Examples:

| `group` | vms |
|---|---|
| `{ by: item.key }` | one per ticket |
| `{ by: item.parent ?? item.key }` | one per feature: a ticket shares its parent's vm |
| `{ by: 'item.labels.includes("docs") ? "docs" : item.key' }` | one vm for the tickets labelled `docs`, one per ticket otherwise |
| `landing` | one vm for every item |

`runy check` evaluates the expression against sample items (a ticket with a parent, one without, and a task item when the feed is a task) and refuses one that throws a `ReferenceError` or does not parse. Another exception is a warning, and reading a field the item does not have is a warning that names it (``group: `item.id` is not a field of a ticket; route by `item.key` ``).

### Selecting tickets

A board pipeline with `group` selects the tickets it routes. `feed.board` is `true` (the default) or a filter:

| field | default | meaning |
|---|---|---|
| `workspace` | the workspace of the pipeline's checkout | the workspace whose board is read, by name or id, as `-w` takes it. Every paired daemon holds every workspace's document, so each hub can route any of them; which one takes a ticket is decided by claims, below |
| `labels` | `[]` | labels a ticket must all have |
| `columns` | every column of kind `ready` | the columns a ticket must be in, by id or title. A column of another kind is refused: of kind `backlog` for now, since a ticket there is not decided; of kind `done` for good; of kind `doing` or `review` because a ticket there is being worked on and is routed only while one of the pipeline's vms holds it |

A ticket is selected when the board calls it ready (in a column of kind `ready`, not archived, no holder, no open blocker), it is in one of `columns`, it has every label, and its group is not `null`. A ticket that a vm's principal created is not selected until a principal that is not a vm's has moved it or changed its labels: a vm does not hand work to the pipelines.

A ticket's `pipeline` link, `<name>@<host>` or `<namespace>/<name>@<host>`, is new, beside `branch`, `pr`, `worktree` and `vm`. A person sets it with `runy ticket link DSK-57 --pipeline tickets` (a bare name is completed with this computer's host label) or the console's Pipeline property, and a vm cannot (``a machine cannot change the pipeline of a ticket: do it on the host``). The link only selects: a ticket that names a pipeline is selected by that pipeline without its labels, and by no other, and it obeys the same column rule. A link to a pipeline that has no `group`, whose feed is a task, or whose filter reads another workspace is refused when the hub that runs the pipeline writes it, and a diagnostic on the ticket otherwise.

Task feeds may take a filter of the same kind later; this proposal does not define one.

### Taking a ticket

The pipeline takes a selected ticket by claiming it for its group's vm. The claim is an ordinary claim (see [Claims](../spec/workspaces.md#claims)): its principal is `agent:runy@<vm>.<host>`, a principal of the vm, its custodian is the hub, and its note is `routed by pipeline tickets`. The take is written when the group's vm exists; a group still waiting for its vm has taken nothing.

- **First wins.** On one hub a ticket held already cannot be taken. Two hubs that take one ticket before they meet both succeed locally, and after they sync the earlier claim holds, ties broken by token; the other hub's custodian removes its own as `yielded`, as for any claim. Two hubs never both keep a ticket.
- **The vm works under it.** The vm may edit, move, link and finish the ticket, since a principal of it holds it. Any principal of the vm may release or finish the take (`runy ticket release`, `runy ticket done`), as its claimant may.
- **A person takes over.** A steal ends the take as `stolen`, as for any claim. The ticket is then held by someone else.
- **A vm that is deleted** loses its takes: its custodian releases them as `abandoned`. (Changed since: a vm that is only not found, because it is made again, keeps them, and a dropped ticket is taken back; see [pipeline.md](../spec/kinds/pipeline.md).)
- **Done.** The pipeline releases a take of a ticket that is archived or moved to a column of kind `done` as `done`.
- `--as runy` is refused, on a host and in a vm alike: ``the name `runy` is runy's own: choose another for --as``. Only the hub writes as `runy`.

**Routing follows the holder.** A ticket held by a principal of one of the pipeline's vms is that vm's item until the claim ends, whatever column it is in and whatever its group is now. A ticket held by anyone else (a person, another hub's vm, another pipeline's vm) is not routed and makes no vm; the pipeline's status lists it under `held_elsewhere` with its holder, and `runy ticket show` says so. A ticket that comes back to ready with no holder is selected afresh.

**Several pipelines.** A ticket that two or more routing pipelines of one hub select, and that names none of them, is taken by none. The board marks it and `runy ticket show` says ``selected by the pipelines tickets and review on desk: name one with `runy ticket link DSK-57 --pipeline <name>` ``; each pipeline's status lists it under `conflicts`. A hub counts the routing pipelines of a workspace across all its checkouts: when two checkouts of one workspace on one hub declare a routing pipeline of the same name, the one in the checkout registered first routes, and the other does nothing and shows ``pipeline tickets does not route: checkout <name> on this hub routes this workspace with a pipeline of the same name``. A `pipeline` link's name is therefore one pipeline per hub.

**When the pipeline stops.** A pipeline that is stopped or whose namespace is disabled keeps the takes it made: its vms go on working. It takes nothing new, makes no vm and retires none. A pipeline that is removed, or loses its `group`, releases its takes with the new outcome `unrouted`. The vms it made stay, shown as ``made by pipeline tickets, which no longer routes``, until a person deletes them.

**When `group` changes.** A held ticket stays with the vm that holds it. Only tickets not yet taken fall into their new groups. A vm left with no item retires as below.

### A ticket's vm wins

A ticket whose `vm` link is set is pinned: it is told to that vm as today and is not selected, whatever its `pipeline` link says. `runy vm run --ticket` and New VM… on a ticket keep working: they make a vm and write the `vm` link. In a routing pipeline such a vm counts against `max_vms`, has no group and is never retired. Clearing the `vm` link lets the ticket be selected again.

### The vm of a group

A group's vm is a `vm.instance` that names the pipeline and states its group in the new key `group`, which also reaches the guest as `RUNY_GROUP` in `env`. The pipeline finds a group's vm by that key, never by the vm's name.

A declared vm gives `group` itself, as the integrator does; the pipeline then makes no vm for that group. `group` on a vm needs `pipeline`, whose pipeline must route (``group: pipeline tickets has no `group`, so its vms have none``), and two vms with the same group of one pipeline are an error of both. A change of it touches neither the machine nor its link.

When a group with an item has no vm, the pipeline makes one:

- as `runy vm run --ticket` makes one: an applied document in the pipeline's namespace, with `pipeline`, `group` and the pipeline's `template` written into it, the pipeline's role over it (0009). The document records that the pipeline made it: `runy ps` shows ``made by pipeline tickets``, and only such a vm is ever retired;
- named, at creation, after the identifier of the ticket it is made for (`DSK-57` makes `dsk-57`), the item's `id` for a task item, or the group for a constant group: in lower case, every run of characters that is not a letter or a digit made one `-`, leading and trailing `-` removed, at most 63 characters. A name that a `vm.instance` of the namespace, or a machine of the driver, already has becomes `<pipeline>-<name>`, cut to 63 characters, then `-2`, `-3` and so on. Since the name is only made from the group once and the group is recorded, a name that two groups would share is no problem;
- with `RUNY_GROUP`, and with `RUNY_TICKET`, `RUNY_TICKET_ID` and `RUNY_TICKET_BRANCH` of the ticket it is made for, as `runy vm run --ticket` gives them. Another ticket of the same group comes later through the feed;
- as a waker: making a vm takes an awake slot within `awake`, and waits for one as a wake does.

A vm with `persistent: true` cannot be retired, so a routing pipeline whose template or role gives `persistent: true` is an error: ``pipeline tickets: a vm it makes would be persistent and could never be retired; drop `persistent` from the template devbox or the pipeline's vm``.

### How many vms

`max_vms` is required with `group`: a whole number, 1 or more, of the vms the pipeline keeps, made, declared and made by `runy vm run --ticket` alike. Without it: ``pipeline tickets: `group` needs `max_vms`, the most vms it keeps (for instance `max_vms: 4`, twice `awake: 2`)``. The name keeps clear of the `vm` block and of the status's `vms`.

A group with an item and no vm is queued. Its status's `queued` lists it with its items, since when, and why: `max_vms (6 of 6)`, `no awake slot`, `the name dsk-57 and tickets-dsk-57 are taken`, or `making the vm failed: <error> (next try in 4m)`, a failure being tried again after a minute, then twice as long each time up to an hour. On the hub that queues it, `runy ticket show` says ``queued for pipeline tickets on desk: max_vms (6 of 6)``. A queue is not written to the board, so it makes no activity on the ticket. Queued groups are served in the order of `runy ticket next`, by each group's most urgent ticket: priority 1, 2, 3, then none, then column order, position and id.

When a group is queued at `max_vms` and one of the vms the pipeline made has no item, is idle and would not be retained, the one whose last item left longest ago is retired at once: `retire` is a grace period only while slots are free.

`awake` keeps its meaning: how many of the pipeline's vms may be awake at once.

### Retiring

`retire` is how long a vm the pipeline made may have no item before it is deleted: a duration with `s`, `m`, `h` or `d` (default `1d`), or `never`.

- A group has an item while a ticket held by a principal of its vm is not archived and not in a column of kind `done`, while a selected ticket falls into it and waits to be taken, or while a task feed's last good list has an item in it. The time counts from the moment the last item left. An item that comes back stops it. After a daemon restart the time counts afresh from the start.
- Only a vm the pipeline made is retired. A declared vm, or one made by `runy vm run`, is never deleted by the pipeline.
- A vm is retired only when it is idle in 0009's sense: no agent turn, no queued message, no session, quiet for two minutes, or asleep.
- A vm is retained, and its status says why, while:
  - a principal of it holds a claim on any ticket: ``retained: agent:orchestrator@dsk-57.desk holds DSK-57``;
  - a ticket's `vm` link names it: ``retained: DSK-60 is linked to it``;
  - a git repository at one of its `workspaces`, or a worktree linked to such a repository, has commits on a local branch or a detached head that no remote-tracking branch has, as its refs are, without a fetch; uncommitted changes to tracked files; files that are untracked and not ignored; or stashes: ``retained: 2 commits on dsk-57 are on no remote branch``;
  - it could not be read: ``retained: could not be read: the link is down``.
- Claims and links are read from the board, without waking the vm. The git state is read when the vm's group is left without an item and the vm is idle, and again only when the vm has been awake since the last reading; a vm about to be put to sleep is read before it sleeps. A sleeping vm is never woken to be read.
- To retire, the pipeline stops delivering to the vm, reads its git state if it is stale, checks its group and the claims once more, and deletes it if all still allow, with nothing delivered in between. Retiring is a `runy vm rm` of the vm: its remove hooks run and its disk is deleted. The journal says `retired dsk-57: no item for 1d`.
- A vm retained for more than a week is listed first in the pipeline's status and in `runy ps`: `1 retained for 9d`.

`runy vm rm --purge` of a vm whose group still has items deletes it all the same: its takes are released as `abandoned`, the tickets are selected again, and the group gets a new vm when a slot is free. Without `--purge` it is refused while it holds a ticket that is not done, as today.

### What the agent is told

A routing board pipeline tells each of its vms the tickets that are its items, and records per vm what it told per ticket stable key, as a task feed records per item id ([0010](0010-pipeline-feeds.md#what-is-kept)), instead of one version of the board. A ticket that stops being the vm's item (released, stolen, archived, done) is told as unassigned. A routed ticket is told as `DSK-57 "..." (Ready, branch dsk-57) was routed to this vm.`

A task item whose group changes is gone to the old vm, owed as 0010 says, and new, with its whole text, to the new one.

`runy feed` in a vm of a routing pipeline prints that vm's items: for a board pipeline its tickets (`DSK-57 Ready "Make the icons the same size"`), for a task feed its items as 0010 prints them. `vms[].told` counts the vm's items its agent was told at their current state.

### Status and commands

The pipeline's status gains:

| field | meaning |
|---|---|
| `group` | the constant group or the expression, or `null` |
| `vms[].group` | the vm's group, `null` for a vm without one |
| `vms[].made` | `true` for a vm the pipeline made |
| `vms[].items` | the ids of its items |
| `vms[].retires_at` | unix ms of when it is retired, while its group has no item |
| `vms[].retained` | why it is retained past `retire`, and since when, else `null` |
| `queued` | `[{ group, items, since, reason }]`, the groups waiting for a vm |
| `held_elsewhere` | the selected tickets held by someone else, with the holder |
| `conflicts` | the tickets another routing pipeline of this hub selects too |
| `unrouted` | the items whose group could not be read, with why |

`runy ps` adds `4 of 6 vms, 1 queued, 1 retained` to the summary, the retained one first when it has been retained for more than a week. `runy ticket show` gains a line `pipeline: tickets@desk, held by its vm dsk-57`, `runy ticket ls` gains `--pipeline <name>`, and `runy ticket link --pipeline <name>` sets the link (`--pipeline ''` clears it). The console's ticket page gains a Pipeline property beside VM, a picker of this hub's routing pipelines with None, and shows a routed ticket's vm as `dsk-57 (routed)`; the board marks a ticket in conflict. The pipeline's page lists its groups with their vms and items, the queued groups and the retained vms.

### Checks

`runy check` and the daemon refuse, on the pipeline: a `group` that is neither a string nor `{ by }`, an expression that does not parse, holds `${` or throws a `ReferenceError` on the sample items, `feed.board` keys not in the table, a `columns` entry that names a column of a kind other than `ready`, `group` without `max_vms`, `max_vms` or `retire` without `group`, a `max_vms` that is not a whole number of 1 or more, a `retire` that does not parse, and a role or template that gives `persistent: true`. On a vm: `group` without `pipeline`, or naming a pipeline without `group`, and two vms of one group. A workspace or column that the board does not have is a warning, since the board may change.

## Compatibility

A pipeline without `group` behaves as today, and still creates and deletes nothing, as 0009 says. A pipeline with `group` makes and retires the vms it made and only those.

Existing `vm` links keep working, and a ticket with one is never routed. Vms made by `runy vm run --ticket` are never retired.

Takes are claims, so a daemon that knows claims shows and syncs them. The `pipeline` link and the outcome `unrouted` are new: an older runy neither shows nor writes the link. An older hub does not route, so a workspace shared between an older and a newer hub is routed only by the newer one. `--as runy`, which was allowed, is now refused.

0010's rule that a task feed tells one vm holds only without `group`.

## Alternatives

- **A link the hub writes to take a ticket.** A link is one value with no order between two writers, so two hubs could each believe they took it. A claim has an order after sync, a custodian that frees it when its vm is gone, and a person's take-over, and it is what `runy ticket` already shows as who works on a ticket.
- **Routing by the identifier or the title.** Both change while a ticket lives; a group keyed on them would move a ticket to another vm. The stable key and the parent's do not change.
- **Finding a group's vm by its name.** Names are cut and changed to stay unique; the recorded group is exact, and it lets a declared vm with any name serve a group.
- **A pipeline that makes its one vm.** 0009 set this aside because a vm would be deleted by an edit of another resource's keys. Here no edit of the pipeline deletes a vm: removing the pipeline or its `group` leaves its vms, and a vm is deleted only by retiring, when it is idle, holds no claim and has nothing unpushed. The integrator stays a declared vm.
- **A vm per ticket, always.** It cannot share a vm between the parts of one feature or give the integrator its one vm. A group covers both.
- **Routing by an agent's own `runy ticket next --claim`.** It needs a running agent before there is work, and an idle vm for each agent. Routing makes a vm only for a group with work.
- **A ticket selected by several pipelines goes to the first.** The order of documents would decide where work runs. Asking for a link makes the choice visible.
- **Retiring as soon as the last item leaves.** A ticket moved to done by mistake, or reopened, would lose its vm and its disk. `retire` keeps it while slots are free.
- **Keeping a vm until its branch is merged.** runy does not read the forge. A branch on a remote is what it can check.
- **Unbounded vms.** A board with fifty ready tickets would make fifty vms. `max_vms` keeps the cost in hand, and the queued groups are visible.
- **Named modes beside an expression** (`group: ticket`, `group: parent`). Two ways to say one thing. A constant string and `{ by }` cover every case.

## Open questions

None. Decided by the maintainers:

- A pipeline that is stopped, or whose namespace is disabled, keeps its takes for its vms. Only a pipeline that is removed or loses its `group` releases them.
- Queued groups are served in the order of `runy ticket next` (priority 1, 2, 3, then none, then column order, position and id of the group's most urgent ticket), not by the time they were queued.

Decided in review: uncommitted work, untracked files, stashes and linked worktrees keep a vm; a column of kind `backlog` is refused for now; `max_vms` is required with `group`; a vm's name is not an expression of its own.

## Status

Accepted (2026-12-20). In the nightly channel.

Where the built version differs from the text above:

- Retiring does not read the vm's git state. A vm whose last items closed (the ticket is done or archived, the item left the feed as closed) is deleted with its disk as soon as it is idle, and unpushed work goes with it. `retire` is waited only for a group whose items left while still open. A ticket that is still open and names the vm in its `vm` link, or that the vm holds, keeps the vm. See [pipeline.md](../spec/kinds/pipeline.md#retiring).
