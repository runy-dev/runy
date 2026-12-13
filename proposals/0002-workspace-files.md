# 0002: Workspace files

## Summary

A workspace can hold files: a screenshot pasted into a ticket, a log an agent attaches to a comment, a recording dropped on the board. The bytes of a workspace's files are stored on one paired computer, the workspace's file host, which the workspace document names so every computer agrees on it. The document itself holds only a small record per file. Tickets and comments refer to a file by its record id, so moving files between computers never rewrites text. Every client (the console, the command line, a vm) talks only to its own daemon, which stores the bytes itself when it is the file host and passes them on to the file host when it is not. Files are shown by the console from its own origin under strict rules: images, audio, video and plain text inline, everything else as a download. The proposal also adds a workspace settings page to the console, where the file host is chosen.

## Motivation

A ticket is text today. A bug report wants a screenshot, a failing build wants its log, and an agent that finished a task wants to attach what it produced. The workspace document cannot carry them: it is replicated in full to every paired computer, a phone downloads it to open the board, and its history only grows. A few pasted images would make every computer pay for them forever.

Files also need a home that is not a vm. A vm is recreated, and a vm keeps no workspace documents. Picking one of the user's own computers, usually the one that is always on, gives the files a place to live that works with the rest of the mesh: `laptop` can paste a screenshot into a ticket and `desk` stores it.

The console needs a place to choose that computer, and it has nowhere to put settings that are not tickets. The workspace settings page this proposal adds is that place, and it gathers what is scattered today (the title, the ticket key, sync, removing the workspace).

## Behaviour

### Principles

- **File bytes never enter the workspace document.** The document holds a record per file: its hash, size, type, name, host, who added it and when. Nothing else of the file is in it.
- **Bytes are kept per workspace and named by their sha256.** The same bytes added to two workspaces are stored twice. A computer or vm that knows a hash from one workspace cannot use it to read or confirm a file of another.
- **Text refers to a file by its record id, not by hash or host.** Moving files between computers never rewrites a ticket or a comment.
- **Every client talks only to its own daemon.** The console, the command line and a vm (through its host) never address the file host directly. That daemon stores the bytes when it is the file host, and otherwise passes them on to it.
- **Other computers fetch through and keep a copy.** A daemon that is not the file host fetches a file from it when it is first needed, checks the bytes against the recorded hash, and keeps a cached copy. Cached copies are listed by `runy gc`.
- **The store is a plain blob store behind the file host.** An S3-compatible store can later be a backend of the file host's daemon without changing the document, the references or the clients. Its credentials are a runy secret held on that computer and are never written to the document.

### The file host

A workspace's file host is one paired computer, or the computer the command runs on. It is named in the workspace document, so every replica agrees on it, and the document names it in a way that survives a rename of the computer's host label. A vm cannot be a file host, and neither can a remote machine reached over ssh.

- While no host is set, the first upload sets it to the computer that takes the upload. The upload and the setting are one change, and the workspace settings page shows it.
- The host can be set or cleared at any time, from the command line and from the console. A vm cannot change it. A console page may, as it may change the workspace title and the ticket key.
- Setting a host that is neither this computer nor a paired one fails: `<name> is not this computer or a paired one`. A document that already names a host this computer is not paired with is still valid, and this computer shows the host as not paired with it.
- Changing the host affects new uploads only. Each file's record names the host that holds its bytes, so existing files keep working while their host is paired and reachable. `runy workspace files migrate` moves them, see [Migrating](#migrating).
- If the file host is forgotten, files that only it held cannot be read, except from a computer that holds a cached copy. Migrating on such a computer recovers them.

### Records and references

A file record has:

| field | meaning |
|---|---|
| id | an identifier minted by the daemon that writes the record. Several records may have the same hash |
| sha256 | the hash of the bytes, 64 hex characters |
| size | in bytes |
| type | the media type the file host decided on by looking at the bytes, not the one the client claimed |
| name | the display name, at most 255 characters, with path separators and control characters removed |
| host | the computer that holds the bytes |
| by, at | who added it and when, as for a comment |
| deleted | when and by whom, once the file is deleted |

Records are written by daemons. A console page cannot write one: it uploads through its daemon, which writes the record once the file host has acknowledged the hash and size. Records are never removed, only marked deleted.

