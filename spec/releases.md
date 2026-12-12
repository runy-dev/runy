# Releases, channels and installation

Scope: how runy is distributed: the two release channels, version numbering, signed manifests, the install script, and `runy self`, which upgrades and switches channels.

Status: Unreleased (nightly) for channels and `runy self`. The install script and the binary download are Released in 0.7.0. The newest stable release when this spec was written is 0.7.0.

Documentation: [Installation](https://runy.dev/start/installation/), [Changelog](https://runy.dev/changelog/), [CLI reference](https://runy.dev/reference/cli/#runy-self).

## Channels and versions

There are two channels:

| channel | versions | built from |
|---|---|---|
| `stable` | `X.Y.Z` | released versions |
| `nightly` | `X.Y.Z-nightly.<UTC commit time as YYYYMMDDHHMM>` | main, with the minor above the last stable |

Each is installed and upgraded on its own, so both can be present. `runy --version` prints the version in use. The nightly channel carries the changes the changelog lists under Unreleased.

## Install

```sh
curl -fsSL https://setup.runy.dev | sh
curl -fsSL https://setup.runy.dev | sh -s -- --channel nightly
curl -fsSL https://setup.runy.dev | sh -s -- --version 0.7.0
```

- The script detects the platform, downloads the matching binary from runy.dev and installs it into the stable channel: `~/.local/share/runy/channels/stable/runy` (`$XDG_DATA_HOME/runy` when set).
- `~/.local/share/runy/bin/runy` links to the active channel's binary, and `runy` in `~/.local/bin` (`RUNY_INSTALL_DIR` changes that) links to that. The first channel installed becomes the active one. Installing another leaves the active channel as it is.
- The script reads the channel's manifest from runy.dev and checks its minisign signature when `minisign` is installed. Without it the script says so and goes on. The binary's size and sha256 are always checked against the manifest, and the binary MUST run (`runy --version`) before it replaces an installed one.
- While the stable channel has no manifest, the script installs the binary of the `latest` folder and checks its `.sha256`.
- `--channel nightly` installs the nightly build beside the stable one. `--version`, or a bare version, selects one release.

### Download by hand

```sh
curl -fsSL -o runy https://runy.dev/cli/latest/runy-darwin-aarch64
chmod +x runy && mv runy ~/.local/bin/
```

Binaries exist for `darwin-aarch64`, `darwin-x86_64`, `linux-x86_64` and `linux-aarch64` (the Linux ones are static), each with a `.sha256` next to it. Every stable version stays available under `https://runy.dev/cli/<version>/`, and the newest nightlies too. A binary put on the `PATH` this way is not part of a channel, so `runy self` does not manage it.

## Manifests and signatures

A channel's `channels/<channel>.json` on runy.dev names its current version and the sha256 and size of each platform's binary. `channels/<channel>.json.minisig` is its minisign signature. Releases come from `https://runy.dev/cli`. `RUNY_RELEASES_URL` points the CLI at another base, such as a mirror.

The CLI verifies the signature with the release key built into the binary before it reads the manifest. `RUNY_RELEASES_PUBKEY` replaces that key, for a mirror that signs its own releases. There is no way to skip the check. It then checks the download against the manifest. A binary that does not run, or that reports another version than the manifest, is not installed. It is renamed over the old one only after that probe, so a failed upgrade leaves the installed binary as it was.

## Layout

Channels live in the data root, `$XDG_DATA_HOME/runy` (else `~/.local/share/runy`, printed by `runy info folder`). `channels/<channel>/runy` is a channel's binary. `bin/runy` is a link to the active channel's binary and is the only record of which channel is active. A command that changes the layout holds `self.lock` in the data root.

## Upgrading

```sh
runy self upgrade [stable|nightly] [--daemon]
runy self use <stable|nightly> [--daemon]
runy self status [--format text|json]
runy self remove <stable|nightly>
```

The commands run in the CLI and need no daemon, except for the last step of `use` and `upgrade`.

- `upgrade` without a channel upgrades every installed channel. With one, that channel, which must be installed. It prints one line per channel (`up to date`, `upgraded <old> -> <new>` or the reason it failed) and exits 1 when any failed.
- A manifest that names an older version than the installed one is refused, so a replayed old manifest never downgrades a channel.
- `use` makes the channel active, installing its latest release first when it is not installed. An installed channel is not upgraded by `use`.
- `remove` deletes a channel and refuses the active one.
- `status` prints the data root, each installed channel with its version and the latest one (`*` marks the active channel), the running binary with where it comes from (`stable`, `nightly`, `homebrew`, `dev build` or `other`) and the daemon's pid, release and binary.
- `upgrade` and `use` end by moving the daemon. When the active binary changed, they run `self finish`, which upgrades a running daemon in place to it. The daemon is touched only when it already runs an installed channel's binary. A daemon started from anywhere else is left alone and the command says so. `--daemon` moves it regardless. With no daemon running nothing is started.
- A runy installed with Homebrew is refused by `upgrade`, `use` and `remove`: `brew upgrade runy` upgrades it.

Upgrading peers over the mesh with `runy self upgrade --host <label>` or `--all` (Unreleased): see [mesh.md](mesh.md#upgrading-a-peer).

## Ports and watchman

The installation page also covers the optional dependency watchman. Without it the daemon reads the resource files once when a workspace starts and again on `runy signal workspace restart`, and `watch` and `watcher` resources stay idle. The daemon's listeners are in [names.md](names.md#the-proxy) and [daemon.md](daemon.md).

## Open questions

- Unspecified: the schedule of nightly builds, and how many nightly versions stay available.
- Unspecified: whether `runy self` supports a platform not in the download list.
- Unspecified: the manifest's field names.
