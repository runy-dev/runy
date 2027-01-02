# 0024: Machine pools apart from pipelines

## Summary

A new kind, `vm.pool`, says where vms come from: the template, the size, how many there may be, when they sleep and how many are kept ready. A pipeline keeps what the work is (its feed, groups, stages, agents and grants) and lists the pools it may use. One pipeline can so run its tickets on machines of several providers, with one queue and one set of stages, and a ticket goes to the next pool when the first is full or its machines are sold out.

## Motivation

A pipeline has one `template`, so it makes vms with one driver. A hub `desk` that works on tickets both on Hetzner servers and on the smol machines cloud needs two pipelines for the same work. They differ in the template, the size, the limits and a label, and repeat the feed, the stages, the agents and the grants.

- **Each change is made twice.** A board or a stage that is added to one pipeline and forgotten in the other leaves tickets waiting that nobody takes.
- **There are two queues.** A ticket labelled for one provider waits while the other has room, and waits for hours when the server type it needs is sold out.
- **A person picks the provider for each ticket.** A ticket with both labels is taken by neither pipeline, since two select it.

Putting both providers into one pipeline as it is today would not do: servers on Hetzner never sleep and count as awake as long as they exist, so under one `awake` they would take the places of the vms that do sleep. Servers that are billed by the started hour are best used again for the next ticket, while a vm that sleeps for nothing is best made for one ticket. The limits and the way of use belong to the machines, not to the work.

## Behaviour

```yaml
kind: vm.pool
name: servers
spec:
  template: server
  max_vms: 4
  awake: 4
  retire: 1d
  slots: { min: 2 }
  vm:
    memory: 8192
    cpus: 4
    hetzner: { server_type: [cx33] }
    hooks: { release: [clean-machine] }
---
kind: vm.pool
name: sandboxes
namespace: cloud
spec:
  template: sandbox
  max_vms: 4
  awake: 2
  sleep: { after: 5m }
  vm: { memory: 8192, cpus: 4 }
---
kind: pipeline
name: tickets
spec:
  pools:
    - { pool: servers, labels: [server] }
    - { pool: cloud/sandboxes, labels: [sandbox] }
  group: { by: item.key }
  feed: { board: { workspaces: [ws_k3v9q2m7xw4p] } }
  stages:
    - { name: work, title: Work, status: doing, agent: { template: coder } }
    - { name: approval, title: Human Review, status: review, approve: change.diff, back: { to: work } }
  vm:
    secrets:
      - secret: ${ secret.forge }
        proxy: true
```

### The kind `vm.pool`

| field | default | meaning |
|---|---|---|
| `template` | required | the `vm.template` its vms are made from, `<name>` in the pool's namespace or `<namespace>/<name>` |
| `max_vms` | required | the most vms of the pool. A whole number, 1 or more |
| `awake` | `2` | how many of them may be awake at once, as a pipeline's `awake` |
| `sleep` | as a pipeline's | when they sleep and what wakes them: `after`, `how`, `wake`, `hold` |
| `retire` | `1d` | as a pipeline's `retire`, and for a slot above `slots.min` |
| `slots` | none | `{ min }`: the vms serve one group after another, as with a pipeline's `pool: { min }` ([0021](0021-vm-pool.md)). Without it a vm is made for each group and retired after it |
| `vm` | `{}` | settings of the machine: `memory`, `cpus`, `hetzner.server_type` and `hooks` (`create`, `start`, `remove`, `release`). No other key |

Each of these means what it means in a pipeline, counted over the vms of the pool alone. One pool's vms never take a place of another's.

**A pool gives no rights.** `secrets`, `tasks`, `reach`, `env`, `contexts` and `namespaces` in its `vm` are refused: what a vm may do is said by the pipeline, and is the same on every machine.

**Where its vms are.** The pipeline makes a pool's vms in the pool's namespace. A template that reads other resources, such as the key of a provider's account, can be used only from its own namespace, so such a template and its pool are in one namespace, whatever namespace the pipeline is in. A vm is named as today, after its ticket, and a slot after its pool: `servers-1`.

**One pipeline.** A pool is used by one pipeline. One that no pipeline names makes no vm, and its status says `no pipeline uses it`.

### `pools` of a pipeline

`pools` is a list of 1 or more entries, in order of preference. It needs `group`.

| key | default | meaning |
|---|---|---|
| `pool` | required | the `vm.pool`, `<name>` in the pipeline's namespace or `<namespace>/<name>`, with `_` for the top level |
| `labels` | `[]` | the entry is open only to tickets that have all of these labels. Without them it is open to every ticket |

