# 0001: Workspace documents and a board

## Summary

A workspace becomes a shared identity with one replicated document. Each computer attaches folders (checkouts) to it, and every paired daemon keeps a full replica of the document, so the same workspace has the same state on every computer. The first content of the document is a board: columns of tickets that people and agents create, claim, move and complete, from the command line or from the console, on a desktop or a phone. A vm reaches the board of its hub through the existing link. The document is a CRDT (a data structure that merges concurrent edits without a central server), and the design uses the [Loro](https://loro.dev) library for it.

## Motivation

Today a workspace is a folder registered with one daemon. The same repository checked out on `desk`, on `laptop` and in the `sandbox` vm is three unrelated workspaces, and nothing in runy is shared between them except what the mesh routes. Work that should be visible everywhere has no home: what is to be done, who is doing it, on which machine, with which branch.

This matters most when agents do the work. An agent in a vm needs a list of work it can take, a way to say it took a ticket so another agent does not, and a place to record its branch, its vm and its result. A person on a phone needs to see and reorder that list. The work to do should live next to the machinery that does it, and keep working when computers are offline.

## Behaviour

### Model

- A workspace is a shared identity with one id, such as `ws_4k7m2q9x1a8c` (`ws_` followed by 12 base32 characters), and a title (by default the folder name).
- A checkout is a folder attached to a workspace on one daemon. It is what runy calls a workspace today: it has its name (`app-1a4ag14u`), namespaces, sources, journals and routed names. Nothing about checkouts changes. Routed names keep the folder label, `-w app` still resolves a checkout, and a worktree is still a child checkout. User-facing text starts saying "checkout" where it means the folder.
- A checkout is bound to a workspace by an id in the workspace's config file, `.runy.json`:

  ```json
  { "id": "ws_4k7m2q9x1a8c" }
  ```

  The file is committed, so every clone, worktree and vm checkout of the repository is the same workspace with no pairing step. For a root without a config, or a config without `id`, the daemon mints an id on the first board write and remembers it. `runy workspace id --write` puts it into the config.
- Every daemon in a mesh keeps a full replica of the document of every workspace it has heard of, whether or not it has a checkout of it. On `laptop`, the workspaces of `desk` show up with their board and no resources.
- A vm does not hold a replica. Its CLI reaches the hub's replica through the link, see [VMs and agents](#vms-and-agents).

```
   desk (daemon, hub)  <----->  laptop (daemon)  <----->  studio (daemon)
   replicas: app, blog          replicas: app, blog        replicas: app, blog
   checkouts: app (+worktree),  checkouts: app             checkouts: none
              blog
     |
     +-- sandbox (vm, guest daemon): no replica
         `runy ticket ...` reaches desk's replica through the link
```

`studio` is not paired with `desk`: it gets the `app` workspace through `laptop`.

### The board

The board is the first section of the workspace document. Other sections (notes, agent memory, pointers to task runs) are possible later and are not part of this proposal.

**Columns.** Each column has a title, a `kind` and a position. The kinds are `backlog`, `ready`, `doing`, `review` and `done`. Agents key on the kind. People rename the title. A workspace with no stored columns shows these five by default. Defaults are not written into the document, so two daemons opening a fresh workspace do not each write them.

**Tickets.** A ticket has:

| field | meaning |
|---|---|
| id | `t-` followed by 5 base32 characters, minted by the creating daemon. The CLI accepts any unique prefix. Ids are not sequential, because sequential numbers collide when computers are partitioned |
| title | text |
| body | Markdown, edited collaboratively |
| column | the column id |
| position | an order within any column |
| labels | a set of names |
| priority | 0 to 3 |
| parent | a ticket id, for subtasks |
| blocked by | a set of ticket ids |
| on | an optional hint for runners: `{ host?, machine?, template? }` |
| created, archived | when and by whom |
| claims | who has taken the ticket, see below |
| attempts | one record per try: who, branch, worktree, vm, pull request, task run, start, end, outcome |
| comments | a list of `{ id, at, by, text }` |
| activity | the visible history: created, claimed, moved, and so on |

Moving a ticket sets its column and position. When two computers move one ticket concurrently to different columns, they converge on one column, never two copies.

**Principals.** Every change records who made it, as a string such as `human:alice@laptop`, `agent:claude@sandbox.desk` or `machine:sandbox@desk`. The daemon stamps it. A guest does not choose it freely.

**Claims.** A claim is a record on a ticket, not a lock. Concurrent claims made while computers are partitioned both survive the merge. The holder is a pure function of the ticket's claims:

1. a claim named in another live claim's `supersedes` list is dropped;
2. of the rest, the holder is the claim with the smallest `(time, token)`;
3. the others are yielding: the ticket shows them, and their owners release them.

A claim stores `by`, the owning daemon (`custodian`), `at`, `supersedes` and an optional note. Releasing a claim deletes it and closes its attempt with an outcome. The claiming daemon is the custodian: it releases the claim when the session that holds it ends. No other computer expires a claim by its own clock. Anyone else needs an explicit steal.

Attempts record the branch, worktree, vm, pull request and task run of one try.

**Presence.** Who is viewing a ticket, and a claim's live progress text (for example "running tests"), are shown beside the document and never enter its history. Presence is advisory: nothing that changes the document depends on it.

### Commands

New commands follow the noun-verb grammar and the addressing flags of [spec/cli.md](../spec/cli.md). `-w` also accepts a workspace id, a title or a unique prefix, and may name a workspace with no checkout on this computer. Without `-w`, the workspace is the one of the checkout the current directory is in. `--host` and `-m` work as everywhere and are rarely needed, because the local daemon has the replica.

```
runy workspace ls [--format text|json]           # id, title, checkouts here, tickets ready/doing, sync per peer
runy workspace show [-w] [--document]            # replicas, size, versions, problems. --document prints the JSON value
runy workspace id [--write]                      # print the id. --write puts it in .runy.json
runy workspace sync [on|off] [-w]                # keep this workspace's document on this daemon only
runy workspace forget <id>                       # delete the workspace everywhere
runy workspace export|import <file> [-w]         # a snapshot file
runy workspace revert --to <time|version> [-w]   # undo changes by writing new ones
runy workspace doctor [--fix] [-w]               # list malformed content. --fix writes repairs
runy workspace migrate                           # an explicit, numbered format upgrade
runy workspace rm <name> [--purge]               # unchanged: removes a checkout

runy board [-w] [--format text|json]             # the columns with their tickets
runy board column add <title> --kind <kind> [--after <column>] | mv | rename | rm

runy ticket add <title> [-d <text>|-d -] [--column <c>] [--label <l>]... [--priority n]
              [--parent <ticket>] [--blocked-by <ticket>]... [--top|--after <ticket>]
runy ticket ls [--column <c>|--kind <k>] [--ready] [--mine] [--label <l>] [--all] [--format text|json]
runy ticket show <ticket> [--format text|json]
runy ticket edit <ticket> [--title t] [-d -] [--label +x] [--label -y] [--priority n]
runy ticket mv <ticket> <column> [--top|--bottom|--before <ticket>|--after <ticket>]
runy ticket claim <ticket> [--as <name>] [--steal]
runy ticket release <ticket> [--outcome <text>]
runy ticket done <ticket> [-m <comment>]             # release as done and move to the first done column
runy ticket comment <ticket> <text>|-
runy ticket link <ticket> [--branch b] [--pr url] [--worktree w] [--vm name]
runy ticket next [--label <l>]... [--wait] [--claim] [--format json]
runy ticket work <ticket>|--next [filters] [--as <name>] -- <command...>
runy ticket watch [filters] [--format json]        # one JSON event per line
runy ticket archive|rm <ticket>
```

Meaning:

- `runy workspace forget` deletes a workspace by tombstone, see [Sync](#sync). `runy workspace revert` produces ordinary new changes, so history is kept. `runy workspace doctor` lists tickets with a missing title, an unknown column, a malformed claim and similar, and does not repair them unless `--fix` is given.
- `runy ticket next --wait --claim --label agent --format json` blocks until a ticket in a `ready` column matches, is unblocked and unclaimed, claims it on the daemon it talks to and prints it. It exits 75 when there is none and `--wait` is not given.
- `runy ticket work` is the session form. It claims the ticket, holds the claim for as long as the command runs, and sets `RUNY_WORKSPACE`, `RUNY_CARD` and `RUNY_CLAIM` in the command's environment. On exit 0 it releases with the outcome `finished` and moves the ticket to the first `review` column (`--done` for `done`). On a non-zero exit it releases with `failed` and comments the exit code. If the claim is lost while the command runs (it yielded after a merge, or a person stole it), the command gets `SIGTERM` and `ticket work` exits 77.
- Exit codes follow `runy task`: 69 daemon or hub lost, 75 nothing or busy, 77 refused or claim lost.
- `--format json` is available everywhere. `ticket show` returns the ticket with `holder`, `yielding`, `attempts` and `comments`.

A typical agent session in a vm:

```sh
ticket=$(runy ticket next --wait --claim --label agent --format json | jq -r .id)
runy ticket show "$ticket" --format json
git switch -c "ticket/$ticket"
runy ticket link "$ticket" --branch "ticket/$ticket"
# ... work ...
runy ticket comment "$ticket" "PR opened: $url"
runy ticket link "$ticket" --pr "$url"
runy ticket done "$ticket"
# or all of it as one supervised session:
runy ticket work --next --label agent --as claude -- claude -p "Do the ticket in \$RUNY_CARD"
```

### VMs and agents

A guest daemon holds no documents. Inside a vm, `runy ticket`, `runy board` and `runy workspace show` go to the hub's replica through the existing link. There is no `--hub` flag. The hub scopes the call to the workspace of the checkout that holds the vm, and refuses `-w` for any other workspace.

The grant is a key on the vm (and on an `agent`), a prepare key like `tasks` and `secrets`: changing it touches neither the machine nor its link.

```yaml
kind: vm.instance
name: sandbox
spec:
  template: devbox
  daemon: true
  workspace: write        # none | read | write. Default: read
```

`write` allows the guest policy: create tickets, comment, claim, release and link its own claims, move and edit tickets it holds, and complete them. It does not include deleting or archiving tickets, releasing or superseding someone else's claim, changing columns or labels, the title, `revert`, or any other workspace. A refusal is one fixed permission-denied answer, journaled on the vm, as for tasks and secrets. The hub stamps the author as `machine:<name>@<host>` or `agent:<as>@<name>.<host>`.

The `agent` kind as it exists today is a machine reached over ssh. This proposal does not change it. See the open question on naming.

### Console

A Board link in the top bar beside Network opens the board of a workspace, with a switcher between workspaces and a ticket panel. The page of a checkout gets two tabs, Journal and Board. The sidebar's workspace rows show a count of ready and doing tickets. Workspaces with no checkout on this computer appear in the board switcher and on the Network page, with their id, title, where they are checked out and the sync state per peer.

**The console holds its own replica.** The page keeps a copy of the workspace document in the browser, built on Loro's first-party JavaScript packages, and syncs it with the daemon that serves it. Edits apply to the local copy at once and are sent to the daemon, so the board is instant and keeps working while the daemon is unreachable. The daemon validates every update from a page before it accepts it. The CLI and agents keep using typed changes. Both paths end in the same validated state.

**The board** is dense and keyboard-first, in the manner of modern issue trackers:

- columns by status with counts (and work-in-progress limits where set), and compact tickets;
- drag and drop on desktop, between and within columns, with the move applied locally at once;
- a command menu and single-key shortcuts for the common actions, with the explicit Move to menu always available;
- inline create at the top or bottom of a column;
- multi-select with bulk move;
- filters (label, claim holder, priority, blocked) and a list view of the same tickets;
- a ticket panel with the title, Markdown description, labels, blocked-by, claim and attempts (with links to the vm, branch and pull request), comments and activity;
- presence: who else is viewing a ticket, and the agents that hold claims, with their progress text;
- undo and redo of the user's own changes.

On a phone, which is the primary layout, one column is shown at a time under a swipeable header with counts. A ticket opens a full-height sheet. There is no dragging on touch. Move to opens a list of columns, then top or bottom, and the sheet's menu has up and down for fine order.

Yielding claims, a holder whose daemon has not been seen for a long time (with a Steal action) and malformed tickets are shown on the ticket, not hidden in a log.

### Sync

Guarantees:

- **Convergence.** Once two daemons have exchanged everything, their documents are identical.
- **Offline edits merge.** Each side commits locally while disconnected. On reconnect each sends what the other lacks. Field conflicts resolve per field, and additions to lists and sets all survive. Claims go through the holder rule.
- **Relaying.** Every daemon is a full replica, so a daemon between two others relays without any routing: with `desk` paired to `laptop` and `laptop` paired to `studio`, `studio` receives `desk`'s workspaces through `laptop`.
- **Catch-up.** A daemon that was offline catches up when its link returns.
- **Upgrades.** An in-place daemon upgrade loses no change. Claims held by running sessions keep their holder across it.
- **Deleting.** `runy workspace forget <id>` writes a tombstone. A peer that receives it moves its copy to a trash folder (kept 30 days, listed by `runy gc`) and keeps the tombstone. A computer that was offline for months and comes back offering the document is told it is gone and does not bring it back. Un-deleting is importing the exported file under a new id.
- **Per-workspace switch.** `runy workspace sync off` keeps a workspace's document on this daemon only. It is never offered to peers.
- **Status.** `runy workspace ls` shows the sync state per peer: `current`, `behind` or `no documents` (the peer runs a runy without this feature).
- **Older peers.** A daemon with an older version keeps relaying content it does not understand and edits only what it understands.

Not guaranteed: that a ticket claimed on two partitioned computers has a single holder before they reconnect. After they reconnect there is one holder, and the other claim is shown as yielding.

### Format evolution

The format only grows: a key's type and meaning never change. A daemon whose version is older than a workspace's minimum writer version still replicates and shows what it understands, and refuses board writes with "this workspace needs runy >= X to edit". Raising the minimum is the explicit `runy workspace migrate`, never something a daemon does on load. A document that fails to load is quarantined and its workspace shows an error. It is never replaced by an empty one.

### Authorization

Pairing already grants control, see [spec/mesh.md](../spec/mesh.md#security). Documents follow the same line, and the pairing commands say so: a paired daemon reads and writes every workspace document, and so does every daemon it is paired with. The transitive part is new in wording and not in substance: a computer paired with your peer can already run commands on that peer, and the peer can run them on you.

The only narrowing proposed here is the per-workspace `sync off` switch. A later per-workspace share list is possible and is not proposed.

### Staged delivery

| stage | ships |
|---|---|
| 1 | a local document and board on one daemon: the `id` in the config, `runy board`, `runy ticket add\|ls\|show\|edit\|mv\|comment\|archive`, survival of in-place upgrades |
| 2 | mesh sync: replicas on paired daemons, tombstones, `runy workspace ls` with per-peer state, a Workspaces block on the Network page |
| 3 | the console board, the phone layout and the ticket sheet |
| 4 | vm and agent access: the `workspace:` grant and the guest CLI through the link |
| 5 | claims: `claim`, `release`, `done`, `next`, `work`, `watch`, presence, the yielding and unreachable-holder display |
| 6 | a runner that watches a board and starts vm instances per ticket, and further sections (notes, memory) |

Stages 2 and 3 are independent after stage 1.

The runner of stage 6 is not designed here. In outline, a resource on some daemon watches a workspace's board. For a ready ticket it claims it with itself as custodian, records an attempt with a vm and a branch, moves the ticket to `doing`, applies a vm instance of a template, and runs a command inside with `RUNY_CARD` and `RUNY_CLAIM`. The ticket's `on` hint picks which daemon's runner takes it when several could. Without it, concurrent runners are resolved by the holder rule and the loser removes its instance.

### Risks users should know

- **Every paired computer holds everything.** A paired laptop stores every workspace's board, comments and, later, notes and agent memory at rest, unencrypted, and so does anything paired with it. A stolen laptop discloses all of it. Secrets MUST NOT be written into a document. The masking that journals apply to secret values is applied to ticket text written by guests.
- **History grows.** The document keeps its full history so that offline edits always merge. Trimming it is possible but unsafe unless every replica has passed the trim point, so it is off by default and refused while a known peer is behind. `runy workspace show` prints the size so growth is seen early. A rough estimate, not a measurement: a ticket's life is a few dozen changes, and ten thousand tickets are on the order of single-digit megabytes of history. Heartbeats, run output or pasted logs written into a document would break that, so such content stays out, and limits on ticket body and comment size and a rate limit per guest are part of stage 4.
- **Clock skew affects which concurrent claim wins.** The claim time orders concurrent claims, so a computer with a skewed clock can hand a ticket to the later claimer after a partition. Displayed times trust the writer. None of it affects convergence.
- **Any replica can write anything.** A peer, or a buggy build, can write content that is valid and wrong. It replicates. The board shows it as flagged, `doctor` lists it and `revert` undoes it.
- **Traffic.** A mesh of N fully paired daemons can send each change up to N-1 times to each node. This is fine for a handful of computers, which is what a personal mesh is, and is not designed for dozens.
- **Two meanings of "workspace".** In today's text a workspace is a folder. Until the vocabulary is settled in the documentation, a sentence can have two meanings. User-facing text says "checkout" for the folder.
- **Downgrade.** A runy older than the stored format cannot read the documents until it is upgraded. They stay intact on the peers.

## Compatibility

- Existing workspaces keep working unchanged. A checkout with no `id` has no shared document until the first board write mints one.
- Resource files, kinds and commands that exist today are not changed. `runy workspace rm` keeps its meaning and removes a checkout.
- A repository copied as a template for another project carries its `id` until someone changes it, and the two projects would share a board. `runy workspace id --write` after clearing the id mints a new one.
- Mixed versions: a daemon without this feature is shown as `no documents` and neither relays nor receives workspaces. A daemon with an older board layer relays everything and edits only what it understands.
- The vm grant defaults to `read`: an existing vm can see its workspace's board and cannot change it until `workspace: write` is set.
- A later rename of the `agent` kind would break files that use it. See the open questions.

## Alternatives

- **One document per local workspace id (per computer).** No shared identity, so `laptop`'s board for the same repository is another board. This defeats the request.
- **A new mesh-wide object ("project", "space") that folders bind to.** Two nouns for one thing, when the workspace is already the root. The checkout and workspace split gives the same structure with one new word for the smaller concept.
- **Identity derived from the git remote or the root commit.** Implicit, wrong for non-git roots, and remotes differ between clones (ssh or https, forks).
- **Board items named `task`.** `task` is an existing kind with a CLI noun, a vm grant key and documentation. A ticket can later run a task, and two words keep "ticket t-7k2m9 ran task/deploy" readable. Renaming the kind would break released resource files.
- **Columns as lists that hold tickets.** A move between columns would be a delete plus an insert, which duplicates a ticket when two computers move it concurrently. A column field on the ticket does not.
- **A copy of the document in each vm.** Boards would work while the link is down, but an untrusted guest would then emit raw changes that the hub cannot validate, branches and packs would copy replica state, and the channel from the guest to the hub would stop being narrow.
- **The console edits through the serving daemon, with no copy of the document in the browser.** The bundle is smaller and there is one validation path, since every write is a typed change. The cost is that the board needs the daemon to be reachable, edits wait for a round trip, and there is no offline editing on a phone. A browser copy gives instant local edits and offline work at the cost of a second copy of the sync library to keep compatible with the daemon's, and a path for raw updates that the daemon has to validate.
- **Claims that expire by a time-to-live every node enforces.** They heal themselves when a daemon vanishes for good, but a partition longer than the time-to-live takes work away from an agent that is still doing it, and they need heartbeat writes in history or trusted clocks.
- **Per-workspace share lists enforced by every relay from day one.** Real work, and a relay that is not on the list could no longer carry the document between two computers that are.

## Open questions

1. **Names.** Recommended: board items are tickets, and when the runner arrives, today's `agent` kind (a machine over ssh, which its own documentation calls a box) is renamed `box`, freeing `agent` for the runner. The alternative is to call the items tasks and rename the `task` kind, which breaks released files, the vm `tasks` key and exit-code documentation. A third option keeps `agent` for the ssh kind and gives the runner another name (`worker`, `crew`).
2. **Where the id lives.** Recommended: a committed `id` in `.runy.json`, so every clone, worktree and vm checkout joins by itself. The alternative is to bind per computer (`runy workspace attach <id>`): nothing in git, but every new clone and every vm instance needs the step, and a forgotten one is a second, empty board.
3. **VMs.** Recommended: no replica in the guest, access through the hub. See the alternatives.
4. **Console.** Recommended: a replica in the browser, built on Loro's JavaScript packages, with updates validated by the daemon. Open: the size of the page's bundle on a phone and over a tunnel; the licence of the sync packages used between the page and the daemon; and how the page's Loro version is pinned against the daemon's, so that the two stay compatible across runy releases.
5. **Trust.** Recommended: accept that every paired daemon, and its peers' peers, reads and writes every workspace, say so in the pairing help, and ship the `sync off` switch.
6. **Claim expiry.** Recommended: claims never expire by another computer's clock. The claiming daemon releases when its session ends, and anyone else steals explicitly. A runner could be configured with a long unreachable threshold.
7. **Limits.** What are the right limits for a ticket body, a comment and the rate of writes from a guest?
8. **Resolving `-w`.** A workspace title equal to another workspace's folder name needs a rule for `-w`. Proposed: the checkout name wins, and the id always works.

## Status

Draft (2026-12-12). Stages 1 (a local document, the board and the ticket commands on one daemon), 2 (sync of documents between paired computers), 3 (the console board), 4 (access from a vm) and 5 (claims) are implemented in the nightly channel and described in [spec/workspaces.md](../spec/workspaces.md) and [spec/cli.md](../spec/cli.md#runy-board-and-runy-ticket). Ticket identifiers of the form `<KEY>-<number>` (`DSK-12`) are in the nightly channel too, and the runner is the only stage not built.

Where the implemented stages differ from the text above:

- A ticket links directly to its branch, pull request, worktree and vm (`runy ticket link`). There is no attempt record yet, so the `attempts` field is empty.
- `runy ticket done` takes `--comment <text>`, not `-m`, because `-m` is the global machine flag.
- A workspace is made only by `runy workspace create`, which writes the id to the config of the checkout. No ticket, file or other write makes one, and `runy workspace id --write` writes only an id that exists.
- A ticket's body is called its description in the commands (`-d`), and `--priority 0` means none. `ticket add` accepts `--bottom` and `ticket archive` accepts `--restore`.
- `runy workspace ls` and `show` list documents and checkouts. `export`, `import`, `revert`, `doctor` and `migrate` are not built.
- `ticket ls` has no `--ready` or `--mine`, and the board has no column or label editing.
- Removing a workspace is a property of its document, not a tombstone. `runy workspace trash` and `restore` take an optional workspace (the cwd's checkout by default) and not `forget`. A removed workspace still reads and refuses every write for 30 days, a removal and a concurrent edit both stand, a restore made after seeing the removal wins, and after 30 days each daemon drops its own copy and keeps no snapshot. A checkout whose config names a dropped id is told to take the id out and does not start a new workspace under it. A computer offline for longer than 30 days that never saw the removal brings the workspace back.
- `runy workspace sync off` reaches peers at once: they show the workspace as `not taken`. Copies they already hold stay with them and stay editable.
- Peer states are `current`, `behind`, `offline`, `not taken` and `no documents`. `workspace ls` lists them per line and `workspace show` prints a `sync:` line. A peer without document sync is skipped, and its routes and tunnels are unaffected.
- A workspace with no checkout on a computer is listed with no checkouts. A folder whose config names an id shows the board once the document arrives, and `workspace show` says `document: not on this daemon yet` until then.
- The id in a checkout's config wins over the one the daemon holds, and `workspace id --write` on a config that has an id changes nothing.
- Updates from peers are checked before they are kept: unreadable updates, malformed tickets, columns, claims or removals and sizes far over the limits are refused, while references to tickets or columns that do not exist pass. A refused update is reported to the sender and holds later updates from that peer for that document, which shows `behind`. Any paired computer can trash or restore a workspace for the whole mesh. A stopped peer shows `behind` after the next edit goes unacknowledged and `offline` after 20 seconds without contact.
- `workspace export|import|revert|doctor|migrate` are not built.
- The console page undoes a change by writing its inverse, so the activity keeps both. Comments and links cannot be undone, and a deleted ticket can be restored only when the page's user wrote the whole ticket.
- A ticket opens as its own page in the console, not a panel, and the board takes the whole page. The top bar's Network link became the Mesh page, selected with Stacks and Board.
- Presence is a count of the pages that have the board open. Who is viewing a ticket, claim progress text and the agents holding claims are not shown.
- The board page of a checkout without a workspace shows no board and names `runy workspace create`.
- `runy workspace rm` is `runy checkout rm`, beside `runy checkout ls`.
- The daemon checks a page's change by a fixed rule (at most 1 MiB, only tickets, columns and the title, no new problem, within the ticket limits, earlier times, comments, activity, claims and attempts unchanged), and signs what the page adds as `human:<the daemon's user>@<host>`. The first open downloads about 1 MB (compressed).
- Dragging by keyboard and by touch is untested, and the phone layout moves tickets with Move to.
- A vm has no `workspace: none|read|write` key. Every vm with `daemon: true` reads every workspace its host holds and writes tickets in any of them, with `-w` naming one, and the workspace of the checkout that declares the vm is the default. The host refuses a vm deleting, archiving or restoring a ticket, changing a title and starting a document, and the CLI in a vm refuses `workspace trash`, `restore`, `sync` and `id --write`. The author of a vm's write is `human:<user>@<machine>.<host>` or `agent:<name>@<machine>.<host>`, decided by the host. Each refusal is journaled on the vm.
- A console page may trash and restore a workspace, recorded as the page's user. It cannot change sync.
- A claim has no session held by a daemon: it is released by its claimant, stolen, or freed by its custodian when it yields or its vm is gone. A session that is killed without a chance to release keeps its claim until it is released or stolen. `ticket work` stops the command when the claim is lost and exits 77.
- A steal deletes the claims it takes over and their attempts end as `stolen`, where the proposal has a `supersedes` list that keeps them.
- There is no `ticket watch` and no presence beyond the page count. Attempts carry who, custodian, start, end and outcome, and no branch, worktree, pull request, vm or task run.
- The kind for a machine reached over ssh is called `box`, as open question 1 recommends. Where this proposal says the `agent` kind, it means that one.
- The environment variables are `RUNY_TICKET` (the stable key), `RUNY_TICKET_ID` (the identifier), `RUNY_WORKSPACE` and `RUNY_CLAIM`. The exit codes are 69, 75 and 77 for `claim`, `release`, `next`, `work` and `done`, and 127 when the command does not start.
- A vm cannot steal and may edit, move, link or finish only a ticket it holds, which narrows the guest policy above. A console page may add and release only its own claims and may take one over.
- `ticket next` orders by priority (1, 2, 3, none), then column order, position and id, and `--wait` waits for a ready ticket.
- A ticket is identified as `<KEY>-<number>`, such as `DSK-12`, not by `t-` and 5 characters. The workspace key is 2 to 5 characters, set with `runy workspace key` or derived from the title, and the creator gives the next number in the same commit. Each ticket also has a stable key, a UUID (version 7), that never changes and that parents and blockers refer to. A ticket is named by its stable key, its identifier in any case, the bare number, or the start of a stable key that one ticket has. Two computers that create while apart can give one number twice and an older writer gives none, so a daemon repairs them, and a number can change once after a sync. Changing the key changes every identifier at once.
