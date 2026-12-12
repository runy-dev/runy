# watcher

Scope: a watched file set whose revision changes when its files do, so other resources render again on source changes.

Status: Released in 0.7.0. The default value (`${ watcher.<name> }`) is (Unreleased).

Documentation: [watcher](https://runy.dev/kinds/watcher/).

## Spec

The spec is a file set.

### File sets

A file set is shared by `watcher` and a process's `watch` key.

| field | default | meaning |
|---|---|---|
| `include` | `[]` | globs of files to follow |
| `exclude` | `[]` | globs to leave out |
| `prefix` | the workspace root | the directory the globs are relative to, itself relative to the workspace root |

File sets are followed through watchman. Without watchman, `watch` and `watcher` resources stay idle.

```yaml
kind: watcher
name: schema
spec:
  prefix: packages/schema
  include: ["**/*.graphql"]
  exclude: ["**/generated/**"]
---
kind: process
name: codegen
spec:
  cmd: pnpm
  args: [codegen]
  env:
    SCHEMA_REVISION: ${ watcher.schema }
```

## Status

```json
{ "revision": "8c1f...", "files": 42 }
```

`revision` is a hash of the set's file list and contents. `files` is the count. `${ watcher.<name> }` reads `revision`. Reading it from another resource renders that resource again whenever a watched file changes, so the `codegen` process above restarts with every schema edit. A process that should restart on its own source changes uses its `watch` key instead.

## Open questions

- Unspecified: the glob syntax (which wildcards are supported).
- Unspecified: the length of `revision` and the hash function.
