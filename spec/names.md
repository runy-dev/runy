# Routed names and the proxy

Scope: the names the daemon's proxy routes (their grammar, the base domain, the host label, reserved labels, clashes), how the proxy forwards HTTP, WebSocket and `CONNECT` traffic, ssh through the proxy, and what the API accepts from web pages.

Status: Released in 0.7.0 for `domains` entries on ports and the HTTP and WebSocket proxy. Everything else on this page (generated names, host label, base domain, machine and gateway names, `CONNECT`, the API's name and origin rule, `runy.localhost`) is Unreleased (nightly).

Documentation: [Domains and the proxy](https://runy.dev/guides/domains/). Related: [mesh.md](mesh.md), [machines.md](machines.md), [secrets.md](secrets.md#the-gateway), [kinds/port.md](kinds/port.md), [kinds/vm-instance.md](kinds/vm-instance.md).

## Grammar

Every name is a sequence of DNS labels ending in the base domain. `<base>` is `localhost` unless the daemon's base domain is changed.

| route | name | protocol |
|---|---|---|
| a port's `domains` entry | whatever the entry says | http |
| a port in a namespace | `<port>.<namespace>.<workspace>.<host>.<base>` | http |
| a top-level port | `<port>.<workspace>.<host>.<base>` | http |
| the daemon's API | `api.<host>.<base>` | http (gRPC-Web) |
| the daemon's console | `runy.localhost` | http |
| a vm port mapping | `<name>.<machine>.<base>` | http |
| a vm mapping to guest port 22 | `ssh.<machine>.<base>` | tcp (`CONNECT`) |
| a machine's port in a namespace | `<port>.<namespace>.<workspace>.<machine>.<base>` | http |
| a machine's top-level port | `<port>.<workspace>.<machine>.<base>` | http |
| a machine's sshd | `ssh.<machine>.<base>` | tcp (`CONNECT`) |
| a machine's daemon API | `api.<machine>.<base>` | http (gRPC-Web) |
| a secret on the gateway | `<name>.<namespace>.secret.<base>`, `<name>.secret.<base>` at the top level | http |

Each machine name also has a host-qualified form with the host label after the machine's name (`ssh.sandbox.desk.localhost`). The daemon answers it without listing it. See [Machines with the same name](mesh.md#machines-with-the-same-name).

### Components

- `<host>` is the daemon's host label, one DNS label (lowercase letters, digits and `-`).
- `<workspace>` is the checkout's folder name (`app`). When another checkout registered with the daemon has the same folder name, or is named exactly like it, the full name (`app-2hx049km`) is used instead, and it is then the only name.
- `<machine>` is a machine's name: for a vm its `machine` key, by default the resource's name, or `<namespace>-<name>` inside a namespace (`acme-sandbox`). For a box its `name`.
- `<name>` of a vm mapping: see [Machine mappings](#machine-mappings).

## The base domain

Every generated name ends in the daemon's base domain, `localhost` by default. `runy daemon domain <base>` sets another, `--clear` returns to `localhost`, and without either it prints the base. The base is kept in the daemon's state across restarts and upgrades. A base is DNS labels joined by dots, its last label not a number.

- The API's name, the ports' default names, machine names and the ssh config follow at once. A vm's mappings and a secret's gateway name keep the old base until their resource starts again, and the command lists them. `runy daemon restart` renames them at once.
- `domains` entries are not affected: each is whatever the file says.
- A base other than `localhost` needs a wildcard DNS record to the proxy. runy provides no DNS or TLS.

## The host label

The host label is the first of:

1. the override set with `runy daemon host <label>`;
2. the mesh name, when it is set and is a DNS label;
3. (Unreleased) in a vm with `daemon: true`, the vm's machine name on its host, once the host said it;
4. the OS host name's first component, lowercased and reduced to a label (`My-Desk.local` becomes `my-desk`).

`runy info host` prints it with where it comes from (`override`, `mesh name`, `machine name` or `host name`). The override is kept in the daemon's state. `runy daemon host --clear` drops it. A new label renames the daemon's routes and announces them to its peers.

With the vm's machine name as its label, the daemon in a vm shows its ports under the short names of [machines.md](machines.md#machine-routes), so a link it prints opens on the host too. This does not hold for a port the vm's `routes` leaves out, for a machine name that two computers of the mesh have, and for a host with another base domain.

A label MUST be one DNS label other than the reserved labels below. No machine of the daemon may have that name, and no known mesh peer may have announced it as its own, so `runy daemon host` refuses such a label.

## Reserved labels

`ssh`, `api`, `secret`, `runy` and `localhost` are reserved. No host label and no machine may take them. A top-level port named `ssh` or `api` gets no default name, because it would have the shape of a machine's name. `secret` names the gateway. `runy` names the console.

## Clashes

- A host that another resource holds makes the resource `Error` with a message naming the holder, and nothing of that resource is routed. This applies to a `domains` entry and to a vm's mappings.
- A local route wins a name over a machine's route and over a peer's route.
- A `domains` entry wins a name over a port's default name.
- A `domains` entry naming the daemon's API fails: "the domain `api.desk.localhost` is the name of the daemon's API, which no port can take".
- A `domains` entry naming the console fails: "the domain `runy.localhost` is the name of the daemon's console, which no port can take". A peer's route of that name is ignored, and it is never announced to peers.
- A `domains` entry cannot take a gateway name. A gateway name that a `domains` entry, the API or another secret already holds is an `Error` naming the holder.
- A machine MUST NOT be named like the host label, a mesh peer's host label, or a reserved label. The declaring resource is `Error` with a message naming the clash.

## Port domains

Each entry of a port's `domains` is one of two forms.

| entry | served by | published as |
|---|---|---|
| a bare host, `app.localhost` | the proxy itself | `http://app.localhost`, with `:<proxy port>` appended unless the proxy listens on 80 |
| a URL, `https://web.example.com` (`http` or `https`, an optional port, no path) | the proxy, by host, behind whatever terminates TLS in front of it | the entry itself, lowercased, no trailing slash |

`domain: x` is sugar for `domains: [x]`. Giving both is an error.

## Default port names

(Unreleased) Every running `port` resource is routed by name even without `domains`: `<port>.<namespace>.<workspace>.<host>.<base>`. Its status lists the name in `urls` after its `domains` entries, and in `url` when it has none. `routes: false` on the port keeps it out of these names. Its `domains` are routed as before. For example, on a daemon whose host label is `desk`, the top-level port `web` of the workspace folder `app` is `http://web.app.desk.localhost`, and its mesh peers reach it by the same name. (Unreleased) The port's `status.host` is the name alone.

(Unreleased) In a machine of the daemon, the daemon inside carries a request for a name under its hub's host label and base, which none of its own routes holds, to the hub over its link, and the hub answers it only for the ports the machine's vm (or box) grants in `reach`; it also serves the entries' aliases, `<alias>.localhost`, one label each, to its own loopback clients. A route of the guest's own wins over both. See [vm-instance.md](kinds/vm-instance.md#reach).

## Machine mappings

A vm's tcp port mappings are routed without a `port` domain: `<name>.<machine>.<base>` is an HTTP route to the mapping's host port, with `:<proxy port>` appended unless the proxy listens on 80. A mapping to guest port 22 is `ssh.<machine>.<base>`, a tcp route that answers only `CONNECT`. `<name>` comes from the mapping:

- A mapping whose host port comes from a `port` resource of the same workspace and namespace is named after that port. A child port is named by its own name, so `port/sandbox.web` gives `web.sandbox.localhost`.
- A mapping with a literal host port is named by its guest port: `8080:8080` gives `8080.sandbox.localhost`.
- A name that is not one DNS label, is all digits, is `ssh` or `api`, or was already taken by an earlier mapping of the machine falls back to the guest port.

The routes exist as soon as runy knows the machine, running or not. A stopped machine answers with the 502 page naming the resource. They are released when the resource stops or is removed and when the daemon stops. The names follow the `port` resources: when a daemon is upgraded or a port moves to another value, the domains are renamed without touching the machine.

## Machine routes

Routes into a machine linked to the hub (a vm with `daemon: true`, or a box) are in [machines.md](machines.md#machine-routes).

## The proxy

The proxy is the daemon's second listener, default `0.0.0.0:80`. `--proxy-addr` of `runy daemon start` or the `RUNY_PROXY_ADDR` environment variable (also reaching daemons that any CLI call starts) changes it. The flag wins.

- The proxy accepts loopback clients only. Any other peer gets `403` and the connection is closed.
- If the bind fails, the daemon logs a warning and serves its API without the proxy. Ports still publish their URLs. `runy ns` ends with `proxy: not listening on 0.0.0.0:80: <error>`.
- Requests are HTTP/1.1, routed by the `Host` header. Method, path and query go to `localhost:<value>` with the hop-by-hop headers removed and `X-Forwarded-Host`, `X-Forwarded-Proto` and `X-Forwarded-For` added.
- Bodies stream both ways, so server-sent events and large downloads work.
- A request with `Upgrade: websocket` is upgraded on a `101` and both sides are copied into each other.
- An unknown host gets a 404 page listing the known URLs and their resources. A known host whose backend does not answer gets a 502 page naming the port, its namespace and workspace and its condition.
- The proxy does not resolve names. `*.localhost` resolves to the loopback in common browsers without setup. Any other domain needs a record pointing at `127.0.0.1`.
- For `https`, a tunnel in front of the proxy terminates TLS and forwards plain HTTP with the original `Host`. The URL form of a `domains` entry exists for this.

### CONNECT

The proxy answers `CONNECT host:port` from a loopback client for any route. It connects to the route's target (the port in the request is ignored), replies `200 Connection established` and copies bytes both ways until either side closes. An unknown host is a 404. A backend that refuses is the 502 page naming the resource. A plain request to a tcp route gets a 400 page that says to connect with ssh.

### Across the mesh

When a host is not in the local table, the proxy looks in the routes its mesh peers announced and tunnels the request, WebSocket or `CONNECT` to the peer. See [mesh.md](mesh.md).

## ssh

ssh reaches a machine through the proxy because `*.localhost` resolves to the loopback and the ssh protocol carries no hostname. `runy ssh-config` and `runy connect` provide this, see [cli.md](cli.md#runy-ssh-config). With the installed config, `ssh acme-sandbox.runy` and `ssh root@ssh.acme-sandbox.localhost` work.

## The API's name and the console

The daemon's API is routed at `api.<host>.<base>`. It takes the place of the API's own address for anything that goes through the proxy. On a paired computer, `http://api.<peer host>.localhost` reaches the peer's API through the mesh, and the console opens peers that way. The name wins over every other route. `runy mesh ls` lists it as `daemon/api`.

The console has the name `runy.localhost`: the proxy routes it to the API's listener, which serves the console beside the API. A runy built from source has no console and answers with a 404 that says so.

### Which web pages the API answers

The API answers a browser only for the console's pages. A request with an `Origin` passes when the origin is:

- on a loopback host (`localhost`, `127.0.0.1`, `[::1]`);
- on `dev.runy.localhost`;
- on a name the daemon routes to one of its own routes (the console's name, its API name, a port's default name, a host of one of its `domains` entries);
- on a name a paired peer announces for itself;
- on an `api.<host>.localhost` or `api.<machine>.<host>.localhost` name the daemon does not route (the hub's console opening a machine's daemon).

Anything else gets `403`, and so does every name routed into a machine, on this daemon or a peer: a machine is untrusted, and a page it serves MUST NOT drive the daemon.

### Through the console's own address

(Unreleased) The console calls the daemons of machines and of paired computers at their API names when its page is at a local name: a loopback host, `runy.localhost`, `dev.runy.localhost` or an API name under `localhost`. A page at any other address, such as a URL in a port's `domains` or a port's default name, sends these calls to its own address, and the daemon that serves it passes them on over the machine's link or the mesh. So a console behind a tunnel, or opened on a phone, shows the same as one on the computer itself.

- The path is `/to/<api name>/`, followed by the call: `/to/api.sandbox.localhost/`. The name is one that `runy mesh ls` lists as `daemon/api`, of a linked machine or a paired computer. No other name is reached this way.
- Only a page of the same address may use it, and only if the API answers that page at all. Any other gets `403`, and so does a request without `Origin`: the command line has `-m` and `--host`.
- Only calls that a web page may make are passed on. The admin calls, calls the daemon does not know, and everything that is not gRPC-Web get `403`.
- The other daemon sees a page's call and refuses by its own rules too. It gets no cookie, no `Authorization` and no other header that says who the person is.
- The page gets the answer of the call and nothing else. A machine that answers with a page, a script, a redirect or a cookie has none of it passed on: the call fails.
- A daemon of an older version has no such path. The console then says to update it.
- A browser opens six connections to a host over HTTP/1.1, and here the streams of all machines share one. A tunnel SHOULD serve browsers over HTTP/2 or newer.

### A console at a public address

runy asks nobody who they are: a tunnel's requests come from the computer itself, and the origin rule only keeps other web pages out. Whoever can open a console controls its daemon: they can start processes there, and so run commands on that computer, on its machines and on its paired computers. A console with a public address MUST have a sign-in in front of it, at the tunnel, that covers every path of the address.

### Calls no page may make

A page also may not make the daemon's admin calls: terminate, upgrade, host and domain settings, workspace removal, garbage collection, mesh invite, join, forget and configure, and machine connect. A browser gets `403` with `<call> is not callable from a web page; use the runy CLI`. A request without `Origin`, such as the CLI's, is answered and may make every call.

## The gateway names

A secret with `inject` is served at `<name>.<namespace>.secret.<base>` (`<name>.secret.<base>` at the top level). See [secrets.md](secrets.md#the-gateway).

## Open questions

- Unspecified: whether `runy.localhost` follows the base domain when it is changed.
- Unspecified: the 404 and 502 page formats beyond the information they list.
- Unspecified: behaviour for HTTP/2 or HTTP/3 requests to the proxy. The documentation states HTTP/1.1.
- Unspecified: whether a name with uppercase letters is matched case-insensitively.
