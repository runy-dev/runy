# port

Scope: a free TCP port, allocated once and published for other resources to read, optionally served under local domains by the daemon's proxy.

Status: Released in 0.7.0. The `routes` key, the default names and the `restart` signal are (Unreleased).

Documentation: [port](https://runy.dev/kinds/port/), [Domains and the proxy](https://runy.dev/guides/domains/).

## Spec

| field | type | default | meaning |
|---|---|---|---|
| `preferred` | integer | none | the port to try first |
| `range` | `[lo, hi]` | `[3000, 3999]` | searched when `preferred` is taken or absent |
| `domains` | list | `[]` | hosts the proxy serves this port at: a bare host (`web.localhost`) or a URL (`https://web.example.com`). A console at a public URL needs a sign-in in front of it, see [names.md](../names.md#a-console-at-a-public-address) |
| `domain` | string | none | one entry, sugar for `domains: [x]`. Not together with `domains` |
| `routes` | boolean | `true` | `false` keeps the port out of the daemon's default names for its own ports and out of what a hub following this daemon routes. `domains` are served either way. (Unreleased) |

## Allocation

The value is allocated by probing a bind on `127.0.0.1` and releasing it: `preferred` first, then the range from `lo`. A running port keeps its value across applies while it still fits the spec, and across daemon upgrades. When every port of the range is taken the resource is `Error` with `no free port in [3000, 3999]`. A `range` whose `lo` is over its `hi` is an `Error` too (`range [4000, 3000] is empty`).

(Unreleased) The `restart` signal allocates again, so a port that fell back because `preferred` was taken returns to it once it is free. The routes move with it.

## Status

```json
{ "value": 3010, "url": "http://web.localhost", "urls": ["http://web.localhost", "https://web.example.com"] }
```

- `value` is the port.
- With `domains`, `urls` has one URL per entry in spec order and `url` is the first. A bare host publishes `http://<host>`, with `:<proxy port>` appended unless the proxy listens on 80. A URL entry publishes itself, lowercased, with no trailing slash. See [names.md](../names.md).
- (Unreleased) The port's default name, `<port>.<namespace>.<workspace>.<host>.localhost` (`<port>.<workspace>.<host>.localhost` at the top level), follows in `urls`, and is `url` when the port has no domains. The name moves when the host label changes or a second workspace with the same folder name is registered, and the status follows. With `routes: false` there is none.

```json
{ "value": 7777, "url": "http://web.app.desk.localhost", "urls": ["http://web.app.desk.localhost"], "host": "web.app.desk.localhost" }
```

- (Unreleased) `host` is the default name alone, without a scheme or a port, `null` with `routes: false`. It is the name a machine of this daemon calls the port by when its vm grants it in [`reach`](vm-instance.md#reach) (`http://${ port.cache.status.host }`), since `url` carries the host proxy's port, which the guest's proxy need not have.
- (Unreleased) `runy ps` shows how many resources reach the port and how many of them may write (`9092 · reached by 7 vms (7 write)`), and `runy get port/<name>` lists them under `Reached by:`.

Other resources read the value as `${ port.web }`, the port's default value (`${ port.web.status.value }` in full), and are `Pending` until the port is allocated. (The default value is Unreleased.)

## Domains

The port registers `host -> 127.0.0.1:<value>` in the daemon's route table when it is applied and releases the hosts when it stops. A host that another resource already holds fails the apply with an `Error` condition naming the holder, and nothing of that apply is registered. A new apply moves the hosts it keeps, adds the new ones and drops the rest. Routing behaviour is in [names.md](../names.md#the-proxy).

## Signals

`restart` (Unreleased): see Allocation.

## Open questions

None.
