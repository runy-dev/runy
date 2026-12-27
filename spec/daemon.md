# The daemon

Scope: the lifecycle of the daemon, how a new build of the CLI upgrades a running daemon in place, the daemon's folders, disk use, and the notifications it sends to phones and browsers. The command grammar is in [cli.md](cli.md#runy-daemon).

Status: Released in 0.7.0 for the lifecycle and the in-place upgrade. The folder layout (state apart from cache), `runy gc`, the base domain, the host label and notifications are (Unreleased).

Documentation: [The daemon](https://runy.dev/guides/daemon/).

runy is a client and a server. The `runy` CLI and the console talk gRPC to a daemon on `127.0.0.1:4122`. The daemon owns the workspaces, runs the resources, keeps the journals and serves the console and the proxy.

## Lifecycle

Any CLI call connects to the daemon and starts one in the background when none answers. It outlives the shell. When it starts it brings back every checkout it ran before with its enabled namespaces. (Unreleased) A checkout whose folder is gone stays known and runs nothing until the folder is back, see [resources.md](resources.md#a-checkout-whose-folder-is-gone). 0.7.0 forgets it. After a reboot the first `runy` command brings the stacks back.

```sh
runy daemon start      # start it explicitly (it daemonizes)
runy daemon stop       # stop it and everything it runs
runy daemon restart    # a full stop and start
```

`runy daemon start` takes `--addr` for the API, `--proxy-addr` for the proxy (or `RUNY_PROXY_ADDR` in the environment, which also reaches the daemon any CLI call starts), `--stdout`, `--stderr` and `--pidfile` for where a daemonized process writes, and `--daemonize false` to stay in the foreground (for a service manager). `--no-daemon` on any command runs it against a daemon in the same process, for debugging. `runy check`, `runy schema`, `runy ssh-config`, `runy self` and `runy app` run in the CLI alone and start no daemon.

A daemon stop leaves a vm machine stopped and kept, and a worktree in place.

## In-place upgrades

The CLI and the daemon carry a build version. A client whose build differs from the daemon's upgrades it in place, instead of restarting it:

1. The client asks the daemon to upgrade, with its own binary.
2. The daemon stops following files, asks every resource for its handover state and writes the record next to its pidfile. The state of a process is its pid and pipe descriptors, or how it exited. A port's is its value. A worktree's is `{ ready, hooks_pending, workspace }`. A vm's is `{ machine }`.
3. It keeps exactly those descriptors open across the exec and starts the new binary under the same pid. The processes stay its children with their pipes open.
4. The new daemon adopts them before its first reconcile and publishes their statuses again, so dependents do not restart. It then reconciles as usual: a resource that renders to the adopted spec keeps its pid and port. One whose render changed meanwhile gets the normal apply.

Calls made during the adoption wait for it. `runy ps` answers once it is done. A daemon too old to know the upgrade call, or whose exec fails, is terminated and started fresh. `runy daemon restart` is always a full restart. The mesh endpoint is not handed over, see [mesh.md](mesh.md#turning-the-mesh-off). A secret resolves its value again after an upgrade, and a process that ran through the upgrade keeps running.

(Unreleased) One daemon runs at a time, whatever happens during an upgrade:

- A client never starts a second daemon, or stops the one there is, because it is slow to answer. While the daemon's process runs, the client waits, and after 3 seconds says on stderr what it waits for. After 90 seconds it fails with an error that names the pid, the log and the command that replaces the daemon, `runy daemon restart --kill`.
- When the daemon's process ended during the upgrade, the client starts a new one. Processes the ended daemon held keep running without a daemon.
- Clients that run at the same moment start or upgrade the daemon one at a time.
- A daemon listens on its API port before it touches its pid file, its logs or its state. An upgraded daemon tries for up to 10 seconds, since the system may free the port a moment late. A port that stays taken ends the daemon with an error that says whether another runy daemon or another program holds it.

## Folders

`runy info folder` prints the daemon's per-user folders: `state <path>`, `cache <path>` and `data <path>`.

| folder | default | holds |
|---|---|---|
| state | `~/.config/runy` (`$XDG_CONFIG_HOME/runy`) | what cannot be regenerated: `state.sqlite` (the workspace list, each workspace's applied documents, enabled namespaces, `runy start` and `runy stop` overrides, loaded sources, and the records of its resources), `secrets.key`, `secrets.revision`, `daemon.json` (the host label and the base domain), the mesh identity and peers and the UDP ports it bound last, and `ssh/config`. (Unreleased) `push.json` holds the key and the subscriptions of [notifications](#notifications), readable by its owner alone. (Unreleased) `docs.sqlite` holds the workspace documents (boards, tickets, artifacts, file records), and on a file host `files.sqlite` holds the clock of each file no ticket refers to, see [workspaces.md](workspaces.md#deleting-files) |
| cache | `~/.cache/runy` (`$XDG_CACHE_HOME/runy`) | what can be regenerated: journals, `folder` resources with `cache: true`, template builds, worktrees, the guest runy binaries a vm downloads and the handover record. (Unreleased) Also the coding agents' adapter and the copies of workspace files this computer fetched or sent to another file host. The daemon's own logs, when daemonized, go to `runy.out.log` and `runy.err.log` there |
| data | `~/.local/share/runy` (`$XDG_DATA_HOME/runy`) | the installed release channels, see [releases.md](releases.md). (Unreleased) On a file host, the workspaces' files, see [workspaces.md](workspaces.md#files) |

Setting `XDG_CACHE_HOME` without `XDG_CONFIG_HOME` is refused. A wiped cache loses none of the state.

## Disk use

The cache folder grows: a template's packs take several GB each, a vm's disk more, and smolvm keeps unpacked copies of the packs machines were created from. Workspaces that were deleted or moved leave their cache folders behind. runy prunes a template's builds after each build and nothing else by itself.

```sh
runy gc            # what is reclaimable, with sizes and reasons
runy gc --apply    # remove it
```

The report lists template builds no instance uses any more, machines with runy's labels that no resource holds, the cache folders of workspaces the daemon does not know, guest binaries of other versions, the vm driver's cache of unpacked packs and (Unreleased) workspace files: stored files due for deletion and cached copies no live record needs. See [cli.md](cli.md#runy-gc).

## Notifications

(Unreleased) The daemon tells a phone or a browser what needs a person, also while no page of the console is open. It sends the message itself, as Web Push, through the push service of the browser. The message is encrypted for that browser, and the push service cannot read it. An account or a server of runy is not involved.

What is sent is what `runy attention` lists, each once, when it begins:

| what | title | text | a tap opens |
|---|---|---|---|
| an agent's question | `ACME-12 asks` | the ticket's title and the question | the ticket |
| an artifact that waits for a review | `ACME-12 is ready for review` | the ticket's title, the artifact, its version and note | the artifact |
| a vm or an agent that failed a minute ago or more | `ACME-12 stopped`, or `box-1 stopped` without a ticket | the ticket's title and what failed | the ticket, or the Factory page |

- Questions and reviews are those of every board the daemon has. Failures are those on its own computer: a paired computer's are not sent.
- What needs a person already when a device is added is not sent to it.
- A new version of an artifact takes the place of the older one's notification. A long text is cut.
- What could not be sent is tried again every minute for as long as it needs a person. The push service keeps a message for a device that is off for 12 hours.
- A restart or an upgrade of the daemon sends nothing twice, and the devices stay.
- A notification whose need is over goes away when the console is next opened on that device.
- A tap goes to the page in a console that is open, without loading it anew, and opens one otherwise.

A device is added and taken off on the device itself, under Notifications… in the menu of the console's top bar. The menu has the entry on pages of the daemon that serves the console, and that daemon sends. A device whose browser gave the subscription up is forgotten when the next message to it is refused. The Mac app has no such entry.

The console can be put on a Home Screen as an app. There it offers notifications once, under the top bar, until they are turned on or declined. On an iPhone or iPad the browser allows notifications only to such an app, from iOS 16.4 on, and the dialog says so in a browser tab. Every browser asks for an https address, or an address of the computer itself such as `http://localhost`.

A daemon in a vm whose host keeps the workspace documents sends nothing and refuses a subscription: its host sends.

## Open questions

- Unspecified: the on-disk schema of `state.sqlite`. Only the information it holds is specified.
- Unspecified: behaviour when two daemons run for one user on different `--addr` values.