A ticket description or a comment refers to a file with standard Markdown and a scheme of its own:

```
![screenshot.png](runy://file/<id>)
[build.log](runy://file/<id>)
```

The first form is an image, the second an attachment. The reference holds no workspace and no host: the workspace is the one of the ticket, and the record names the host. A reference to a deleted file shows as `file removed`. Until the console has an editor that shows the references inline, the ticket page shows an attachment strip under the description and under each comment, with thumbnails of the images.

The console's address for a file is relative and on the page's own origin: `/files/<workspace id>/<id>`, with `?download=1` to force a download. It does not depend on which computer is the file host.

### Uploading

An upload fails with a plain error when it cannot be completed. There is no queue.

- **From the console.** A page sends the file to its own daemon: paste, drop or the file picker, with progress. The page inserts the reference into the description or comment being written when the upload completes. A page that is open on `laptop` uploads to the daemon on `laptop`, which passes the bytes to `desk` when `desk` is the file host.
- **From the command line.** `runy file add <path>... [--ticket <TICKET> [--comment]]` uploads files and prints the reference lines. With `--ticket` the reference is appended to the ticket's description, or posted as a comment with `--comment`, in the same write.
- **From a vm.** `runy file add` inside a vm goes to the host's daemon over the vm's link, like the vm's other workspace commands, and then follows the same path. The vm keeps nothing. A write attached to a ticket follows the rules for vms in [spec/workspaces.md](../spec/workspaces.md#from-a-vm): a vm may comment on any ticket, and edit only a ticket it holds.
- **When the file host cannot be reached**, the upload fails: `the file host <name> is offline: try again when it is connected, or choose another file host in the workspace settings`. The console keeps the draft and the picked file, so trying again takes one click. Reading works for every file this computer has already fetched.

### Downloading and display

`runy file get <id|reference> [-o <path>]` writes a file out. The console shows a file at its address. The daemon that serves it looks the record up in its copy of the document and then reads the bytes from the first of these that has them: its own store, when it is the file host, or its cached copy. Otherwise it fetches them from the file host, checks them against the recorded hash, keeps the copy and serves it. A hash mismatch is an error and nothing is kept. A file that has not been fetched yet is served once it is whole. If the file host is offline the console shows `on <name>, offline` with a retry.

Files are immutable under their id, so they are served with a long cache lifetime and an entity tag, and a client's repeat request is answered as not modified. A request for a part of a file is answered with that part, which video and audio need.

**Safety on the console's origin.** A file a user adds is untrusted content on the origin that also serves the console, which can call the daemon's API. The rules are:

- Only recognised raster images (PNG, JPEG, GIF, WebP, AVIF), video (MP4, WebM), audio (MP3, Ogg, WAV, WebM) and plain text are shown inline. Everything else is a download, including SVG, HTML and PDF. A download is sent as an opaque binary type with its file name.
- The type used is the one the file host decided on from the bytes, never the client's claim. Content type sniffing by the browser is turned off.
- Every file response carries a content security policy that allows nothing to run and sandboxes the document.
- A request that comes from another site is refused, so another site cannot embed a file or test whether it exists. A request typed in the address bar, or made by the command line, is allowed.

### Limits

These are settings of the file host's daemon, shown read-only in the console. The values are the defaults.

| limit | default |
|---|---|
| per file | 50 MiB |
| per workspace, on the host | 5 GiB |
| free disk the host keeps | an upload is refused when the host would be left with under 2 GiB free |
| per file, from a vm | 25 MiB |
| per vm, per day | 500 MiB |

The per file limit is enforced while the bytes arrive, whatever the client said about the size. A refusal says which limit it was and what it is. A vm's refusal is also written to the vm's journal. A vm cannot delete a file, change the file host or migrate.

An update from a console page or a paired computer is checked for the shape of its file records like other content: a record with a hash that is not 64 hex characters, or a negative size, is refused. A record that names an unknown host is let through, so a forgotten computer does not stop sync.

### Deleting files

