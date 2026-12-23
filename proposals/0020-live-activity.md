# 0020: What an agent is doing now

## Summary

A ticket shows what the agent that works on it is doing now: that it runs a turn, since when, and in a few words what. It changes while one looks at it, on the card, in the list and on the ticket's page, on every paired computer. runy reports most of it by itself, and an agent may say it in its own words with `runy ticket now`. None of it is written to the workspace's document.

[0001](0001-workspace-documents.md) describes this as presence. This proposal gives it names and rules. What happened is an event ([0018](0018-pipeline-events.md#summary) has the line between them), and what an agent needs from a person is a question ([0019](0019-ask-a-person.md)).

## Motivation

`DSK-57` is in Doing and held by `dsk-57`. Whether the agent is running tests, thinking, or stopped an hour ago is known only in the vm, on the page of its agent. An agent that writes its progress as comments fills the ticket and its history with lines that are worthless a minute later, on every computer, forever.

## Behaviour

### What is shown

```
DSK-57  Doing  "Keep the theme"   dsk-57  working 8m: Running the api tests (3 of 5)
```

A ticket has one entry for each agent that works on it, most often one:

| field | value |
|---|---|
| `by` | the agent, as a principal: `agent:orchestrator@dsk-57.desk` |
| `state` | `working`, `idle`, `limited`, `failed`, `done`, `starting`, `asleep` or `unknown` |
| `since` | since when it is in this state |
| `text` | what it does, one line of at most 200 characters |
| `from` | where the text comes from: `agent`, `step`, `tool` or `said`; absent when the text is the reason of the state |
| `steps` | `{ "done": 2, "of": 5 }` when the agent keeps a list of steps |
| `turn` | the number of the running turn |
| `said` | the last thing it said, when `text` is another |
| `at` | when it was last reported |

`text` is the first of these there is:

1. `agent`: what the agent said with `runy ticket now`;
2. `step`: the step it works on, of the list of steps its program keeps, when the program reports one;
3. `tool`: the title of the tool that runs, such as `npm test`;
4. `said`: the first line of the last thing it said.

The ticket's page also shows the last thing it said when `text` is another. An agent that is idle with an open question shows the question, as 0019 says, and not `idle`.

### What runy reports by itself

Every [agent.instance](../spec/kinds/agent-instance.md) is reported, on each ticket it works on that is not closed:

- in a vm, the tickets that a principal of the vm holds or whose `vm` link names it;
- on a host, the tickets held by `agent:<the instance's name>@<host>`.

An agent with several tickets is shown on each of them. Nothing has to be turned on.

### In its own words

```
runy ticket now <TICKET> <TEXT>
runy ticket now <TICKET> --clear
```

- It is for a line that says more than a tool's title (`Moving the old settings over, 40 of 120`), and for an agent that runy did not start and knows nothing about, such as one in a terminal that claimed the ticket with `--as`.
- Who may: an agent that works on the ticket, as for a question. Otherwise it is refused with `the ticket DSK-57 is not claimed: claim it first`, and on a closed ticket with `the ticket DSK-57 is closed`. A person is refused: `what a person does is not shown: give --as <name>`. A person and an unclaimed ticket exit 77, an empty text exits 2.
- The text is one line. A longer one is cut at 200 characters and not refused.
- It holds until it is replaced or cleared, until the turn ends, or for 10 minutes. After that the entry falls back to what runy sees. For an agent that runy did not start the entry goes.
- It prints nothing. When the text cannot be shown because the host does not know the command, it says so on standard error and exits 0, so that an agent's work never fails for it.

### How fresh it is

- A change of `state` is sent at once. Other changes are sent at most once a second for each agent, and to a paired computer at most every 2 seconds. Of several changes in between only the last is sent.
- Every agent is reported at least every 15 seconds, also an idle one and when nothing changed.
- An entry that was not heard of for 45 seconds is `unknown`, and its text is shown dimmed with its age: `no word for 3m, last: Running the api tests`.
- An entry is at most 1 KiB, `said` is left out first, and a ticket shows at most 8. A card and a row show the first and `+2` for the others.

| what happens | what is shown |
|---|---|
| the turn ends | `idle`, with what the agent said last |
| the agent is `limited`, `failed` or `done` | that state, with its reason as the text |
| the vm goes to sleep | `asleep`, since when, with what the agent said last |
| the vm's link breaks | `unknown` after 45 seconds |
| the paired computer that runs the vm goes offline | `unknown` after 45 seconds |
| the host's daemon restarts | the last report, as `unknown`, until the agent is heard of again; what it said with `runy ticket now` is lost |
| the ticket is closed or leaves the vm, or the vm is deleted | nothing |

### The last report

The host keeps the last report of each of its vms, so that a sleeping vm has something to show: the state, what the agent said last, the turns and the cost. It is one record for each vm, replaced each time a turn ends and when the vm goes to sleep, and deleted with the vm. It is not a history.

The pipeline's status has it as `vms[].last`, also while the vm sleeps and its agent cannot be asked:

```json
"last": { "at": 1797260000000, "state": "idle", "text": "The request is open.", "turns": 14, "cost_usd": 4.1 }
```

### Where it goes

- **In a vm** the vm's daemon reports to its host, which decides from the link which vm it is. A vm can report only for itself.
- **To open pages** it goes with the board that the page already follows. A page that opens gets what is known at once.
- **To paired computers** it goes along with the workspace's document, to every computer the document reaches, also through one in the middle. `runy workspace sync off` keeps both on this computer.
- **On the command line** `runy ticket show` has a line `now: orchestrator in dsk-57, working 8m: Running the api tests`, and JSON of `ticket show` and `ticket ls` has `"now": [ ... ]`, empty when nothing is known. The history of a ticket is already called `activity` there, which is why this is not.

### What depends on it

Nothing. It is a hint for people. No claim, pipeline, sleep or question is decided by it, and a report that is lost is not sent again.

### Secrets

- A report is masked as a journal is, by the vm's daemon and again by the host: a live secret value of 8 bytes or more is `•••`. It is cut after it is masked.
- Of a tool only its title is shown, and of that the first line. Its input, its output, the agent's reasoning and the contents of files are never reported.
- A title can be a command as it was typed, and a secret that runy does not know is not masked in it. It is seen by those who read the board: the paired computers, and the vms with `daemon: true` of their hosts.

## Compatibility

- **An older vm** reports nothing by itself. Its host shows `working`, `idle` and the other states with the last thing the agent said, which it reads from the agent's status for a pipeline. `runy ticket now` does not exist there.
- **An older host** does not take reports. The vm's daemon stops sending them and tries again every 60 seconds.
- **An older paired computer** passes over the reports, shows none and does not hand them on. A computer behind it shows none either.
- **An older console** ignores them. A newer console with an older daemon shows no line, and not `unknown`.
- The workspace's document does not change, so no version refuses anything. No resource file changes, so `runy check` has nothing new.

## Alternatives

- **Writing it to the document.** Every line would stay in every computer's copy forever, and each would be a change that all of them store.
- **Comments that are edited in place.** The history keeps each edit, and the ticket's readers would be told of them.
- **Asking the vm when a page is open.** It does not work for a sleeping vm or one behind another computer, and each page would ask again.
- **Only what runy sees.** It leaves out agents in a terminal, and a tool's title often says little.
- **Only what the agent says.** Agents forget to, and it costs a tool call each time.
- **Showing every tool call or the conversation.** That is the agent's journal, one click away in its vm.
- **Keeping all reports for a while.** What is worth keeping is an event.

## Open questions

None. Settled on 2026-12-23: the title of a tool is shown, its first line, masked.

## Status

Accepted (2026-12-23). Unreleased.
