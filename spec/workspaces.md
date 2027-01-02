# Workspace documents and the board

Scope: a workspace's shared id, the document the daemon keeps for it, and the board that is the document's first section: columns, tickets, how they are named and changed, who a change is recorded as, and what a write guarantees. The folder of a checkout, its sources and its resources are in [resources.md](resources.md).

Status: Unreleased (nightly). Nothing here is in a stable release. That covers the document and its board, the sync between paired computers, the board in the console, access from a vm, claims, workspace files on their file host (see [Files](#files)) and artifacts (see [Artifacts](#artifacts)). The runner is Proposed in [proposal 0001](../proposals/0001-workspace-documents.md) and is not built.

Documentation: [Workspaces](https://runy.dev/concepts/workspaces/), [Board and tickets](https://runy.dev/concepts/board/), [Files and artifacts](https://runy.dev/concepts/files/).

## Workspace id

A workspace has an id, `ws_` followed by 12 characters, such as `ws_4k7m2q3xpabc`. The id names the workspace's document. Its [checkouts](resources.md#checkouts) are the folders on one computer that belong to it: the repository, its clones and its git worktrees, each with its own resources, namespaces and journals. A document belongs to the id, so every checkout on the daemon shares it.

Only `runy workspace create` and the console's [New workspace](#a-new-workspace-in-the-console) make a workspace. The command is run in a checkout and

- makes an id and writes it as the `id` key of the checkout's config file, the first key. A root with no config file gets a `.runy.json`. The id then travels with the repository, so every clone of it is the same workspace on any daemon;
- starts the document with a title, `--title` or else the folder's name, and with `--key` a key (see [Ticket identifiers](#ticket-identifiers));
- refuses in a checkout that has a workspace, by its own id or as a worktree of one, with exit 1: `<checkout> belongs to the workspace <id> (<title>) already: ` and where the id comes from. A title or a key that is not valid makes nothing.

(Unreleased) `runy workspace create --no-checkout --title <TITLE>` makes a workspace without a checkout: the document alone, with its board and files. It needs a title, as there is no folder to take one from, and it touches no folder. Such a workspace is listed, synced, given a file host, removed and restored as any other, and is named by its id or its title.

A checkout joins a workspace that exists, with a checkout or without, when its config names the id: the key `id` in the config file it has, whichever of the names that file has, or a new `.runy.json` with `{ "id": "ws_..." }` when it has none. The settings of a workspace in the console say so, with that file's content to copy.

Nothing else makes one. In a checkout without a workspace every write is refused with exit 1 and nothing written, from the command line and from a console page alike: adding a ticket, a file or an artifact, setting the key or the file host, `runy workspace id --write`. The message is ``<checkout> has no workspace yet: run `runy workspace create` in it first``. Reads show an empty board that says so.

The daemon also keeps the binding of a checkout to its id, and it keeps the bindings made by earlier nightly builds, where the first ticket made the id. The binding is not a file: another clone of the repository does not know it. `runy workspace id --write` puts the id of such a checkout in its config.

A checkout whose config names an id that the daemon has no document for belongs to that workspace: the document arrives from a paired computer, or the first write starts it under that id.

The id in a checkout's config wins over the one the daemon holds: a checkout whose config names another id belongs to that workspace from then on, and the daemon's record is used again only if the id leaves the config. `runy workspace id --write` on a config that already has an id changes nothing. A config `id` that is not a workspace id is an error.

A worktree shares the id of the checkout it is a worktree of, see [resources.md](resources.md#git-worktrees).

`runy workspace id` prints the id, and fails when the checkout has none.

A repository copied as a template for another project carries its `id` until someone clears it. Clearing it and running `runy workspace create` makes a new one.

## The document

Each workspace has one document, kept by the daemon. Every write is stored before the command that made it returns. A change is validated in full before any of it is written: a batch of changes is applied entirely or not at all.

A document written by a newer runy than the daemon understands is read-only: reads show what the daemon understands, and writes are refused. Content that cannot be read is reported as problems, which `runy workspace show` and `runy board` list. Reading never fails because of them.

The document survives daemon restarts and in-place upgrades.

`runy workspace ls` lists the workspaces the daemon knows, with their id, title, tickets by column kind and checkouts. A checkout without a workspace is in `runy checkout ls` only. `runy workspace show` lists one workspace's key, its checkouts, the size of its document and its problems, and with `--document` prints the whole document as JSON.

## The board

The board shows the workspace's columns, each with its tickets in order. Archived tickets and hidden columns are left out.

### Columns

A column has an id, a title, a kind and optionally a work-in-progress limit. The kinds are `backlog`, `ready`, `doing`, `review` and `done`. A workspace with no stored columns shows one column of each kind, in that order. Tools key on the kind and people may retitle the column.

(Unreleased) The sixth kind is `cancelled`: closed without being done. A board with a `done` column and no column of kind `cancelled` has two of this kind after its last column, `Cancelled` (id `cancelled`) and `Duplicate` (id `duplicate`), unless it uses one of the two ids itself. They are in no document: every daemon that knows them adds them when it reads a board. A ticket in one of them is stored in the first `done` column with a mark of its own, so a daemon from before these columns shows it as done, keeps the mark when it changes the ticket, and ends it when it moves the ticket, also within that column.

(Unreleased) A ticket is **closed** when it is archived or in a column of kind `done` or `cancelled`.

A column is named in a command by its id, its title or its kind. A kind names the first column of that kind, so (Unreleased) `cancelled` is `Cancelled`, and `Duplicate` is named by its id or title.

Editing columns and labels is not built.

(Unreleased) The document also holds the routing pipelines that the daemons publish, under `board.pipelines`, by the link that names each: `pipelines: { "tickets@desk": { at } }`, where `at` is when the entry was written (unix seconds). A daemon writes the entries of its own computer and no others. A reader leaves out an entry whose key is not a whole pipeline link or whose value is of another shape, ignores keys of an entry it does not know, and reports no problem for either. A runy that does not know `board.pipelines` reads and writes the document as before and keeps it. A console page does not write it: a page's update that does is refused.

(Unreleased) An entry of a pipeline with stages has them beside `at`: `stages: [{ name, title, column, agent?, approve?, back?, waits? }]`, in order. `column` is the id of a column, `agent` the name of the agent, `back` the name of a stage. A reader that knows only `at` goes on as before.

### Tickets

A ticket has:

| field | meaning |
|---|---|
| `id` | the identifier, `<KEY>-<number>` such as `DSK-12`, see [Ticket identifiers](#ticket-identifiers) |
| `key` | the stable key, which never changes: a UUID (version 7, made from the creation time, lowercase with hyphens). The parent and blockers inside the document refer to it |
| `number` | the number in the identifier |
| `title` | one line of text |
| `body` | the description, Markdown |
| `column`, `kind` | the column the ticket is in, and that column's kind |
| `priority` | 0 to 3. 0 is none, 1 is the highest |
| `labels` | a set of names |
| `parent` | the ticket this one is a part of |
| `blocked_by` | the tickets that must be done first |
| `duplicate_of` | (Unreleased) the ticket this one duplicates. Only a ticket in the column `duplicate` has it, and leaving the column clears it. It is optional and never the ticket itself. The original lists its duplicates |
| `links` | what the work lives in: `branch`, `pr`, `worktree` and `vm`, each one value, and (Unreleased) `pipeline`, the routing pipeline that selects the ticket, see [A ticket's pipeline](#a-tickets-pipeline) |
| `stage` | (Unreleased) the stage of its pipeline the ticket is in, see [A ticket's stage](#a-tickets-stage) |
| `created`, `archived` | when and by whom |
| `comments` | a list of `{ id, at, by, text }` |
| `activity` | the history of the ticket: `{ at, by, type, detail }` for each change |
| `artifacts` | (Unreleased) the artifacts attached to it, see [Artifacts](#artifacts) |

A ticket's column and position are fields of the ticket, so a ticket is always in exactly one place.

Limits: a title is one line of at most 200 characters, a description at most 64 KiB and a comment at most 16 KiB, a ticket has at most 32 labels, each of lowercase letters, digits, `.`, `_` and `-`, at most 32, starting with a letter or digit, and a link is one line of at most 512 bytes. A batch holds at most 100 changes. A value over a limit refuses the whole batch, naming the limit.

### A ticket's vm

(Unreleased) A ticket's `vm` link names the vm its work runs in, as `<vm>@<computer>`: the vm's machine name and the host label of the computer that runs it, for example `dsk-57@desk`. A ticket has at most one vm, and one vm may serve several tickets. The link is the only place this is kept: a vm does not know its tickets, and the tickets of a vm are the tickets whose link names it.

- A new value must have that form. A vm name has no spaces, `@`, `/` or backticks, and the computer is a host label (see [names.md](names.md#the-host-label)). Anything else is refused, from the command line, a console page and a vm alike, with ``` `<value>` is not a vm link: write `<vm>@<computer>`, the vm's name and the host label of the computer that runs it ```; a daemon's own refusal ends instead with an example vm name at its own host label.
- A link written before this rule, a bare name, is still read and shown as a vm whose computer is not known.
- `runy ticket link --vm <name>` with a bare name completes it with this computer's host label when this computer runs a vm of that name, and otherwise refuses with ``this computer (<host>) has no vm `<name>`: write `<name>@<computer>` for a vm of another computer``.
- A vm of this computer is `running`, `stopped` (its document is idle or its machine is kept), `failed`, or on its way (`waiting` on its template's build, `starting`). A link to a vm this computer does not have is `gone`. A link to another computer's vm says only where it is.
- Making a vm for a ticket, from the command line or the console, creates the vm and then writes the link, so a failure between the two leaves the vm and says so, and doing it again writes the link to the same vm, see [cli.md](cli.md#runy-vm).
- Deleting a vm clears the links of the tickets it served, and is refused while it serves a ticket that is not closed, unless forced.

### A ticket's pipeline

(Unreleased) A ticket's `pipeline` link names the routing [pipeline](kinds/pipeline.md#routing) that takes it, as `<name>@<computer>` or `<namespace>/<name>@<computer>`: `tickets@desk`. A ticket that names a pipeline is selected by that pipeline without its labels, and by no other. A ticket that names none is taken only by a pipeline whose filter selects it, and there is no default pipeline. The link does not say which vm works on the ticket; the claim does.

- A person sets it with `runy ticket add <title> --pipeline tickets`, `runy ticket link DSK-57 --pipeline tickets` or the Pipeline picker of the console's ticket page and composer. A bare name is completed with this computer's host label; `--pipeline ''` clears it. A vm cannot, also not on a ticket it adds: ``a machine cannot change the pipeline of a ticket: do it on the host``.
- The hub writes it, once, when one of its pipelines takes a ticket that names none, in the same write as the claim. A ticket that a pipeline already holds and that names none gets it at the pipeline's next look. The hub never replaces a link that is there.
- While a pipeline holds the ticket for a vm (the holder is `agent:runy@<vm>.<host>`), changing or clearing the link is refused, on the command line and in the console: ``pool-1@desk holds DSK-57 for its pipeline: release it first (`runy ticket claim DSK-57 --steal`, then `runy ticket release DSK-57`)``. Writing the link that is there already is allowed.
- When the claim ends, the link stays. A ticket that becomes ready again goes back to the pipeline it names.
- A link to a pipeline that has no `group`, whose feed is a task, or whose filter does not read the ticket's workspace is refused when the hub that runs the pipeline writes it, and is a diagnostic on the ticket otherwise.
- A routing pipeline takes a ticket by claiming it for a vm, see [Claims](#claims): the principal is `agent:runy@<vm>.<host>`, the custodian is the hub, and the note is `routed by pipeline tickets`. The vm then holds the ticket and may edit, move, link and finish it.
- A ticket whose `vm` link is set is pinned to that vm and is not selected by any pipeline, whatever its `pipeline` link says. Clearing the `vm` link lets it be selected again.
- `runy ticket show` has a line `pipeline: tickets@desk, held by its vm dsk-57`. On the hub that runs the pipeline it also says ``queued for pipeline tickets on desk: max_vms (6 of 6)`` for a ticket whose group waits for a vm, and ``selected by the pipelines tickets and review on desk: name one with `runy ticket link DSK-57 --pipeline <name>` `` for one that several routing pipelines select; the board marks such a ticket. A ticket a pipeline selects but someone else holds says so.

**Publishing.** A daemon publishes in a workspace's document the pipelines that route its tickets: those with `group`, fed by the board, whose filter reads that workspace. A stopped pipeline stays published. A pipeline fed by a task is not published. The daemon compares the document with what its checkouts declare every few seconds and writes only a difference. It takes an entry out when the pipeline is gone, once every checkout on that computer that may declare it has read its files, so a daemon that is starting takes nothing out.

**When the pipeline cannot take the ticket.** The console says why a ticket that names a pipeline is not taken, on the ticket's page while nobody holds it, and on the Factory page under Needs you once it is ready and nothing blocks it:

| case | text |
|---|---|
| the pipeline is stopped, or its namespace is off | `tickets on desk is stopped: it takes nothing` |
| its computer has no such pipeline that routes these tickets | on the page, for this computer: `This computer has no such pipeline that routes these tickets`. On Factory: `desk has no pipeline tickets that routes these tickets` |
| its computer was not asked, and publishes none of that name | `laptop announces no pipeline tickets` |

A computer that runs an older runy publishes nothing, so the last line is also said of its pipelines when they are read only from the document.

A ticket is named in a command by its stable key, by its identifier in any case (`dsk-12`), by the bare number (`12`), or by the start of a stable key that only one ticket has. An ambiguous or unknown name is an error that says so.

### A ticket's stage

(Unreleased) The document keeps a ticket's stage as one plain value that is written whole:

`stage: { of, name, column, at, by, from?, seen?, rounds?, returned? }`

- `of` is the pipeline link the ticket had, `name` the stage, and `column` the id of the column the ticket was put into with it.
- `at` and `by` say when and by whom, as for other changes.
- `from` is the name of the stage the ticket was sent back from, while it is in the stage it was sent to.
- `seen` is the time of the request for changes the ticket came into an approval with. That request does not send it back again.

The column says where a ticket is. The stage counts only while the ticket names the pipeline `of`, is in the column `column`, and the pipeline still publishes a stage of that name. So a writer that does not know stages can move a ticket by its column, which ends the stage, and nothing has to be repaired. The pipeline's daemon then writes the first stage of the new column. When two computers write at once, the values merge as other fields do, and the daemon corrects what does not fit.

A person moves a ticket to any stage, with `runy ticket mv`, the picker on its page, or by its column. A stage behind an approval that is missing is refused: `DSK-57 needs change.diff approved first`. A move to a column whose first stage is behind a missing approval is written, and the daemon sends the ticket to the approval.

(Unreleased) A published stage can have `rounds`, the number of `back.rounds`.

(Unreleased) The value of `stage` can have `rounds`, a map from the name of a stage that counts rounds to how often the ticket came into it. It is kept while the ticket is back in the earlier stage. It is written anew when a person sends the ticket back.

- `returned` is `{ from, at }`: the name of the stage with `waits` that the ticket last came back from, and when. It is kept while the ticket goes through the stages before that one, and removed when a person moves the ticket on or it is in a stage with `waits` again. Where a writer that does not know it left it out, `from` says the same as long as it names a stage with `waits`.

(Unreleased) `waits` of a published stage is the name as the pipeline's file has it. `<name>` is read in the namespace of the pipeline whose entry it is in, and the computer is the one in that entry's link.

### Ticket identifiers

(Unreleased) A ticket is shown everywhere as `<KEY>-<number>`, for example `DSK-12`: on the command line, on the board, on the ticket page and in messages. `<KEY>` is the workspace's key and `<number>` is the ticket's number.

**The workspace key** has 2 to 5 characters, a letter first and then letters or digits. It can be typed in any case and is stored in upper case.

- `runy workspace key` prints it, `runy workspace key <KEY>` sets it and `--clear` removes the stored one. In the console it is set in the workspace settings, see [The workspace settings page](#the-workspace-settings-page).
- While none is stored, the key comes from the workspace title: the ASCII letters and digits of the title, leading digits dropped, the first three, in upper case. A title with fewer than two such characters gives `TKT`. A key derived from the title follows a rename of the title. `runy workspace show` prints the key and says when it comes from the title.
- Changing the key changes every identifier at once. The old prefix no longer names anything.
- A vm cannot change the key: `a machine cannot change a workspace's key: do it on the host`.

**One workspace per key.** Two workspaces of a daemon cannot be given the same key. Creating a workspace, setting or clearing a key, changing a title the key comes from and restoring a workspace from the trash are refused when another workspace has the key, on the command line and in the console, with the name of that workspace. A workspace in the trash holds no key; when another took it, `runy workspace restore <workspace> --key <KEY>` restores it with a new one. Two computers that were apart can still give one key twice. Both workspaces keep working then, and `runy workspace show` and the workspace settings say so for both until one gets another key.

**The board of a ticket.** Without `-w`, a ticket written `<KEY>-<number>` is of the folder's workspace when that has the key, and else of the one workspace outside the trash that has it, from any folder. A command that writes to another workspace than the folder's names it. When several workspaces have the key, or one that may have it cannot be read, the command is refused and asks for `-w`. A bare number and a stable key are of the folder's workspace. One command is about the tickets of one workspace.

**Numbers.** The creator of a ticket gives it the next number, the highest number ever given plus one, in the same commit that creates it. The document keeps the highest number given, so normally the number of a deleted ticket is not used again.

Two computers that create tickets while apart can give the same number, and a writer that is older than this feature gives none. A daemon repairs both when it starts and after every change of a document. Of the tickets sharing a number, the earliest created keeps it, by creation time and then by stable key. The others, and the tickets without a number, get the following numbers in creation order. A ticket's number can therefore change once after a sync. A console page and a vm never renumber, a page may set a number only on a ticket it creates in that update, and a removed workspace is not renumbered.

A new ticket goes in the first `backlog` column unless a column is given, and last in its column unless a place is given.

Archiving takes a ticket off the board and keeps it. An archived ticket is listed with `runy ticket ls --all`, and `runy ticket archive --restore` puts it back. Deleting a ticket removes it for good.

### Who made a change

Every write is recorded, in the ticket's activity and comments, as a principal: `human:<user>@<host>` for the person who ran the command, or `agent:<name>@<host>` when the command is given `--as <name>`. `<host>` is the daemon's host label (see [names.md](names.md#the-host-label)).

(Unreleased) A write from a vm is by one of that vm's principals, whose part after `@` is `<machine>.<host>`: `agent:<name>@<machine>.<host>` with `--as <name>`, and the vm itself, `agent:vm@<machine>.<host>`, without it. A vm never writes as a person: the host records a `human:` author sent by a vm as the vm itself, see [From a vm](#from-a-vm). Any principal whose part after `@` names a vm of a host is that vm's, also one written by an earlier runy as `human:<user>@<machine>.<host>`.

### Commands

The commands are in [cli.md](cli.md#runy-board-and-runy-ticket). `--format json` prints the ticket as an object with the fields above. A column's tickets are in board order.

## Sync

(Unreleased) Every daemon keeps a copy of every workspace document of the daemons it is paired with, whether or not it has a checkout of the workspace. Computers are paired as in [mesh.md](mesh.md).

- A write on one computer reaches the others while they are connected, or at their next connection. Each side sends what the other lacks, so a computer that was offline catches up.
- A daemon in the middle relays: with `desk` paired to `laptop` and `laptop` paired to `studio`, the workspaces of `desk` reach `studio` through `laptop`.
- Concurrent edits merge. Changes to different fields all survive, additions to lists and sets all survive, and a ticket moved to different columns on two computers at once ends in one column, the same on both.
- A folder whose config names a workspace id shows that workspace's board as soon as the document arrives. Until then `runy workspace show` says `document: not on this daemon yet`, and a command that needs the document fails.
- A change is stored on a daemon before it is acknowledged to the sender, and a daemon restart or in-place upgrade loses none.
- A peer that runs a runy without document sync is skipped. Its routes and tunnels work as before.

An update from a paired computer is checked before it is kept.

- Refused: an update that cannot be read, that leaves a ticket without a title, column or position, a ticket field of the wrong type, a column of an unknown kind, a malformed claim or a malformed removal, or whose title or tickets are far over the size limits (about four times the limits of the ticket commands, unless they were over already).
- Let through: references to tickets or columns that do not exist, such as a parent, a blocker or a column, because merging sound edits made on different computers can produce them.

A refused update changes nothing. It is reported to the sender and logged on both sides. Later updates from that peer for that document wait until it is resolved, and the peer shows `behind`. Other documents and other peers are not held up. Content that is valid and wrong still spreads, and the board shows the problems it can read, which `runy workspace show` lists.

A daemon sends an edit once to each peer when all the computers are paired with each other. A computer that only passes an edit along adds up to 200 ms.

### Peer states

`runy workspace ls` and `show` name each peer and the state of this workspace with it:

| state | meaning |
|---|---|
| `current` | the peer and this daemon hold the same document |
| `behind` | the peer has not acknowledged an edit, or updates from it for this document are on hold because one was refused |
| `offline` | there has been no contact with the peer for 20 seconds |
| `not taken` | sync is off for this workspace on the peer, so it takes nothing |
| `no documents` | the peer runs a runy without document sync |

### The sync switch

`runy workspace sync off` keeps a workspace's document on this daemon alone: nothing of it is sent and nothing is taken until `runy workspace sync on`. Peers see the workspace as `not taken` at once. The copies other daemons already hold stay with them and can still be edited there. `sync on` catches up in both directions. The switch is per workspace and per daemon.

### Removing a workspace

(Unreleased) Removing a workspace is a property of its document, so it syncs like any other change.

```sh
runy workspace trash [<workspace>] [--as <name>]
runy workspace restore [<workspace>] [--key <KEY>] [--as <name>]
```

- `trash` marks the workspace removed, with the time and who did it. The first mark is kept: trashing a removed workspace changes nothing.
- While a workspace is removed its board still reads. Every write is refused with a message naming `runy workspace restore`: from the command line, from a console page, from a vm and from a checkout whose config names the id. A console page may trash and restore a workspace, recorded as the page's user. It cannot change sync.
- `restore` takes the mark out. With `--key` the workspace gets that ticket key, which it needs when another workspace has its own by now, see [Ticket identifiers](#ticket-identifiers).
- A removal and an edit made at the same time both stand: the edit is kept.
- A restore made after seeing the removal wins. When a restore and a removal are made without either having seen the other, every computer resolves them the same way.
- A removed document keeps syncing for 30 days. After that each daemon drops its own copy, and no snapshot is kept. A computer offered a document whose removal is older than 30 days does not keep it.
- After the drop a checkout whose config names the id is told that the workspace was removed and dropped, and to take the id out of its config. Nothing written there starts the workspace again under that id. With the id out of the config, `runy workspace create` makes a new one.
- The files of the checkouts are not touched.

`runy workspace ls` and `show` say when a workspace was removed, by whom and when it is dropped, see [cli.md](cli.md#runy-workspace).

### Trust

Pairing grants control, see [mesh.md](mesh.md#security). Documents follow the same line: any paired computer reads and writes every workspace document, and can trash or restore a workspace for the whole mesh. Updates from paired computers are checked as described in [Sync](#sync), which does not make them right: a peer can still write content that is valid and wrong.  (Unreleased) Changes made on a console page are checked by the daemon, see [the console board](#the-console-board). (Unreleased) A vm run with `daemon: true` reads every workspace its host holds, adds tickets and comments in any of them with `-w` and works on the tickets it claims, from the command line and from the console it serves: there is no per-vm grant yet, see [From a vm](#from-a-vm). Every paired computer stores every workspace's board and comments unencrypted. Secrets MUST NOT be written into a ticket. The only narrowing is `sync off`, which stops this daemon sending and taking one document.

## Files

(Unreleased) A workspace can hold files. This is the built part of [proposal 0002](../proposals/0002-workspace-files.md): files are stored on one computer, the workspace's file host, and travel to and from the other paired computers.

### The file host

A workspace's file host is one computer: the one the command runs on, or a paired computer. The document names it by the computer's identity in the mesh, with its host label kept as a hint, so renaming the computer leaves it the file host.

- `runy workspace files host` prints it, `runy workspace files host <computer>` sets it, and `--clear` removes it. `<computer>` is `this`, or the host label, the mesh name or the identity of this computer or of a paired computer. An unknown name is refused. A vm and a machine reached over ssh cannot be a file host.
- The console sets or clears it in the Files section of the workspace settings.
- While none is set, the first file added sets it to the computer that takes it, in the same change.
- Changing the file host affects new files only. The files already kept stay where they are until `runy workspace files migrate` moves them.
- `runy workspace show` prints the file host, with its state: `this computer`, `online`, `offline`, or `not paired` for a computer this one is not paired with.

### Records

The document holds one record per file, and never the bytes. A record has an identifier minted by the daemon that writes it, the sha256 of the bytes, the size, the type decided from the bytes, the name, the file host that holds the bytes, who added it and when, and, once it is deleted, when and by whom. A record whose file was moved to a new file host also has a move, see [Moving files to a new file host](#moving-files-to-a-new-file-host). A record is never removed: deleting a file marks it deleted, and a reference to it shows as removed.

A workspace holds at most 20,000 live records.

### Who may write what

- A console page may set or clear the file host. It never writes a record: it sends the file to its daemon, which stores it and writes the record.
- (Unreleased) A console page may delete files, by asking its daemon, which marks the record deleted as `runy file rm` does. The deletion is recorded as the page's user, whatever author the request names. A page of another site cannot ask for it, and the page of a vm is refused as the vm is.
- A vm may not set or clear the file host: `a machine cannot change a workspace's file host: do it on the host`. It may add and read files through its host, see [Files from a vm](#files-from-a-vm). It may not delete a file.
- An update from a paired computer may add records and mark them deleted. It may not remove a record, restore a deleted one or rewrite one.
- A workspace in the trash takes none of these changes.

### Limits

A file is at most 50 MiB, a workspace holds at most 5 GiB of files, and an upload is refused when it would leave the disk of the file host under 2 GiB free. The size is checked while the bytes arrive, whatever the client announced. A refused upload keeps nothing.

### References

(Unreleased) A ticket's description or comment refers to files and to other tickets with links of one scheme, `runy://`. The same rules are read by the daemon, the CLI and the console.

- **A file** is `runy://file/<id>`, written `![name](runy://file/<id>)` for an image and `[name](runy://file/<id>)` for anything else, where `<id>` is the file's record identifier. `runy file add` prints the reference to paste. It holds no workspace or computer, so it does not change if the file host does. The form written before, `runy-file:<id>`, is still read everywhere and is no longer written, so a file that only an old text refers to is kept.
- **A ticket** (a mention) is `[DSK-12](runy://ticket/<key>)`, where `<key>` is the ticket's stable key, which a renumbering leaves alone. The label is a hint of what the identifier was when the mention was written: readers show the ticket's current identifier and title.
- The scheme is read in lowercase only, wherever it stands in the text: in a link, an image, bare or inside other text. A file id is the 36 characters after the scheme, a UUID with hyphens, its hex digits in either case. A ticket key is the run of letters, digits, hyphens and underscores after the scheme. Anything else after the scheme is no reference. The label of a link plays no part in what is referred to.
- File references count inside code, so a file is kept when in doubt. Mentions do not: a mention inside a code span or a fenced code block is text.
- A mention is no relation between tickets: nothing but the text is stored. A ticket's "Mentioned in" is derived from the texts of the other tickets, archived ones included, and a ticket's mention of itself is left out.

On the command line `runy ticket add`, `edit`, `comment` and `done --comment` write mentions, see [cli.md](cli.md#runy-board-and-runy-ticket).

### How the console reads files

The console uploads a file with a request to `/files/<workspace>`, with the file as the body, its size announced and its name given, and reads it at `/files/<workspace>/<id>`, with `?download=1` to force a download.

- An upload needs the console's own origin and an announced size. A request from another site is refused, and a body without a size is refused.
- A file is served with the type decided from its bytes, never the one the client claimed. Only recognised raster images, audio, video and plain text that is clean UTF-8 are shown inline. Everything else, including SVG, HTML, XML and PDF, is a download.
- Every response forbids the browser from guessing the type, carries a content security policy that allows nothing to run and sandboxes the document, and allows only the same origin to use it. A read from another site is refused. A read with no fetch metadata, such as a link typed in the address bar or the command line, is allowed.
- A part of a file can be requested, and a repeat request is answered as not modified.
- A file over the limit is answered with 413, and a full workspace or disk with 507.

### Files from a vm

(Unreleased) Inside a vm run with `daemon: true`, `runy file add`, `get` and `ls` go to the host's daemon over the vm's link and act on the workspace of the checkout that declares the vm, or with `-w` on any workspace the host holds. The vm keeps no file and no copy. The host stores the file, or sends it to the workspace's file host, as for its own callers.

- A file a vm adds is recorded as added by the vm, `agent:vm@<machine>.<host>`, or `agent:<name>@<machine>.<host>` with `--as`. The host decides the part after `@` from the link.
- A vm may add files of at most 25 MiB each, and 500 MiB in a rolling day. The host counts this per vm, also when it passes the file on to another computer, including bytes it already held, and the count starts afresh when the host's daemon restarts. A refusal names the vm and the allowance. Reads have no allowance.
- `runy file add --ticket` from a vm appends to the description only of a ticket the vm holds. On another ticket it is refused before any byte is stored: `the ticket <ticket> is not claimed: claim it first`. With `--comment` it works on any ticket, and there is no fallback from the first form to the second.
- `runy file rm` from a vm is refused: `a machine cannot delete a file: do it on the host`.
- A vm cannot start a workspace's document by adding a file: `a machine cannot start a workspace's document: do it on the host`. When the workspace has a document and no file host yet, a vm's first upload makes the vm's host the file host.
- Each refusal exits 1, changes nothing and is journaled on the vm with its reason.
- A vm whose host runs a runy that does not serve files to its machines is told to upgrade runy on the host. A machine that is not a vm of the host is not served.

### Between computers

- A file added on a computer that is not the file host is sent to the file host, which stores it. The record is written only after the file host answers with the size and hash it stored. The uploading computer keeps a cached copy too.
- A file read on a computer that is not the file host is fetched once from the computer its record names, checked against the recorded hash while it is written into the cache folder, and served from the cached copy afterwards, also while the file host is away. A first read of a part of a file fetches the whole file.
- The file host serves a paired computer only for a workspace it holds with sync on. It refuses to take a file for a workspace in the trash, for one written by a newer runy, and for one whose copy on that computer names another file host. Its limits apply as for its own uploads. It serves a file only for a hash that a live record of that workspace names as held on that computer, so a deleted file is not served and a computer cannot test whether other bytes exist.
- A file host that is offline, not paired with this computer or on an older runy is a plain error that names it: `the file host <name> is offline: try again when it is connected, or choose another file host in the workspace settings`. Nothing is queued and no record is written. The file host's own refusals (a file over the limit, a full workspace or disk) are reported in its words. A transfer fails after 60 seconds without a byte moving.
- Reading works while the file host is away for the files a computer has already fetched or uploaded.

Known gaps: on a third computer a record can arrive before the file host has the bytes, and a read in that moment is refused and succeeds when repeated.

### Deleting files

(Unreleased) The file host deletes files nobody needs. This deletes data.

- **A reference.** A ticket refers to a file when its description or one of its comments refers to it in either form, see [References](#references). Archived tickets count. An artifact that is not removed refers to the file of each of its versions, and to those its comments refer to, whether or not it is attached to a ticket. The daemon and the console use the same rule.
- **Upgrade the file host first.** A file host on an earlier nightly that already deletes unreferred files does not know `runy://file/` and would delete a file that only a new reference names. One that does not know artifacts would delete a file that only an artifact refers to.
- **Files nothing refers to.** A live file that no ticket and no artifact refers to is deleted by its file host 7 days after the host first saw it unreferred, and never before the file is 7 days old. The host keeps that clock itself, across restarts. It starts over when the file is referred to again, when the host has not looked for more than a day, and when its clock went back. Deleting marks the record deleted, by `runy@<host>`, and removes the bytes unless another live record names them.
- **Bytes no live record names**, after a deletion with `runy file rm` or in the console, or for an upload whose record was never written, are removed 24 hours after the later of when they were stored and that deletion. Bytes removed by the sweep of unreferred files go with their record.
- **Never deleted or counted:** the files of a workspace in the trash (restoring it starts the clocks again), the files of a workspace a newer runy wrote, and an upload in flight.
- **A workspace dropped** after its trash grace takes its stored files with it, and every computer drops its cached copies of it.
- **When.** The file host checks everything when it starts and every hour, and a changed workspace a second after it changes. Each deletion is written to the daemon's log.
- Only the file host deletes. Another computer only ever removes its own cached copies. Nothing a paired computer or a vm asks for deletes anything.
- `runy file ls` on the file host marks an unreferred live file with when it will be deleted. Other computers show nothing, because the clock lives on the file host. `runy gc` lists what is due and what is deleted later, with its date and reason, and `runy gc --apply` deletes what is due and the stored files of workspaces the daemon does not hold. It never deletes before a grace has passed.
- Deleted records stay in the document, and nothing compacts them. The limit of 20,000 files counts live records only.

Worst cases: a reference written on a computer that stays offline for more than 7 days arrives to a file already deleted, and shows as removed. A file uploaded from another computer whose record does not reach the file host within 24 hours loses its bytes, and the record, when it arrives, cannot be read.

### Moving files to a new file host

(Unreleased) `runy workspace files migrate [--from <computer>] [--dry-run]` moves the live files that other computers hold to the file host. It is run on the file host: on another computer it is refused with a message that names the file host and says how to run it there, or to make this computer the file host first. It is also refused when no file host is set, inside a vm, and from a console page.

- It moves every live file held on another computer, or only those held on `--from`, which is a host label, a mesh name or an identity. `--dry-run` lists what would move and from where, and changes nothing.
- For each file, the bytes this computer already stores or has cached are used. Otherwise they are fetched from the computer that holds them, straight into the store, which checks the size and the hash and applies its limits. Only then is the record changed, one change per file. No ticket text changes: a reference names the file's id, which stays.
- A record keeps its first host and gains a move that names the new one, with when, by whom, and the file host setting it was made under. A move may name only the workspace's file host. A console page and a vm cannot make one, and an update from a paired computer that removes a move or moves a file elsewhere is refused. A computer running an older runy accepts the document, keeps seeing the first host, and reads the file from there while its bytes last.
- The computer a file moved from keeps serving it to paired computers while it has the bytes, and deletes them a day after the move. Bytes whose record names a computer this one is not paired with are kept, so a computer whose mesh identity changed deletes nothing it held.
- A source computer that is offline, not paired or on an older runy has its files skipped with the reason. The rest move, and the command exits 1. Running it again moves what is left. A file the store refuses, over a limit or because the disk is full, is reported as failed and is never half moved. A run with nothing left says so and exits 0.
- The output has one line for each file, `moved`, `would move`, `skipped` or `failed`, with the computer it came from and whether its bytes were fetched, taken from the cached copy or already here, and a summary line. The vm allowance does not apply, because a vm cannot run it.

### Where the bytes are kept

The file host keeps a workspace's files in its data folder, one folder per workspace, and in it one folder per file, named by the file's hash under two levels of folders made from the first four hex digits of the hash. A file is written under a temporary name, checked for its size and hash, and then moved into place whole, so a crash never leaves a half-written one. The same bytes added twice to a workspace are kept once. Two workspaces never share bytes. A computer that is not the file host keeps the files it fetched or uploaded in its cache folder, with no size limit, and `runy gc` lists the copies no live record needs, see [cli.md](cli.md#runy-gc).

### Not built yet

- There is no S3-compatible store.

## Artifacts

(Unreleased) An artifact is a named thing with versions that people read and judge, such as a plan an agent wants approved. This is the built part of [proposal 0003](../proposals/0003-artifacts.md). The commands are in [cli.md](cli.md#runy-artifact), and the pages in [Artifacts in the console](#artifacts-in-the-console).

An artifact belongs to the workspace and has an id (a UUID, version 7), a name, when and by whom it was created and, when it is removed, when and by whom, its versions, its comments, a verdict and a history. Names are not unique. A ticket has artifacts attached, and one artifact can be attached to several tickets. Attaching and detaching is recorded in the ticket's activity. An artifact attached to no ticket is kept until it is removed. A removed one shows on no ticket, and restoring it brings it back where it was attached.

### Versions of an artifact

- A version is added and never changed or removed. It has an id (`v-` and 8 characters), its author and time, the sha256 and size of its content, and an optional note of one line, at most 200 characters.
- A version's number is its place in the list, from 1. When two computers that were apart both added a version, both are kept in one order, the same everywhere. A number can then change. An id does not, and comments and verdicts name a version by it.
- Adding content equal to the latest version is refused: `plan.md: nothing changed since v1`. A diff of other commits is a new version even when its text is the same. (Unreleased) So is the same content when a file of the latest version was deleted: adding it again brings the content back.
- (Unreleased) A version can be the diff of two commits, which `runy artifact add --diff` makes. It records both by their full ids, the base being their merge base, and the branches or tags they were named by. The daemon records the commits it is told and does not check them.
- `runy artifact add` with a ticket adds a version to the artifact of that name attached to the ticket, or creates and attaches a new artifact. When two artifacts of that name are attached, which two computers apart can cause, it is refused and names their ids.

### Where the content is kept

- (Unreleased) **Every version** is a file of the workspace, see [Files](#files), under its limits and its errors. Its record is written in the same change as the version. So the file host has to be reachable to add a version, and to read one on a computer that has not read it before. A version that was read there, or added from there, is read again from the cached copy while the file host is away.
- **A text of an earlier runy**, a version of a `.md`, `.markdown` or `.txt` of at most 256 KiB, is in the workspace's document and is read from there. A later version of the same artifact is a file. The document keeps its history: such a text stays in it, on every computer that has the workspace, after the artifact is removed.
- The files of a removed artifact are deleted as any file nothing refers to, see [Deleting files](#deleting-files). An artifact restored after that has its versions and comments, and no content.
- **Upgrade the file host first.** An artifact that is a file needs a file host that knows artifacts, see [Deleting files](#deleting-files).
- A version is checked against its sha256 when it is read. One that cannot be rebuilt says why, and the artifact's other versions, the board and sync go on.

### The review

- The state is `requested`, `approved` or `changes`. It is the last verdict while that is about the latest version, and `requested` otherwise, so a new version asks for a review again unless it keeps the approval.
- (Unreleased) A version can be a log, a record of what happened, such as a [transcript](kinds/pipeline.md#transcripts). It asks for no review: without a verdict on it the state is `none`, shown as `no review asked`. The ticket's activity in the console has the first version of a log and not the later ones. Only runy adds logs. An older runy shows one as `requested`.
- (Unreleased) `runy artifact add --keep-approval "<why>"` adds a version for which the approval of the latest one still holds, after a rebase for example. An agent may say so, and a vm for an artifact it may add versions to; a verdict stays refused to them. It is refused unless a person approved the latest version, or an earlier one whose approval every version since keeps. The version records which one it follows and why, and the state stays `approved`. The approval ends with a request for changes, with a version that does not keep it, and when two computers that were apart each added a version. An older runy shows such a version as `requested`.
- A verdict is about the latest version. When the version that was read is not the latest any more, the verdict is refused: `plan.md has v2 since v1: the verdict is on the latest version, read it first`. Two verdicts given on computers that were apart end as one, the same everywhere, and the history has both.
- An agent (`agent:<name>`) asks for changes and is refused an approval: `an agent does not approve an artifact: a person does`.
- A verdict moves no ticket and changes nothing else.
- A comment has an id, an author, a time, a text and the version it is about. It is open while that version is the latest. Comments on an artifact are not comments of the ticket: `runy ticket show` prints the open ones under a heading of their own.

### Comments on a passage

A comment can be about a passage of its version. It then keeps a quote (the words, and the text before and after them: up to 64 characters each from the command line, at most 200 bytes each in the document), and the first and last line of the passage in the version's source. The words take at most 2,000 bytes: a longer passage is cut off at the end of a character, and its lines stay those of all of it.

The console quotes a Markdown text as it is read. `runy artifact comment --quote` quotes it as it is written. Both are placed in a formatted text by one rule, in which any run of whitespace counts as one space:

1. The words with the text before and after them are looked for, first as they are, then with the marks of Markdown left out on both sides. Where they are exactly once is the passage.
2. Otherwise the words alone are looked for in the same way, and have to be there exactly once.
3. Otherwise the passage is not placed. It is never guessed between several places.

In the version the comment was made on, a place outside its lines does not count, and when the words do not settle it the passage is its lines. In another version the lines mean nothing.

Not placed in another version are: words that were changed, words that are there several times while the text around them changed, and what is in the source and is not read, such as the address of a link, the fence of a code block or a comment in HTML.

### Stacks

(Unreleased) A version of an artifact may be a stack: a diff of 2 to 20 commits with a layer for each, the first commit first. Each layer has its own diff, comments and verdict, and the version has the diff of them all. The artifact is approved when every layer is, and changes are requested when they are of one. A verdict that names no layer is on all of them.

- A layer is known by its commit's title. In a new version it keeps a person's approval while it changes the same lines of the same files, wherever a rebase moved them and whatever the order of the layers.
- A layer that changes something else asks for a review again, unless `--keep-approval` says why not. A new or renamed one always asks.
- An approval does not pass between a stack and a single diff.
- A verdict on a layer of an earlier version counts for the latest when the layer changes the same in both, and is refused otherwise.
- An older runy shows a stack as a version that needs a newer one, and never as approved. Upgrade the file host first: an older one does not know that the layers refer to their files, see [Deleting files](#deleting-files).

### Limits of artifacts

A workspace holds at most 5,000 artifacts that are not removed. An artifact has at most 200 versions and 2,000 comments, and a ticket at most 50 artifacts attached. An update from a paired computer that is far over them is refused, as for tickets.

### Who may write artifacts

- A console page does not write artifacts in the document it sends. Its daemon makes such a change for it, by the page's own principal whatever the request names.
- An update from a paired computer may add artifacts, versions and comments, and may not remove or rewrite one that is there. A version, a comment's place or a verdict that only a newer runy understands is kept, and shown as needing a newer runy.
- A vm works on its host's artifacts, see [From a vm](#from-a-vm).
- A workspace in the trash takes none of these changes.

## Search

(Unreleased) The words of a workspace's tickets, comments and artifacts can be searched, with [`runy search`](cli.md#runy-search) and in the board's command menu. [Proposal 0025](../proposals/0025-search.md) has the reasons.

- Searched are the id, title, description and labels of every ticket, closed and archived ones too; every comment on a ticket; the name of every artifact that is not removed, the content of its latest version when that is text, at most the first 1 MiB, and the comments on it. Of HTML it is the text without the tags. Mentions are searched as they are shown.
- Every word has to match in one place: the ticket's own texts, one comment, or one artifact. Case does not matter.
- A word matches its other English forms, and the words it begins. A number matches only itself. One wrong letter is forgiven in a word of five letters or more when the word as written is found nowhere.
- What is written without a space, or between double quotes, is a phrase. A word in camelCase is found by its parts too. There are no operators.
- The best result comes first. A ticket whose id or number is searched for comes before all others. The order is otherwise not guaranteed.
- A search finds what is on the board when it is asked. The contents of artifacts are read by the first search that lacks them and may come after its answer, which says how many are missing. One that cannot be read, because the computer that has it does not answer, is tried again by a search at least 30 seconds later. Its artifact is found by name.
- Each computer searches its own copy of the board. Nothing of a search is stored in the document or on a disk.

## Claims

(Unreleased) A claim says who works on a ticket. It is a record on the ticket, not a lock.

A claim has a token (`c-` and 8 lowercase letters and digits), who made it (a principal, see [Who made a change](#who-made-a-change)), its custodian (the host label of the daemon that wrote it), the time, an optional note of one line (at most 200 characters) and the claims it superseded. Each claim has an attempt: its start, its end and an outcome. An outcome is `finished`, `failed`, `released`, `done`, `yielded`, `stolen`, `abandoned`, (Unreleased) `unrouted` (a take of a routing pipeline that was removed or no longer routes), or the text given to `runy ticket release --outcome`. An attempt carries no branch, worktree or pull request: those are the ticket's links.

### Holder and ready

The holder of a ticket is the claim made first. A claim made on another computer before the two met yields to it. The ticket's `holder` and `yielding` claims are shown by `runy ticket show` and in JSON.

A ticket is ready when it is in a column of kind `ready`, is not archived, has no holder and has no open blocker. An open blocker is a `blocked_by` ticket that is on the board and not closed.

### What frees a claim

A claim never ends because it is old. It ends when:

- its claimant releases it (`runy ticket release`, `runy ticket done`, (Unreleased) `cancel` or `duplicate`, the end of `runy ticket work`);
- someone steals it (`runy ticket claim --steal`, or Take over on the console). Any principal on a daemon or a console page can; a vm cannot. A steal deletes the claims it takes over, and their attempts end as `stolen`;
- its custodian daemon releases it: as `yielded` when another claim holds the ticket, as `stolen` when it is superseded and still there, and as `abandoned` when the claimant is a vm of that host that was deleted after the claim was made. (Unreleased) Only a deletion on purpose ends a claim: the vm's document removed, its pipeline retiring it, its checkout removed, or its machine renamed. A vm that is stopped, asleep, made again (`runy vm recreate`, a move to cheaper stock) or that the daemon does not find keeps its claims; before, a vm made again lost them. A claim of a vm its host no longer knows stays until someone takes the ticket over.

A claim whose custodian has left for good is freed only by a steal. A session that is killed without a chance to release keeps its claim until it is released or stolen.

### Races

On one daemon the second claim of a ticket fails with exit 75. On two computers that are apart, both claims succeed locally. After they sync the earlier claim holds the ticket, and ties are broken by token. The later one shows as yielding, its custodian removes it as `yielded`, a running `runy ticket work` for it stops and exits 77, and a later `done` or `release` by it exits 77. Claim times have a resolution of one second and trust the writers' clocks.

### Commands

The commands are in [cli.md](cli.md#claims): `ticket claim`, `release`, `next`, `work`, and `ticket done`, (Unreleased) `cancel` and `duplicate`, `ticket ls --ready|--mine`. `ticket next --claim` picks and claims in one commit, so two callers of one daemon never get the same ticket. The order of `next` is priority 1, 2, 3, then none, then column order, position and id.

### Takes of a pipeline

(Unreleased) A routing pipeline's take is a claim like any other, made by the hub in the name of the vm of the ticket's group. It is freed as any claim is: released or finished by a principal of the vm, stolen by a person, `abandoned` when the vm is deleted, and by the pipeline as `done` when the ticket is archived or moved to a column of kind `done`, as `cancelled` or `duplicate` when it is closed as that, or as `unrouted` when the pipeline is removed or loses its `group`. A pipeline that is only stopped keeps its takes. The name `runy` is the hub's own: `--as runy` is refused, on a host and in a vm alike, with ``the name `runy` is runy's own: choose another for --as``.

### Checks

A console page may add and release only its own claims and may take one over. An update from a paired computer may not rewrite an existing claim, or an attempt's who, custodian or start.

### The console

The board marks tickets ready, or blocked with a count. A ticket's page has a Claimed by row with Claim, Release and Take over, which asks for a confirmation. The `a` key and a command menu item claim the ticket. A Claimed by filter offers Anyone, Me, Nobody and each holder. The activity shows claim lines. Claim and release cannot be undone.

## From a vm

(Unreleased) A vm run with `daemon: true` works on the documents of its host, through its link to the host (see [machines.md](machines.md#what-the-remote-can-ask-of-the-hub)). The vm keeps no document of its own.

- `runy board`, `runy search`, `runy ticket ls|show|add|edit|mv|done|cancel|duplicate|comment|link|claim|release|next|work` and `runy workspace ls|show|id` inside the vm act on the host's document for the workspace of the checkout that declares the vm. `-w` names any workspace the host holds. An unknown one fails with `Workspace not found: <name>`.
- `runy workspace ls` lists checkouts by name only: their folders are the host's, so the JSON has `"cwd": ""`. `runy workspace id` prints the host's id, and its JSON is `{ "id", "config": null, "written": false }`.
- A write is recorded as the vm, `agent:vm@<machine>.<host>`, or `agent:<name>@<machine>.<host>` with `--as`. The host decides the part after `@`, and records a `human:` author that a vm sends as the vm: a vm cannot write as a person. `runy ticket ls --mine` in a vm lists the tickets that principal holds at this vm.
- A workspace in the trash refuses writes from a vm with the usual message naming `runy workspace restore`.
- The host refuses, with exit 1 and nothing changed: deleting a ticket, archiving or restoring an archived ticket, (Unreleased) setting, changing or clearing a ticket's `vm` link, its own included, or its `pipeline` link, adding a ticket with one, changing a workspace's title or key, making a workspace for a checkout of the host that has none, and starting the document of one that has none yet. The messages are `a machine cannot delete a ticket: do it on the host`, `a machine cannot archive a ticket: do it on the host`, `a machine cannot change the vm of a ticket: do it on the host`, `a machine cannot change a workspace's title: do it on the host` ``a machine cannot create a workspace (`runy workspace create`): do it on the host`` and `a machine cannot start a workspace's document: do it on the host`. Each is journaled on the vm as `machine <vm> asked to <what> over the hub (<host>): refused`.
- (Unreleased) While its pipeline has stages, a vm moves a ticket that the pipeline holds for it only with `runy ticket mv <ticket> next` and `back`. `next` is for a stage with an agent, `back` for a stage that has `back`. A move to a column is refused with the commands to use: ``DSK-57 moves by the stages of tickets: `runy ticket mv DSK-57 next` (to Human Review)``.
- (Unreleased) `next` is refused for a ticket that was sent back from a stage with `waits`, until there is a new version or a new approval by a person, see [Handing a ticket to another pipeline](kinds/pipeline.md#handing-a-ticket-to-another-pipeline).
- The CLI in a vm refuses `runy workspace create`, `trash`, `restore`, `sync` and `id --write`, with exit 1 and ``` `runy workspace trash` is run on the host: this vm works on the host's workspaces through its link```.
- Errors that start with `this vm keeps no workspace documents (its board is the host's), and `: `the host's runy <version> does not serve them to its machines: upgrade runy on the host`; `it has no link to the host: <path> is missing; the vm needs `daemon: true` on the host`; `the host could not be asked: <why>`. A machine that is not a vm gets `the host does not serve its workspace documents to this machine`.

A vm claims, releases and works as itself, with its host as custodian. It may add tickets and comment on any ticket. It may edit, move, link or finish only a ticket that a principal of that vm holds. Otherwise it is refused with `the ticket <t> is not claimed: claim it first`, or `the ticket <t> is held by <by>: claim it first`. A vm cannot steal: `a machine cannot take over someone else's claim: do it on the host`. Each refusal is journaled on the vm.

A vm adds, changes and removes the artifacts of the tickets it holds, attaches to such a ticket only an artifact a principal of that vm created, and comments on any artifact. It restores only an artifact that a principal of that vm removed (`plan.md was removed by human:sam@desk: a machine restores only what it removed itself`). It is refused an artifact on no ticket (`a machine adds an artifact to a ticket it holds: name the ticket with --ticket`) and any verdict (`a machine cannot give a verdict on an artifact: do it on the host`). What it adds counts towards its allowance for files, see [Files from a vm](#files-from-a-vm). `runy artifact wait` in a vm follows the host's board. Each refusal is journaled on the vm.

A daemon inside a vm refuses to start a document of its own. `runy -m <vm> ticket add` run on the host answers that the vm keeps no workspace documents, and to run the command in the vm without `-m` or on the host. `runy workspace show` in a vm says the host.

### The console in a vm

(Unreleased) The console served by the daemon inside a vm run with `daemon: true` shows the host's boards, through the vm's link, so the board looks as it does on the host.

- Its board page lists the workspaces the host holds and follows the host's document of the one it shows, updates included. The checkouts are named without their folders.
- The page writes as the vm itself, `agent:vm@<machine>.<host>`, whatever user runs the browser. Every write is checked by the host as a write of the vm from the command line is: the refusals and messages above apply unchanged, the page shows the host's message, and each refusal is journaled on the vm. A page in a vm cannot take over a claim, archive, restore or delete a ticket, or change the workspace's title, key or file host, or delete a file.
- A change shows on the page once the host has stored it. There is no undo or redo on such a page.
- Moving a workspace to the trash or restoring it is refused with `a machine cannot move a workspace to the trash or restore it: do it on the host`.
- Files uploaded on the page go to the host, as `runy file add` in the vm does: added by the vm and counted towards its allowance, see [Files from a vm](#files-from-a-vm). The page reads files from the host, by the rules of [How the console reads files](#how-the-console-reads-files).
- Only the page's requests go to the host. A caller of the vm daemon's API without a page, such as `runy -m <vm>` on the host, is answered as before.

There is no per-vm grant yet: every vm with `daemon: true` reads every workspace its host holds, adds tickets and comments in any of them, and claims tickets in any of them.

## A new workspace in the console

(Unreleased) New workspace… in the board's workspace menu, and on the board page while there is no workspace, opens a dialog with

- the name;
- the key of the tickets, which is the one the name gives until another is typed;
- the folder: one of this computer's checkouts that have no workspace, or none. For a repository and its git worktrees, which share one workspace, it is the repository.

Choosing a checkout without a workspace in the workspace menu opens the dialog with that folder picked. The workspace is made as `runy workspace create` makes it, recorded as the page's user, and its board opens. A refusal is said in the dialog.

Only the daemon's own console may make a workspace: a page opened at `runy.localhost` (the console's name under the daemon's base domain) or at a loopback address, which calls the address it was served from. On any other page the entry is not shown and the daemon refuses the call: on the console of a paired computer, of a vm or a dev server, and at the daemon's API name. The call writes a file that is committed with the repository. It names a registered checkout, never a path, writes only an id the daemon made, and never replaces one.

## The console board

(Unreleased) The console has a board page for a workspace's tickets, reached from the Stacks, Board and Mesh selector in the top bar. It shows the same board as `runy board`.

- The board takes the whole page: the resource tree is not shown, and the breadcrumb's first crumb leads back to it. The top bar holds the workspace switcher and the sync state after the breadcrumb, and undo, redo, the command menu, the shortcuts and New ticket before the page links. One row under the bar holds the view (Board, List or [Files](#the-files-tab)), the text filter, labels and archived.
- (Unreleased) The workspace switcher is a radio group of small icons, one for each workspace, with the name of the open one after them. An icon has two letters of the title on a colour of its own, and its tooltip is the title. Tab stops at the group once, the arrow keys go along it, and Enter or Space opens the workspace. The name opens a menu with the workspaces that do not fit in the bar, the folders without a workspace, the workspaces in the trash, New workspace… and Settings…. The open workspace always has its icon, and a bar without room for two icons has the name and its menu alone.
- Columns show their ticket counts and the column's kind as a status circle. A ticket shows its id, an avatar of the holder or else the creator (square for an agent), its title, priority bars, labels and the number of comments. The list view is flat rows in groups, each with a button to add a ticket.
- (Unreleased) In the list view the priority and the status of a row are buttons: each opens a menu that changes it, without opening the ticket. They are marks only on a board that takes no writes and on the muted row of a parent from another group. While a menu is open, the keys pressed in it are the menu's and not the board's shortcuts. When it closes, the row has the focus, so the next key is the board's again.
- (Unreleased) The menu that sets a priority is the same on a ticket's page, in the list view, in the composer and for several selected tickets. It lists the priorities with their bars and a digit each, `0` for none to `3`, and pressing the digit while the menu is open picks that priority. The ticket's own priority is checked, and picking it changes nothing. For several selected tickets none is checked. On a ticket's page `p` opens the menu, except on a board that takes no writes, and in a one-column page it opens the details that hold it.
- A ticket can be dragged within a column and between columns, and a new one is made in the composer, see [The composer](#the-composer). Several tickets can be selected to move or archive together. There are text and label filters and a list view. The text filter matches titles, the start of a stable key, or a whole number.
- A ticket opens as its own page, at `/board/<workspace>/<identifier>`. Other forms that name the ticket are replaced by the identifier. The top bar names the workspace and the ticket and has undo, redo, copy id, copy link, archive and delete. The page has the title as an editable heading, the description, the sub-tickets with an Add sub-ticket button that opens the composer, the tickets that mention this one under Mentioned in when there are any, and one timeline of comments and activity in time order with the comment box under it. Beside them are the properties: status, priority, labels, parent, blocked by, (Unreleased) VM, links, holder and creator. The description is edited in place and saved when the editor is left, and an archived ticket's description is read only; see [The editor](#the-editor). Below 900 px it is one column. Escape or the workspace crumb goes back to the board, which keeps its filter and scroll, and `j` and `k` step through the tickets of the column.
- (Unreleased) A ticket card with a `vm` link shows a small server mark, whose tooltip names the vm.
- (Unreleased) A card shows the name of the pipeline its ticket names, in the row of its labels; the computer is in the tooltip.
- (Unreleased) A card names the stage of its ticket after the pipeline.
- Undo and redo, a command menu and keyboard shortcuts are available.
- (Unreleased) The command menu lists under `Found in tickets and artifacts` what a [search](#search) finds for what is typed, from two characters on, after its commands and the tickets whose title matches. A row has the text around what was found, with the words marked, and opens the ticket, or the artifact on its page, at the comment when it was found in a comment on it. With a daemon that does not search there are no such rows. The commands and tickets of the menu are those that have the words typed.
- The board shows how many pages have it open. It does not show who they are.
- (Unreleased) The browser keeps a copy of a board it opened, unencrypted, for each address of the console apart. The next visit shows the board from it at once and downloads only what changed. The page takes no changes until the daemon has answered. While the daemon cannot be reached, the board, its tickets and its artifacts say that they are the ones last saved and may be old.
- (Unreleased) A copy is dropped, and the board loaded whole, when the daemon lacks something of it (it was restored from a backup), when it holds no document of the workspace, or when the copy does not read. It is deleted when the daemon says that the workspace is gone, also after it dropped the workspace at the end of its time in the trash, and when the board was not opened in that browser for 30 days, which is looked at when a board is opened there. A change that the daemon has not stored is never in a copy. A browser that keeps nothing loads the board whole each time.
- On a phone the board shows one column at a time under column tabs, and each ticket has a Move to control. There is no dragging on a phone and no list view. The bar there has the choice of Board and Files in a row of its own, and under it the filter, a button that opens the other filters, undo, redo and the command menu.

### The Pipeline property

(Unreleased) The ticket page's Pipeline property, beside VM, shows the ticket's `pipeline` link and changes it. The picker offers this computer's routing pipelines, each with its number of vms or `stopped`, those the other computers publish in the document, each with `on <computer>`, and None. While a pipeline holds the ticket for a vm the picker's entries are off, and it says which vm holds the ticket. A routed ticket's vm is shown as `dsk-57 (routed)`. The board marks a ticket that several routing pipelines select.

### The Stage property

(Unreleased) The ticket page's Stage property shows the stage and, for a ticket that was sent back, `Sent back from <stage>`. It is there for an open ticket that is in a stage or that its pipeline holds. The picker lists the stages in order. One behind a missing approval is off and says what it needs.

(Unreleased) Below the stage the property names the agent that works in it and the round: `reviewer works in it, round 2 of 2`, or `its 2 rounds are used up`. The picker names the agent of each stage.

### Factories

(Unreleased) A factory is the pipelines and machines that work together, on this computer and on every paired one, with the tickets of every board they serve. A pipeline or a machine belongs to the workspace its checkout is bound to, and workspaces whose boards one pipeline reads (`feed.board.workspaces`) are one factory, also through a board that two pipelines share. A checkout without a workspace is a factory of its own. A factory is listed while it has a pipeline, a machine, or a ticket the page says something of.

(Unreleased) A factory is called as the folder of its pipelines' checkout: `web` for `~/code/web`. With several folders it is the one whose pipeline reads the most boards, then the first by name. A checkout without a workspace is `<folder> on <computer>`, and a workspace that has only a board is called by the board's title. Two factories of one name have the title of their main board after it: `web (Acme)`.

(Unreleased) The Factory page shows one factory. Its address is `/factory/<factory>`: the id of its main workspace, which is that of the checkout whose pipeline reads the most boards, or `<checkout>@<computer>` for a checkout without a workspace. The id of any other of its workspaces opens it too. `/factory` opens the factory of what `?show=` names, else the one shown last in that browser, else the first that needs the person, else the first. With several factories the page then puts the factory in the address. With one factory the address stays `/factory`.

(Unreleased) The page's bar names the factory that is shown, after `Factory`. With several factories an icon for each stands before the name, as in the board's [workspace switcher](#the-console-board), those with a workspace first. The tooltip of an icon says how many of the factory's pieces need the person (`2 need you`) or else how many agents work (`3 at work`). The factories that do not fit are in a menu that the name opens, each with the same counts; with room for all of them there is no menu. Choosing one opens its address, so Back returns to the one before. The count in the bar and the lists of the page are of the shown factory only.

(Unreleased) A factory with several boards has a second switcher beside its name, with an icon for `All boards` and one for each board, which filters the page by one of them. The address keeps it: `?board=<workspace id>`. The filter narrows the tickets and what needs the person. Every pipeline and machine stays, and a machine that serves another board says so (`busy with Docs`). The counts in the bar and on the Factory's icon are of all boards, and when the filter hides something that needs the person the page links to it: `1 needs you on other boards`. A ticket's id has its board's title after it where the keys of two boards are the same.

(Unreleased) What needs the person in a factory that is not shown is not hidden: its icon in the bar carries a dot, or the name does when the factory is in the menu, the page has a link for each such factory (`2 need you in Notes`), and the number on the Factory's icon counts every factory.

(Unreleased) A paired computer that is being connected to or cannot be read is a row of the name's menu that cannot be chosen (`Connecting to studio…`, `studio cannot be read`), and the page says why its work is not shown. While a computer has not answered, the page says `Reading the pipelines…` where it would say that there is no pipeline, and it waits for that computer before it opens another factory than the one the address names or the one shown last. When the address names a factory that is not known and a computer cannot be reached, the page says `Nothing of this factory can be read now.` and keeps the menu; when every computer answered, it opens the default factory.

### Stages on the Factory page

(Unreleased) A pipeline with stages is drawn as them, after the columns its tickets are taken from. Each heading says who acts: the agent, `you approve <artifact>`, or `waits for <pipeline>`. A ticket says how long it is in the stage and whether it was sent back. A ticket with no stage stands in the first stage of its column. A pipeline without stages is drawn as the columns of the board.

(Unreleased) A card says the round of its ticket. The state on it is that of the stage's own agent, and the details list every agent of the vm. A stage that waits for a pipeline names it without its namespace where only one pipeline is called so.

### The VM property

(Unreleased) The ticket page's VM property shows the ticket's vm (see [A ticket's vm](#a-tickets-vm)) and changes it.

- A vm of this computer shows its name and how far it is: `creating` while it waits on its template's build, `starting`, `ready` once it runs and is ready, `failed` with the reason under it, `stopped`, or `gone` when this computer has no such vm. A button beside it opens the vm's page. A vm of another computer shows its name and `on <computer>`, and a bare name `(computer unknown)`.
- The property is a picker: the vms of this computer, each with its state and the number of tickets it serves that are not archived, then None and New VM…. Picking a vm moves the link to it, None clears it. New VM… is offered only to a ticket without a vm.
- New VM… opens the New VM dialog for the ticket: a choice of every `vm.template` this computer knows, the name (the ticket's identifier in lower case), the environment with `RUNY_TICKET` and `RUNY_TICKET_ID`, the branch (`RUNY_TICKET_BRANCH`: the ticket's `branch` link, else the identifier in lower case), memory and CPUs, all editable. It creates the vm and the link in one request, the same as `runy vm run --ticket`, stays on the ticket's page, and shows the daemon's message when it is refused.
- A vm's page lists the tickets it serves, each leading to the ticket's page. Deleting a vm that serves a ticket that is not closed is refused with the tickets named, and the same Delete then deletes it anyway and clears their links.
- On a phone the property is in the one column, and its controls are as tall as the neighbouring ones.

### The composer

(Unreleased) The composer is the only way to create a ticket in the console. It is a dialog over the board or the ticket page it was opened from, at `/board/<workspace>/new`; the address may set `column` and `parent`, and Back closes it. On a phone it fills the screen.

- It holds the title, the description in the same editor as the ticket page (with attachments and `@`), the column, priority, labels, parent and blocked by. The ticket is created in one change, so one undo removes it, and goes to the bottom of its column. Cmd or Ctrl and Enter creates it. Enter in the title moves to the description.
- It is opened by `c`, New ticket, the command menu, the + of a column or of a group in the list view (with that column set), and Add sub-ticket on a ticket's page (with the parent set).
- Create more keeps the properties for the next ticket and clears the title and description.
- Creating waits for the uploads to finish, and closing cancels them.
- A board that takes no writes (a workspace in the trash, or written by a newer runy) has no openers. Its address still opens the composer, which says why a ticket cannot be created.

(Unreleased) The composer has the same Pipeline picker as the ticket page. The picked pipeline is kept in the draft and with Create more.

A draft is kept for each workspace in that browser only, while there is a title or a description. Closing the composer keeps it, Discard drops it and closes, and creating drops it. What the button that opened the composer sets, or the address, wins over the draft.

### Mentions in the console

(Unreleased) Typing `@` at the start of a word in a description, a comment or the composer lists tickets by identifier, number and the starts of title words, at most 30. A ticket whose identifier or number is exactly what was typed comes first, then open tickets, closed ones and archived ones. Enter or Tab inserts the mention and Escape closes only the list. The ticket being written is not offered.

A mention shows its ticket's status, identifier and title as they are now. An archived ticket's mention is muted, and one whose ticket was removed shows its label struck out. A click opens the ticket, with a modifier key or the middle button in a new tab; while the text is being edited, a plain click selects the mention instead. In the Markdown source view `@DSK-12` stays text.

A ticket's page lists under Mentioned in the tickets that mention it, once each with where, open ones before archived ones. The section is shown when there are any. See [References](#references).

### The editor

(Unreleased) The description and the comment box of a ticket's page are a rich text editor over Markdown. Comments are shown as Markdown and written in the same editor, and posted with Cmd or Ctrl and Enter or the button; a refused comment stays in the box.

- Markdown is what is stored. Text that is opened and not edited is stored unchanged, an edit rewrites only the blocks it touches, and Markdown the editor does not model is shown as source and kept. A switch shows the Markdown itself.
- File references show as images and chips. A save that would lose a file reference nobody deleted is refused.
- Lists whose items hold fenced code are rich text. A pasted or dropped image gets a paragraph of its own.
- Escape leaves the editor first and the page second.
- The editor loads on demand, and the text shows as written until it has.

### Edits made at the same time

A description saved in the console is the change from the text as it was when editing started, merged line by line with what another computer, an agent or the CLI wrote meanwhile. Both sides' lines survive. A line both rewrote is kept in both versions, the other side's first, with no conflict markers, and a save that changes nothing writes nothing. While the text changes underneath, the page keeps the draft and says the changes will be merged when the editor is left.

### The workspace settings page

(Unreleased) The settings of a workspace are at `/board/<workspace>/settings`, opened from Settings in the workspace menu and Workspace settings in the command menu. The top bar steps back to the board, and so does Escape. A workspace in the trash, or written by a newer runy, has its controls disabled. Edits go through the board's changes, so undo and the save state work as on the board.

- **General:** the title, the ticket key with the key the title gives while none is stored, and the workspace id with a copy action.
- **Folders on this computer:** the folders whose commands use this board, read only. Each shows its path, with the name `-w` takes under it, or the name alone when the daemon gives no path. With no folder the section says so; the board can still be read and edited there. (Unreleased) It says how another folder joins the workspace, with the id for its config file and the content of a `.runy.json` for a folder without one, which has a copy action. The section is titled `Folders on <host>`, with the host label of the computer that serves the page, unless the page is opened at `runy.localhost` or a loopback address.
- **Sync:** whether this computer syncs the workspace and the state of each paired computer, read only, with the command that changes it.
- **Files:** the file host, as a choice between this computer, each paired computer and none, and one line with the number and the size of the files, which opens [the Files tab](#the-files-tab).
- **Danger zone:** move the workspace to the trash, and restore it.

### Attaching files

(Unreleased) On a ticket's page the description and the comment box take a pasted file, files dropped on them and a paperclip button.

- Each file is sent to the workspace's file host through this computer's daemon, at most two at a time, with its name, its size and a cancel button. A failure shows the daemon's message with a retry. A file over 50 MiB, and an empty one, is refused before it is sent.
- The reference is inserted at the caret, or appended.
- A comment shows the images it refers to in place and other files as chips with a download link. The description shows its files in its text only, as images and chips. A removed file shows as removed. The properties list every file the ticket refers to. Each file in that list, and in the Files tab, has a tile of one size before its name: a small preview of an image, an icon for any other file. The tile opens the file like the name does.
- (Unreleased) Two or more images that follow each other, with only spaces or line breaks between them, stand side by side in a grid of as many columns as fit, two on a phone. A single image shows as before.
- The first upload says which computer now stores the workspace's files, with a link to the settings.

### The Files tab

(Unreleased) The files of a workspace are a view of its board, beside Board and List, at `/board/<workspace>/files`. The workspace settings and the command menu lead there too. Back returns to what was shown before, and a ticket opened from the tab returns to the tab as it was left.

- It lists the live files, the newest first. They can be sorted by date, size or name, each both ways. Numbers in a name are compared as numbers.
- The bar has a search that matches a part of the name in either case, a filter by type (images, videos, text, other) and `Not used by a ticket`, which work together. Audio, and what the daemon serves only as a download, is among the others. A file only an artifact on no ticket refers to counts as not used by a ticket.
- Above the list stand the number and the size of the files the filters leave.
- A row has the file's tile, its name, its size, who added it and when, and the tickets that use it, as links; past three, the others are counted. A click on the name or the tile opens the file as on a ticket, in [the viewer](#the-file-viewer) where it can show it.
- A file's actions are Copy reference, Download and Delete. On a narrow screen they are in a menu, and the details stand under the name.
- Files are selected with the box of their row, a range with Shift, and all that the filters leave with the box above the list. Only files that are shown count as selected. Escape clears the selection.
- Delete asks first. The question says how many of the files a ticket still uses, and names the tickets of a single file. It also says when an artifact that is on no ticket uses one. Files are deleted one after the other, with the progress shown, also while another view or a ticket of the board is open. Leaving the board of the workspace stops it. When the daemon refuses one, the page says how many were deleted and why it stopped. A deletion cannot be undone, and the bytes go as in [Deleting files](#deleting-files).
- In a workspace that takes no changes the files can be read, and nothing can be selected or deleted.
- The tickets' keyboard shortcuts do nothing there. `/` goes to the search and `c` opens the composer.

### The file viewer

(Unreleased) A plain click on an attached image, video or audio file opens it in a viewer over the page. This works on an image shown in a comment, a video or audio chip, the ticket's attachment list and [the Files tab](#the-files-tab). A click with a modifier key or the middle button opens a new tab as before. Files the daemon does not show inline (text, SVG, HTML and anything unrecognised) keep their download.

- The viewer shows the file fitted to the window, an image never larger than its own size, with its name, size, who added it and when, Download, Open in new tab, and a position such as `2 of 5`.
- Left and Right, or the buttons, step through the ticket's viewable files in the order the ticket shows them: the description first, then the comments in order, each file once. They stop at the ends. In the Files tab they step through the viewable files of the list, as it is filtered and sorted. While a video or audio has focus the arrow keys seek it instead.
- Escape, a click on the backdrop and the close button close the viewer, and focus returns to what opened it. The address of the page does not change.
- Video and audio play from the file's address with the browser's controls, never on their own, and pause when stepped away from or closed.
- A file that fails to load says so with a download link. A file removed while the viewer is open shows as removed.
- On a phone the viewer fills the screen with its controls at the bottom.
- There is no zoom, and no preview of PDF or text.

### Artifacts in the console

(Unreleased) A ticket's page has an Artifacts section while the ticket has [artifacts](#artifacts) attached. Each row shows the name, the latest version's number, the state, the number of open comments, and who added the latest version and when. The row opens the artifact.

An artifact has a page of its own at `/board/<workspace>/artifact/<id>`. `?v=2` shows version 2, and without it the page shows the latest. `#<comment id>` opens the page at that comment. Back and Escape return to the ticket it was opened from, or to the first ticket that has it attached. (Unreleased) Opened from the Factory page they return there, and the breadcrumb has the ticket as a step between: `Factory / ACME-12 / change.diff`.

- The page shows the name, the state with who gave the verdict and when, the version shown with its author, time and note, and the tickets that have the artifact attached. A menu lists every version and switches to it.
- A Markdown text is shown formatted, and any other text as it is. An image, a video or an audio file is shown in the page. Anything else, HTML included, shows its name and a download with its size. A text over 1 MiB is a download too.
- (Unreleased) An artifact whose latest version records the commits it compares, or whose name ends in `.diff` or `.patch`, is shown as a diff: its files with their added and removed lines, each of which folds. Lockfiles, snapshots, generated files, files with more than 400 changed lines and files whose content was left out start folded, with the reason. A diff over 1 MiB is a download, and up to 8 MiB its files are listed. Text that does not read as a diff is shown as it is, with the reason.
- (Unreleased) The code in a diff is coloured by its language, which is told by the file's name. The colours come after the text and change nothing else: the text shown, copied and commented on is the diff's own. The highlighter is loaded when a diff is opened, and a language when lines of an open file in it come near the screen. Where it cannot be loaded, the language is unknown or a line is longer than 2,000 characters, the text stays plain. In Markdown only headings and code are coloured.
- A comment on a diff is on a line, a range of lines or a file. Its text begins with the place, `` `path:12-15` ``, followed by `(before the change)` when the numbers are of the old file, and an empty line.
- A later version of a diff is compared with the one the reader last commented on or judged, or else with the one whose approval it keeps: files that are the same are folded and marked. The browser remembers the files marked as viewed for as long as their changes stay the same.
- A version that keeps an approval is shown as approved, with who approved which version, who kept it and why. Changes can still be requested, and the version itself approved.
- (Unreleased) The page of a [stack](#stacks) shows one commit at a time, with the list of all commits and their states, and all of them as one diff. It opens on the first commit that waits for a review. A verdict and a comment are on the commit that is shown; after an approval the page goes on to the next commit that waits, and after the last it says that all are approved and land together. The view of all commits as one diff takes comments and no verdict. In a new version each commit says whether it is the same, changed or new, and whether it kept its approval. A commit of an earlier version can be judged there while the latest version has it with the same changes. The address takes `?layer=<number>` or `?layer=all`; a link to a comment opens the commit it is on.
- (Unreleased) A diff or a Markdown artifact can be read full screen: a view over the whole window, with one line that names the file, its position and the way out. On a phone the other controls are a bar over the text that hides on scrolling down and comes back on scrolling up, on a tap and at the end. There it begins by itself once a person reads into the text, unless they last left it by its button, which the browser remembers. On a wide window a button or `f` opens it. Each file of a diff ends with a button that marks it as viewed and goes to the next one not viewed. Back and Escape leave full screen before the page. On a phone, indentation shared by all lines of a hunk is not shown.
- A version added while the page is open does not replace the one that is read. The page says who added it, when and with what note, and offers to show it.
- Comments are on the version shown. They are listed by version, the latest version's first, in a column beside the content, or on a narrow screen in a sheet that opens from the bottom.
- In a Markdown text a comment can be about a [passage](#comments-on-a-passage). With a mouse, selected text gets a Comment button, and so does the block under the pointer, in the margin. With the keyboard, the button in the margin is reached with Tab and goes from block to block with the arrow keys. With a finger, a tap on a block or a selection puts the button in the bar at the bottom, and on a wide screen by the text. A block is a paragraph, a heading, an item of a list, a row of a table or a block of code. Links, mentions and files keep what a press on them does.
- The passage stays marked while the comment is written and is quoted over the box, where it can be dropped. The comment goes on the version the passage was read in, also when another version was added or is shown since.
- Passages with comments are tinted, and more strongly where several overlap. On a wide screen the comments on passages stand beside them and scroll with the text, and the ones on the whole artifact are under General. A press on a passage shows its comment and a press on a comment its passage. On a narrow screen a press on a passage opens its comments in the sheet, and a press on a comment's quote goes to the passage.
- A comment made on another version stands at its passage with the number of its version when the passage is found in the version shown. Otherwise it is listed under `Changed since v1` with its quote and a link to its version. Whether a comment is open does not depend on this.
- **Approve** and **Request changes** are offered on the latest version only, and the verdict names the version that was shown: when another one was added meanwhile it is refused, as in [The review](#the-review). Request changes asks for a comment, which may be left empty and is written together with the verdict.
- A write is sent once, however often a button is pressed, and is not tried again. The page says that it is being sent, then that it is written, until the board shows it. A write that is refused or not answered says so, and what was typed stays.
- A file whose computer is away says which computer has it, with a button that tries again. A version that needs a newer runy, one that cannot be rebuilt, a removed artifact, an unknown id and an unknown version each say so. A removed artifact takes no comment and no verdict.

The ticket's activity tells what happened to its artifacts since they were attached: versions, verdicts, and comments, with comments that follow each other told as one line that opens the first of them. These lines are read from the artifact and are not stored on the ticket.

A card on the board and a row in the list have a mark while an artifact of the ticket awaits a review.

### A workspace in the trash

A workspace in the trash shows a banner, `This workspace is in the trash: its board takes no changes.`, with who moved it there and when, when every computer drops its copy, and a Restore button. Writes are disabled, and the workspace switcher marks the workspace `in the trash`. `Move <title> to the trash...` in the switcher and the command menu asks for a confirmation that says the board stays readable, takes no changes on every paired computer, is dropped after 30 days unless restored, and that checkouts and files are not touched. A page may trash and restore a workspace, recorded as the page's user. It cannot change sync.

### The page keeps a copy

The page keeps its own copy of the workspace's document and changes it locally, so an edit shows at once. The daemon sends the document to the page from the version the page already has, and the page sends its changes back. The first time the board is opened the page downloads about 1 MB (compressed); until then the rest of the console does not load it.

A change from a page is kept by the daemon only when all of these hold:

- it is at most 1 MiB;
- it changes nothing but tickets, columns and the workspace title, and no ticket's artifacts;
- it adds no problem to the document;
- it keeps within the limits on a ticket's fields;
- it leaves the earlier times, comments, activity, claims and attempts as they were.

What a page adds is recorded as `human:<user>@<host>`, where `<user>` is the daemon's user and `<host>` its host label: whoever is at the browser. A refused change is reported on the page, and the board reloads from the daemon. A change the page asks its daemon to make instead of making it in its copy is recorded the same way: an author the request names is ignored.

The page of a checkout that belongs to no workspace has no board: it says so and names `runy workspace create` and the folder to run it in. It follows once the workspace is made.

### Undo

Undo writes the inverse change. Undoing a move leaves both moves in the ticket's activity. Comments and links cannot be undone. A deleted ticket can be restored only when the page's user wrote the whole ticket.

## Open questions

- Unspecified: whether a reference in a ticket's activity or title keeps a file: only descriptions and comments count.
- Unspecified: the exact text output of `runy board`, `runy ticket ls` and `runy ticket show`.
- Unspecified: a limit on the number of tickets.
- Unspecified: how the document's history grows. Nothing compacts it.
- Unspecified: how `-w` resolves a title equal to another workspace's checkout name (the proposal suggests the checkout name wins and the id always works).
- Unspecified: whether times a page writes are checked against the daemon's clock. They are not.
- Unspecified: dragging by keyboard and by touch on a page is untested, and the announcements a screen reader makes during a drag name raw ids.
- Unspecified: what the list shows for two peers that have the same name.
- Unspecified: a computer that was offline for longer than 30 days and never saw the removal brings the workspace back when it reconnects.
- Unspecified: a vm with `daemon: false` has no link, so a command that needs the host fails with the no-link error.
- Unspecified: a session killed without a chance to release keeps its claim until it is released or stolen.
- Unspecified: `runy ticket watch`, and attempts that record a branch, worktree or pull request, are not built.
- Proposed, not built: the runner (a resource that watches a board and starts vm instances per ticket), a per-vm grant for documents (`workspace: none|read|write`), `runy workspace export|import|revert|doctor|migrate`, and editing columns and labels. See [proposal 0001](../proposals/0001-workspace-documents.md).
