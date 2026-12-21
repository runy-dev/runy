# box

Scope: a machine reached over ssh. The hub links to the runy daemon on that box and uploads the runy binary when it differs.

Status: Unreleased (nightly). The kind was called `agent` before. There is no alias: `kind: agent` is an unknown kind, and ids are `box/<name>`.

Documentation: [box](https://runy.dev/kinds/box/). Concepts: [machines.md](../machines.md).

## Spec

`host` is required. Unknown keys are rejected.

| field | type | default | meaning |
|---|---|---|---|
| `host` | string | required | the ssh destination, anything `ssh` accepts |
| `name` | string | the resource's name | the machine's name, as `-m` takes it |
| `ssh_args` | list | `[]` | more ssh arguments (`[-J, bastion]`) |
| `transport` | string | `ssh` | `ssh`. `et` is not supported yet |
| `binary` | string | `.local/share/runy/bin/runy` | the runy binary on the box, relative to the remote home |
| `port` | integer | `4122` | the remote daemon's API port |
| `workspaces` | list | `[]` | remote paths registered as workspaces on every connect. `~` is the remote home. The first is the default |
| `routes` | boolean or list | all | the box's `port` resources the proxy routes, see [Routes](#routes) |
| `reach` | list | none | (Unreleased) the hub's ports the box's daemon may call over its link, as a vm's [`reach`](vm-instance.md#reach), ports of the checkout that declares the box. `build` is refused. A change applies to the running link without reconnecting |

```yaml
kind: box
name: build
spec:
  host: me@build.example.com
  workspaces: [~/work/app]
```

The hub runs `ssh -T -o BatchMode=yes <ssh_args> <host> -- <binary> --port <port> daemon bridge`. ssh keys, agents and the user's ssh config apply. No password prompt can appear.

## Status

```json
{ "machine": "build", "host": "me@build.example.com", "state": "connected", "ready": true, "version": "0.7.0", "build": "5b70a93e", "os": "linux", "arch": "x86_64", "binary": { "path": "/home/me/.local/share/runy/bin/runy", "sha256": "9b1f4c0e..." }, "workspaces": [{ "path": "/home/me/work/app", "name": "app-9xk2p7qd" }], "routes": [{ "domain": "web.dev.app.build.localhost", "protocol": "http", "resource": "dev/port/web", "url": "http://web.dev.app.build.localhost" }], "reason": null }
```

- `state` is `connecting`, `connected`, `disconnected`, `incompatible` or `closed` (the link was closed on purpose).
- `ready` is `true` when `state` is `connected`. `${ box.<name> }` reads it, so `needs: ["${ box.build }"]` waits for the link.
- `reason` holds the last stderr lines of a failed link.
- `binary` is `null` until the box was probed. `workspaces` lists what the remote answered for each path.

## Provisioning

The first time, and on the `setup` signal, runy probes the box with one ssh call: `uname -s`, `uname -m`, `$HOME` and the sha256 of `binary`. The matching runy binary comes from the first of these that has it:

1. the hub's own executable, when the box has the hub's os and architecture;
2. the folder named by `RUNY_GUEST_BINARIES`, holding `runy-<linux|darwin>-<x86_64|aarch64>`;
3. the release of the hub's own version, downloaded from runy.dev, as for a [vm](vm-instance.md#runy-inside-the-machine).

The binary is uploaded over ssh only when its sha256 differs from the box's. Provisioning also runs when the bridge exits with 126 or 127 (the binary is missing) and once after `incompatible`.

The box follows the hub's build. When a hub starts, cold or after an in-place upgrade, the first link compares the installed binary with the one it resolves for the box and uploads the new one before the bridge connects, so the new binary upgrades the daemon on the box in place. The journal says `runy in the machine: <old sha> -> <new sha>; relinking` when they differ. A failed upload makes the resource `Error` (`machine build: updating runy: ...`) and the link goes on with the binary that is on the box.

## Routes

`routes` makes the hub's proxy serve the `port` resources the daemon on the box runs, through the link. Absent or `true` routes all, `false` none, and a list of `<namespace>/<port>` globs the matching ones (`*`, `?`; `_` is the top level). Changing `routes` keeps the link. A box adds no ssh name, since the box is already reached over ssh. Route names and limits are in [machines.md](../machines.md#machine-routes).

## Signals

| signal | effect |
|---|---|
| `restart` | respawns the link |
| `setup` | provisions again, then respawns the link |

Other signals are ignored.

## Removal

Removing the resource, or stopping the daemon, only closes the link. The runy daemon on the box keeps running and its resources with it.

## Caveats

- A runy of another build on the box that uses the same `port` upgrades the shared daemon in place, back and forth with the hub's. Set `port` when the box runs runy for something else.
- With systemd's `KillUserProcesses=yes` the daemon is killed when the last ssh session of the user ends. `loginctl enable-linger <user>` on the box prevents it.
- A development hub (not a release build) can reach a Mac box only through the published release of the same version.

## Open questions

- Unspecified: whether `box` accepts `secrets` or `tasks`. The documentation says a box has no `secrets` key and is granted no secret.
