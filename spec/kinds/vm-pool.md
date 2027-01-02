# vm.pool

Scope: where the vms of a pipeline come from: the template, the size, how many there may be, when they sleep and how many are kept ready. A [pipeline](pipeline.md) says what the work is and lists the pools it may use in `pools`, so one pipeline can have machines of several providers.

Status: Unreleased (nightly). See [0024](../../proposals/0024-machine-pools.md).

Related: [pipeline.md](pipeline.md), [vm-instance.md](vm-instance.md), [vm-template.md](vm-template.md), [cli.md](../cli.md#runy-vm).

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
---
kind: pipeline
name: tickets
spec:
  pools:
    - { pool: servers, labels: [server] }
    - { pool: cloud/sandboxes, labels: [sandbox] }
  group: { by: item.key }
  agent: { template: coder }
```

## Spec

| field | default | meaning |
|---|---|---|
| `template` | required | the `vm.template` its vms are made from, `<name>` in the pool's namespace or `<namespace>/<name>` |
| `max_vms` | required | the most vms of the pool. A whole number, 1 or more |
| `awake` | `2` | how many of them may be awake at once, as a pipeline's [`awake`](pipeline.md#the-limit) |
| `sleep` | as a pipeline's | when they sleep and what wakes them: `after`, `how`, `wake`, `hold` |
| `retire` | `1d` | as a pipeline's [`retire`](pipeline.md#retiring), and for a slot above `slots.min` |
| `slots` | none | `{ min }`: the vms serve one group after another, as with a pipeline's [`pool: { min }`](pipeline.md#the-pool). Without it a vm is made for each group and retired after it |
| `vm` | `{}` | settings of the machine: `memory`, `cpus`, `hetzner.server_type` and `hooks` (`create`, `start`, `remove`, `release`). No other key |

Each of these means what it means in a pipeline, counted over the vms of the pool alone. One pool's vms never take a place of another's.

- **A pool gives no rights.** `secrets`, `tasks`, `reach`, `env`, `contexts` and `namespaces` in its `vm` are refused: what a vm may do is said by the pipeline, and is the same on every machine.
- **Where its vms are.** The pipeline makes a pool's vms in the pool's namespace. A template that reads other resources can be used only from its own namespace, so such a template and its pool are in one namespace, whatever namespace the pipeline is in. A vm is named after its ticket, as in any pipeline, and a slot after its pool: `servers-1`.
- **One pipeline.** A pool is used by one pipeline. One that no pipeline names makes no vm, and its status says `no pipeline uses it`.

## `pools` of a pipeline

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

With `pools`, the keys `template`, `max_vms`, `awake`, `sleep`, `retire` and `pool` of the pipeline are refused: they are the pools'. A pipeline without `pools` works as [pipeline.md](pipeline.md) says.

### Which tickets are selected

The feed's filter [selects](pipeline.md#selecting-tickets), and of those tickets only the ones that an entry is open to, whether their group has a vm or not. A ticket with the labels of several entries is no conflict.

A ticket that names the pipeline in its `pipeline` link is selected without the feed's `labels`, and also when no entry is open to it. When its group has a vm, it joins that vm. When it has none, it is listed in `queued` with what is missing: `no pool is open to DSK-57: it needs the label server or sandbox`.

### Which pool a group gets

Groups are served in the order of the [queue](pipeline.md#how-many-vms). For each, the pipeline goes through `pools` in order and takes the first pool that is open to the group and has room. A pool with several entries is tried once, at the first of them that is open to the group.

- **Open to a group** is a pool with an entry that is open to each of its tickets that wait. When each ticket has such an entry and the group has none, it is queued with `no pool is open to DSK-57 and DSK-58 together`.
- **Room** is an idle slot whose machine is there, or a place for a new vm under `max_vms` and `awake`. A place that the pool can free at once counts, by putting an idle vm to sleep or retiring one that has no item, is idle and would not be retained.
- **While a machine is made** the group waits for it and does not go to another pool, also when one gets room. Its reason in `queued` is `servers: its machine is being made`. Only when the making fails does the group go on.
- **Sold out.** When the provider cannot make the machine, for whatever reason, the pool has no room for one minute, and the group goes on to the next pool at once. The vm that could not be made is taken away, or is an idle slot again. This never happens to a vm whose machine exists or that holds a ticket.
- **Trying again.** After that minute the next group the pool is open to tries it, and until the outcome is known no other group is sent there for a new machine. A pool that no group needs is not tried. The tries for `slots.min` go on by themselves, and one that fails does not close the pool to groups.
- **Over a restart.** That a pool was sold out is not kept: a daemon that starts may try it at once. A machine that was being made for a group when the daemon stopped is made on for that group, and no second one is.
- **None has room.** The group is queued with the reason of each pool that is open to it, each once: `servers: no cx33 in stock; cloud/sandboxes: max_vms (4 of 4)`. The first that gets room takes it.
- **A group that waits does not hold up the others.** A later group that another pool is open to gets its vm.

A ticket is claimed once the group's machine exists. Until then it is queued and stays in its column. When somebody else takes it in the meantime, the machine serves the next group or is retired.

Once its machine exists, a group does not change its pool, whatever its labels are and whichever pool gets room. When the vm is deleted, the group is placed afresh.

## A vm's settings

A vm of a pool is made of four layers, later ones over earlier ones by the rules of [the layers](pipeline.md#the-layers): the template, the pool, the pipeline, the vm's own document. Hooks are appended in that order; of the template's, `hooks.create` is left out. A pool's `vm` is rendered for each vm, and its names are read in the pool's namespace.

A pipeline with `pools` may set `memory`, `cpus` and `hetzner.server_type`, which then hold on every pool. Where a pool sets the same key, `runy check` warns: ``pipeline tickets: `vm.memory` goes over the one of vm.pool cloud/sandboxes``.

A change of a pool's `vm` reaches its vms when each is idle, and a change of `template` is for new vms.

## The pool of a vm

A `vm.instance` has the key `pool`, as `<name>` or `<namespace>/<name>`. The pipeline writes it into each vm it makes. It needs `pipeline`.

| the vm's document has | its pool | its template |
|---|---|---|
| `pool` | that one. It has to be in the pipeline's `pools` or, for a vm that exists, have been | its own `template`, else the pool's |
| `template` and no `pool` | the first entry whose pool has that template | its own |
| neither | the first entry of `pools`. For a vm whose machine exists, the first entry whose pool has the template it was made from | the pool's. A machine that exists keeps the one it was made from |

The pool that was found for a vm without the key is kept with its machine. When the list's order or the pool's template changes later, the vm stays in that pool and goes on with the template it was made from. `runy vm recreate` keeps the pool and takes the template that pool has then. When, for a vm that has no pool yet, no entry has the template, the vm is `Pending` and keeps its last applied settings: `pipeline tickets has no pool of the template devbox: name one with pool`. It goes on with its tickets and does not sleep.

## Moving a pipeline to pools

`template`, `max_vms`, `awake`, `sleep`, `retire` and `pool` of the pipeline go into a `vm.pool`, `pool` being called `slots` there, and the machine's keys of its `vm` go along. The vms the pipeline has belong to that pool by their template. They keep their machines, tickets, agents, conversations and names, in whatever order the documents change, and new slots are named after the pool. A vm whose pool cannot be told for sure, because a document is missing, invalid or being changed, is neither cleaned, retired nor deleted. Vms do not move from one pipeline to another.

## Stopping a pool, and taking it away

In each case new groups go to the other pools.

| what | its vms |
|---|---|
| `runy stop vm.pool/servers` | none is made and none is deleted, and `slots.min` is not kept up. Those there are go on with their tickets, sleep and wake. A slot whose group is over is released and waits |
| no entry of `pools` names it any more | finish their tickets and are retired, idle slots at once, whatever `slots.min` and `retire` say. A server billed by the hour still goes at the end of its hour, and an unclean slot waits for a person |
| its namespace is disabled | are stopped and kept, as every vm of a disabled namespace. Their tickets wait for them and do not move to another pool |
| its document is removed | are `Pending` with their last applied settings: `vm.pool servers is not declared`. They go on with their tickets, do not sleep and are not deleted |

A pipeline that is stopped stops the work in all its pools.

## Checks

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
| a pool with `slots`, where `group` is constant or the agent is not delivered by the hub | the pipeline | as for [`pool`](pipeline.md#spec) |
| a pool two pipelines name | both pipelines | ``vm.pool servers is used by the pipelines tickets and review: a pool belongs to one`` |
| a key that is not a machine's | the pool | ``vm.pool servers: `vm.secrets` is the pipeline's to set: a pool takes `memory`, `cpus`, `hetzner.server_type` and `hooks` `` |
| a `slots.min` over `max_vms`, and a template that gives `persistent: true` | the pool | as for a pipeline |

A pool that is used by two pipelines gets no new group from either, and its vms go on. A pool that is invalid has no room, and the pipeline goes on with its others. The warnings about `sleep` and `retire: never` with a driver that never sleeps are the pool's. `runy check` also warns about a pool that no pipeline names.

## Status

`runy ps` has a line for each pool:

```
pipeline/tickets         running  6 of 8 vms
vm.pool/servers          running  4 of 4 awake, 4 of 4 vms, 1 idle
cloud/vm.pool/sandboxes  running  1 of 2 awake, 1 asleep, 2 of 4 vms
```

| field | meaning |
|---|---|
| `pipeline` | the pipeline that uses it, or `null` |
| `template`, `max_vms` | as in the spec |
| `summary` | what `runy ps` shows |
| `awake` | `{ limit, now }` |
| `vms` | the names of its machines |
| `room` | `true`, or why it has none for one more group: `max_vms (4 of 4)`, `no awake slot`, `no cx33 in stock`, `it is stopped`, `no pipeline uses it` |
| `min`, `machines`, `idle`, `unclean`, `wants` | with `slots`, as the pipeline's [`pool`](pipeline.md#status) |
| `queued` | with `slots`, how many groups wait that it is open to |

In the status of a pipeline with `pools`:

- `pools` lists `{ pool, labels, vms, max_vms, room }` for each entry in order, `pool` as `<namespace>/<name>` and `vms` as a number;
- `vms[].pool` is the vm's pool as `<namespace>/<name>`;
- `template` and `pool` are `null`, and `awake` is the sum over the pools.

`runy signal pipeline/tickets '{"pool":{"retry":"servers-2"}}'` and `clear` work for the unclean slots of all its pools. They take the name of the machine: the vm's name at the top level, `<namespace>-<name>` in a namespace. The vm's name alone works for a slot in a namespace while no other slot of the pipeline has it.

## History

In the [history](../../proposals/0018-pipeline-events.md) of a pipeline with `pools` every event that has a `vm` also has its `pool`, as `<namespace>/<name>`. `queued` has the field `pools`, a list of `{ pool, cause }` for the pools that are open to the group, in the order of the list. Its `cause` is that of the first of them, or `no_pool` when none is open. A pool that is sold out has the cause `failed`, and one that is stopped, disabled or invalid the cause `closed`. The event is written again when a cause in the list changes, and not for a group whose machine is being made.

The journal says where a group went, and why not to a pool before it: `made dsk-57 in cloud/sandboxes for group DSK-57 (servers: no cx33 in stock)`.
