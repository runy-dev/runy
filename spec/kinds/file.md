# file

Scope: one file whose content is rendered from expressions, such as a config file that combines secrets and plain settings and stays out of git. runy never overwrites or deletes a file it did not write.

Status: Unreleased (nightly).

Documentation: [file](https://runy.dev/kinds/file/).

## Spec

| field | type | default | meaning |
|---|---|---|---|
| `path` | string | required | the file: relative to the workspace root, absolute, or under `~` (the home folder). Missing parent folders are created, readable by the user alone |
| `content` | string | required | the text to write. May be empty |
| `mode` | string | `"0600"` | the file's permission bits as an octal string, such as `"0644"`. Quote it: YAML reads a bare `0600` as a number |

```yaml
kind: file
name: server_config
spec:
  path: config/local.toml
  content: |
    [ai]
    openai_api_key = "${ secret.openai }"
---
kind: process
name: server
needs: ["${ file.server_config }"]
spec:
  cmd: ./server
```

A secret in `content` is its placeholder everywhere runy shows the spec (`runy get`, the console, the state database). The value is swapped in only when the file is written. The file on disk holds the values, so its path should be kept out of version control.

## Writing

- The file is written when the resource starts, when its rendered spec changes and on the `restart` signal.
- It waits, `Pending`, until every secret it reads has a value, so the file never holds a placeholder for a secret that is still resolving. When a secret's value changes, its placeholder changes, the spec renders differently and the file is written again.
- A write goes to a temporary file in the same folder. The temporary file gets the mode before any content and is renamed over `path`, so a reader never sees half a file.
- A file that already has the content and the mode is left alone.

## Files runy did not write

runy never overwrites or deletes a file it did not write. It remembers a keyed hash of what it wrote (never the content), and when the resource is applied it looks at what is at `path`:

| at `path` | what happens |
|---|---|
| nothing | the file is written |
| the file runy wrote, unchanged since | it is replaced |
| a file that already has the content to write | it is taken over, and nothing is written |
| any other file | an `Error` |

There is no setting that forces an overwrite. Remove the file, or point `path` elsewhere, and send `restart`. A `path` that is a directory or a symbolic link (which runy does not follow), or that lies in the workspace's cache folder or runy's state folder, is an `Error` too.

## Removal

| what happens to the resource | the file |
|---|---|
| its document is removed (`runy delete`, an edited resource file, `runy unload`) | deleted if it is unchanged since runy wrote it. A file someone changed is left, and the journal says so |
| it goes idle (`runy stop`, a disabled namespace) | kept. Deleted later if the document is removed while it is idle |
| the daemon stops, restarts or upgrades | kept. The next daemon recognises the file by its hash and does not write it again when the content is the same, and deletes it if the document was removed meanwhile |
| its checkout is removed with `runy checkout rm --purge` | deleted if unchanged, also when the workspace is not running. A file left is named in the command's warnings |
| `path` changes | the new file is written, then the old one is deleted under the same rule |

A file is deleted only when it is a regular file with the content runy wrote. A symbolic link at its path is not followed and is left. Folders it created are never removed. (Unreleased) A file that another `file` resource of the checkout has taken over since, as when a resource is renamed and its `path` stays, belongs to that one and is left.

## Status

```json
{ "path": "/home/me/app/config/local.toml", "revision": "5c1e9a07" }
```

| field | meaning |
|---|---|
| `path` | the absolute path. `${ file.<name> }` reads it, so `needs: ["${ file.<name> }"]` waits until the file is written |
| `revision` | eight hex digits that change with the written content. A keyed hash, so it does not reveal a short value |

There is no status while the file is not written (the resource is `Pending` or `Error`), so its readers wait. A process that reads the path keeps running when the file is rewritten. A process that reads its config only at start can restart on a change by putting the revision in its spec, for instance in an env value.

## Journal

The resource's journal has `wrote <path> (<n> bytes, mode 0600)`, `kept <path>: unchanged`, `adopted <path>`, `removed <path>` and `left <path>: changed since it was written`, and the errors. The content is never journaled.

## Errors

| message | cause |
|---|---|
| `` `<path>` exists and was not written by runy; remove it or point `path` elsewhere `` | a file runy did not write, or one changed since runy wrote it |
| `` `<path>` is a symbolic link, which runy does not follow `` | a link at `path` |
| `` `<path>` is a directory `` | a directory at `path` |
| `` `<path>` is inside runy's own folder `` | a path in the workspace's cache folder or the state folder |
| `` `mode` must be octal permission bits `` | a `mode` such as `"rw"` or one above `"0777"` |
| `` content: the secret `<namespace>/<name>` has no value of this revision `` | the secret stopped or changed while the file was written. Nothing was written |

## Signals

| signal | effect |
|---|---|
| `restart` | checks the file and writes it again, under the same rules |

## In a machine

The kind works the same in a vm's own workspace. A secret the file reads there gets its value from the host when the vm grants it with `resource: true`, see [secrets.md](../secrets.md#resource-the-value-for-the-resources-inside).

## Open questions

- Unspecified: the character encoding of `content`.
- Unspecified: whether the parent folders of `path` created by runy get a mode other than "readable by the user alone".
