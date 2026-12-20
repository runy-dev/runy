# secret

Scope: one value, such as a token or a password, resolved by the daemon and published as a placeholder instead of the value. The model (where the value goes, who can read it, the ways to use it) is in [secrets.md](../secrets.md).

Status: Unreleased (nightly).

Documentation: [secret](https://runy.dev/kinds/secret/).

## Spec

Give at most one source. (Unreleased) A secret with none is a [stub](#stubs):

| field | meaning |
|---|---|
| `encrypted` | an armored age file encrypted to the workspace's recipients, decrypted with this machine's key. Written by `runy secret set` |
| `command` | a shell command run with `sh -c` in the workspace root. Its stdout, without one trailing newline, is the value. It may run for 30 seconds. Its stderr goes to the secret's journal |
| `file` | a file whose contents, without one trailing newline, are the value. Relative to the workspace root, `~` for the home folder. Unrelated to the [`file`](file.md) kind, which writes one |
| `env` | a variable of the daemon's environment |

And optionally `inject`, which serves the secret on the gateway and lets a machine use it as a credential:

| field | default | meaning |
|---|---|---|
| `hosts` | required | the host names the value is for, no scheme, port or path. The gateway forwards to the first |
| `header` | `Authorization` | the request header the value goes in |
| `value` | `Bearer {value}` | the header's value, with `{value}` standing for the secret |

```yaml
kind: secret
name: anthropic
spec:
  file: ~/.config/anthropic/key
  inject:
    hosts: [api.example.com]
    header: x-api-key
    value: "{value}"
```

A value is UTF-8 text and MUST NOT be empty. A trailing `\n` or `\r\n` is dropped once from a command's output and from a file. A change of `inject` is a new revision, like a new value.

## Stubs

(Unreleased) A secret whose spec has no source, or an empty `encrypted` (`""`), is a stub: a document committed before its value is set, with its `inject` and comments. `runy check` accepts it with no error and no warning. The daemon resolves no value and the secret is `Error` with the message `no value yet: runy secret set <name>` (with `-n <namespace>` outside the top level); its readers wait, as for any secret without a value. `runy secret set <name>` writes the `encrypted` value into the stub, keeping the rest of the document, and has the daemon read the files again: the secret resolves and its readers start, without a restart of the daemon. `runy secret ls` shows a stub's source as `none`, `runy secret get` says it has no value yet, and `runy secret rekey` skips it.

```yaml
# A stub: `runy secret set forge` writes its value here.
kind: secret
name: forge
spec:
  inject:
    hosts: [git.example.com]
    value: "token {value}"
```

## Naming

A secret's name and namespace are ASCII letters, digits, `.`, `_` and `-`. With `inject` they must also be DNS labels (lowercase letters, digits and `-`), since the gateway's host name is built from them. A name outside these rules is an `Error`. In an expression a hyphenated name needs brackets (`${ secret["github-token"] }`). The gateway's host name keeps the hyphen: `github-token.secret.localhost`.

## Status

```json
{
  "value": "runy-secret:_/anthropic:3f9a0c1e",
  "source": "file",
  "revision": "3f9a0c1e",
  "url": "http://anthropic.secret.localhost",
  "host": "anthropic.secret.localhost"
}
```

| field | meaning |
|---|---|
| `value` | the placeholder `runy-secret:<namespace>/<name>:<revision>`, never the value. `${ secret.<name> }` reads it |
| `source` | the spec key the value came from, or `hub` in a machine whose host handed it the value |
| `revision` | eight hex digits of a keyed HMAC of the value and, with `inject`, of its hosts, header and value format |
| `url` | the gateway's URL, published as soon as the spec has `inject`. In a machine, a secret with `source: hub` leaves the name to the host's gateway |
| `host` | (Unreleased) the gateway's host name, without a scheme, a port or a path, ending in the daemon's base domain. Published with `url`. `url` carries the port of this daemon's proxy when that is not 80, which need not be the port of a machine's own proxy, so a command written for a machine uses `http://${ secret.<name>.status.host }` |

There is no status (or only `url` and `host`) while the value is not resolved, and the readers of the value wait. `url` and `host` do not depend on the value, so a reader of `${ secret.<name>.status.url }` does not wait. The key used for revisions is kept in the state folder, so the same value renders the same placeholder after a restart or an upgrade.

## States and errors

The value is resolved when the resource starts, when its spec changes and on the `restart` signal. Until then every resource that reads the value stays `Pending`. A failed resolution forgets the value the secret had and is the secret's `Error`, with condition key `Secret`. Its readers keep waiting. `runy secret ls` shows the state as `resolved <revision>`, `resolving`, `pending`, `error: ...`, `idle`, `disabled` or `unknown`.

| message | cause |
|---|---|
| ``set at most one of `encrypted`, `command`, `file` and `env` `` | more than one source (Unreleased; before: ``set exactly one of ...``, also for none) |
| `no value yet: runy secret set <name>` | a [stub](#stubs) (Unreleased) |
| ``a secret's name and namespace are ASCII letters, digits, `.`, `_` and `-` `` | a name outside the naming rule |
| `` `x` is not a host name (no scheme, port or path) `` | an `inject.hosts` entry that is not a bare host |
| `` `x` is not a header name `` | an invalid `inject.header` |
| `` `value` must contain `{value}` `` | an `inject.value` without the token |
| `` `<script>` did not finish within 30s `` | a `command` that ran too long |
| `` the daemon's environment has no `X` `` | an `env` source naming a variable the daemon lacks |
| `the value from ... is empty`, `... is not UTF-8 text` | a value that is empty or not text |
| ``not a recipient: add `age1...` to the workspace's recipients and run `runy secret rekey` where the value can be read`` | the value was not encrypted to this machine's key |
| `this machine cannot decrypt the value (...), and ...` | in a machine: the host did not hand the value over |

A gateway name that a `domains` entry, the API or another secret already holds is an `Error` naming the holder.

## Signals

| signal | effect |
|---|---|
| `restart` | resolves the value again, which picks up a changed `file` or `command` output |

After a daemon upgrade the secret resolves its value again, and a process that ran through the upgrade keeps running.

## Open questions

- Unspecified: the maximum length of a value.
- Unspecified: the exact armored age format version accepted for `encrypted`.
