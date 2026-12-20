# task

Scope: a fixed program the daemon runs on request, with declared parameters, a timeout and a history of runs. A vm can be granted to run it on the host.

Status: Unreleased (nightly).

Documentation: [task](https://runy.dev/kinds/task/).

A task is a program with a fixed command line. Nothing runs when it starts. A run begins when someone asks (`runy task run deploy -p env=staging`) and ends when the program exits, its `timeout` passes, or it is cancelled. The caller can choose only the values of the parameters the spec declares.

```yaml
kind: task
name: deploy
spec:
  description: Deploy a branch
  cmd: ./scripts/deploy.sh
  args: [--env, { param: env }, { param: ref, flag: --ref }]
  params:
    env: { enum: [staging, prod], required: true }
    ref: { pattern: "[a-z0-9/._-]+", default: main }
  timeout: 1800
```

## Spec

| field | default | meaning |
|---|---|---|
| `cmd` | required | the program, run directly with no shell |
| `args` | `[]` | literal strings, `{ param: p }` (one argv element, the value of `p`) and `{ param: p, flag: --f }` (two: `--f`, then the value) |
| `params` | none | the declared parameters by name, see [Parameters](#parameters) |
| `cwd` | the workspace root | the working directory, relative to the workspace root or absolute |
| `env` | `{}` | environment variables of the program. A secret placeholder is swapped for its value at each run |
| `timeout` | `3600` | seconds a run may take. A positive number |
| `concurrency` | `1` | how many runs may go at once. At least 1 |
| `output` | `status` | `status` or `full`: what a caller outside the daemon gets of a run, see [Output](#output) |
| `description` | none | text shown by `runy task ls` |

A key that is not in the table, an empty `cmd` or `cwd`, and an `args` item that names a parameter `params` does not declare are errors when the spec is checked.

## Parameters

Each entry of `params` declares one parameter, named with ASCII letters, digits, `_` and `-` (at most 64 characters), and sets exactly one of:

| key | meaning |
|---|---|
| `enum` | the values the parameter may take |
| `pattern` | a regular expression the whole value must match |

- `required` is `true` unless set otherwise.
- A parameter with a `default` takes it when no value is sent. The default is checked like a sent value, so a bad default is an error in the spec.
- A caller sends values only. Each value is one whole argv element: it is never put into a string, so there is nothing to quote.
- A value is refused when it is longer than 256 bytes, contains a control character, or starts with `-`, so a value cannot become a flag. A parameter the task does not declare, one sent twice and a required one that is missing are refused too. The refusal never repeats the value.
- With `{ param: p, flag: --f }` the flag is its own argv element before the value. When an optional parameter has no value, the flag is left out with it.

## Status

```json
{
  "ref": "runy-task:ops/deploy",
  "state": "ready",
  "concurrency": 1,
  "runs": [
    {
      "id": "3f9a1c0b7d42", "caller": "host", "args": { "env": "staging" },
      "state": "exited", "started_at": "2026-12-12T09:00:00Z", "finished_at": "2026-12-12T09:01:12Z",
      "exit_code": 0, "signal": null, "reason": null
    }
  ]
}
```

| field | meaning |
|---|---|
| `ref` | `runy-task:<namespace>/<name>`. `${ task.<name> }` reads it, which is what a vm's `tasks` entry names |
| `state` | `running` while any run goes, else `ready` |
| `concurrency` | the rendered `concurrency` |
| `runs` | the last 20 runs, newest first. A running run is never dropped |

A run has an `id` (twelve hex digits), its `caller` (`host`, `machine:<name>` for a machine that asked through its vm's `tasks`, or (Unreleased) `pipeline:<namespace>/<name>` for a run of a pipeline's feed), the parameter values it took in `args`, its `state`, the start and end times, and when the program ended by itself, its `exit_code` or the `signal` that ended it. `reason` says why a run was interrupted. The states of a run are `running`, `exited`, `timed_out`, `cancelled` and `interrupted`.

## Starting and ending a run

```sh
runy task ls
runy task run deploy -p env=staging -p ref=feature/docs
runy task runs deploy
runy task cancel deploy 3f9a1c0b7d42
```

The commands are in [cli.md](../cli.md#runy-task). The same runs start from the `run` signal and end with the `cancel` signal:

| signal | meaning |
|---|---|
| `run` | starts a run with no arguments: `runy signal task/deploy run` |
| `{ "run": { "args": { "env": "staging" }, "id": "<run id>" } }` | starts a run with these values, each a string. `id` is optional and names the run: 8 to 32 lowercase letters and digits, unique within the task. `runy task run` sends one so that it follows its own run |
| `{ "cancel": "<run id>" }` | ends that run |
| `restart` | accepted, and does nothing |

- A run starts the program directly, with no shell, in its own process group, with stdin on `/dev/null`. Its environment is the daemon's, the spec's `env` with the secret placeholders swapped for their values, then `RUNY_TASK_RUN` (the run's id) and `RUNY_TASK_CALLER` (`host`, `machine:<name>` or (Unreleased) `pipeline:<namespace>/<name>`).
- The program's output lines go to the task's journal, tagged with the run id, with `stream: tasks` lines for each start and end.
- A run that would go beyond `concurrency` is refused as busy. It is never queued.
- A run that is still going when its `timeout` passes, or that is cancelled, gets `SIGTERM` to its process group and `SIGKILL` 10 seconds later if the group has not ended. Its state is `timed_out` or `cancelled`.
- A changed spec applies to the runs that start afterwards. A run that is going keeps the spec it started with.

## A pipeline's feed

(Unreleased) A [pipeline](pipeline.md#its-feed) whose `feed` names a task runs it on the hub every `every`, with the `args` of the feed as the run's parameter values, and reads what the program prints as its list of items.

- The run is a run of the task like any other: it counts against `concurrency`, is in `runs` with the caller `pipeline:<namespace>/<name>`, obeys `timeout`, and `runy task cancel` ends it.
- The pipeline reads the program's standard output, whatever `output` says. Those lines are not written to the task's journal: a feed's run journals its standard error and one summary line, `feed run 4f1c2a9b03de: 2 items, 1840 ms`.
- A run by hand, or by a machine the task is granted to, is not the feed's and changes nothing of it.
- A task that is idle or in a disabled namespace is not run, and the pipeline's status says so.

## Output

With `output: status` a caller outside the daemon gets a run's end: its id, how it ended and how long it took. With `output: full` it gets the lines the program wrote too, masked for secret values, and `runy task run` prints them as they come. The journal has the lines in both cases.

## What interrupts a run

Stopping the task, going idle (`runy stop`, a disabled namespace), a daemon or workspace shutdown and a daemon upgrade end the runs that are going. Their state is `interrupted`, with the reason. The history survives all four: the next daemon lists the runs, and adopts none of them.

## Granting a task to a machine

A [vm](vm-instance.md) can be allowed to ask the host to run one of its tasks. The grant is the vm's `tasks` key, a list of `{ task: ${ task.<name> } }`, and needs `daemon: true`.

```yaml
kind: vm.instance
name: sandbox
spec:
  driver: smolvm
  image: debian:bookworm-slim
  net: true
  daemon: true
  tasks:
    - task: ${ task.deploy }
```

- Each entry is one whole reference, and a task may be named once.
- In the machine, `runy task run deploy` runs the hub's task when the machine has no task of that name. `runy task run deploy --hub` runs it even then. The run's caller is `machine:sandbox`, and a machine only gets what `output` allows.
- A task the vm does not grant is refused, and `runy task` exits with 77.
- A machine cannot name its runs.
- Changing `tasks` touches neither the machine nor its link.

## Open questions

- Unspecified: the regular expression dialect of `pattern`, beyond "the whole value must match".
- Unspecified: where the 20-run history is stored, and whether it is bounded by age.