A pool may have several entries with different labels, and is one pool all the same: its limits, slots and status are counted once. So a pool can be the first choice of some tickets and the last one of all others:

```yaml
pools:
  - { pool: cloud/sandboxes, labels: [sandbox] }
  - { pool: servers }
  - { pool: cloud/sandboxes }
```

A ticket with the label `sandbox` tries `cloud/sandboxes` and then `servers`. Every other ticket tries `servers`, and goes on to `cloud/sandboxes` when `servers` is full or sold out.

With `pools`, the keys `template`, `max_vms`, `awake`, `sleep`, `retire` and `pool` of the pipeline are refused: they are the pools'. Without `pools` they work as before.

**Which tickets are selected.** The feed's filter selects as before, and a ticket that no entry is open to is not selected. In the example a ticket with neither label is left alone. An entry without `labels` is how a pipeline says "any machine will do". A ticket with both labels is no conflict: the first entry with room takes it.

The labels of the entries count for selecting a ticket whether its group has a vm or not. A ticket that no entry is open to is left alone also when other tickets of its group are in work: a part of a feature is worked on only when it has the label itself.

A ticket that names the pipeline in its `pipeline` link is selected without the feed's `labels`, as before, and also when no entry is open to it. When its group has a vm, it joins that vm. When it has none, the labels of the entries say which machine it needs, and the ticket is listed in `queued` with what is missing, so that the person who named the pipeline sees it: `no pool is open to DSK-57: it needs the label server or sandbox`.

### Which pool a group gets

Groups are served in the order of today's queue. For each, the pipeline goes through `pools` in order and takes the first pool that is open to the group and has room.

