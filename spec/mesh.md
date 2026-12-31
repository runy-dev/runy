# Mesh

Scope: pairing runy daemons on several computers so each daemon's proxy serves the others' domains: pairing, peers, what crosses the mesh, what pairing grants, addressing a peer with `--host`, relays, and upgrading a peer.

Status: Unreleased (nightly).

Documentation: [Mesh](https://runy.dev/concepts/mesh/). Related: [names.md](names.md), [machines.md](machines.md), [cli.md](cli.md#runy-mesh).

A mesh is peer to peer and routes domains and the daemons' APIs among the peers. It is different from a machine, which is a hub's one-way link to a daemon it drives, see [machines.md](machines.md).

## Purpose

Two daemons, `laptop` and `desk`, run on two computers. `desk` runs a vm that publishes `web.sandbox.localhost` and `ssh.sandbox.localhost` in its proxy. On `desk` those names work. On `laptop` they do not, because its proxy has never heard of them. Once the two daemons are paired, `laptop`'s proxy knows `desk`'s domains and forwards requests for them to `desk` over an encrypted connection, where `desk`'s daemon connects the backend as it always did. `*.localhost` resolves to the loopback on every machine, so nothing changes in DNS, and the proxy still serves loopback clients only.

## Pairing

On one computer:

```sh
runy mesh invite
```

It prints a ticket, `runy-mesh-...`, and the command for the other computer. The ticket is good for 10 minutes and for one use. On the other computer:

```sh
runy mesh join runy-mesh-...
```

It prints `joined <name> (<id>)`. Both sides now know each other, and either can be the one that dials. A ticket is a secret until it is used or expires.

```sh
runy mesh
```

```
Mesh: laptop <id>
Listening: 192.168.1.20:51234
Relay: off

Peer  Id            Host  State      Path    Routes  Since
desk  3f9a1c0b7d42  desk  connected  direct  4       2026-11-08T10:12:00Z
```

| column | meaning |
|---|---|
| `Peer` | the peer's name |
| `Id` | its id (64 hex characters, the table shows the first 12) |
| `Host` | the host label it announced |
| `State` | `connecting`, `connected` or `disconnected` |
| `Path` | `direct` or `relay` while connected |
| `Routes` | how many routes the peer announced |
| `Since` | when the link came up |

### Names

Each daemon has a mesh name, by default the OS host name. `runy mesh name <name>` changes it (an empty name is refused). A mesh name that is one DNS label is also the daemon's host label unless `runy daemon host` overrides it, see [names.md](names.md#the-host-label). Each daemon announces its host label with its routes. A host label a peer announced is not yours to take: `runy daemon host desk` is refused while a peer has it.

### Forgetting

`runy mesh forget <name|id>` removes a peer from this side. The argument is a name, a full id or an id prefix of at least 8 characters. It prints `forgot <peer>`. The other side shows the link as disconnected until it forgets too.

### Turning the mesh off

The mesh is on by default. `runy daemon start --mesh off` (or `RUNY_MESH=off`) turns it off. `--mesh-addr <ip:port>` binds a specific UDP address instead of `0.0.0.0` with a random port. With the mesh off, `runy mesh` prints `mesh: off (runy daemon start --mesh on)` and exits 1. Other subcommands except `ls` fail with that text. A mesh that is still binding or failed to bind prints `mesh: not running: <reason>`.

The mesh endpoint is not handed over on an in-place daemon upgrade. The old daemon closes it before the exec and the new one binds the same UDP ports again. A port that is taken by then is replaced by a free one, with a warning. Each side sends its current addresses when a link opens, so peers reconnect at the addresses they stored.

## What crosses the mesh

Routes and secrets cross the mesh, and (Unreleased) workspace documents.

### Routes

Each daemon sends its peers the domains it serves itself, with the resource behind each, and sends the whole table again whenever it changes.

- A daemon's own domains win: a remote domain that collides with a local one is ignored and a warning is logged. Between two peers, the first to announce a domain keeps it.
- The proxy's 404 page lists remote domains as `<url> - <resource> via <peer>`.
- `runy mesh ls` (alias `routes`) prints the route table: this daemon's own domains, which are what it announces to its peers, followed by the domains its peers serve. It works with the mesh off and lists local domains only. The console's name `runy.localhost` and the secrets gateway's names are not announced.
- (Unreleased) The names a sleeping vm keeps (see [vm.instance](kinds/vm-instance.md#sleep)) stay in the list while its link is closed, one per route as when it was awake, with `Via` `machine <name> (asleep)` and the `vm.instance` as their resource. They are listed by the daemon holding the vm only: a peer is not told of them.

| column of `runy mesh ls` | meaning |
|---|---|
| `Domain` | the host the proxy routes |
| `Protocol` | `http`, or `tcp` for a route that answers `CONNECT` only |
| `Via` | `local`, `machine <name>` for a route into one of this daemon's machines (`machine <name> (asleep)` while its vm sleeps), the name of the peer that serves the domain, or `<peer> / machine <name>` for a peer's machine route |
| `Resource` | the resource that registered it, on the daemon that serves it |
| `Workspace` | that resource's workspace |
| `Target` | the backend address of a local domain (empty for a machine route). For a machine route or a peer's, the URL through this proxy (empty for `tcp`) |

A hub's machine routes are among the domains it announces, as its own, and a peer's connection for one is tunnelled on through the link to the machine. The default names of the daemon's own ports are announced too. The daemon inside a machine runs with the mesh off and is not a peer.

### Tunnels

For a remote domain the proxy opens a stream to the peer and the peer connects the route's local backend. HTTP requests (one stream each), WebSocket upgrades and `CONNECT` all work. If the peer is down or its backend refuses, the proxy answers a 502 page naming the resource, the peer and the error.

### One hop

A peer announces the routes it serves itself and answers tunnels only for those, never for routes it learned from a third daemon.

(Unreleased) One path leads further: a daemon passes the calls of a console on to its own paired computers too, see [Through the console's own address](names.md#through-the-consoles-own-address), and a peer can call that path as it can the whole API. A peer gains nothing by it, since it controls this daemon already. The console never goes this way.

### Secrets

A peer sees a secret as its placeholder and cannot ask any daemon for a value. The gateway's names are not announced, so a peer cannot reach them.

### Workspace documents

(Unreleased) A paired daemon also keeps a copy of every workspace document of the daemons it is paired with, and exchanges changes over the same connection, see [workspaces.md](workspaces.md#sync). A peer that runs a runy without document sync is skipped, and its routes and tunnels work as before. Pairing grants the access: see [Security](#security).

### The Mesh page

(Unreleased) The console's Mesh page draws the mesh. This computer is on the left and its peers are in a column on the right, with a pipe for each link. Each host shows its label, its state (this computer, direct, relayed, connecting, or disconnected with the reason), its version and the number of names it serves, and its machines as rows inside it. A machine shows no state, because only its names are announced. Links between two peers are not drawn, because a daemon knows only its own links.

- A connected pipe carries moving marks: blue towards the peer when the peer serves names, green towards this computer when it does. A relayed link is drawn in segments with a slower flow. A link coming up pulses amber, and a link that is down is grey, dashed and still. With reduced motion the pipes stay and the marks stop.
- (Unreleased) A machine whose vm sleeps stays on the page, its state `asleep`, with the names it keeps and a Wake button that wakes the vm as `runy vm wake` does. Its names link to the `vm.instance` on this computer; the machine's own daemon is not asked.
- Selecting a host, a machine or a pipe shows its state, path, since when and routed names under the diagram. The facts of this computer and the full routes list with its filter are below.
- On a phone the hosts stack with the pipes down a trunk on the left.
- A connected peer is asked for its version at most once a minute while the page is open.
- The page is selected with Stacks and Board in the top bar. The resource tree is shown only under Stacks.


## Machines with the same name

When two daemons of a mesh each hold a machine of the same name, the names without a host label (`ssh.box.localhost`) would mean two machines. A third peer then routes neither daemon's short names, only the host-qualified ones (`ssh.box.desk.localhost`, `ssh.box.laptop.localhost`). Each of the two keeps its own short names and routes the other's host-qualified ones, and the daemon logs a warning naming the machine. Peers remember which machines each daemon held, so the names stay host-qualified while one of the two is unreachable. Once one of the machines is gone, the other's short names come back.

## Addressing a peer

The CLI addresses a peer with `--host <label>` (a peer's host label, as `runy mesh` lists them) and its machines with `-m`:

| flags | target |
|---|---|
| `--host desk` | the peer's own daemon. `-w` defaults to its only workspace |
| `-m box` | the machine `box`, the one this daemon holds or, failing that, one a peer holds |
| `-m box --host desk` | the machine `box` held by the peer `desk`. Needed when two computers of the mesh hold a machine of that name |

```sh
runy ps --host desk
runy get -m sandbox --host desk demo/process/api
runy ns --host desk -w app-2hx049km
```

A machine this daemon holds wins over a peer's of the same name. Errors for these calls are in [machines.md](machines.md#addressing-a-machine). The flags apply to `ns`, `apply`, `delete`, `get`, `start`, `stop`, `signal`, `build`, `vm`, `agent`, `task`, `load`, `unload`, `sources`, `ps` and (Unreleased) `feed`, `board`, `ticket`, `artifact`, `file` and `workspace`. `runy checkout ls`, `runy checkout rm`, `runy gc` take `-m` and `--host`, not `-w`.

## Relays and NAT

On one network, daemons find each other by mDNS and connect directly (Path `direct`). Across networks a direct connection needs a reachable address, and a relay can carry the traffic when there is none. Relays are off by default.

```sh
runy mesh relay n0                          # public relays, for development and testing
runy mesh relay https://relay.example.com
runy mesh relay off
```

`n0` is a public service for trying things out. For anything relied on, the user runs their own relay and gives its URL. The relay carries encrypted traffic and cannot read it. The setting applies at once and also goes into the tickets the daemon creates. A connection through a relay shows `relay` in the Path column. `name` and `relay` print the new status.

## Security

A peer is a key paired by hand. An endpoint that is not a peer can do nothing except present a valid, unused, unexpired invite token. Anything else closes the connection. A peer can subscribe to your routes and open a tunnel to a domain your daemon serves locally. (Unreleased) A peer can also read and write every workspace document your daemon keeps, and trash or restore a workspace for the whole mesh, see [workspaces.md](workspaces.md#trust).

Pairing grants control. A daemon's API is one of the domains it serves, at `api.<host>.localhost`, so a paired peer can call every API of that daemon: start and stop processes, apply documents, and run commands in its machines. That is remote command execution between the paired computers, in both directions, and there is no separate setting for it. Pair only computers whose users you trust with this.

- The console uses this access to show a peer's workspaces. The CLI's `--host <label>` runs a command against the peer's daemon.
- (Unreleased) A console at a public address reaches the paired computers and their machines too, [through its own address](names.md#through-the-consoles-own-address). Whoever can open it controls all of them, so it MUST have a sign-in in front of it, see [A console at a public address](names.md#a-console-at-a-public-address).
- The API answers web pages only for the console's origins and refuses the admin calls from a page, see [names.md](names.md#which-web-pages-the-api-answers).
- A tunnel also reaches the backend of every published route. Every running `port` resource is published by its default name. `routes: false` on a port keeps it from peers.

## Upgrading a peer

(Unreleased) A daemon can upgrade the runy of a paired peer:

```sh
runy self upgrade --host <label>
runy self upgrade --all
runy self upgrade --host <label> --check
```

- `--host <label>` addresses the peer with that host label. `--all` addresses every connected peer, in turn. It does not upgrade the computer the command runs on.
- The peer's daemon upgrades itself from the release channel it runs: it downloads and verifies the release itself, and nothing is sent to it but the request. It then restarts in place, keeping its processes, machines and ports.
- A peer that is not connected is reported as skipped.
- `--check` only reports what would happen.
- A channel argument does not combine with `--host` or `--all`.
- A daemon that was installed by a package manager, built from source or not run from a channel refuses, and says what to do instead.
- A peer whose version does not know the request is told to run `runy self upgrade` on that computer once.

Otherwise the semantics are those of `runy self upgrade`, see [releases.md](releases.md#upgrading).

## Open questions

- Unspecified: what `runy self upgrade --host` and `--all` print, and the order in which `--all` visits peers.
- Unspecified: the transport and encryption details beyond "an encrypted connection".
- Unspecified: the maximum number of peers.
- Unspecified: what happens when two daemons try to pair with the same ticket at once.
