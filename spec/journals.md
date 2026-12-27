# Journals

Scope: every resource's output and events, their retention, and the query language that the console and the API use to filter them.

Status: Released in 0.7.0 for process journals, retention and the query language. Journals of other kinds and the workspace journal's contents follow the kinds that write them (Unreleased).

Documentation: [Journals](https://runy.dev/guides/journals/).

## What is journaled

Every resource writes its output and events to a journal. A process's stdout and stderr land there line by line, with its starts, exits, signals and health transitions. The workspace's own journal takes what the daemon reports about the workspace: reloads and diagnostics. Each kind's spec lists the lines it writes (for example the file kind's `wrote ...` lines, the vm's hook and metrics lines, the task's per-run lines).

## Retention

A journal keeps its last `max_lines` lines. For a process the key is `spec.journal.max_lines`, default 1000, which a changed spec applies without restarting the child. For a vm the default is 5000. Lines are appended in batches and pruned back to the cap once the journal is a tenth over it (at least 50 lines), so a chatty process is not pruned per line.

```yaml
spec:
  journal:
    max_lines: 200
```

## Queries

The console's filter box, the API's journal call and (Unreleased) [`runy log`](cli.md#runy-log) take the same query language. Every condition in a query must hold. Several values of one field are alternatives.

| query | matches |
|---|---|
| `@stdout`, `@stderr` | lines of that stream |
| `level: warn` | lines at that level (`trace`, `debug`, `info`, `warn`, `error`) |
| `field: value` | a field whose value contains `value`. `req.id: 42` descends into nested objects |
| `error` | a bare word: the message contains it |
| `@stderr level: error connection` | all three |

The same query applies to the lines already stored and to the ones appended while the stream is open, so a filtered view keeps following. Resources that tag their lines use `stream: <name>` fields, for example `stream: metrics`, `stream: egress` and `stream: tasks`.

## Streaming

The API streams a window over the matching lines. Lines are addressed by absolute indexes from 0 in journal order. The window is described by the index of its first line and its length, and lines are fetched by index. Pruning raises the first index and leaves the indexes above alone, so a client keeps what it rendered. A client that fell behind starts over under a new epoch.

## Masking

Exact occurrences of a live secret value of 8 bytes or more are replaced with `•••` in journals. A value the program has transformed is not caught. See [secrets.md](secrets.md#where-the-value-goes).

## Open questions

- Unspecified: the on-disk format of a journal beyond "a SQLite file per resource".
- Unspecified: how lines longer than a limit are handled.
