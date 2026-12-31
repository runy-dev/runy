# 0019: An agent asks a person

## Summary

An agent that needs a decision asks for it on its ticket: one question, and choices if it has some. The ticket is marked as waiting for a person on the board, in the console, in `runy ps` and in the pipeline's status. Any person answers with an ordinary comment, or by picking a choice, which writes one. The answer reaches the agent as comments do, also when its vm sleeps, and the agent goes on.

## Motivation

An agent works on `DSK-57` in the vm `dsk-57` and finds two ways to store the setting. Which one is right is a person's decision. Today it can write a comment and end its turn. The board shows the ticket in Doing, the pipeline shows an idle agent, and both look the same as an agent that finished or gave up. The person learns of the question when they happen to open the ticket.

An artifact covers a plan that wants approval. A question of one line should not need a document.

## Behaviour

### Asking

```
runy ticket ask <TICKET> <QUESTION>|- [--choice <TEXT>]... [--several] [--wait [--timeout <DURATION>]]
runy ticket ask --new <TITLE> <QUESTION>|- [--choice <TEXT>]... [--several]
runy ticket ask <TICKET> --withdraw
```

```
$ runy ticket ask DSK-57 "Where should the setting be kept?" --choice "In the profile" --choice "In the browser"
DSK-57: asked. End your turn: the answer comes as a message.
```

- It takes `--as`, `-w` and `--format` as the other `ticket` commands do, and `@DSK-12` in the question is a mention. In a vm it acts on the host's board.
- A question is at most 4 KiB. It has no choices, or 2 to 6, each one line of at most 200 characters. Anything else is refused and names the limit: `a question has 2 to 6 choices, or none`.
- `--several` says that the answer may be several of the choices. It needs choices.
- **Who may ask.** An agent that works on the ticket: it holds it, or the ticket's `vm` link names its vm. In a vm, a claim of any principal of the vm counts. Otherwise it is refused with ``the ticket DSK-57 is not this vm's: a question is asked on a ticket you work on``, or on a host with `the ticket DSK-57 is not claimed: claim it first`. A person is refused: `a question is asked by an agent: comment instead, or give --as <name>`. A closed ticket is refused: `the ticket DSK-57 is closed`.
- **One question at a time.** A ticket has at most one open question. Asking again replaces it, and the command says so: `DSK-57: asked, in place of "Where should the setting be kept?"`. Several things to decide go into one question.
- `--withdraw` ends the question without an answer. Only the vm or the agent that asked may. Without an open question it fails with `the ticket DSK-57 has no open question`.
- `--wait` returns when the question is answered and prints the comment. It is for an agent that nobody sends messages to, such as one started by hand on a host. It exits 75 after `--timeout`, and 77 when the question ended without an answer. `runy ticket ask DSK-57 --wait` without a question waits for the one that is open, and prints the answer at once when the caller's last question has one already. When no pipeline tells the caller its tickets, the command's output says so: ``nobody sends you the answer: `runy ticket ask DSK-57 --wait` waits for it``.

### What a question is

A question is a comment of the ticket with a field `question`, `{ text, choices }`, and `several: true` when it takes several of them. Its text has the question and the numbered choices, and then `Pick one or more.` when it takes several, so it reads well wherever comments are shown.

Whether it is open is read from the ticket and stored nowhere. A question is open when all of these hold:

- it is the last question on the ticket;
- no comment by a person comes after it;
- it was not withdrawn;
- the ticket is not closed;
- the agent that asked, or its vm, still works on the ticket, as for asking.

So it ends by itself:

| what happens | the question |
|---|---|
| a person comments on the ticket | is answered, by the first such comment |
| the agent asks again, or withdraws it | is replaced, or withdrawn |
| the ticket is done, cancelled, a duplicate or archived | ends |
| a person takes the ticket over, also while its `vm` link still names the vm, or it is released or unlinked | ends |
| the vm is deleted, or made again and loses its claim | ends, unless the ticket's `vm` link still names it |
| the agent is restarted, fails, or gets a new conversation | stays open |
| the vm sleeps or is stopped | stays open |
| either daemon restarts or is upgraded | stays open |

### Answering

- **Any person may answer,** on any computer that has the workspace: with `runy ticket comment DSK-57 "In the profile"`, in the comment box, or with a click on a choice in the console, which writes the choice's text as a comment by that person. The answer is free text also when there are choices. Of a question with `--several` the console shows a box to tick for each choice, and sends the ticked ones as one comment: a single one as its text, several as a list with a line for each, in the order of the question.
- **Any comment by a person answers.** `human:` principals are persons. A comment that only says "tomorrow" is told to the agent, which can ask again.
- **Computers that are apart.** A comment that was written before the question arrived on that computer can come after it once they sync, and then counts as the answer. The agent is told it and asks again.
- **An agent's comment does not answer,** be it another vm's, one on a host, or a pipeline's note. It is told as a comment, and the question stays open. A console served by a daemon in a vm writes as the vm, so nobody answers there.

### What the agent is told

The answer comes in the pipeline's next message, in place of the comment:

```
[tickets of dsk-57@desk] 1 ticket changed.

DSK-57 "Keep the theme" (Doing): human:ann@desk answered your question "Where should the setting be kept?":
  > In the profile
Read: runy ticket show DSK-57 -w <workspace>
```

