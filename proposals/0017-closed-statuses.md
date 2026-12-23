# 0017: Cancelled and duplicate tickets

## Summary

A ticket can be closed without being done. A board has two more statuses after its others, `Cancelled` and `Duplicate`, and a duplicate may name the ticket it duplicates. Such a ticket is not ready, blocks nothing and is taken by nobody, and it says why it was closed. `runy ticket cancel` and `runy ticket duplicate` put one there, and the console offers both wherever a status is picked.

## Motivation

Work is often closed without being done: it is no longer wanted, or somebody filed it twice. Today such a ticket is archived, which takes it off the board and says nothing of the reason, or moved to Done, which says something wrong. On `web`, `DSK-12` and `DSK-19` report the same crash. Whoever closes `DSK-19` can only write a comment, and a reader of `DSK-12` does not learn that another report exists. An agent that works on `DSK-19` is told that the ticket is done, not that it can stop.

## Behaviour

**The statuses.** There is a sixth column kind, `cancelled`: closed without being done. A board that has a column of kind `done` and none of kind `cancelled` has two columns of this kind after its last one, `Cancelled` (id `cancelled`) and `Duplicate` (id `duplicate`). They are there in every workspace, old ones included, with nothing to migrate. A board that uses one of the two ids for a column of its own does not get them.

A kind names the first column of that kind, so `cancelled` is always `Cancelled`. `Duplicate` is named by its id or its title.

**Closed.** A ticket is closed when it is archived or in a column of kind `done` or `cancelled`. A closed ticket is not ready, is no open blocker, does not keep its vm, and ends its pipeline's take, whose outcome is then `cancelled` or `duplicate` instead of `done`. The agent of its vm is told `DSK-19 is a duplicate of DSK-12, not done: stop working on it.`

**The original.** A ticket in `Duplicate` may have `duplicate_of`, another ticket of the board. It is optional. A ticket cannot duplicate itself: ``the ticket DSK-19 cannot be a duplicate of itself``. Only a ticket in the column has it, so leaving the column forgets it. An original that is removed later leaves the duplicate as it is.

**Commands.**

```
runy ticket cancel <TICKET> [--comment <TEXT>] [--no-mentions]
runy ticket duplicate <TICKET> [--of <TICKET>] [--comment <TEXT>] [--no-mentions]
```

Both are to these columns what `ticket done` is to Done: one write with the comment, the release of the caller's claim (as `cancelled` or `duplicate`), and exit 77 for a ticket someone else holds. `duplicate` prints `DSK-19 moved to Duplicate, a duplicate of DSK-12`. `ticket show` has `duplicate of: DSK-12` on the one and `duplicates: DSK-19` on the other, and JSON has `duplicate_of` and `duplicates`. `runy board` prints only how many tickets each of the two columns has, and leaves out an empty one.

**The console.** Both statuses are offered on a ticket's page, on the mark of a row in the list, in the Move menu of a selection, in the command menu, by the number keys and in Move to on a phone. A move to `Duplicate` asks which ticket it duplicates and can go on without one. One undo takes back both. The composer does not offer them. In the list the two are groups after Done, folded away until opened. The board shows them as one narrow strip after its columns that also takes a dropped ticket, and a click opens one as a column. A phone has them as its last two chips. The page of a duplicate links the original, and the page of the original lists its duplicates.

**Not part of this.** Columns are not edited here, and there is no filter by status.

## Compatibility

Workspace documents are shared by computers that run different versions. A version from before this one refuses an update that brings a column of a kind it does not know, and shows a ticket in a column it does not know in the first one. So nothing of that sort is written:

- The two columns are never stored. Each daemon that knows them adds them when it reads a board.
- A ticket closed this way is stored in the board's first `done` column, with a field that says it is cancelled or a duplicate, and of which ticket. An older version shows it as done, unblocks what waited for it, and keeps the field when it changes the ticket.
- When a person on an older version moves the ticket, that move wins: the field no longer applies. This includes reordering it within Done there, which makes it a done ticket everywhere.
- The console offers the two statuses only when its daemon says it knows them. With an older daemon the page shows such a ticket where another computer put it and offers the first five kinds.

## Alternatives

- **Two kinds, `cancelled` and `duplicate`.** Every rule treats them alike, so the second kind would only be another name.
- **Storing the columns.** An older version refuses the update, and with it every later change of the document.
- **Storing the ticket in a column that older versions do not have.** They would show it in the backlog as open work, and pipelines there could take it once somebody moved it.
- **A reason on an archived ticket.** Archived tickets are off the board, and who closes a ticket wants to see what was closed and why.
- **A link for the original.** Links name where a ticket's work lives and take any text; an original has to be a ticket of the board.

## Open questions

None.

## Status

Accepted (2026-12-22). In the nightly channel.