- A file that no ticket refers to is deleted by the file host 7 days after it stopped being referred to. A ticket refers to a file when its description or one of its comments contains the reference. Archived tickets still refer to their files. The delay covers a file pasted and not yet saved, an undone edit, and an edit that has not synced yet.
- A file in a comment lives as long as its ticket, because comments cannot be edited or removed. Deleting a ticket frees its files.
- `runy file rm <id>` and the console delete a file at once, whatever still refers to it. The text keeps the reference, which shows `file removed`.
- The bytes are removed once no live record of that workspace has the same hash.
- A workspace in the trash keeps its files and refuses uploads like every other write. When every computer drops the workspace after its trash grace, the file host removes its files, and other computers remove their cached copies.
- `runy gc` lists cached copies of files and the files of a workspace the daemon no longer knows. It does not delete the latter silently.

### Migrating

`runy workspace files migrate [--from <computer>]`, run on the new file host, fetches every file whose record names the old host, checks it, stores it, and rewrites the record's host. It can use a cached copy of a file that matches the hash. The workspace settings page shows how many files, and how many bytes, are still on another computer, and whether that computer is online. Migrating takes no other action: references and addresses do not change.

### Commands

```
runy file add <path>... [-w <workspace>] [--ticket <TICKET> [--comment]] [--as <name>]
runy file get <id|reference> [-o <path>]
runy file ls [-w <workspace>] [--unreferenced] [--format text|json]
runy file rm <id>...

runy workspace files host [<computer>|this|--clear]      # print or set the file host
runy workspace files migrate [--from <computer>]         # move files held elsewhere to the file host
```

`-w`, `--as`, `--format json`, `-m` and `--host` work as for the other workspace commands, see [spec/cli.md](../spec/cli.md). `runy workspace show` prints the file host, its state, and the files and bytes held on it.

### The workspace settings page

The console gets a settings page for a workspace, opened from the workspace menu and the command menu. It replaces the Ticket key entry of the menu, which becomes a section of the page. It has these sections:

1. **General.** The title, the ticket key (with the title it comes from while none is set), the workspace id with a copy action, and the checkouts on this computer.
2. **Sync.** Whether sync is on for this computer, with the command that changes it, and each peer with its state. Sync stays a command line setting, because it decides what leaves this computer.
3. **Danger zone.** Move the workspace to the trash, or restore it, with the same confirmation as the board.
4. **Files** (added with the file stages). The file host: a choice of this computer and each paired computer with its state, or none. Usage on the file host, its limits, the files still on other computers with the way to migrate them, and the cached copies on this computer.

A columns section is a later addition and is not part of this proposal.

### Later: an S3-compatible store

The file host's daemon can later keep its bytes in an S3-compatible bucket instead of its own disk. That is a setting of that daemon: the endpoint, the bucket, a prefix and the name of a runy secret that holds the credentials. The workspace document, the references, the addresses, the vm and the console do not change, and the credentials stay on one computer. Because bytes are named by their hash, a repeated upload is harmless. The cost is the same as for a local disk: the file host must be online to upload and to read files that are not yet cached. A mode where any computer that holds the credentials uploads directly to the bucket is possible later and adds a new kind of host to the record.

### Trust

Files follow the reach of the document: whoever may read a workspace's board may read its files, and nobody else. A paired computer can already run commands on its peers, see [spec/mesh.md](../spec/mesh.md#security), so the quotas protect against accidents and broken writers, not against a hostile paired computer. The file host serves bytes to a paired computer only for a live file record of a workspace it holds and syncs, whose record names the file host. A client names a record id in a workspace, never a hash. A workspace with sync off on the file host is not served to other computers.

Files are not encrypted at rest on the file host or in the caches, as the workspace document is not. A paired computer that has fetched a file keeps it. Secrets MUST NOT be put in a file attached to a ticket.

### Staged delivery

| stage | ships |
|---|---|
| 1 | the workspace settings page with what exists today: general, sync (read-only with the command), the danger zone, and the menu entries |
| 2 | file records and the file host setting in the document, `runy workspace files host`, the checks on page, vm and peer updates, and the file host in `workspace show` |
| 3 | upload and download on the file host itself: the store, limits, type detection and the serving rules, `runy file add|get|ls|rm` |
| 4 | the console: paste, drop and picker uploads, the references, the attachment strip, and the Files section of the settings page |
| 5 | across the mesh: upload through a daemon that is not the file host, fetch through with a verified cached copy, the offline errors and the `runy gc` listing |
| 6 | vms: upload and read through the host's daemon, with the vm limits, journaling and refusals |
| 7 | deletion: the sweep of unreferenced files, removal with a workspace, and the leftovers listing |
| 8 | `runy workspace files migrate` and the settings page's list of files on other computers |
| 9 | an S3-compatible backend of the file host |

