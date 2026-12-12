# Contributing

This repository holds the public specs of runy and proposals for changing them. runy's source is closed, so everything here is about behaviour. Nothing in a contribution needs access to the source, and contributions MUST NOT include it or quote it.

## What goes where

| you have | do this |
|---|---|
| a question about what runy does, or a spec sentence that is unclear | open an issue |
| a bug in the spec: it contradicts runy.dev, contradicts itself, or states something runy does not do | open an issue, or a pull request with the correction |
| a typo, a broken link, a missing cross-reference | open a pull request |
| a behaviour of runy that the specs leave out | open an issue, or a pull request that adds it under the right spec and marks anything you are unsure of as Unspecified |
| a change to runy's behaviour, a new kind, a new command, a new key | write a proposal, see below |

A bug in runy itself (it does not do what the spec says) is not tracked here. If you open an issue about it, say which spec statement it breaks.

## Corrections to a spec

- Keep the spec's conventions: see [spec/README.md](spec/README.md). Use the status markers, tables for keys, and an "Open questions" entry for anything the public documentation does not settle.
- Write behaviour: inputs, outputs, states, errors, names, formats, guarantees. Do not write how it is implemented, and do not name source files, internal modules, libraries used inside runy or build tooling.
- Use neutral example names: `web`, `api`, `sandbox`, `laptop`, `desk`, `example.com`. Do not use the names of real computers, hosts, domains, people or projects.
- Do not state something you have not seen runy do or read in its documentation. If you are unsure, say Unspecified.
- Use plain technical English. Commas, colons and parentheses are enough punctuation, and the specs use no em or en dashes.
- Link to the matching page on runy.dev where one exists.

## Proposals

A proposal describes a change as users will see it. The process, the statuses and how a proposal becomes spec text are in [proposals/README.md](proposals/README.md). A good proposal contains:

1. A summary a reader can take in within a minute.
2. The motivation: what cannot be done today, or is awkward, for whom.
3. The behaviour: the commands, files, keys, states, names and errors, with examples. Everything a user could observe, and the failure cases.
4. Compatibility: what happens to existing resource files, commands and users. Say what breaks, if anything, and how a user migrates.
5. Alternatives considered and why they were set aside.
6. Open questions: what is undecided, and what you would like reviewers to weigh in on.

A proposal does not need an implementation plan. It MUST NOT depend on knowledge of runy's source.

Start a proposal as a pull request that adds `proposals/NNNN-short-name.md` from the template. Use the next free number. Discussion happens on the pull request.

## Licence of contributions

By submitting a contribution you agree that it is licensed under [CC BY 4.0](LICENSE), the licence of this repository, and that you have the right to license it so. Do not submit text you did not write unless its licence allows this.

## Implementation and status

The specs and proposals are written here. runy is implemented in a separate, closed repository. A merged proposal is a statement of intent about behaviour. Its Status says where it stands: for example `Accepted` (agreed, not built) or `Implemented in <version>` (released). A spec marked `Unreleased (nightly)` describes behaviour in the nightly channel that no stable release has.

## Review

Pull requests are reviewed by the maintainers of runy. Review is done on a best-effort basis and no response time is promised. A reviewer may ask for changes, may ask for a pull request to be split, and may decline a proposal. Declined proposals stay in the repository with the Status `Declined` and a short reason, so the discussion is not lost.
