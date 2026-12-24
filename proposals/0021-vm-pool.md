# 0021: A pool of vms that serve one ticket after another

## Summary

A pipeline that makes a vm for each group of tickets can keep those vms. With `pool`, a vm whose ticket is done is made clean, gets a new agent and serves the next ticket, instead of being deleted. A number of vms, `pool.min`, is kept ready while there is no work.

## Motivation

A pipeline on `desk` makes a server for each ticket and deletes it afterwards. The server is billed by the started hour, takes minutes to be made, and starts with cold caches. The cheap type is often sold out: one that is given back may not be had again for hours, and then the next ticket pays for a dearer one or waits. Keeping a cheap server once there is one solves both, but a vm that is named after a ticket, with that ticket's branch and an agent that remembers it, cannot serve another.

## Behaviour

```yaml
kind: pipeline
name: tickets
spec:
  template: devbox
  agent: { template: worker }
  group: { by: item.key }
  max_vms: 4
  awake: 4
  retire: 1d
  pool: { min: 2 }
  vm:
    hetzner: { server_type: [cx33] }
    hooks:
      release: [clean-machine]
```

### Slots

- `pool` needs `group: { by: <expression> }` and `agent: { template: <name> }`. With a constant group there is one vm, which nothing else could use, and an agent of the vm's own files keeps its conversation. `runy check` refuses both.
- The vms the pipeline makes are slots, named `<pipeline>-<n>` with the lowest number that is free. A slot serves one group at a time.
- Only a vm the pipeline made with a pool is a slot. A declared vm, one of `runy vm run --ticket`, and one the pipeline made before it had a `pool` keep the rules they have without one. All of them count towards `max_vms`.

A slot is in one of these states, shown as `vms[].slot`:

| state | meaning |
|---|---|
| `idle` | clean, without a group, waiting for one |
| `starting` | it has a group, and its machine is started again for it |
| `serving` | its agent works on its group |
| `releasing` | its group is over, and its release hooks run |
| `clearing` | they passed, and its agent is taken away |
| `unclean` | they failed: it waits for a person |

The state is written in the vm's document, in one step with the group and the env, so a daemon that stops at any point goes on from what is written. Only a slot written down as `idle` gets a group.

### From one group to the next

A slot whose group is over is released under the conditions under which the pipeline retires a vm: its items closed, or left for `retire`, or left while another group waits at `max_vms`; it is idle, and no open ticket is linked to it or held by it. Then:

1. The pipeline stops telling its agent anything.
2. `vm.hooks.release` run in the machine, in order, with the vm's env, `RUNY_RELEASE` (`closed` when the items closed, `left` when the last one left open) and `RUNY_RELEASE_WHY` (a sentence such as `DSK-57 is done`). They have 10 minutes in all.
3. The agent is taken away, and its conversation with it. The vm loses its group, `RUNY_GROUP` and the `RUNY_TICKET` variables. It is `idle`.
4. When a group waits, the slot gets it, with the variables of its first ticket. The machine is started again, so its start hooks run with them, and a new agent is delivered and told.

Release hooks that were cut short (the daemon stopped or was upgraded) run again from the first. They have to bear that, also while the earlier run still ends.

A start hook that fails is the vm's error, as in any vm: the slot stays `starting` until the hook passes.

A waiting group takes an idle slot before a new one is made: a machine that runs and is ready first, then one of the preferred type.

### An unclean slot

A slot whose release hooks fail, or do not end in time, is `unclean`. It is kept as it is, its agent included. It gets no group, is never deleted by the pipeline, and counts towards `max_vms`. The status and the journal say why. A person looks into the vm, then

- `runy signal pipeline/tickets '{"pool":{"retry":"tickets-2"}}'` runs the release hooks again,
- `runy signal pipeline/tickets '{"pool":{"clear":"tickets-2"}}'` takes it as clean, without the hooks, or
- `runy vm rm tickets-2` deletes it, and the pool makes another one when it wants one.

### Machines without work

`pool.min` (default 0, at most `max_vms`) is how many machines are kept, with or without work. Busy, idle and unclean ones count. It does not depend on the feed: a pipeline whose feed selects nothing holds its `min` machines.

While there are fewer, or a group waits and `max_vms` allows, a machine is made. One that cannot be made is tried again about once a minute, for as long as it takes. The wait does not grow. `max_vms` and `awake` are never exceeded for it.

An idle slot above `min` is deleted once it was idle for `retire`. A machine billed by the started hour is deleted only in the last ten minutes of an hour, since the rest is paid for.

### Several server types

`hetzner.server_type` may be a list in order of preference. In a pool:

- `min` is filled with the first type only, and counts only machines of it.
- A machine of a later type is a stand-in. It is made only for a group that waits, when the first type cannot be had. It is deleted when it is idle near the end of its paid hour, whatever `min` and `retire` say.
- A machine between two groups is not moved to a cheaper type.

With one type, none of this applies.

A pipeline's `vm` may now set `hetzner.server_type`, over the template's. Two pipelines can so use one template, and its build, with different types. The other keys of `hetzner` stay the template's.

### Status

`runy ps` shows `3 of 4 vms, 1 idle, 1 unclean, 1 queued, wants 1 more (no cx33 in stock since 14:02)`. The status has:

```json
{
  "pool": {
    "min": 2, "machines": 3, "idle": 1, "unclean": 1, "queued": 1,
    "wants": { "count": 1, "why": "no cx33 in stock", "since": 1797260000000 }
  }
}
```

The journal has the events `assigned`, `releasing`, `released` and `unclean`, see [0018](0018-pipeline-events.md).

## Compatibility

- A pipeline without `pool` is unchanged.
- An earlier runy refuses `pool` as an unknown key, and ignores `vm.hetzner` with a warning.
- Adding `pool` to a pipeline leaves the vms it has: they are retired when their tickets close, and the slots come beside them within `max_vms`.
- Without `pool` again, the slots are treated as any vm the pipeline made: those without a ticket are retired. An unclean one stays.

## Alternatives

- **Stopping instead of deleting.** A server is billed while it exists, stopped or not.
- **A pool as a resource of its own**, which several pipelines draw from. Pipelines differ in what they grant their vms, and a machine that had one set of grants would have to be proven free of it.
- **Deleting an unclean machine.** It gives back a machine that may not be had again, and what could not be saved from it with it.
- **runy reads the clone itself** to tell whether it is clean. What clean means is the project's to say, so a hook says it.

## Open questions

- A ticket that waits for a review holds its machine. Should it give it to a ticket that waits, and get one again when changes are asked for?
- Should an unclean machine, or one that served many tickets, be made anew in place, on the same server with a fresh disk?

## Status

Accepted (2026-12-23). Unreleased.
