# Expressions

Scope: the `${ ... }` language that any string in a resource's `spec` or `needs` may contain: what an expression can reference, how a bare reference reads a kind's default value, how references are checked, when a resource waits, and which errors arise.

Status: Released in 0.7.0, except where marked (Unreleased). Default values, `child` and `parent`, and the top-level reference `ns._` are (Unreleased).

Documentation: [Expressions](https://runy.dev/concepts/expressions/). See also [resources.md](resources.md).

## Evaluation

Any string scalar in `spec`, or in an entry of `needs`, may contain `${ expression }`. The expression is JavaScript, evaluated by an embedded engine with no access to time, randomness, files or the network, because results are memoized.

- A string that is exactly one expression takes the expression's value with its type: `"${ port.web }"` renders to the number `3010`.
- Otherwise each expression is stringified into the string: `"http://localhost:${ port.web }/api"`.

## Scope

| name | value |
|---|---|
| `self` | `{ kind, name, namespace, spec }` of the resource being rendered. `spec` is raw, unrendered. `namespace` is `_` at the top level |
| `<kind>.<name>` | `{ kind, name, spec, status }` of another resource in the same namespace (the top level for a top-level document). `status` is `null` until the kind publishes it |
| `ns.<namespace>.<kind>.<name>` | the same for a resource of another namespace. `ns._.port.ssh` reads a top-level resource |
| `child.<kind>.<name>` | in a document with `children`, the child it declares: `{ kind, name, spec, status }` |
| `parent` | in a child, the resource that declares it: `{ kind, name, spec, status }` |
| `workspace` | `{ name, cwd }` |
| `env` | the daemon's environment variables, snapshotted at daemon start and on `workspace restart` |

A name that is not a JavaScript identifier needs brackets: `process["wasm-build"].status.exit_code`, `ns["my-ns"].process["x"]`. Without brackets `process.wasm-build` is a subtraction. `runy check` warns about `<kind>.<a>-<b>` where `<a>-<b>` is a resource and `<a>` is not.

## Default values

A reference that stops at the resource name reads the kind's default value. `${ port.web }` is `${ port.web.status.value }`. The other fields stay one segment away (`port.web.status.url`, `port.web.spec.preferred`).

| kind | `${ <kind>.<name> }` reads |
|---|---|
| `port` | `status.value`, the port number |
| `folder` | `status.path` |
| `file` | `status.path`, so `needs: ["${ file.config }"]` waits until the file is written |
| `worktree` | `status.path` |
| `watcher` | `status.revision` |
| `vm.instance` | `status.ready`, so `needs: ["${ vm.instance.box }"]` waits for the create hooks |
| `vm.template` | `status.build`, so `needs` waits for a first build |
| `box` | `status.ready`, the link |
| `task` | `status.ref`, `runy-task:<namespace>/<name>`, what a vm's `tasks` entry names |
| `secret` | `status.value`, the secret's placeholder, see [secrets.md](secrets.md); `status.url` is the gateway's URL |
| `agent.instance` | `status.state` (Unreleased) |
| `agent.template`, `pipeline` | no default (Unreleased) |
| `process` | no default: the whole `{ kind, name, spec, status }` object |

The rewrite is static, before evaluation, so a bare reference waits for the status like an explicit `status` read. `waiting_on` and error messages show the reference as it was written.

## Children and the parent

(Unreleased) A document that declares `children` reads them as `child.<kind>.<name>`, with the child's own name. `child.port.ssh` is the resource `port/<parent>.ssh`. A name that needs brackets is written `child.port["my-name"]`. In a child, `parent` is the resource that declares it.

Both roots are rewritten before references are read: `child.port.ssh` becomes `port["sandbox.ssh"]` and `parent` becomes `vm.instance["sandbox"]`. Everything else then applies as usual: a bare `${ child.port.ssh }` reads the port's `status.value`, a bare `${ parent }` reads the parent kind's default, references are schema-checked, `needs` accepts them, and a reference cycle through a parent and its child is the usual cycle `Error`.

A `child.<kind>.<name>` the document does not declare, and `parent` in a document that is not a child, are an `Error` that says so.

## A pipeline's `vm`

(Unreleased) The `vm` block of a [pipeline](kinds/pipeline.md#its-vm-settings) is not rendered with the pipeline. It is rendered for each vm that takes it, as part of that vm's spec:

| name | in a pipeline's `vm` |
|---|---|
| `<kind>.<name>`, `ns.<namespace>.<kind>.<name>` | read in the pipeline's namespace, whatever namespace the vm is in: `${ secret.forge }` in a pipeline of namespace `integrator` is `integrator/secret/forge`, and a top-level secret is `${ ns._.secret.forge }` |
| `self` | the vm: `{ kind, name, namespace, spec }`, `spec` being the vm's own document |
| `child.<kind>.<name>` | a child of the vm, cloned from its template (`child.port.ssh`) |
| `workspace` | the vm's checkout, which is the pipeline's |
| `env` | the daemon's environment, as anywhere |

A template follows another rule: its expressions are read in the namespace of the instance that uses it, so a template that reads other resources may be used only by instances of its own namespace. A pipeline is one role written in one place, often in a namespace of its own that is switched on and off as a whole.

## A pipeline's `group`

(Unreleased) The `group` of a routing [pipeline](kinds/pipeline.md#groups) may be `{ by: <expression> }`. The expression is JavaScript like any other, but it is written without `${ }`, which would render it once when the document is read: it is evaluated for each item of the pipeline's feed, and a `${` in it is an error.

- The scope is `item` alone: for a ticket `{ key, parent, labels, column, kind, priority, links }`, for an item of a task feed `{ id, title, url }`. It reads no resource, and it has no access to time, randomness, files or the network.
- Its value is the item's group: a string of 1 to 128 characters, a number being turned into its string, or `null` for an item that is not routed. Any other value, an exception, or an evaluation over 10 milliseconds leaves the item unrouted with a diagnostic of the pipeline that names it.
- It is evaluated again when the item changes.
- `runy check` evaluates it against sample items and refuses one that does not parse or throws a `ReferenceError`. Another exception is a warning, as is reading a field the item does not have.

## References

A reference is a static member chain rooted at a kind name or `ns`: `port.web.status.value`, `folder.cache.status.path`. References are extracted from the source before evaluation. This makes dependency tracking fine-grained: a resource is rendered again when exactly the statuses it reads change. Computed access such as `port[name]` is not supported.

Every reference is checked against the kinds' schemas before anything renders, whether the target's status is published or not. After the resource name comes `kind`, `name`, `spec` or `status`, then the fields that kind declares. A misspelled field is an `Error` condition naming the reference and the known fields:

```
port.web.status.vlaue: unknown field `vlaue` (fields: url, urls, value)
```

- Segments below a scalar (`.toString()`, `.length`) are not checked.
- The keys of a map such as `env` are not checked.
- A key that takes one of several forms (a vm's `ssh: true` or `{ user, keys }`, a process's `restart`, whose keys depend on its `kind`) is checked against the forms that have keys.
- `runy check` runs these checks without a daemon, see [cli.md](cli.md#runy-check).

## Waiting

A read of a `status` that is `null` makes the resource `Pending` with that reference in `waiting_on`. The reader is applied once the status is published and rendered again whenever it changes. A status field that does not exist yet (a process's `exit_code` while it runs) is `undefined`.

Reading a resource of a namespace that is not enabled waits the same way, and `waiting_on` says so:

```
notes/port/web.status (namespace `notes` is not enabled)
```

## `needs`

`needs` is a list of expressions next to `kind`, `name` and `spec`. The resource stays `Pending` until each evaluates to a truthy value. The entries that do not are listed in `waiting_on`.

```yaml
needs:
  - ${ process.build.status.exit_code === 0 }
  - ${ process.api.status.health.web.ok }
```

Because a missing field is `undefined`, the first entry waits for the build to exit, and the second for the check to pass. A `needs` that turns false later makes the resource `Pending` again, and it keeps running on its last spec.

A build with `restart: never` or `on: failure` stays `stopped` with `exit_code: 0` after it finishes, so dependents start and are not held back by a restart loop.

## Errors

A resource is `Error` when its rendering hits one of:

- a reference to an unknown resource;
- a misspelled field in a reference;
- an evaluation error;
- a reference cycle (`a` reads `b` reads `a`), reported with the path;
- a `child.<kind>.<name>` the document does not declare, or `parent` in a document that is not a child. (Unreleased)

## Open questions

- Unspecified: the version of JavaScript the engine implements, and which built-in objects other than the scope names are available.
- Unspecified: how an exception thrown by an expression is worded in the `Error` message.
- Unspecified: whether `workspace.cwd` is an absolute path.
