# Proposals

A proposal describes a change to runy's behaviour, or a new feature, as users will see it. Proposals are written here, discussed on pull requests, and implemented in runy's closed source. This page describes the process. For the general rules of contributing, see [CONTRIBUTING.md](../CONTRIBUTING.md).

## When a proposal is needed

| change | needs a proposal |
|---|---|
| a correction to the specs, or a spec statement the documentation supports | no, open a pull request |
| a new command, flag, resource kind, key, name, file format or state | yes |
| a change to existing behaviour, including removing or renaming something | yes |
| an implementation detail users cannot observe | no, and it does not belong here |

## Numbering and files

A proposal is one Markdown file, `proposals/NNNN-short-name.md`. `NNNN` is a four-digit number, the next free one when the pull request is opened. `short-name` is lowercase words joined by hyphens. [0000-template.md](0000-template.md) is the template and is not a proposal. Numbers are not reused. A number taken by a withdrawn or declined proposal stays taken.

## The template

A proposal has these sections, in this order:

| section | content |
|---|---|
| Summary | one paragraph a reader can take in within a minute |
| Motivation | what cannot be done today or is awkward, and for whom |
| Behaviour | what users see: commands, files, keys, states, names and errors, with examples. Write it so a spec could be derived from it |
| Compatibility | what happens to existing resource files, commands and users. Say what breaks and how a user migrates |
| Alternatives | other designs considered and why they were set aside |
| Open questions | what is undecided |
| Status | one of the statuses below, with the date it last changed |

A proposal MUST NOT depend on knowledge of runy's source and MUST NOT quote it. Names in examples are neutral (`web`, `api`, `sandbox`, `laptop`, `desk`, `example.com`).

## Statuses

| status | meaning |
|---|---|
| Draft | the author is still writing. Not yet ready for review |
| Discussion | open for review on its pull request or issue |
| Accepted | the maintainers agree on the behaviour. It is not built yet |
| Implemented in `<version>` | released. `<version>` is the stable release that contains it. A proposal in the nightly channel only is marked `Accepted` with a note that it is in the nightly channel |
| Declined | the maintainers will not build it. The reason is recorded in the proposal |
| Withdrawn | the author withdrew it |

The Status section carries the current status and the date of the last change. Moving a proposal between statuses is a pull request that edits that section.

## From proposal to spec

When a proposal is Accepted, the behaviour it describes is added to the specs under [`spec/`](../spec/README.md) with the status marker `Proposed`. When it is released, the marker becomes `Released in <version>` and the proposal's status becomes `Implemented in <version>`. The proposal stays in the repository as the record of why the behaviour is what it is. A later change to the same behaviour is a new proposal.

A proposal that is Declined or Withdrawn does not change the specs.

## Review

Review is by the maintainers of runy and anyone who comments. It is best effort and no response time is promised. A maintainer may ask for a proposal to be narrowed or split. The decision to accept or decline rests with the maintainers.

## Index

| number | title | status |
|---|---|---|
| [0001](0001-workspace-documents.md) | Workspace documents and a board | Draft |
| [0002](0002-workspace-files.md) | Workspace files | Draft |
| [0003](0003-artifacts.md) | Artifacts | Draft |
| [0004](0004-agents.md) | Agents | Accepted, in the nightly channel |
| [0005](0005-cloud-machines.md) | Machines on the smol machines cloud | Accepted, in the nightly channel |
| [0006](0006-contexts.md) | Contexts | Accepted, in the nightly channel |
| [0009](0009-pipeline-vm-settings.md) | A pipeline's vm settings give its vms their role | Accepted, in the nightly channel |
| [0010](0010-pipeline-feeds.md) | Pipeline feeds | Accepted, in the nightly channel |
| [0011](0011-pipeline-routing.md) | Pipeline routing | Accepted, in the nightly channel |
| [0012](0012-pipeline-agent.md) | The pipeline's agent | Accepted, in the nightly channel |
| [0013](0013-reach.md) | Reach a service of the host | Accepted, in the nightly channel |
| [0014](0014-hetzner.md) | Machines on Hetzner Cloud | Accepted, in the nightly channel |
| [0015](0015-private-networks.md) | Private networks shared by vms | Withdrawn |
| [0016](0016-was.md) | Moving and renaming a resource with `was` | Accepted, in the nightly channel |
| [0017](0017-closed-statuses.md) | Cancelled and duplicate tickets | Accepted, in the nightly channel |
| [0018](0018-pipeline-events.md) | The history of a pipeline | Accepted |
| [0019](0019-ask-a-person.md) | An agent asks a person | Accepted |
| [0020](0020-live-activity.md) | What an agent is doing now | Accepted |
| [0021](0021-vm-pool.md) | A pool of vms that serve one ticket after another | Accepted |
| [0022](0022-agent-transcripts.md) | Transcripts of agents on their tickets | Discussion |
| [0023](0023-console-through-its-address.md) | The console reaches machines through its own address | Accepted, in the nightly channel |
| [0024](0024-machine-pools.md) | Machine pools apart from pipelines | Discussion |
| [0025](0025-search.md) | Search over tickets and artifacts | Accepted |

The numbers 0007 and 0008 are taken: one by a draft that is not published yet, one by a draft that was withdrawn before it was published.
