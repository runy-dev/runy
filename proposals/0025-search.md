# 0025: Search over tickets and artifacts

## Summary

A workspace's tickets, comments and artifacts can be searched by their words, with the best result first. `runy search` does it on the command line, in a vm too, and the command menu of the console's board does it while a person types. The contents of artifacts are searched, so a plan or a diff is found by what it says.

## Motivation

Most of what is known about a piece of work is in comments and in artifacts: why a machine type was dropped, which design was chosen. The board's filter looks for one piece of text in titles and descriptions, the command menu finds a ticket by its id or title, and the command line has no search. `servers sold out` finds nothing, although a comment on `DSK-57` explains it and a plan attached to it has a section on it. An agent that starts on a ticket cannot look up whether the question was settled before.

## Behaviour

### What is searched

- The id, title, description and labels of every ticket, closed and archived ones too.
- Every comment on a ticket.
- The name of every artifact that is not removed, the content of its latest version when that is text (at most its first 1 MiB; of HTML the text without the tags), and the comments on it.

Earlier versions of an artifact, images, the other files of the workspace and the history of tickets are not searched. Mentions are searched as they are shown (`DSK-12`).

A search is of one workspace. It finds what is on the board when it is asked.

### What matches

- **Every word has to match, in one place**: in one ticket's own texts, in one comment, or in one artifact. Case does not matter.
- A word matches its other English forms (`sleeping` finds `sleep`) and the words it begins (`migr` finds `migration`). A number matches only itself.
- One wrong, missing, extra or swapped letter is forgiven in a word of five letters or more, when the word as written is found nowhere.
- What is written without a space is a phrase: `check_files`, `docs/design.md`, `DSK-12`. So is what is between double quotes: `"sold out"`.
- A word in camelCase is found whole and by its parts: `BoardPage` by `page`.

There are no operators. Any text with a letter or a digit is a search, of at most 500 bytes.

### The order

The best result comes first. A title counts more than other text, and the content of a diff or a log less. A search that is a ticket's id or number has that ticket first and then what mentions it. The exact order is not guaranteed and may change between versions.

A result is a ticket with the best place found on it and its artifacts that were found, at most three and the number of the others. An artifact that is on no ticket is a result of its own.

### On the command line

```
runy search <WORD>... [--open] [--label <LABEL>]... [--in tickets|comments|artifacts]... [--limit <N>] [--format text|json]
```

```
$ runy search sold out
DSK-57  done     A pool of machines
  comment by agent:claude@desk: The cheap type is often sold out, so the pool takes the next one.
  pool-plan.md v2: … When a type is sold out, the next one of the list is tried. …
DSK-61  backlog  Say which server types are sold out
```

- `--open` leaves out what is not on an open ticket, `--label` what is not on a ticket with all the labels given, and `--in` what was found elsewhere. `comments` are those on tickets and on artifacts.
- `--limit` is 20, and at most 100. When there are more, stderr says so: `20 of 34 results: --limit`.
- It takes `-w`, `-m` and `--host` as `runy ticket` does. In a vm it searches the host's board.
- The exit code is 0 also when nothing is found. stderr then says `nothing found`.

### Contents that are not there yet

The content of an artifact may be on another computer. The first search of a board reads the contents, and later ones only what is new. The command waits up to 5 seconds for them, then prints what it has and says on stderr how many are missing: `the content of 2 artifacts is still being read: search again for more`. When the computer that has them does not answer: `the content of 2 artifacts could not be read and was not searched`. Such an artifact is found by its name.

### In the console

The command menu of the board (⌘K, Ctrl+K) lists what was found under `Found in tickets and artifacts`, after its commands and the tickets whose title matches, from two typed characters on. Each row has the text around what was found, with the words marked. Enter opens the ticket, or the artifact on its page. The board's filter stays what it is: it narrows the columns.

## Compatibility

Nothing existing changes. An older daemon does not search: the command says `that daemon is of an older runy, which does not search: upgrade it`, or `the host of this vm is ...`, with exit code 1, and the command menu works as before. Paired computers search their own copy of a board, so each needs the version only for itself.

## Alternatives

- **The query language of a search engine**, with fields and operators. `DSK-12: fix` would then be an error, and the language could not change any more. Flags do what was asked for so far.
- **Searching in the browser.** A page does not hold the contents of artifacts, and agents and the command line would be left out.
- **Search by meaning.** It needs a model on each computer, or a service that is sent the texts.

## Open questions

- Whether one search should go over all workspaces of a computer (`--all`).

## Status

Accepted (2027-01-01). Unreleased.