Stages 1 and 2 are independent. A stage ships only with the earlier stages it needs.

### Deliberately left out

- **Queued uploads.** An upload that cannot reach the file host fails. A queue needs a pending state for a file the other computers cannot see, and a rule for what happens to it.
- **Replication to several computers.** A file has one host. Computers that read a file keep a cached copy, which is not a replica.
- **Encryption at rest.** Files follow the document.
- **Sharing outside the mesh.** A file is reachable only by computers and vms of the workspace's mesh. There are no public links.
- **A file origin of its own.** See [Alternatives](#alternatives).
- **Editing a file**, or versions of one. A file is replaced by adding another and changing the text.
- **Cross-workspace storage and deduplication.**

## Compatibility

- A workspace with no files is unchanged. The `files` records and the host setting are added to the document the first time they are used, and a workspace that never uses them has the same document as before.
- A computer running a runy older than this feature keeps relaying the document and ignores what it does not understand, as for any new part of the document. It shows the references as plain text. It cannot upload, serve or fetch files, and it is not a file host.
- A computer that is not the file host and runs an older runy cannot show a file that only the host has.
- A ticket that contains a `runy://file/` reference on a computer without this feature shows the text as written.
- Files can only be added on a computer that knows the feature, so no existing file or reference is affected.

## Alternatives

- **Put the bytes in the document.** Simplest, and every computer would have every file. It makes the document, its history and every page download grow with each screenshot, forever, and the history cannot shrink.
- **Replicate every file to every paired computer.** Reads never wait and files survive a computer being lost, at the cost of every computer storing everything, including small ones, and a transfer of large content to each paired computer. One host with fetched copies is the smaller step and does not close the door to replication.
- **A vm or a remote machine as the file host.** A vm is recreated and keeps no workspace documents, and a machine reached over ssh is one hop away, so other computers cannot reach it. A paired computer that is always on does the job.
- **No host until someone picks one.** Stricter, and it adds a step to the first upload for no safety gain. The first upload sets it, and the settings page shows it.
- **Queue uploads while the host is offline.** Convenient and costly: a pending record, a pusher in the background, and files that some computers can see and others cannot. A plain error first, and a queue can be added without changing stored data.
- **Move files automatically when the host changes.** It may move gigabytes without being asked. An explicit command is predictable, and an automatic option can be added.
- **Share bytes across workspaces by hash.** It saves disk. It lets a member of one workspace test whether a file exists in another, and dropping a workspace is no longer removing a folder.
- **Reference a file by its hash.** A reference would then show whether some content exists and would need the host's name or to be rewritten when files move. A record id inside one workspace does neither.
- **Serve files from a separate origin.** It isolates files from the console completely. It breaks the console served over https, which would load images over http from a name of the daemon, and it needs the origin policy to be taught about the new name. The console's own origin with the rules above is the smaller first version.
- **Let a console page write the records.** It saves the page a round trip, and it lets a page forge a record that names another computer's file. The daemon writes the record after the file host has acknowledged the hash and size.

## Open questions

1. **Setting names.** What the limits are called, whether they live in a file or in a command, and how they are shown in the console. This proposal fixes their defaults only.
2. **Where cached copies stop.** A cap on the cache of fetched files on a computer, and who can clear it. A cap of a few GiB with the oldest removed first is proposed.
3. **The number of records.** Each record adds a few hundred bytes to the document and is never removed. A limit on live records per workspace is proposed, for example 20,000, and the right number is open.
4. **Names.** Whether a file can be renamed, and whether two files with the same name in one ticket are told apart.
5. **Hosts that cannot be reached for a long time.** A file whose only copy is on a forgotten computer is unreadable. Whether the settings page should warn before a computer is forgotten is open.
6. **What a ticket link on upload does for a vm** when the vm does not hold the ticket: it can add a comment, and cannot change the description. Whether `--ticket` without `--comment` should then fall back to a comment is open.
7. **Large uploads through proxies.** Something that carries the console over the internet may limit the size of a request. The default limit of 50 MiB is chosen to fit common limits, and whether it should be lower for the console than for the command line is open.
8. **Files of a workspace with sync off on the file host.** The proposal does not serve them to other computers. What the settings page should say to a computer that cannot fetch them is open.

## Status

Draft (2026-12-13). Stages 1 (the workspace settings page), 2 (file records and the file host setting in the document), 3 (storage, and upload and download on the file host, with `runy file add|get|ls|rm` and the console's file routes), 4 (the console's attaching of files), 5 (files between paired computers, with the cached copies and their listing in `runy gc`) 6 (a vm adds and reads its host's files) 7 (deletion of files nobody needs) and 8 (migrate) are in the nightly channel, described in [spec/workspaces.md](../spec/workspaces.md#files) and [spec/cli.md](../spec/cli.md#runy-file). Stage 9 (an S3 backend) is not built.

Where the built stages differ from the text above:

- A file's bytes are kept in a folder of its own, under two levels of folders made from the first four hex digits of its hash, so that files made from an original, such as thumbnails, can sit beside it.
- A record's identifier is a UUID (version 7). A workspace holds at most 20,000 live records, an update from a computer that breaks it is refused, and the number is no longer open.
- `runy file ls` has `--all` for deleted files and no `--unreferenced`. `runy file add` has `--name` for one file. `runy file rm` marks files deleted and their bytes are removed 24 hours later unless another live record names them.
- A file added on a computer that is not the file host is sent to it, and its record is written once the file host has confirmed the size and hash it stored. The hash follows the bytes while they are sent, where the proposal announces it first. The uploader keeps a cached copy of the file it sent.
- A file host serves a paired computer a file only if a live record of that workspace names it as held there. A deleted file is not served to other computers.
- The cache of fetched files has no size cap, and `runy gc` lists, and with `--apply` removes, the copies of a workspace the computer no longer holds and of files no live record names. A first read of a part of a file fetches the whole file.
- A transfer fails after 60 seconds without a byte moving, and a host that is offline, not paired or on an older runy is a plain error naming it. Nothing is queued.
- A vm adds and reads files through its host with `runy file add|get|ls`. A vm's `--ticket` without `--comment` on a ticket it does not hold is refused before any byte is stored, with no fallback to a comment, which closes open question 6. `runy file rm` and setting the file host are refused in a vm. The vm limits (25 MiB a file, 500 MiB a day) are kept in memory on the host and start afresh when its daemon restarts. A vm cannot start a document by adding a file, and the vm's first upload on a workspace with no file host makes its host the file host.
- The console's upload route needs the console's own origin and an announced size, and answers 413 for a file over the limit and 507 for a full workspace or disk. The console takes pasted and dropped files and has a paperclip button, with at most two uploads at a time, on the ticket's description and comment box.
- The file host is named by the computer's identity in the mesh with its label as a hint. `runy workspace files host` takes `this`, a host label, a mesh name or an identity. `runy workspace show` prints the file host and its state.
- The sweep's clock is kept by the file host, counted from when it first saw a file unreferred and never before the file is 7 days old, where the proposal counts from when the file stopped being referred to. It starts over when the file is referred to again, when the host has not looked for more than a day, or when its clock went back. Bytes no live record names are removed 24 hours after the later of their storing and the deletion.
- A reference is `runy://file/<id>`, and the form the proposal used, `runy-file:<id>`, is still read; both are read in lowercase scheme only, anywhere in a description or a comment, code included, and archived tickets count. The daemon and the console use the same rule. `runy file ls` marks an unreferred file on the file host with its deletion time, and `runy gc` lists what is due and what is deleted later. A workspace in the trash is not swept.
- A record keeps its first host and gains a move that names the new one, with when, by whom and under which file host setting, instead of the record's host being rewritten. An older runy keeps reading the first host while the old bytes last. A move may name only the workspace's file host.
- `runy workspace files migrate` runs only on the file host, and is refused elsewhere, with no file host, in a vm and from the console. It uses bytes already stored or cached, otherwise fetches them into the store, and changes the record only then. The computer a file moved from keeps serving it and deletes its bytes a day after the move, keeping bytes whose record names a computer it is not paired with. A source that cannot be reached is skipped with the reason and the command exits 1.
- The S3 backend is not built.
