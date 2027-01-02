# Machines

Scope: a machine is a runy daemon inside a vm or on an ssh box that a daemon (the hub) links to, so one command line and one console cover several hosts. This spec covers declaring a machine, the link and its states, how the remote follows the hub, remote workspaces, addressing, routes into the machine, and what a guest can ask of its hub.

Status: Unreleased (nightly).

Documentation: [Machines](https://runy.dev/concepts/machines/). Related: [kinds/vm-instance.md](kinds/vm-instance.md), [kinds/box.md](kinds/box.md), [mesh.md](mesh.md), [names.md](names.md).

A runy daemon owns one host. A machine is another runy daemon that the hub links to: one running inside a vm, or on a box reached over ssh. Once linked, `runy apply -m sandbox -f x.yaml` applies resources there, `runy ps` lists the machine's resources, and the console shows its workspaces, journals and actions. The remote daemon keeps its own resource files and applied documents. The hub does not sync documents to it: calls are addressed to it.

A machine is a one-way link from a hub to a daemon it drives. To reach another computer's published domains from your own proxy instead, pair the daemons in a [mesh](mesh.md).

## Declaring a machine

Two kinds declare one.

```yaml
kind: vm.instance
name: sandbox
spec:
  driver: smolvm
  image: debian:bookworm-slim
  net: true
  workdir: /work/app
  daemon: true
---
kind: box
name: build
spec:
  host: me@build.example.com
  workspaces: [~/work/app]
```

- A `vm.instance` with `daemon: true` names the machine after the vm's machine name (`acme-sandbox`).
- A `box` names it `spec.name`, by default the resource's name (`build`).
- A name held by another resource is an `Error` on the second one.
- A vm created from a pack is a machine of its own: it links under its own name and routes its own ports, whatever machine it was packed from.

## The link

The hub runs a child process whose stdio is a byte stream to `runy daemon bridge` on the remote: the driver's stdio exec for a vm ((Unreleased) the API's tunnel for smolcloud, ssh for hetzner), `ssh -T` for a box. The bridge makes sure a daemon of its own build runs there (it starts one, or upgrades it in place, like any CLI call), prints a banner with its version, and then the hub talks to the remote daemon's API over that stream. The versions MUST be equal, otherwise the machine is `incompatible`. When the stream breaks the machine is `disconnected` and the hub reconnects, waiting 1 second at first and up to 30 seconds between tries. When the driver reads a vm's machine as stopped or otherwise not running, the link waits as `disconnected (the machine is <state>)` instead of retrying, and the vm's journal says `machine <machine> reads as <state>: its link waits until it runs`. When the driver reads it as running again, the link connects at once and the journal says `machine <machine> runs again (it read as <state>): linking`. A machine whose process runs but does not answer the driver (`unreachable`, as a busy machine can be) keeps its link as it is.

| state | meaning |
|---|---|
| `connecting` | the link is being set up or provisioned |
| `connected` | the remote answers |
| `disconnected` | the stream ended. The reason is the bridge's last stderr lines |
| `incompatible` | the remote's runy is another version than the hub's |
| `closed` | (box only) the link was closed on purpose |

### What the remote can ask of the hub

The remote can call back these things only:

1. a greeting that answers the hub's version and host label, and (Unreleased) the machine's name on the hub;
2. the value of a secret that the machine's vm grants with `resource: true`;
3. a request through the hub's gateway for a secret that the vm grants with `proxy: true`;
4. (Unreleased) the host's workspace documents: a vm with `daemon: true` lists and reads the workspaces its host holds, adds tickets and comments, reads artifacts and adds them to the tickets it holds, claims and works on tickets, and edits, moves, links or finishes only the tickets it holds, see [workspaces.md](workspaces.md#from-a-vm). (Unreleased) The same goes for a console page served by the vm's daemon, which follows the host's document as the vm, see [The console in a vm](workspaces.md#the-console-in-a-vm). There is no per-vm grant yet. Machines that are not vms are not served;
5. (Unreleased) the current items of the feed of the vm's own pipeline, which `runy feed` prints in the vm, see [kinds/pipeline.md](kinds/pipeline.md#its-feed). The hub answers for no other pipeline;
6. (Unreleased) a request to a port of the host that the vm or the box grants with `reach`, see [kinds/vm-instance.md](kinds/vm-instance.md#reach).

A box is granted no secret. A vm may also grant tasks (`tasks`) that the machine asks the hub to run, see [kinds/task.md](kinds/task.md#granting-a-task-to-a-machine). The bridge keeps a Unix socket for these calls on the remote, `hub.sock` in the daemon's cache folder (mode 0600, removed when the bridge exits). The hub serves only those calls there, never its own API, so nothing on the box can run `runy apply` or `runy ps` against the hub. Any root process on the box can open the socket too.

Every request of a machine over the link is written to the vm's journal and to the secret's journal, never with the value:

```
machine sandbox asked for secret _/db over the hub: granted
machine sandbox asked for the gateway of secret _/anthropic over the hub: refused
machine sandbox asked for secret _/db over the hub: unavailable, the host has no value of it now
```

(Unreleased) The hub tells two answers apart. A secret the vm does not grant is refused, and the refusal is final: the machine does not ask for it again until the vm's grants can have changed. A secret the vm grants but the hub cannot hand over now (it has no value yet, or the hub is stopping) is unavailable, and the machine asks again later. The hub tells the machine over the link when the vm's grants change (its `secrets`, its template's, or what those entries render to, such as a secret of a namespace that is enabled or a value that is rotated), and the machine then asks again for what was refused. It also asks again on a new link, after an upgrade of either daemon and on `restart` of the secret. Granting a secret on the host therefore reaches a running machine without restarting it. A machine of an older version asks again for any refusal with a growing pause, and a newer machine treats the refusal of an older hub the same way, since that refusal does not say whether it is final.

A refusal is written once for each machine, secret and answer. The same refusal is not written again until that secret is granted to that machine.

## The remote follows the hub

The hub keeps the runy binary in a machine equal to its own. When the hub is upgraded in place, or a daemon starts cold and finds the machine already running, and the binary installed there differs from the one the hub resolves for the machine, the hub copies the new one in and links again. The new bridge, run from that binary, upgrades the remote daemon in place.

- A vm machine is not restarted and its create hooks do not run. The processes the remote daemon runs keep running.
- A box gets the binary over ssh before the first bridge.
- The journal of the resource that declares the machine says `runy in the machine: <old sha> -> <new sha>; relinking`.
- A failed copy or upload makes that resource `Error` and the link goes on with the binary that is there.

A vm prepares the machine in a fixed order before it links: the binary, `hooks.create`, `hooks.start`, the ssh keys and sshd, then the link.

## Remote workspaces

On every connect the hub registers each path of the resource's `workspaces` on the remote. The remote resolves the root like the CLI does (the nearest workspace config upward, else the path itself) and names it `<folder>-<hash>`. The first path is the machine's default workspace: a call with `-m` and no `-w` goes there. A vm's paths default to its `workdir`. Without any, `-m` needs `-w <name>`:

```
machine sandbox has no default workspace; pass -w <name>
```

## Addressing a machine

`-m <machine>` and `-w <checkout>` on `apply`, `delete`, `get`, `start`, `stop`, `signal`, `ns`, `load`, `unload`, `sources`, `ps`, `build`, `vm`, `task` and (Unreleased) `agent`, `board`, `ticket`, `artifact`, `file` and `workspace` send the call to the machine's daemon. `checkout` and `gc` take `-m` and no `-w`.

```sh
runy apply -m acme-sandbox -n demo -f service.yaml --enabled
runy get -m acme-sandbox demo/process/api
runy ns disable -m acme-sandbox demo
```

The CLI asks its own daemon, the hub, for a tunnel to the machine's API and runs the call over it, so the request is the one the machine's daemon would get from a CLI running inside the machine. The tunnel goes through the hub's API port, so it works when the hub's proxy is not listening.

With `-m` the current directory is not consulted, because it is not a path on the machine. `apply` puts documents without `namespace:` at the top level unless `-n` is given. `load` and `unload` take paths on the machine as given.

A call that cannot reach the machine fails with exit code 1 and a message naming it:

| cause | message |
|---|---|
| no such machine | `` no machine named `x` `` |
| no such machine on that host | `` no machine named `x` on host `desk` `` |
| no such host | `` no daemon has the host label `h` `` |
| two computers hold one | `machine x is held by more than one daemon: laptop (mesh peer l), desk (mesh peer d); pass --host <label>` |
| the link is down | `machine x: disconnected (<reason>)` |
| another runy version | `machine x: incompatible: <detail>` |
| the link drops during the call | `machine x: <error>` |

A machine held by a mesh peer can be addressed from the other computer too, by the same name: `-m` reaches it through the peer, and without `-w` the CLI asks that peer for the machine's default workspace. When two computers of the mesh each hold a machine of that name, add the holder's host label: `runy get -m sandbox --host desk demo/process/api`. A machine this daemon holds wins over a peer's of the same name. `--host` alone sends the call to the peer's own daemon rather than one of its machines.

`runy ps` lists the hub's resources, then asks each connected machine for its own and lists them with the machine in the workspace column (`acme-sandbox:app-9xk2p`), followed by a table of the machines. A machine that does not answer within 5 seconds gets one line on stderr, `<machine>: no answer in 5s`, and the rest is listed. See [cli.md](cli.md#runy-ps).

## Machine routes

The hub's proxy can serve the ports a machine runs, through the link it already holds. The machine's daemon announces its running `port` resources and the hub names them, so no host port and no `ports:` mapping is needed.

| route | name |
|---|---|
| a port in a namespace | `<port>.<namespace>.<workspace>.<machine>.localhost` |
| a top-level port | `<port>.<workspace>.<machine>.localhost` |
| sshd | `ssh.<machine>.localhost` |
| the machine's daemon API | `api.<machine>.localhost` |

`<machine>` is the machine's name and `<workspace>` the folder name of the machine's checkout that runs the port (`app` for `app-2hx049km`): `web.api.app.sandbox.localhost`. When two checkouts of the machine share a folder name, both are named by their full names and the declaring resource's journal says so. These are the names the status, the console and `runy mesh ls` show, on the hub and on its mesh peers. Each name also has a host-qualified form with the hub's host label after the machine's name (`ssh.sandbox.desk.localhost`). The hub answers it without listing it. It is the only form mesh peers route when two daemons of the mesh hold a machine of the same name. A local route wins a name.

- The `routes` key of the vm or box selects the ports: absent or `true` routes all, `false` routes none, and a list of `<namespace>/<port>` globs routes the matching ones (`_` is the top level). A vm without `daemon: true` routes nothing. Changing `routes` keeps the machine and the link.
- sshd is routed for a vm with `ssh` and `daemon: true`, whatever `routes` says.
- The machine's daemon API is routed for every linked machine, whatever `routes` and `ssh` say, while its link is connected. The bridge connects it to the address it reaches its own daemon at (`127.0.0.1:4122` unless the machine's daemon uses another port), never to one the machine announces. gRPC-Web, streaming calls included, passes through it. The machine's daemon answers browsers only for the consoles' origins, as every daemon does. The pages a machine serves are not consoles: no daemon accepts a name routed into a machine as an origin, so a page of the machine's ports cannot call your daemon's API.
- A mesh peer of the hub reaches the API by the same name, or by `api.<machine>.<hub host>.localhost` when another daemon of the mesh holds a machine of that name.
- For each connection the hub opens a stream on the link and names an announced port. The bridge in the machine connects `127.0.0.1:<port>` there, so a server listening on the machine's loopback works. The hub never sends a port number.
- A machine that is not connected has no routes.

### The machine is untrusted input

Anyone with root in a machine can replace its runy binary. The hub builds every name from parts it checks to be single lowercase DNS labels and skips an entry that fails, loses its name to a local route or to another machine, or is a top-level port called `ssh`, with one warning in the declaring resource's journal. A machine that announces more than 256 ports routes none of them and the declaring resource is `Error`. At most 64 tunnels are open into one machine. A new one waits up to 10 seconds for a slot, then the request is a 502.

(Unreleased) A console that is not at a local name gets a machine's answers through the hub, at the console's own address. The hub passes on only the answer of a call, never a page, a script, a redirect or a cookie, and tells the machine nothing of who the person is, see [Through the console's own address](names.md#through-the-consoles-own-address).

A vm with a network refuses private destinations by default, so a process in it does not reach the host's daemon API or the host's other ports over the network; the link is its way to the hub, see [vm-instance.md](kinds/vm-instance.md#private-destinations).

A machine MUST NOT be named like the hub's host label, a mesh peer's host label, or `ssh`, `api`, `secret`, `runy` or `localhost`. The declaring resource is `Error` with a message naming the clash.

## In the console

The console lists each machine in its Machines section under the host that holds it. Selecting one shows the machine's workspaces with their namespaces and resources, read from the machine's own daemon at `api.<machine>.localhost`, and switches, menus, journals and metrics run on that daemon. (Unreleased) A console at another address than a local name, such as a tunnel's or one opened on a phone, reaches it [through its own address](names.md#through-the-consoles-own-address) instead. When no answer comes, the page says from which address, and what to do. A machine's pages are at `/~<machine>/workspace/<workspace>/...`. The journals of what runs inside stay on the remote. The Output of the vm or box resource that declares the machine has only that resource's own lines: its lifecycle, hooks, the link and the bridge's messages, and for a vm the machine's console and metrics.

## Limits

- One level: a remote's own machines are not shown on the hub.
- The hub does not manage the remote's lifecycle beyond the link and the binary. Removing the resource, stopping it or stopping the hub closes the link. The remote daemon keeps running.
- Upgrade, terminate and version calls are local only. The hub keeps the remote's binary current itself.
- A box needs the same runy version as the hub. The `box` resource uploads it. A development hub can reach a Mac box only through the published release of its version.

## Open questions

- Unspecified: the link's wire format. Only the stated behaviour (equal versions, the callbacks listed above) is part of the contract.
- Unspecified: the banner's text.
- Unspecified: whether a machine's declared `workspaces` that do not exist on the remote are created or reported as errors.
- Unspecified: the 502 page text for a machine that does not answer.
