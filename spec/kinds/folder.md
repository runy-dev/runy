# folder

Scope: a directory that exists, in the workspace or in runy's cache, with its absolute path published.

Status: Released in 0.7.0. The `cache` key and the default value are (Unreleased).

Documentation: [folder](https://runy.dev/kinds/folder/).

## Spec

| field | meaning |
|---|---|
| `path` | a directory relative to the workspace root. Created if missing |
| `cache: true` | a directory under the workspace's cache folder, named after the resource |

Give one of the two: both is an `Error` (`` `path` and `cache: true` are exclusive ``), and so is neither (``set `path` or `cache: true` ``). A `path` where a file is, or that cannot be created, is an `Error` naming it (`failed to create <path>`). The directory and what is in it stay when the resource stops or its document is removed. (Unreleased) A renamed cache folder keeps its content when its document names the old id with `was`, see [resources.md](../resources.md#moving-and-renaming-a-resource).

```yaml
kind: folder
name: uploads
spec:
  path: tmp/uploads
---
kind: folder
name: cache
spec:
  cache: true
```

## Status

```json
{ "path": "/home/me/app/tmp/uploads" }
```

`path` is the absolute path. `${ folder.<name> }` reads it, the kind's default value (see [expressions.md](../expressions.md#default-values)).

## Open questions

None.