Every pipeline with an `agent` tells a vm the answers to its own questions, also on a ticket that the vm holds and is not told about otherwise: without `group` a pipeline tells only the tickets linked to the vm. An answer follows the rules every comment follows today: it wakes a sleeping vm when `sleep.wake` has `feed`, waits for a slot within `awake`, starts a failed agent again, waits while the agent is `limited`, and is told once.

### While it waits

- **The vm may sleep.** An agent that asked and ended its turn is idle, so its vm sleeps after `sleep.after`, and gives its place to another one. A vm whose driver never sleeps stays awake and billed.
- **The vm is not retired,** since it still works on a ticket that is not closed. This is the rule there is.
- A question has no deadline, and nobody is reminded.

### Where it is seen

| where | what |
|---|---|
| `runy board`, `runy ticket ls` | the row ends with `asks: Where should the setting be kept?`, cut to the line. `ticket ls --asking` lists only tickets with an open question |
| `runy ticket show` | the open question with its choices, who asked and since when, above the description |
| JSON | the ticket has `"question"`: `{ "id", "by", "at", "text", "choices", "several" }` while one is open, else `null`. A comment that is a question has `"question"`: `{ "text", "choices", "several" }` |
| the console | a mark on the card and the row, a filter Needs an answer, and on the ticket's page the question over the comment box with its choices as buttons, or as boxes to tick when it takes several |
| the pipeline's status | `vms[].asks`: `[{ "ticket", "key", "question", "since", "text" }]`, else `[]` |
| `runy ps` | the pipeline's summary ends with `· 1 question` |
| the pipeline's history ([0018](0018-pipeline-events.md)) | `asked` and `answered` |

What needs a person is then a list to read and not a guess: an open question, an artifact whose review is requested, and an agent that is `failed` or `done`.

### An agent without a ticket

The agent of a pipeline that is fed by a task is told items and no tickets. `--new` makes a ticket for the question, claims it for the vm and asks on it, in one write:

```
$ runy ticket ask --new "pr-9 conflicts with main" "Keep the old parser or the new one?" --choice Old --choice New
DSK-61 added to Backlog and asked. End your turn: the answer comes as a message.
```

- Such a pipeline tells its vm about these tickets: the answer, a later comment, and that the ticket was closed or taken over. Of another ticket that the vm holds it tells the answer to a question the vm asked there, and nothing else. A comment written after the vm lost the ticket is not told. They wake the vm as an item does. Its message begins with `[tickets of integrator@desk]`, apart from the feed's.
- The agent finishes the ticket with `runy ticket done` when it has the answer. Until then the claim holds the vm, as any claim does.
- No routing pipeline takes the ticket: it is held, and a vm's own ticket is not selected before a person moves it.
- `--new` works for every agent, for a question that is of none of its tickets.

### How an agent learns of it

- When a ticket is assigned or routed, the pipeline's message ends with ``Ask a person: runy ticket ask DSK-57 -w <workspace> "<question>"`` after `Read:`. A task feed's first message ends with the form with `--new`, without `-w`, since the feed names no workspace. The line is left out for a vm whose runy does not have the command.
- An agent whose template does not allow every tool needs the rule for it, such as `Bash(runy ticket *)`. runy adds none by itself.
- What a template does not allow is still refused at once. Asking for a permission is not part of this proposal.

## Compatibility

Workspace documents are shared by computers that run different versions.

- **An older daemon** takes the comment, keeps the field it does not know and shows the text with its choices. It marks nothing. A comment written there by a person answers.
- **An older host** of a vm with this version posts the question as a plain comment. The command says so and exits 0: `DSK-57: the host's runy does not know questions: it was posted as a comment`. `--new`, `--withdraw` and `--wait` fail there and ask for an upgrade of the host.
- **An older host that knows questions but not `--several`** is asked without it, and the question ends with `Several choices may be picked: name them in a comment.` An older console shows the choices as buttons, and a click answers with that one.
- **A withdrawal** is a line of the ticket's activity, `withdrew`. An older version shows the word.
- **An older vm** has no `ticket ask` and is not told of it. Its agent comments, as today.
- **An older console** shows questions as comments and can answer them. A newer console with an older daemon reads them from the document by itself.
- Nothing is migrated, a ticket without a question is as it was, and no resource file changes, so `runy check` has nothing new.

## Alternatives

- **A state on the ticket, or a column Needs input.** It has to be set and cleared by every way a question can end, and one computer that is offline leaves it standing. What can be read from the ticket is never wrong about it.
- **A field of the ticket with the open question.** An older daemon would not show it anywhere. As a comment it is seen by everybody and stays as part of the talk.
- **A message straight to a person, outside the board.** It needs a place to answer, a store that outlives the vm and a way to other computers, which tickets have.
- **An artifact with a verdict.** It is right for a plan. A verdict is yes or no on a document.
- **A turn that waits for the answer.** It holds the vm awake, runs into the limit for a turn, and is lost with the program.
- **Several open questions.** Each answer would have to name its question, which an ordinary comment does not.
- **Guessing from an idle agent.** That is today.

## Open questions

None. Settled on 2026-12-23:

- Every comment by a person answers. It works from every version and every place, and an agent that did not get its answer asks again.
- An agent does not answer an agent, as it does not approve an artifact. Its comment is told all the same, and the asker may withdraw the question.
- The question of an agent without a ticket is asked on a ticket made for it, with `--new`.

## Status

Accepted (2026-12-23). Unreleased.
