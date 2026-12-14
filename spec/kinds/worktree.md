# worktree

Scope: a git worktree of a branch, with create and remove hooks and a child workspace. It is removed with the resource's document. Its path and head are published.

Status: Released in 0.7.0 (hooks, `namespaces`, child workspace). Idle and suspended behaviour, and the default value, are (Unreleased).

Documentation: [worktree](https://runy.dev/kinds/worktree/).

## Spec

| field | type | default | meaning |
|---|---|---|---|
| `branch` | string | required | the branch to check out. Created from `base` if it does not exist |
| `repo` | string | the workspace root | the repository, relative to the workspace root |
| `path` | string | `<cache>/worktrees/<name>` | where to check it out |
| `base` | string | the repository's default branch | the starting point of a new branch |
| `hooks.create` | list of shell strings | `[]` | run once the worktree is added |
| `hooks.remove` | list of shell strings | `[]` | run before the worktree is removed |
| `namespaces` | list | `[]` | namespaces of the worktree's own workspace to enable |

The worktree is added with `git worktree add`. It is removed with `git worktree remove --force` when the resource is removed, that is when its document is gone (a file edit, `runy delete`, an unloaded source). `--force` discards uncommitted changes. The branch is kept.

A changed `repo`, `path` or `branch` is a different checkout: the kept worktree is removed first.

A checkout on a detached head is reused as it is instead of being an `Error`. (Unreleased)

## Stopping keeps the worktree

Only removing the resource's document removes the worktree. `runy stop worktree/preview`, disabling its namespace, stopping its parent, `runy daemon stop`, a daemon restart and an upgrade leave it in place. Its workspace stays registered but is suspended:

- its resources go idle (machines stopped and kept, processes stopped);
- a daemon restart starts it without running anything;
- the next start of the worktree resumes it with its namespaces, picks the checkout up again and does not run the create hooks;
- `runy ps` lists the workspace as `<name> (suspended)` and the idle worktree with the status `kept`.

If the document is removed while the resource is stopped, the daemon removes the worktree then, running the remove hooks from the spec it recorded, and removes what the suspended workspace's idle records describe, such as its stopped machines. (Unreleased)

## Status

```json
{ "path": "/home/me/.cache/runy/app/worktrees/preview", "branch": "feature/preview", "head": "3f9c1e2", "ready": true, "workspace": "preview-9a1c" }
```

`ready` is `true` once the create hooks have passed (at once when there are none). `workspace` is the name of the worktree's own workspace, and is absent when the worktree holds no workspace config. `${ worktree.<name> }` reads `path`.

## Hooks

Hooks are lists of shell strings. Each runs with `sh -c` in the worktree, one after the other, and its output goes to the resource's journal. These variables are set for every hook:

| variable | value |
|---|---|
| `RUNY_WORKTREE_PATH` | the worktree's absolute path |
| `RUNY_WORKTREE_BRANCH` | the branch |
| `RUNY_WORKTREE_NAME` | the resource's name |
| `RUNY_WORKSPACE` | the parent workspace root |

- Create hooks run only when the worktree was newly added. A path that already is a worktree of the branch is reused and its hooks are skipped. The `setup` signal runs them again.
- A failing create hook stops the sequence. The worktree stays, `ready` is `false` and the condition is `Error` with the hook's message. The `setup` signal tries again.
- Remove hooks run best effort when the resource is removed. A failure is logged and the removal goes on. Each hook is cut off after 60 seconds.

## The worktree as a workspace

A worktree that holds a workspace config is a workspace root of its own. The resource registers it as a child of the workspace that declares it, named `<folder>-<hash>` as the CLI names a workspace, so `runy` run inside the worktree finds the same workspace. The console shows it nested under the worktree's row.

`namespaces` lists the namespaces of that workspace to enable. On removal of the document the child's namespaces are disabled first, then the child is unregistered, then the remove hooks run and the worktree is deleted. The child's journals stay.

- List service namespaces only. A namespace of the worktree that declares the worktree itself would try to check the same branch out a second time.
- The child cannot read the parent's resources: `ns.<name>` and bare references resolve inside the child workspace.
- A port `domains` entry equal to one of the parent's clashes in the proxy, so the child's ports need other hosts.

(Unreleased) A worktree made by hand with `git worktree add` needs no resource to be used: the first command run in it registers it as a child of the checkout it was added from, see [resources.md](../resources.md#git-worktrees). Its namespaces are its own to enable, no hooks run for it, and `runy checkout rm` takes it off the daemon. A checkout that a `worktree` resource made goes with the resource.

(Unreleased) When the folder of the checkout that declares the resource is gone, the resource goes idle and the worktree stays.

## Signals

| signal | effect |
|---|---|
| `setup` | runs the create hooks again |

## Open questions

- Unspecified: what happens when `repo` is not a git repository.
- Unspecified: the order in which `namespaces` are enabled.
