# 0003: Artifacts

## Summary

An artifact is a named thing with versions that people read and judge: a plan an agent wants approved, a report, a log. It belongs to a workspace and is attached to the tickets it is for. An agent adds a plan to its ticket with one command and waits for the verdict with another. The user reads it, comments on it, and approves it or asks for changes. The agent's next version asks for a review again. Short texts are kept in the workspace's document, so they can be added and read while every other computer is away. Anything else is a file of the workspace.

## Motivation

An agent that works on a ticket often has to agree on something before it goes on, usually a plan. Today it can paste the plan into a comment, where a second version is a second comment, nothing says which one was agreed on, and the agent has to look again and again whether somebody answered. Or it can attach a file, which has no versions and no verdict.

With an artifact, `plan.md` on `DSK-12` is one thing. Its versions are kept, each comment says which version it is about, an approval says what was approved, and the agent is told the moment there is a verdict.

## Behaviour

### Artifacts, versions and tickets

- An artifact has an id, a name, the time and author of its creation, versions, comments and one verdict. The name is not unique in a workspace.
- A version is added and never changed. It has an id of its own, an author, a time, an optional note of one line saying what changed, and the size and sha256 of its content. Its number is its place in the list. Two computers that were apart can both add a version. Both are kept, in the same order everywhere, and one of them then has another number than it was added with. Its id stays.
- A ticket has any number of artifacts attached, and an artifact can be attached to several tickets. One that is attached to none stays in the workspace until it is removed.
- A removed artifact shows on no ticket. It can be restored, and is then attached where it was.

### The review

- An artifact is `review requested`, `approved` or `changes requested`. The verdict counts while it is about the latest version, so adding a version asks for a review again.
- A verdict is about one version, the one that was read. A verdict on a version that is no longer the latest is refused.
- An agent may ask for changes and may not approve.
- A verdict changes nothing else. In particular it moves no ticket.
- A comment is about a version, by default the latest. It is open while that version is the latest.
- A comment can be about a passage. It quotes the words with a little of what is around them, so that the passage is found again in a later version, and says its lines, so that an agent finds it in the source. Where the words changed, or are there several times, the comment is shown with its quote and is not put at a guessed place.

### Where the content is kept

- **A text** is kept in the workspace's document: a name ending in `.md`, `.markdown` or `.txt`, valid UTF-8, at most 256 KiB. A later version is kept as its changed lines where that is shorter. It needs no file host.
- **Everything else** is a file of the workspace, under the rules of [proposal 0002](0002-workspace-files.md). So is a text of an artifact whose texts already take 2 MiB of the document.
- A text stays in the history of the document after its artifact is removed, on every computer that has the workspace. Secrets must not be written into an artifact, as into a ticket.
- A version that cannot be read (the version it builds on is missing, or its content does not match its sha256) is reported when it is asked for, and leaves everything else readable.

### Commands

```sh
runy artifact add plan.md --ticket DSK-12 --as claude
# DSK-12 plan.md v1 (0197a3c2-5e10-7b3f-9c41-2d6a8e0f4b17) review requested
runy artifact wait plan.md --ticket DSK-12 --timeout 9m
# DSK-12 plan.md v1 (0197a3c2-5e10-7b3f-9c41-2d6a8e0f4b17) changes requested by human:sam@desk at 2026-12-13T10:20:00Z
#
# m-4f2k9a  plan.md v1:12  human:sam@desk at 2026-12-13T10:19:12Z
#   > Delete the old files nightly with a job of its own.
#   Use the existing sweep.
runy artifact add plan.md --ticket DSK-12 --as claude --note "uses the sweep"
runy artifact review plan.md --ticket DSK-12 --approve
```

`runy artifact` has `add`, `ls`, `show`, `get`, `comments`, `comment`, `wait`, `review`, `attach`, `detach` and `rm`. Inside `runy ticket work` the ticket need not be named. The full grammar is in [spec/cli.md](../spec/cli.md#runy-artifact).

`wait` returns as soon as the latest version has a verdict, at once when it has one already, and prints the verdict and the open comments. It goes on over an upgrade of the daemon. With `--timeout` it exits 75 when the time passed without a verdict.

### From a vm

A vm works on the artifacts of its host. It adds artifacts and versions to the tickets it holds, changes and removes the artifacts of those tickets, attaches to such a ticket only an artifact it made, brings back only what it removed itself, comments on any artifact, and gives no verdict. What it adds counts towards its allowance for files, texts included.

## Compatibility

- Existing workspaces, tickets and files do not change. A workspace that has no artifact is written as before.
- A computer on an older runy keeps the artifacts of a document it syncs and does not show them.
- **Upgrade the computer that stores a workspace's files first.** An older runy does not know that an artifact refers to a file, and deletes a file that only an artifact refers to a week after it was added. Artifacts that are texts are not affected.
- Proposal 0002 says that file bytes never enter the document. That stays true of files. A text artifact is not a file.

## Alternatives

- **A list of versions on the ticket.** Simpler, and wrong for a plan that two tickets share.
- **Every version a file.** One rule for all content, at the price that a plan cannot be read or added while the file host is away, which for the plan of an agent is the common case.
- **A text that people edit together.** A verdict has to be about something that does not change after it was given.
- **A verdict per ticket.** An artifact on two tickets would be approved and not approved at once.
- **Approving moves the ticket.** What an approval means differs from board to board. The agent that waited for it knows what to do next.

## Open questions

1. **Comments on a passage.** Answered: a passage is kept as a quote with its surroundings and its source lines, and found by the rule in [spec/workspaces.md](../spec/workspaces.md#comments-on-a-passage). Positions that follow edits were not chosen, because a version never changes and the next one is written by a program that knows nothing of them. Passages of plain text, images and other files can be quoted with the command line where they are text, and are not marked in the console yet.
2. **Answering a comment.** Comments cannot be marked resolved or replied to yet. A new version closes those on the version before.
3. **Telling others.** An agent on another ticket that has the same artifact attached is not told of a new version. The command that adds it names those tickets and who holds them.
4. **Growth.** Whether old versions should ever be removed from the document is open.

## Status

Draft (2026-12-13). The command line, the rules, the sync of artifacts, their pages in the console and comments on passages are in the nightly channel, described in [spec/workspaces.md](../spec/workspaces.md#artifacts) and [spec/cli.md](../spec/cli.md#runy-artifact).
