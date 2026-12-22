# folder

Scope: a directory that exists, in the workspace or in runy's cache, with its absolute path published.

Status: Released in 0.7.0. The `cache` key and the default value are (Unreleased).

Documentation: [folder](https://runy.dev/kinds/folder/).

## Spec

| field | meaning |
|---|---|
| `path` | a directory relative to the workspace root. Created if missing |
| `cache: true` | a directory under the workspace's cache folder, named after the resource |

Give one of the two. (Unreleased) A renamed cache folder keeps its content when its document names the old id with `was`, see [resources.md](../resources.md#moving-and-renaming-a-resource).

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

- Unspecified: what happens when `path` exists and is a file, or when both or neither of `path` and `cache` are given (the docs say to give one of the two).
- Unspecified: whether a folder is ever deleted when its resource is removed. The docs describe no removal.
