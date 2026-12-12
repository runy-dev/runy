# The daemon

Scope: the lifecycle of the daemon, how a new build of the CLI upgrades a running daemon in place, the daemon's folders, and disk use. The command grammar is in [cli.md](cli.md#runy-daemon).

Status: Released in 0.7.0 for the lifecycle and the in-place upgrade. The folder layout (state apart from cache), `runy gc`, the base domain and the host label are (Unreleased).

Documentation: [The daemon](https://runy.dev/guides/daemon/).

runy is a client and a server. The `runy` CLI and the console talk gRPC to a daemon on `127.0.0.1:4122`. The daemon owns the workspaces, runs the resources, keeps the journals and serves the console and the proxy.

## Lifecycle

Any CLI call connects to the daemon and starts one in the background when none answers. It outlives the shell. When it starts it brings back every workspace it ran before with its enabled namespaces. A workspace whose folder is gone is forgotten. After a reboot the first `runy` command brings the stacks back.

```sh
runy daemon start      # start it explicitly (it daemonizes)
runy daemon stop       # stop it and everything it runs
runy daemon restart    # a full stop and start
```

`runy daemon start` takes `--addr` for the API, `--proxy-addr` for the proxy (or `RUNY_PROXY_ADDR` in the environment, which also reaches the daemon any CLI call starts), `--stdout`, `--stderr` and `--pidfile` for where a daemonized process writes, and `--daemonize false` to stay in the foreground (for a service manager). `--no-daemon` on any command runs it against a daemon in the same process, for debugging. `runy check`, `runy schema`, `runy ssh-config` and `runy self` run in the CLI alone and start no daemon.

A daemon stop leaves a vm machine stopped and kept, and a worktree in place.

## In-place upgrades

The CLI and the daemon carry a build version. A client whose build differs from the daemon's upgrades it in place, instead of restarting it:

1. The client asks the daemon to upgrade, with its own binary.
2. The daemon stops following files, asks every resource for its handover state and writes the record next to its pidfile. The state of a process is its pid and pipe descriptors, or how it exited. A port's is its value. A worktree's is `{ ready, hooks_pending, workspace }`. A vm's is `{ machine }`.
3. It keeps exactly those descriptors open across the exec and starts the new binary under the same pid. The processes stay its children with their pipes open.
4. The new daemon adopts them before its first reconcile and publishes their statuses again, so dependents do not restart. It then reconciles as usual: a resource that renders to the adopted spec keeps its pid and port. One whose render changed meanwhile gets the normal apply.

Calls made during the adoption wait for it. `runy ps` answers once it is done. A daemon too old to know the upgrade call, or whose exec fails, is terminated and started fresh. `runy daemon restart` is always a full restart. The mesh endpoint is not handed over, see [mesh.md](mesh.md#turning-the-mesh-off). A secret resolves its value again after an upgrade, and a process that ran through the upgrade keeps running.

## Folders

`runy info folder` prints the daemon's per-user folders: `state <path>`, `cache <path>` and `data <path>`.

| folder | default | holds |
|---|---|---|
| state | `~/.config/runy` (`$XDG_CONFIG_HOME/runy`) | what cannot be regenerated: `state.sqlite` (the workspace list, each workspace's applied documents, enabled namespaces, `runy start` and `runy stop` overrides, loaded sources, and the records of its resources), `secrets.key`, `secrets.revision`, `daemon.json` (the host label and the base domain), the mesh identity and peers and the UDP ports it bound last, and `ssh/config` |
| cache | `~/.cache/runy` (`$XDG_CACHE_HOME/runy`) | what can be regenerated: journals, `folder` resources with `cache: true`, template builds, worktrees, the guest runy binaries a vm downloads and the handover record. The daemon's own logs, when daemonized, go to `runy.out.log` and `runy.err.log` there |
| data | `~/.local/share/runy` (`$XDG_DATA_HOME/runy`) | the installed release channels, see [releases.md](releases.md) |

Setting `XDG_CACHE_HOME` without `XDG_CONFIG_HOME` is refused. A wiped cache loses none of the state.

## Disk use

The cache folder grows: a template's packs take several GB each, a vm's disk more, and smolvm keeps unpacked copies of the packs machines were created from. Workspaces that were deleted or moved leave their cache folders behind. runy prunes a template's builds after each build and nothing else by itself.

```sh
runy gc            # what is reclaimable, with sizes and reasons
runy gc --apply    # remove it
```

The report lists template builds no instance uses any more, machines with runy's labels that no resource holds, the cache folders of workspaces the daemon does not know, guest binaries of other versions, and the vm driver's cache of unpacked packs. See [cli.md](cli.md#runy-gc).

## Open questions

- Unspecified: the on-disk schema of `state.sqlite`. Only the information it holds is specified.
- Unspecified: behaviour when two daemons run for one user on different `--addr` values.
