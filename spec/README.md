# Specs

The specs describe runy as observed by its users: commands, resource files, names, states, errors and guarantees. Each file starts with its scope and a Status line.

## Index

| spec | scope |
|---|---|
| [resources.md](resources.md) | documents, kinds, names, namespaces, sources, workspaces, conditions, the reconcile cycle, enabling, idle resources, applied documents, signals |
| [expressions.md](expressions.md) | the `${ ... }` language in specs and `needs`: scope, default values, references, waiting, errors |
| [kinds/process.md](kinds/process.md) | a command kept running, with restart policy, watch and health checks |
| [kinds/port.md](kinds/port.md) | an allocated TCP port, optionally served under domains |
| [kinds/folder.md](kinds/folder.md) | a directory that exists |
| [kinds/file.md](kinds/file.md) | one file written from rendered content |
| [kinds/worktree.md](kinds/worktree.md) | a git worktree with hooks and a child workspace |
| [kinds/vm-instance.md](kinds/vm-instance.md) | a virtual machine kept running by a driver |
| [kinds/vm-template.md](kinds/vm-template.md) | a vm spec built into a pack, the source of instances |
| [kinds/pipeline.md](kinds/pipeline.md) | the vms of a role, such as those made for tickets: gives them their settings, tells their agent the items of its feed (the board or a task), puts idle ones to sleep, wakes them within a limit, and with `group` routes tickets and items to a vm per group that it makes and retires |
| [kinds/vm-pool.md](kinds/vm-pool.md) | where the vms of a pipeline come from: template, size and limits, so that one pipeline can use the machines of several providers |
| [kinds/box.md](kinds/box.md) | a machine reached over ssh |
| [kinds/watcher.md](kinds/watcher.md) | a watched file set with a revision |
| [kinds/secret.md](kinds/secret.md) | one value, published as a placeholder |
| [kinds/task.md](kinds/task.md) | a fixed program run on request |
| [kinds/agent-template.md](kinds/agent-template.md) | what a group of coding agents has in common |
| [kinds/agent-instance.md](kinds/agent-instance.md) | one conversation with a coding agent |
| [workspaces.md](workspaces.md) | a workspace's shared id, its document and the board of tickets |
| [names.md](names.md) | routed names, the proxy, reserved labels, ssh names |
| [mesh.md](mesh.md) | pairing daemons, what crosses the mesh, addressing peers |
| [machines.md](machines.md) | machines: a hub's link to a daemon inside a vm or on an ssh box |
| [secrets.md](secrets.md) | the secret model, the gateway, secrets in machines, recipients |
| [journals.md](journals.md) | journals, retention and the query language |
| [daemon.md](daemon.md) | the daemon's lifecycle, in-place upgrade, folders, disk use |
| [cli.md](cli.md) | the command grammar |
| [releases.md](releases.md) | channels, versions, signatures, install and self upgrade |

The web console is described in the [documentation](https://runy.dev/guides/console/) and has no spec yet.

## Status markers

Every spec has a Status line. It is one of:

| marker | meaning |
|---|---|
| `Released in <version>` | the behaviour is in that stable release, and in every later one unless the text says otherwise. The newest stable release when these specs were written is 0.7.0 |
| `Unreleased (nightly)` | the behaviour is in the nightly channel and in no stable release yet. It can change before it is released |
| `Proposed` | the behaviour is described in a proposal and is not built |

A spec whose statements differ in status says so in its Status line and marks each differing statement inline with `(Unreleased)` or `(Proposed)`. A statement with no inline marker has the file's status. The source for which behaviour is released is runy's [changelog](https://runy.dev/changelog/).

## Normative words

MUST, MUST NOT, SHOULD and MAY have their usual meaning in specifications. They are used sparingly, and only where the documentation states a guarantee. Plain present tense ("the daemon writes the file") also states required behaviour: it is what runy does.

## Open questions

Where the public documentation does not settle a point, the spec says so under an "Open questions" heading, as "Unspecified: ...". A reader MUST NOT infer behaviour from an Unspecified entry. A pull request that settles one is welcome, see [CONTRIBUTING.md](../CONTRIBUTING.md).

## Examples

- Examples are YAML, shell or output, in code blocks. They illustrate and do not add rules.
- Names are neutral: `web`, `api`, `sandbox`, `laptop`, `desk`, `example.com`.
- Placeholders are in angle brackets: `<namespace>`, `<name>`. A list shown as `<NAMES>...` takes one or more.
- Shell examples start no line with a prompt. Output follows the command in its own block.
- `...` inside a block stands for omitted content.

## Links

Each spec links to the matching page on runy.dev where one exists, and to other specs by relative path. A runy.dev page and a spec cover the same behaviour in different forms: the page teaches, the spec states.
