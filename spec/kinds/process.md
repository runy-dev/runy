# process

Scope: a command the daemon runs and keeps running, with a restart policy, a watched file set, health checks and a journal of its output.

Status: Released in 0.7.0. Stopping the whole process group is Released in 0.7.0. A secret placeholder swapped into `env` is (Unreleased).

Documentation: [process](https://runy.dev/kinds/process/), [Health checks](https://runy.dev/guides/health-checks/).

## Spec

| field | type | default | meaning |
|---|---|---|---|
| `cmd` | string | required | the program, looked up on the daemon's `PATH` or relative to `cwd` |
| `args` | list | `[]` | arguments. Each may be an expression |
| `env` | mapping | `{}` | variables added to the daemon's environment. A secret read here arrives as its value |
| `cwd` | string | the workspace root | working directory, relative to the workspace root |
| `restart` | string or mapping | `never` | the [restart policy](#restart) |
| `watch` | file set | none | a [file set](watcher.md#file-sets) whose changes restart the process |
| `health` | mapping | `{}` | named [health checks](#health-checks) |
| `journal.max_lines` | integer | `1000` | lines the [journal](../journals.md) keeps |

Unknown keys are rejected and reported as a diagnostic.

A secret's placeholder is swapped for the value in `env` when the child starts and in the `env` of its `exec` health checks (Unreleased). In `args` or anywhere else it stays a placeholder, see [secrets.md](../secrets.md#where-the-value-goes).

The process runs in its own process group with stdout and stderr piped into its journal. A changed `cmd`, `args`, `env`, `cwd`, `restart`, `watch` or `health` restarts it. A changed `journal.max_lines` is applied to the running child.

## Restart

`restart` is `never` (the default), `always`, or a mapping with a `kind`.

| value | meaning | fields |
|---|---|---|
| `never` | the process stays `stopped` or `failed` after it exits | |
| `always` | restart at once | `on` |
| `{ kind: fixed }` | wait `delay` between restarts | `delay` (ms, default `1000`), `max_restarts`, `on` |
| `{ kind: exponential }` | the wait starts at `initial_delay` and multiplies up to `max_delay` | `initial_delay` (ms, `1000`), `max_delay` (ms, `30000`), `multiplier` (`2`), `max_restarts`, `on` |

`on` is `always` (the default: every exit restarts) or `failure`. With `failure`, only a non-zero exit, a death by signal or a health check that failed `failures` times in a row restarts the process. A clean exit under `on: failure` leaves it `stopped`, which is how a one-shot build stays finished and lets its dependents' `needs` pass. `max_restarts` caps the attempts. After it the process is `failed`.

## Watch

`watch` is a file set (`include`, `exclude`, `prefix`, see [watcher.md](watcher.md#file-sets)). Any change in it restarts the process. It needs watchman.

## Health checks

A process declares checks under `spec.health`, one entry per name. Each check has exactly one probe and a schedule.

| probe | passes when | fields |
|---|---|---|
| `http` | a `GET http://<host>:<port><path>` answers 2xx or 3xx | `host` (`localhost`), `port`, `path` (`/`) |
| `tcp` | a connect to `<host>:<port>` succeeds | `host` (`localhost`), `port` |
| `exec` | the command exits 0 | `cmd`, `args`, `cwd` (the process's, relative to the workspace), `env` (merged over the process's) |

| field | default | meaning |
|---|---|---|
| `initial_delay` | `0` | seconds after each start before the first attempt |
| `period` | `5` | seconds between attempts |
| `timeout` | `5` | seconds an attempt may take |
| `failures` | none | consecutive failures that stop the process as a failed exit |

`port` may be an expression over a [port](port.md): `http: { port: "${ port.web }" }`.

- Every start of the child starts every check after its `initial_delay`. Checks run every `period` for the life of that child.
- `failures` counts failures in a row since the last pass or the child's start. `checked_at` is the last attempt (`null` before the first). `error` says why a check failed.
- `healthy` is true while the process runs and every check passes. A process without checks is healthy exactly while running. Both reset when the child exits.
- With `failures: N`, a check that fails N times in a row stops the child as a failed exit and logs why. The `restart` policy then decides what follows. Without `failures` a failing check only reports.
- The journal logs a check's first result and each change between passing and failing, not every attempt.
- A reader waits on a check with `needs: ['${ process.api.status.health.web.ok }']`. If the check fails later, the reader becomes `Pending` again and keeps running.

## Status

```json
{
  "pid": 4242,
  "state": "running",
  "restarts": 0,
  "started_at": 1762070000000,
  "healthy": true,
  "health": { "web": { "ok": true, "failures": 0, "checked_at": 1762070005000 } }
}
```

| field | meaning |
|---|---|
| `pid` | the child's pid, `null` when not running |
| `state` | `starting`, `running`, `stopped` (exited cleanly, or stopped on purpose) or `failed` (a non-zero exit, a signal, or the restarts ran out) |
| `restarts` | restarts since the resource was applied |
| `started_at` | milliseconds since the epoch, `null` before the first start |
| `exit_code` | present once the process exited: the code, or `null` when killed by a signal |
| `healthy` | the process runs and every check passes (no checks: true while running) |
| `health` | one entry per declared check: `ok`, `failures` in a row, `checked_at`, `error` |

`runy ps` prints these as `running healthy`, `running unhealthy`, `stopped (exit 0)` and so on.

## Signals

| signal | effect |
|---|---|
| `restart` | stops the child and starts it again on the same spec |
| `stop` | stops it without recording anything: it stays down until the spec changes or the namespace is enabled again |

`runy stop` records the stop instead, and the resource is idle until `runy start`, see [resources.md](../resources.md#autorun-idle-resources-and-startstop). A stop signals the whole process group, the child and everything it started: `SIGTERM` first, then `SIGKILL` to whatever is left once the five-second stop timeout has passed. A child that is dropped takes its group along.

## Open questions

- Unspecified: what `cwd` does when the directory does not exist.
- Unspecified: the encoding and maximum length of a journal line.
- Unspecified: the exact condition message when `cmd` cannot be started.
