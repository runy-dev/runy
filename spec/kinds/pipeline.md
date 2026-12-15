# pipeline

Scope: the vms of a checkout made for tickets. A pipeline puts the idle ones to sleep, wakes them on demand within a limit of how many are awake at once, and gives a new vm for a ticket its template and size. It creates and deletes nothing.

Status: Unreleased (nightly).

Documentation: none yet. Related: [vm-instance.md](vm-instance.md#sleep), [cli.md](../cli.md#runy-vm), [workspaces.md](../workspaces.md#a-tickets-vm).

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
| `sleep.wake` | `[tickets, routes, ssh]` | what wakes its sleeping vms: `routes` (a page opened on one of its names) and `ssh` (a `CONNECT` to one of its names). `tickets` is accepted and does nothing yet. `runy -m`, `runy vm wake`, `runy vm keep` and the console's Wake always wake |
| `sleep.hold` | `20s` | how long a page opened on a sleeping vm's name is held for the wake before it gets the page that reloads |

A key that is not in the table, a `template` that is empty, `awake: 0` and a duration that does not parse are errors when the spec is checked. The workspace is not a key: a pipeline belongs to its checkout, as its vms do.

## Its vms

Its vms are the running `vm.instance` resources of its checkout whose spec says `pipeline: <name>`, read at each decision. The pipeline keeps no list and no state of its own. A vm without the key, one that names another pipeline and one that is idle (`runy stop`) are not its vms: they never sleep by its decision and do not count against its limit. A branch does not inherit its source's `pipeline`.

## Idleness

A vm is idle when, for `sleep.after`, none of these happened: an ssh session through the proxy was open, a `runy -m` connection was open, a page was opened on one of its names, or a metrics sample was over 10 % cpu. When a vm has been idle that long, is ready, and no person keeps it awake (`runy vm keep`), the pipeline puts it to sleep the way `sleep.how` says. A vm that is starting, being set up or updated is not put to sleep.

## The limit

`awake` counts its vms that are awake or waking. A request for a sleeping vm (a page, ssh, `runy -m`, `runy vm wake`, Keep awake) is granted at once below the limit. At the limit the vm idle longest that is ready and not kept awake is put to sleep for it, even within `sleep.after`; the journal says `<vm> put to sleep for <waker> (idle 12m)`. When every awake vm is active or kept, the waker waits: its status's `wanted.waits` says `waits for a slot: <vm> and <vm> are working`, a page that waits says the same, and the journal has `<waker> waits: 2 of 2 awake and active` once. It is granted as soon as a slot frees. `runy vm wake --force` goes over the limit.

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
| `vms[].active` | what keeps an awake vm active now (`ssh`, `runy -m`, `cpu 34%`), else `null` |
| `vms[].idle_since`, `vms[].sleeps_at` | unix ms of an idle vm's last activity and of when it sleeps, else `null` |
| `vms[].kept` | `{ until }` while a person keeps it awake |
| `vms[].since`, `how`, `by` | of a sleeping vm |
| `vms[].wanted_by`, `waits` | who asked for a sleeping vm and why it waits |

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