- **Open to a group** is a pool that is open to each of its tickets that wait. When there is none, the group is queued: `no pool is open to DSK-57 and DSK-58 together`.
- **Room** is an idle slot whose machine is there, or a place for a new vm under `max_vms` and `awake`. A place that the pool can free at once counts, by putting an idle vm to sleep or retiring one that would go anyway.
- **While a machine is made**, which can take minutes, the group waits for it and does not go to another pool, also when one gets room. Its reason in `queued` is `servers: its machine is being made`. Only when the making fails does the group go on.
- **Sold out.** When the provider cannot make the machine (no server type of the list is in stock, the account's limit is reached, its API does not answer), the pool has no room for one minute, and the group goes on to the next pool at once.
- **Trying again.** After that minute the pool counts as having room again, if `max_vms` and `awake` allow. The next group it is open to, a new one or one that waits, tries it in its turn and waits for the outcome, and until then no other group is sent there for a new machine. So a pool that was sold out is tried again by the work that comes, at most once a minute, and one that no group needs is not tried. The tries for `slots.min` go on by themselves as today, and one that fails does not close the pool to groups: it asks for the first server type only, while a group may get a later one of the list. A machine that such a try gets is an idle slot, and so room.
- **None has room.** The group is queued with the reason of each pool that is open to it: `servers: no cx33 in stock; cloud/sandboxes: max_vms (4 of 4)`. The first that gets room takes it.
- **A group that waits does not hold up the others.** A later group that another pool is open to gets its vm.

**When a ticket is taken.** In a pipeline with `pools` a ticket is claimed once the group's machine exists. Until then it is queued and stays in its column. When somebody else takes it in the meantime, the machine serves the next group or is retired.

**A group stays where it is.** Once its machine exists, a group does not change its pool: work that is on that disk and nowhere else would be lost. It stays when its labels change, when the vm sleeps and waits for a place under `awake`, and when a pool it would prefer gets room. A later ticket of the group that is selected joins that vm, also when its labels are those of another entry. When the vm is deleted, the group is placed afresh.

### A vm's settings

A vm of a pool is made of four layers, later ones over earlier ones by the rules a pipeline's `vm` has today: the template, the pool, the pipeline, the vm's own document. Hooks are appended in that order; of the template's, `hooks.create` is left out as before. A pool's `vm` is rendered for each vm, and its names are read in the pool's namespace.

A pipeline with `pools` may still set `memory`, `cpus` and `hetzner.server_type`, which then hold on every pool. Where a pool sets the same key, `runy check` warns: ``pipeline tickets: `vm.memory` goes over the one of vm.pool cloud/sandboxes``.

A change of a pool's `vm` reaches its vms when each is idle, and a change of `template` is for new vms, as with a pipeline's.

### The vm's `pool`

A `vm.instance` has a new key, `pool`, as `<name>` or `<namespace>/<name>`. The pipeline writes it into each vm it makes. It needs `pipeline`.

| the vm's document has | its pool | its template |
|---|---|---|
| `pool` | that one. It has to be in the pipeline's `pools` or, for a vm that exists, have been | its own `template`, else the pool's |
| `template` and no `pool` | the first entry whose pool has that template | its own |
| neither | the first entry of `pools`. For a vm whose machine exists, the first entry whose pool has the template it was made from | the pool's. A machine that exists keeps the one it was made from |

So a declared vm with nothing but `pipeline: tickets` works as before, and one that should be of a certain pool names it. The namespace rule holds for it too: a template that reads other resources is refused for a vm of another namespace.

The pool that was found for a vm without the key is kept with its machine, for a declared vm and for one the pipeline made before it had `pools`. When the list's order or the pool's template changes later, the vm stays in that pool and is not `Pending`: it goes on with the template it was made from, and `runy vm recreate` finds its pool afresh, by the table, and takes the template that pool has then. When, for a vm that has no pool yet, no entry has the template, the vm is `Pending` and keeps its last applied settings: `pipeline tickets has no pool of the template devbox: name one with pool`. It goes on with its tickets and does not sleep.

`runy vm run --ticket DSK-57 --pipeline tickets` takes the first pool that is open to the ticket, whether it has room or not, and the first of the list when none is. `--pool <name>` names one. A `TEMPLATE` that is not the pool's is refused.

### Stopping a pool, and taking it away

| what | new groups | its vms |
|---|---|---|
| `runy stop vm.pool/servers` | go to the other pools | none is made and none is deleted, and `slots.min` is not kept up. Those there are go on with their tickets, sleep and wake. A slot whose group is over is released and waits |
| no entry of `pools` names it any more | go to the other pools | finish their tickets and are retired, idle slots at once, whatever `slots.min` and `retire` say. A server billed by the hour still goes at the end of its hour, and an unclean slot waits for a person |
| its namespace is disabled | go to the other pools | are stopped and kept, as every vm of a disabled namespace. Their tickets wait for them and do not move to another pool |
| its document is removed | go to the other pools | are `Pending` with their last applied settings: `vm.pool servers is not declared`. They go on with their tickets, do not sleep and are not deleted |

A pipeline that is stopped stops the work in all its pools, as today. So does one that is removed: its tickets are released as `unrouted`, and the vms stay.

### Checks

`runy check` and the daemon refuse:

| what | on | message |
|---|---|---|
| `pools` beside a key that is the pools' | the pipeline | ``pipeline tickets: `awake` is a key of each vm.pool when the pipeline has `pools` `` |
| neither `template` nor `pools` | the pipeline | ``pipeline tickets: `template` or `pools` is required`` |
| `pools` without `group` | the pipeline | ``pipeline tickets: `pools` needs `group` `` |
| an empty list | the pipeline | ``pipeline tickets: `pools` is a list of 1 or more`` |
| an entry whose pool has an earlier entry without labels, or with no label that this one has not | the pipeline | ``pipeline tickets: `pools[2]` is never used: `pools[0]` has servers for the same tickets`` |
| a pool that is not declared | the pipeline | ``pipeline tickets: no vm.pool `_/servers` `` |
| `labels` of an entry with a task feed | the pipeline | ``pipeline tickets: `pools[0].labels` needs a feed from the board: an item of a task has no labels`` |
| a pool with `slots`, where `group` is constant or the agent is not delivered by the hub | the pipeline | as for `pool` today |
| a pool two pipelines name | both pipelines | ``vm.pool servers is used by the pipelines tickets and review: a pool belongs to one`` |
| a key that is not a machine's | the pool | ``vm.pool servers: `vm.secrets` is the pipeline's to set: a pool takes `memory`, `cpus`, `hetzner.server_type` and `hooks` `` |
| a `slots.min` over `max_vms`, and a template that gives `persistent: true` | the pool | as for a pipeline today |

A pool that is used by two pipelines gets no new group from either, and its vms go on. A pool that is invalid has no room, and the pipeline goes on with its others: its status has the pool's error.

The warnings about `sleep` and `retire: never` with a driver that never sleeps are the pool's. `runy check` also warns about a pool that no pipeline names.

### Status

`runy ps` shows a line for each pool, with what the pipeline's line says today about its vms:

```
pipeline/tickets         running  6 of 8 vms
vm.pool/servers          running  4 of 4 awake, 4 of 4 vms, 1 idle
cloud/vm.pool/sandboxes  running  1 of 2 awake, 1 asleep, 2 of 4 vms
```

The status of a `vm.pool` has `pipeline`, `template`, `summary`, `awake` (`{ limit, now }`), `max_vms`, `vms` (the names of its machines), `room` (`true`, or the reason why not) and, with `slots`, what the pipeline's `pool` has today: `min`, `machines`, `idle`, `unclean`, `queued` and `wants`. Its `queued` counts the groups that wait and that it is open to.

In the status of a pipeline with `pools`:

- `pools` lists `{ pool, labels, vms, max_vms, room }` in order;
- `vms[].pool` is the vm's pool as `<namespace>/<name>`, with every other field of `vms[]` as it is;
- `template` and `pool` are `null`, and `awake` is the sum over the pools.

`runy signal pipeline/tickets '{"pool":{"retry":"servers-2"}}'` and `clear` work for the unclean slots of all its pools. They take the name of the machine, which is the vm's name at the top level and `<namespace>-<name>` in a namespace: with the pools `servers` and `cloud/servers`, `servers-1` is the slot of the first and `cloud-servers-1` that of the second. The vm's name alone works for a slot in a namespace while no other slot of the pipeline has it.

In the [history](0018-pipeline-events.md) every event that has a `vm` also has its `pool`, and `queued` has the field `pools`, a list of `{ pool, cause }` for the pools that are open to the group, in the order of the list. Its `cause` is that of the first of them, or `no_pool` when none is open. A pool that is sold out has the cause `failed`, and one that is stopped, disabled or invalid the new cause `closed`. The event is written again when a cause in the list changes, and not for a group whose machine is being made. The journal says where a group went, and why not to a pool before it: `made dsk-57 in cloud/sandboxes for group DSK-57 (servers: no cx33 in stock)`.

## Compatibility

- **A pipeline without `pools` is unchanged**: its keys, its vms, their names and its status. Nobody has to move.
- **An earlier runy** refuses `kind: vm.pool` as an unknown kind and `pools` as an unknown key. Upgrade each daemon that reads the files first.
- **Moving one pipeline to a pool.** Its `template`, `max_vms`, `awake`, `sleep`, `retire` and `pool` go into a `vm.pool`, `pool` being called `slots` there, and the machine's keys of its `vm` go along. The vms it has belong to that pool by their template and keep their tickets, agents and conversations. Slots keep their names, and new ones are named after the pool.
- **Joining two pipelines.** Vms do not move from one pipeline to another. The joined pipeline is declared beside the old ones and takes the labels; the old ones get a feed that selects nothing new, and are removed when their last ticket is closed. Meanwhile the limits of both count, so the old `max_vms` is lowered first if the account or the budget does not allow for both. A ticket whose `pipeline` link names an old pipeline and that no vm holds has to be given the new name.
- **Scripts.** A script that reads `template` or `pool` of a pipeline's status finds `null` once the pipeline has `pools`, and reads the pools instead.

## Alternatives

- **Two pipelines, one of which takes the other's stages and settings.** It ends the repetition and is much smaller. There are still two queues, and a person still picks the provider.
- **A list of machines inside the pipeline, without a new kind.** It does the same for the queue. The vms would need a namespace for each entry anyway, and an entry could not be stopped, looked at or changed by itself.
- **Several pipelines that draw from one pool.** Pipelines differ in what their vms may do. A machine that passes from one to the other would have to be proven free of what the first was granted, which a release hook that cleans up after a ticket does not do. [0021](0021-vm-pool.md) set it aside for the same reason. Nothing here rules it out later.
- **A `template` list in the pipeline.** The limits, the sleep and the use of slots would be common to all, which is what does not work for machines of different providers.
- **Moving a ticket to another pool while it is in work.** Its disk would have to move from one provider to another.

## Open questions

- **How soon to go on to the next pool.** Here a group goes on at once when the first pool has no room. Where the first is much better or cheaper, it may be worth a wait, such as `after: 10m` on the second entry. Should that be part of the first version?
- **Machines that differ.** Two pools may have different processor architectures, and an entry without labels then gives a ticket either. Is it enough that the pipeline's author knows, or should `runy check` say so?
- **The name of `slots`.** In a pipeline the key is `pool: { min }`. Should the pipeline's key get the new name too, with `pool` staying as another name for it?

## Status

Accepted (2027-01-01). Unreleased. Its behaviour is in [vm-pool.md](../spec/kinds/vm-pool.md).

Changed after it was accepted: a list may name one pool several times, with different labels. The first text refused that.

One thing differs from the text above: `runy vm recreate` of a vm with neither `pool` nor `template` in its document keeps the pool that was found for it and takes the template that pool has now.
