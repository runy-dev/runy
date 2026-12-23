# runy spec

This repository is the public contract of [runy](https://runy.dev): what runy does, written as behaviour, and a place to propose changes to it. runy is a service runner for development workspaces. A daemon reconciles resources declared in YAML (processes, ports, folders, files, git worktrees, microVMs, templates, ssh machines, file watchers, secrets, tasks, coding agents, pipelines of vms) and keeps them running. One binary holds the CLI, the daemon and the web console.

The source code of runy is closed. This repository does not contain it and does not describe how it is built. It describes what a user, a script or another implementation can observe: commands, files, names, states, errors and guarantees.

## How this relates to runy.dev

The documentation at [runy.dev](https://runy.dev) is the user-facing manual. The specs here state the same behaviour in a stricter form: tables of keys with types and defaults, lists of states, lists of errors, and explicit statements of what is guaranteed. When a spec and the documentation disagree, open an issue: one of them is wrong.

[`llms.txt`](llms.txt) is the condensed documentation for LLM agents, also served from runy.dev. When it and a linked page disagree, the page is authoritative.

## Layout

| path | content |
|---|---|
| [`spec/`](spec/README.md) | the specs, one file per subject, one file per resource kind under `spec/kinds/` |
| [`proposals/`](proposals/README.md) | proposals for changes and additions, numbered |
| [`examples/`](examples/README.md) | resource files for whole setups, each in a folder with a README |
| [`llms.txt`](llms.txt) | condensed documentation for LLM agents |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | how to report problems, correct a spec and propose a change |
| [`LICENSE`](LICENSE) | CC BY 4.0 |

## How to read a spec

Every spec starts with a scope paragraph and a Status line. The status says which release the described behaviour is in: `Released in <version>`, `Unreleased (nightly)` or `Proposed`. Inside a spec, statements that differ from the file's status are marked inline. Statements about things the public documentation does not settle are collected under an "Open questions" heading as "Unspecified". The conventions, including the meaning of MUST, SHOULD and MAY, are in [spec/README.md](spec/README.md).

## How to propose a change

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [proposals/README.md](proposals/README.md). In short: a correction to existing spec text is a pull request. A change to runy's behaviour or a new feature is a proposal: copy [proposals/0000-template.md](proposals/0000-template.md) to the next free number, fill it in and open a pull request. Implementation happens in the closed source. A proposal's Status says where it stands.

## Licence

The contents of this repository are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). See [LICENSE](LICENSE). `llms.txt` is a copy of the file served by runy.dev and is covered by the same licence.
