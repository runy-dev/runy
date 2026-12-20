# 0011: Pipeline routing

## Summary

A pipeline with `route` takes the tickets its board filter selects, sorts them by a routing key, and gives each key a vm: one vm per ticket by default, one vm for a group of tickets, or one vm for all of them. It makes the vm for a key when the key's first item comes, from the pipeline's role ([0009](0009-pipeline-vm-settings.md)), tells it its items through its feed ([0010](0010-pipeline-feeds.md)), and deletes it a day after its last item has gone, unless it holds a claim or work that is not pushed. A person moves tickets on the board; nobody has to make, link or delete a vm for each one. A ticket may name its pipeline, and a ticket linked to a vm by hand stays with that vm.

This proposal is stacked on 0009 and 0010.

## Motivation

A hub `desk` has a pipeline `tickets` whose vms each work on one ticket. Today a person gives every ticket its vm: `runy vm run --ticket DSK-57`, New VM… on the ticket's page, or `runy ticket link --vm`. The pipeline only tells a vm about the tickets whose `vm` link names it. Three things follow:

- Work that is ready waits until a person makes its vm, though the pipeline has everything it needs to make one: a template, a role and a limit of how many vms run.
- Vms of finished tickets stay. Deleting them is a chore, and deleting one too early loses commits that were not pushed. They pile up, each with its disk.
- A team that wants one vm for a group of tickets (the parts of one feature, everything labelled `docs`) links each ticket to it by hand.

The integrator's pipeline from 0010 has the opposite shape: one long-lived vm for every item of its feed. 0010 refuses a task feed with more than one vm because nothing says which item goes to which vm. A routing key says it.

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
  route: item.id
  vms: 6
  awake: 2
  retire: 1d
  vm:
    memory: 8192
    cpus: 4
