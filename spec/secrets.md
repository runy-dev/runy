# Secrets and the gateway

Scope: how runy keeps a value such as a token out of specs, statuses and logs: the placeholder, where the value goes, encryption and recipients, the ways a process or a machine can use a value, the gateway, and secrets in machines. The `secret` resource's keys are in [kinds/secret.md](kinds/secret.md).

Status: Unreleased (nightly).

Documentation: [Secrets](https://runy.dev/concepts/secrets/), [The secrets gateway](https://runy.dev/guides/secrets-gateway/), [Secrets for a team](https://runy.dev/guides/secrets-team/), [Secrets in machines](https://runy.dev/guides/secrets/).

## The placeholder

A `secret` resource holds one value. Its document carries the value encrypted, or names where to read it from (a command, a file, an environment variable). The daemon resolves the value into its memory and publishes a placeholder in its place:

```
runy-secret:_/github:3f9a0c1e
```

The placeholder is `runy-secret:<namespace>/<name>:<revision>`. The revision is eight hex digits that change when the value changes, so a resource that reads the secret renders a new spec and takes the change (a process restarts with the new value). It is not a hash of the value that anyone could test guesses against.

A resource reads a secret like any other resource (`${ secret.github }`), and the kinds that consume one swap the placeholder for the value at the last step.

## Where the value goes

The value lives in the daemon's memory while its secret runs. It is removed when the secret stops, goes idle or fails to resolve again, and when the daemon shuts down. It is never written to a record, a status or a file of runy's own, and no call of the daemon's API returns it. The one file it is written to is the one a `file` resource declares.

| where | what you see |
|---|---|
| `runy get`, the rendered spec, the status | the placeholder |
| the console | `•••` and the secret's id |
| mesh peers | the placeholder. A peer cannot ask for a value |
| journals | exact occurrences of a live value of 8 bytes or more are replaced with `•••` |
| a process's environment | the value itself, swapped in when the child starts |
| a `file` resource's file | the value itself, swapped in when the file is written |

Masking in journals catches accidents, such as a process that prints its environment. A value the program has transformed is not caught.

The placeholder is swapped for the value in three places: a process's `env` when the child is spawned, the `env` of its `exec` health checks on every attempt, and a `file` resource's `content` when the file is written. A placeholder anywhere else, such as a `cmd` argument or a vm's `env`, stays a placeholder.

## Encryption and recipients

An `encrypted` secret is an age file kept in the workspace's resource files, so it can be committed. Each machine has its own key, created the first time it is needed and kept in the state folder. The workspace config lists the public keys the values are encrypted to, the recipients. Any machine whose key is a recipient can decrypt the value.

The CLI does the encrypting and decrypting in its own process with this machine's key. The daemon is only asked where a secret's document lives and how the secret is doing, so neither a browser nor a mesh peer can ask any daemon for a value.

### Recipients

Recipients are listed in the workspace config:

```json
{
  "sources": [".runy"],
  "recipients": {
    "alice": "age1...",
    "ci": "age1..."
  }
}
```

The names are labels. A recipient that is not an age public key makes the config invalid.

### The key

`runy secret key` prints this machine's public key (`age1...`) and creates the key when it is missing. The private key is `secrets.key` in the state folder, readable by the user only, created once and never replaced. A runy daemon inside a machine created from a pack has no key. `secrets.key` is the only copy of the private key: without it the machine can no longer decrypt values encrypted to it. `secrets.revision` next to it is a random key for the placeholders' revisions. It decrypts nothing. Losing it restarts the processes that read a secret once.

### Setting, reading and rekeying

- `runy secret set <name>` reads the value from stdin, drops one trailing newline and encrypts it to every recipient (none is an error). It replaces only the `encrypted:` block of the secret's document, in the file the daemon read it from. A secret the daemon does not know yet is written as `<source>/<name>.secret.yaml` in the one source whose default namespace is the secret's. When several sources hold that namespace, `set` fails with `several sources hold that namespace: pass --source <folder>`. When none does it fails with `no source of the workspace has <the namespace> as its namespace: pass --source <folder>`. A secret that reads `command`, `file` or `env` is refused, and so is an applied one. (Unreleased) A [stub](kinds/secret.md#stubs), a document with no source or an empty `encrypted`, gets its `encrypted` value written in place, with its `inject` and comments kept.
- `runy secret get <name>` decrypts an `encrypted` secret and prints the value.
- `runy secret rekey` re-encrypts every `encrypted` secret in the workspace's sources to the current recipients. It reads them all first. When this key cannot read one, it lists them and writes nothing.
- `set` and `rekey` make the daemon read the resource files again, and warn when this machine's key is not a recipient.
- Removing a recipient and running `rekey` does not revoke what the person already read. The values SHOULD be rotated at their provider.
- A secret this machine cannot read is in `Error`: ``not a recipient: add `age1...` to the workspace's recipients and run `runy secret rekey` where the value can be read``.

## Ways to use a secret

A process on the host gets the value in its environment, or reads it from a config file a `file` resource writes. A client that should not hold the value uses the gateway. A virtual machine gets nothing unless its spec lists the secret under `secrets`, with one or more of three ways to use it.

| way | the consumer holds the value | protects against | does not protect against |
|---|---|---|---|
| host process `env` | yes, the process | the value in specs, statuses, logs and the console | the process doing what it likes with it |
| a `file` resource | yes, whoever can read the file | the value in specs, statuses, logs, the console and the state database | anyone who can read the file (mode `0600` by default), and copies of it such as backups |
| gateway on the host | no, the daemon attaches it to requests | a client reading the value | any local process sending requests through it |
| `credential` in a vm | no, the guest holds a stand-in that the driver replaces on HTTPS requests | the guest reading the value | the guest sending requests to the secret's hosts |
| `proxy` in a vm | no, the host's gateway attaches it | the guest reading the value | any process in the vm sending requests through the gateway |
| `resource` in a vm | yes, the runy daemon inside and the resources that read it | a machine that is not granted the value reading it | root in the vm, which can read it |

The flags combine in one entry.

## The gateway

A secret with `inject` is served by the daemon's proxy. A client calls the gateway without a credential, and the daemon forwards the request over HTTPS to the secret's host with the header set. The client never holds the value.

### The URL

The name is `<name>.<namespace>.secret.localhost`, or `<name>.secret.localhost` for a top-level secret. The secret's `status.url` is `http://anthropic.secret.localhost` for a secret named `anthropic`, with `:<proxy port>` when the proxy does not listen on port 80. The URL is published as soon as the secret has `inject`, before it has a value. A resource that reads `${ secret.<name>.status.url }` does not wait for the value. (Unreleased) `status.host` is the name alone, without a scheme or a port, published with `url`; in a machine the gateway is served by the machine's own proxy, whose port need not be the hub's, so a command written for a machine uses `http://${ secret.<name>.status.host }`.

### Rules

- The request goes to the first of `inject.hosts`, port 443, whatever host, absolute-form target or `x-forwarded-host` the client names. The certificate is checked for that name against the public roots built into runy.
- HTTP/2 is used when the host offers it, else HTTP/1.1. Request and response bodies stream.
- Every copy of the configured header that the client sent is removed, whatever its case, and the header is set to the secret's value. The value is read for each request, so a rotated value is used by the next request.
- No `X-Forwarded-*` or `Forwarded` header is sent.
- Redirects are returned to the client, never followed.
- A response header that contains the value is dropped.
- A request from a browser, one with an `Origin` or a `Sec-Fetch-*` header, is refused.
- The gateway's names are not announced to mesh peers, and `CONNECT` does not reach them. Only clients on this computer (loopback) are served.
- A WebSocket upgrade works: the upgrade request goes over an HTTP/1.1 connection with the header set, and once the host answers `101` both connections are copied into each other.
- Each request is written to the secret's journal with its method, its path without the query, the status, the upstream and the caller (`local <address>`, or `machine <name>` for a request carried over a machine's link). A header, the query and the value are never written.

### Answers

Besides the host's own responses the gateway answers:

| status | when |
|---|---|
| `403` | the request is from a browser, or, from a machine, the vm does not grant the secret with `proxy: true` |
| `503` | the secret has no value yet: it is resolving, or its source failed. The body names the secret. From a machine also: its host cannot be reached |
| `502` | the host cannot be reached. The body has the error |
| `500` | the value cannot be sent in a header |
| `400` | a bad request target |
| `404` | in a machine, a name that is not a gateway name or that no secret holds |

No answer contains the value.

### What it does not protect

Any process on this computer can send requests through a gateway name. The gateway keeps the value from being read, not the credential from being used. Bodies are not inspected: a host that echoes the credential in a response body hands it to the client. Journals mask exact occurrences of a value, which does not cover a transformed one.

## Secrets in machines

A secret lives on the host. A vm gets nothing of it unless the vm (or its template) lists it under `secrets`, and each entry says how the machine may use it. The list is on the host, where nothing in the machine can change it.

| | `credential` | `proxy` | `resource` |
|---|---|---|---|
| the vm holds the value | no, a stand-in | no | yes |
| the client needs | a variable and HTTPS to the secret's hosts | a base URL setting | nothing special |
| needs `inject` on the secret | yes | yes | no |
| needs `daemon: true` | no | yes | yes |
| WebSockets and bodies over 8 MiB | no | yes | the program holds the value |
| a change | recreates or restarts the machine | in place | in place |

(Unreleased) A service the host runs on a `port`, rather than a secret, is granted to a machine with `reach`, which the host checks per request in the same way, by the machine the link belongs to: see [vm-instance.md](kinds/vm-instance.md#reach). It forwards to the port on the host's loopback, where the gateway forwards only to public HTTPS hosts.

### credential: the driver substitutes it

The guest gets a stand-in in a variable, and the driver replaces it with the value on HTTPS requests to the secret's `inject.hosts`. The value never enters the vm.

- With the default header, `Authorization: Bearer {value}`, the guest writes the header itself. With another `header` or `value`, the driver sets that header to the formatted value.
- The value is handed to the driver's start command in its environment at every start and is in no argument, file, status or journal line. A start whose secret has no value fails, naming the variable and the secret.
- The driver's limits (smolvm): HTTP/1.1 toward the guest, no WebSockets on a bound host, bodies up to 8 MiB and port 443 only. A credential also turns the machine's network on. With an egress allow list, the secret's `inject.hosts` are added to it.
- The binding (the variable, the secret, its hosts and its header) is part of the machine: a changed binding recreates it (an `Error` with `persistent: true`). A rotated value or a changed value format stops the machine and starts it with the new value.

### proxy: the host's gateway

A process in the vm calls the secret's gateway at the same URL as on the host, on the machine's own proxy. The daemon inside carries the request over its link to the host, which forwards it to the secret's host with the header set. The vm sends only the secret's name and the path, never a host. Everything in [Rules](#rules) applies. Any process in the vm can spend the credential while the entry is there.

- When the host refuses (no entry with `proxy: true`), the guest answers `403` with one fixed message that does not say which check failed. (Unreleased) When the entry is there but the host's gateway does not serve the secret now (it does not run with `inject`, or is stopped), the guest answers `503` with the host's reason; a host of an older version answers that case with the `403` too, and a machine of an older version answers the newer host's reason with `502`. A host the guest cannot reach within 15 seconds is `502`. (Unreleased) A machine that is not linked, because its host is away or has not linked it yet, answers `503` and says that the host cannot be reached; before, it answered `404`.
- The machine's daemon serves a gateway name itself only for a secret it resolved by itself, from its own key, `command`, `file` or `env`. A secret whose value came from the host (`source: hub`) leaves its name to the host, so its requests go out from the host with the host's value, and only with `proxy: true` on the entry. `resource: true` alone gives the value to the resources inside and the gateway answers `403`.

### resource: the value, for the resources inside

Resources in the machine's own workspaces can read the secret with `${ secret.<name> }` from a `secret` document of their own, which MUST have the same namespace and name as on the host. When that document's `encrypted` value does not decrypt in the guest, because the guest has no key or its key is not a recipient, the daemon inside asks the host for the value. Only an `encrypted` source asks the host: `command`, `file` and `env` resolve in the guest as anywhere.

- The secret then shows `source: hub` inside, and its value is kept in that daemon's memory only.
- The host answers only when the vm's current spec has an entry with `resource: true` for that secret and the secret has a value there. Without such an entry (or for a name that is no secret's) it refuses with one message that does not say which check failed.
- (Unreleased) That refusal is final. The secret inside is in error with a message that names it and the fix, such as `the host does not grant secret _/db to this machine: add it with resource: true to the secrets of this machine's vm on the host, which makes this machine ask again (...)`, and what reads it waits on it. The daemon inside asks again only when the host says over the link that the vm's grants changed, on a new link, after an upgrade of either daemon and on `restart` of the secret, so adding the entry on the host hands the value to the running machine without restarting it. See [machines.md](machines.md).
- A secret the host grants but has no value of now, an unreachable host, a refusal of a host of an older version and a machine whose link is not up yet are asked again with a pause that grows from 1 second to 60, and on `restart`.
- The value is in the vm: any root process there can read it.
- A program that reads its keys from a config file gets one from a `file` resource in the machine's own workspace. The file stays `Pending` until the secrets arrive.

### Templates and boxes

A template may list `secrets`. Its instances inherit the entries and may add their own. An instance's entry for a secret replaces the template's entry for the same secret. The template's builder machine gets no secret, so a build has no secrets, and a change of `secrets` never makes a build stale. (Unreleased) The builder does get the entries whose value never enters it: `credential`, whose changed binding makes the next build a clean one, and with `daemon: true` `proxy`, see [vm-template.md](kinds/vm-template.md#builds-that-use-the-gateway). A box has no `secrets` key, so the requests of the daemon on an ssh machine over the link are always refused.

## Open questions

- Unspecified: the exact wording of the fixed refusal message.
- Unspecified: key rotation for the machine key itself, beyond "created once and never replaced".
- Unspecified: which age versions or plugins are supported.