```

Every ticket of the checkout's workspace labelled `agent` that is in a column of kind `ready`, `doing` or `review` is routed to `tickets` on `desk`. The pipeline makes the vm `dsk-57` for the ticket `DSK-57`, tells its agent the ticket as assigned, and lets it sleep and wake as before. When `DSK-57` moves to `done`, its agent is told so, and a day later the vm is deleted, unless a principal of it still holds a claim or its clone has commits that are on no remote branch.

### Routing is opt-in

A pipeline routes when it has `route`. Without `route` it behaves as today: its vms are the ones that name it, and a vm is told the tickets whose `vm` link names it. `feed.board` filters and the `vms` and `retire` keys need `route`: ``pipeline tickets: `feed.board.labels` selects the tickets to route; add `route` ``.

### Selecting tickets

`feed.board` is `true` (the default) or a filter:

| field | default | meaning |
|---|---|---|
| `workspace` | the workspace of the pipeline's checkout | the workspace whose board is read, by name or id, as `-w` takes it. Its board must be on this hub |
| `labels` | `[]` | labels a ticket must all have |
| `columns` | the columns of kind `ready`, `doing` and `review` | the columns a ticket must be in, by id, title or kind. A column of kind `backlog` or `done` is refused |

A ticket is selected when it is in the workspace, not archived, in one of the columns and has every label. The default columns are the ones where work is decided and not finished: a ticket in the backlog is not decided, and one in a done column is finished, so routing either would make a vm for nothing. A ticket that moves out of the selected columns, loses a label or is archived is no longer selected.

Task feeds may take a filter of the same kind later; this proposal does not define one.

### A ticket's pipeline

A ticket gains a `pipeline` link, `<name>@<host>` or `<namespace>/<name>@<host>`, beside `branch`, `pr`, `worktree` and `vm`. It is written two ways:

- **By a person.** `runy ticket link DSK-57 --pipeline tickets` (a bare name is completed with this computer's host label when this computer has the pipeline, as for `--vm`) or the console's Pipeline property. Such a link names the ticket's pipeline whatever the filters of any pipeline say: the ticket is routed to that pipeline while it is not archived and not in a column of kind `done`. A vm cannot set, change or clear it: ``a machine cannot change the pipeline of a ticket: do it on the host``.
- **By the hub that takes the ticket.** When a pipeline routes a selected ticket that has no `pipeline` link, its hub writes the link, as `agent:runy@<host>`. That link says which hub took the ticket. The hub clears it when the ticket is no longer selected, so a ticket that comes back is routed afresh.

A link's author tells the two apart: one written by `agent:runy@<host>` was taken, any other was set by a person. A person's link is cleared only by a person.

**Several pipelines on one hub.** A ticket that two or more pipelines of one hub select, and that has no `pipeline` link, is routed to none of them. The board marks it and `runy ticket show` says ``selected by the pipelines tickets and review on desk: name one with `runy ticket link DSK-57 --pipeline <name>` ``; each pipeline's status lists it under `conflicts`.

**Several hubs.** Hubs that hold the same workspace see the same board. A hub routes a ticket only when its `pipeline` link is empty or names one of its own pipelines, and it takes a ticket by writing the link. When two hubs take one ticket before they meet, the earlier write holds after they sync and ties are broken by host label, as for claims; the later hub sees the link name another hub, stops telling the ticket, and its vm for it retires as for any ticket that left. Write times have a resolution of one second and trust the writers' clocks. Two hubs never both keep a ticket.

### A ticket's vm wins

A ticket whose `vm` link is set is not routed: it is pinned to that vm and told to it as today, whatever its `pipeline` link says. `runy vm run --ticket` and New VM… on a ticket keep working: they make a vm and write the `vm` link, which pins the ticket. Clearing the `vm` link lets the ticket be routed again.

Claims are unchanged. Routing decides which agent is told about a ticket; who works on it is still the ticket's claim.

### Routing keys

`route` is a JavaScript expression evaluated for each item, with `item` in scope. It is written without `${ }`, which would render it once when the pipeline's document is read: a `${` in it is an error. Its value is the item's routing key, and each distinct key gets one vm.

For a ticket `item` is `{ id, key, title, labels, column, kind, priority, parent, links }`: `id` its identifier (`DSK-57`), `key` its stable key, `parent` the parent's identifier or `null`. For a task feed's item it is `{ id, version, title, url }`.

| route | vms |
|---|---|
| `item.id` | one per ticket. The default for a board feed |
| `item.parent ?? item.id` | one per feature: a ticket shares its parent's vm |
| `item.labels.includes("docs") ? "docs" : item.id` | one shared vm for the tickets labelled `docs`, one per ticket otherwise |
| `"integrator"` | one vm for every item. The integrator's case |

- A key is a string of 1 to 63 characters; a number is turned into its string. `null` leaves the item unrouted, which a route may use as one more filter. Anything else, an exception or a key over the limit leaves the item unrouted and is a diagnostic of the pipeline naming the item: ``route: DSK-57: the key is an object, not a string``.
- The expression has no access to time, randomness, files or the network, as any expression, and is evaluated again when the item changes.
- A task feed with `route` addresses its items: an item goes to the vm of its key. 0010's rule that a task feed tells one vm applies only without `route`. With `route: '"integrator"'` every item goes to one vm, which needs nothing more of 0010.

### The vm of a key

A key's vm is a `vm.instance` that names the pipeline and carries the key in its `env` as `RUNY_ROUTE`. The pipeline makes it when the key has its first item and no vm:

- as `runy vm run --ticket` makes one: an applied document in the pipeline's namespace, `pipeline: <name>`, the pipeline's `template` written into it, the pipeline's role over it (0009);
- named the key in lower case, with every run of characters that is not a letter or a digit made one `-` and leading and trailing `-` removed (`DSK-57` makes `dsk-57`). When the name is taken by a vm that is not this key's, or another pipeline's key gives the same name, it is `<pipeline>-<name>`; when that is taken too, the key waits and the pipeline's status says ``route: key DSK-57: the vm names dsk-57 and tickets-dsk-57 are taken``;
- with `RUNY_TICKET`, `RUNY_TICKET_ID` and `RUNY_TICKET_BRANCH` of the ticket, as `runy vm run --ticket` gives them, when the route is `item.id`, so the vm has one ticket for life. With any other route a vm's tickets change over its life, and env is fixed when it is made, so these are not set; `RUNY_ROUTE` is, and the agent learns its tickets from its messages.

A vm that names the pipeline and whose name is what a key would make, declared in a file or made by hand, is that key's vm: the pipeline makes none for the key. The integrator's declared vm `integrator` is the vm of the key `"integrator"`.

The tickets of a vm are the tickets whose `vm` link names it and the tickets routed to its key. `runy ticket ls --vm <vm>` lists both, and the agent is told both. A routed ticket is told as `DSK-57 "..." (Ready, branch dsk-57) was routed to this vm.`; one that leaves is told as unassigned.

### How many vms

`vms` caps the vms of the pipeline, made and declared, at a whole number, 1 or more; the default is 4. A key with an item and no vm waits for a slot when the pipeline is at its cap: its status's `waiting` lists it with its items and since when, and the journal says `key DSK-61 waits: 4 of 4 vms`. A slot frees when a vm is retired or deleted. The waiting key whose most urgent ticket has the highest priority goes first, then the one that has waited longest.

`awake` keeps its meaning: how many of the pipeline's vms may be awake at once. A new vm counts as awake while it starts.

### Retiring

`retire` is how long a key may be without items before its vm is deleted: a duration (`1d` by default, with `s`, `m`, `h` or `d`) or `never`.

- A key has an item while a ticket routed to it is selected, or a task feed's last good list has an item with that key. A ticket that moves to a column of kind `done` or out of the filter, is archived, deleted, linked to a vm by hand, or taken by another pipeline or hub is no longer the key's item. The time counts from the moment the last item left. An item that comes back before `retire` stops the count.
- Only a vm the pipeline made is retired. A declared vm, or one a person made with `runy vm run`, is never deleted by the pipeline.
- A vm is kept while a principal of it (`...@<vm>.<host>`) holds a claim on any ticket, and while a git repository at one of its `workspaces` has commits on a local branch or a detached head that are on no remote-tracking branch, or changes to tracked files that are not committed. To read this, a sleeping vm is woken within the pipeline's limit when the time is up. A vm that cannot be read (its link is down, its daemon does not answer) is kept.
- A kept vm is not deleted until what kept it is gone; the pipeline looks again every 10 minutes. Its status says why: ``kept: 2 commits on dsk-57 are on no remote branch``, ``kept: human:sam@dsk-57.desk holds a claim on DSK-57``, ``kept: could not be read: the link is down``. A person deletes it with `runy vm rm --purge`.
- Retiring is a `runy vm rm` of the vm: its remove hooks run and its disk is deleted. The journal says `retired dsk-57: no item for 1d`.

### Status and commands

The pipeline's status gains:

| field | meaning |
|---|---|
| `route` | the expression, or `null` |
| `vms[].key` | the vm's routing key, `null` for a vm that has none |
| `vms[].items` | the ids of its items |
| `vms[].retires_at` | unix ms of when it is retired, while its key has no item |
| `vms[].kept` | why it is kept past `retire`, else `null` |
| `waiting` | `[{ key, items, since }]`, the keys waiting for a slot |
| `conflicts` | the tickets it selects that another pipeline of this hub selects too |
| `unrouted` | the items whose key could not be read, with why |

`runy ps` adds `4 of 6 vms, 1 waiting, 1 kept` to the summary. `runy ticket show` gains a line `pipeline: tickets@desk (taken by desk) → vm dsk-57`, `runy ticket ls` gains `--pipeline <name>`, and `runy ticket link --pipeline <name>` sets the link (`--pipeline ''` clears it). The console's ticket page gains a Pipeline property beside VM, a picker of this hub's pipelines with None, and shows a routed ticket's vm as `dsk-57 (routed)`; the board marks a ticket in conflict. The pipeline's page lists its keys with their vms and items, the waiting keys and the kept vms.

### Checks

`runy check` and the daemon refuse, on the pipeline: `route` that does not parse or holds `${`, `feed.board` keys not in the table, a `columns` entry that names a column of kind `backlog` or `done`, `vms` that is not a whole number of 1 or more, a `retire` that does not parse, and a filter, `vms` or `retire` without `route`. A workspace or column that the board does not have is a warning, since the board may change.

## Compatibility

A pipeline without `route` behaves as today, and still creates and deletes nothing, as 0009 says. A pipeline with `route` makes and retires the vms of its keys and only those. Existing `vm` links keep working, and a ticket with one is never routed. Vms made by `runy vm run --ticket` are never retired.

The `pipeline` link is new. An older runy neither shows it nor writes it. An older hub does not route, so a workspace shared between an older and a newer hub is routed only by the newer one.

`sleep.wake`, `awake`, `agent` and `feed` keep their meanings. A pipeline with a task feed and several vms, refused by 0010, is accepted with `route`.

## Alternatives

- **A vm per ticket, always.** Simple, but it cannot share a vm between the parts of one feature or give the integrator its one vm. A routing key covers both, and `item.id` is the default.
- **Routing to vms directly, by a vm link the hub writes.** It would mix a person's choice with the hub's, and a ticket moved back to the backlog would still name a vm. The `pipeline` link names the pipeline, and the vm follows from the key.
- **Routing by claims:** an agent picks work with `runy ticket next --claim`. It needs a running agent before there is work for it, and an idle vm for each agent; routing makes a vm only for a key that has work, and claims still say who works.
- **A ticket matched by several pipelines goes to the first.** The order of documents would decide where work runs. Asking for a link makes the choice visible.
- **Retiring by deleting at once when the last item leaves.** A ticket moved to done by mistake, or reopened, would lose its vm and its disk. A day keeps them.
- **Keeping a vm until its branch is merged.** runy does not read the forge; a branch on a remote is what it can check.
- **Unbounded vms.** A board with fifty ready tickets would make fifty vms. `vms` keeps the cost in hand, and the waiting keys are visible.

## Open questions

1. Whether uncommitted changes and untracked files should keep a vm, or only commits that are on no remote branch.
2. Whether `columns` should be allowed to include `backlog` for a pipeline that prepares tickets, such as one that writes plans.
3. Whether 4 is the right default for `vms`, or whether `vms` should be required with `route`.
4. Whether a key's vm should be named by an expression of its own, for a declared vm whose name is not the key's (the integrator's vm named `lander` for the key `integrator`).

## Status

Draft (2026-12-20).
