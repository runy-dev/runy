# Workers and an integrator

Coding agents that work on a repository's tickets, each in a vm of its own, and one more agent that lands the pull requests they open. The computer that runs the vms, the hub, holds the tokens and the board. The agents hold neither: they reach the model and the forge through the hub's gateway, and move `main` only through a task the hub runs for them.

The pieces are standard kinds: a [`vm.template`](https://runy.dev/kinds/vm-template/), two [`pipeline`](https://runy.dev/kinds/pipeline/)s, a [`vm.instance`](https://runy.dev/kinds/vm-instance/), a [`task`](https://runy.dev/kinds/task/), two [`secret`](https://runy.dev/kinds/secret/)s and two pairs of [`agent.template`](https://runy.dev/kinds/agent-template/) and [`agent.instance`](https://runy.dev/kinds/agent-instance/). Which daemon loads what is decided by [contexts](https://runy.dev/concepts/workspaces/#contexts) of the workspace config. The forge is `git.example.com/acme/app`; see [Your own forge](#your-own-forge).

## What it sets up

```
                 hub (runy load --context hub)
   secrets claude, forge ── gateway: claude.secret.localhost, forge.secret.localhost
   vm.template worker       pipeline tickets (agent: worker)
   vm.instance integrator   pipeline integrator      task land
        │                                   │
   ticket vms (contexts: [worker])     integrator vm (contexts: [integrator])
   agent worker, top level             agent integrator, namespace integrator
```

- **A ticket vm** is made from the template `worker` for one ticket of the board, on the ticket's branch. Its daemon loads the context `worker`, so the agent `worker` runs in it, and the pipeline `tickets` tells that agent about the vm's tickets: assigned, commented on, moved. The agent makes the change, pushes the ticket's branch, opens a pull request and moves the ticket to Review.
- **The integrator vm** is one long-lived instance of the same template. Its `contexts: [integrator]` replaces the template's list, so its daemon runs the agent `integrator` instead of a worker. Woken by a message that names pull requests, it rebases each onto `main`, runs the checks, pushes the result to a branch `integrate/<n>` and asks the hub to run `land`, which fast-forwards `main` to it.
- **The hub** loads the context `hub`: the secrets, the template, the pipelines, the integrator's vm and the task. It never loads `worker` or `integrator`, so no agent runs on the hub itself.

## Layout

| file | context | what it declares |
|---|---|---|
| [`hub/worker.yaml`](hub/worker.yaml) | `hub` | `vm.template/worker`, `pipeline/tickets` |
| [`hub/integrator.yaml`](hub/integrator.yaml) | `hub` | `vm.instance/integrator`, `pipeline/integrator`, `task/land` |
| [`hub/claude.secret.yaml`](hub/claude.secret.yaml) | `hub` | `secret/claude`, a stub |
| [`hub/forge.secret.yaml`](hub/forge.secret.yaml) | `hub` | `secret/forge`, a stub |
| [`worker/agent.yaml`](worker/agent.yaml) | `worker` | `agent.template/worker`, `agent.instance/worker` |
| [`integrator/agent.yaml`](integrator/agent.yaml) | `integrator` | `integrator/agent.template/integrator`, `integrator/agent.instance/integrator` |
| [`runy.json.example`](runy.json.example) | | the workspace config's `contexts` |
| [`recipe.json`](recipe.json) | | the recipe manifest of [proposal 0008](../../proposals/0008-recipes.md), a draft |

The config is named `runy.json.example` because a `.runy.json` would make this folder a checkout root of its own. Its contexts:

```json
{
	"sources": [".runy/workspace"],
	"contexts": {
		"hub": [".runy/agents/hub"],
		"worker": [".runy/agents/worker"],
		"integrator": [{ "path": ".runy/agents/integrator", "namespace": "integrator" }]
	},
	"recipients": {}
}
```

## Steps

1. **Copy** this folder into the repository as `.runy/agents/` and merge `contexts` into the repository's `.runy.json`. No entry of `sources` may contain `.runy/agents`: a source that does (`".runy"`) would load every context on every daemon, and the overlapping folders are dropped. Keep the files every daemon loads in a folder of their own, such as `.runy/workspace`.
2. **Workspace and recipients.** On the hub, `runy workspace create` makes the board the tickets live on (once per repository; it writes the workspace's `id` into `.runy.json`), and `runy secret key` prints the hub's key: add it to `recipients`.
3. **Secrets.** On the hub:

   ```sh
   runy secret set claude --file .runy/agents/hub/claude.secret.yaml < claude-token.txt
   runy secret set forge --file .runy/agents/hub/forge.secret.yaml < forge-token.txt
   ```

   `set` writes the encrypted value into the stub, keeping its `inject` and comments; `--file` names it, since the hub loads the context `hub` only in step 6. A stub passes `runy check`. Until a value is set, the secret is in `Error` with `no value yet: runy secret set claude`, and the template and the integrator vm wait for it.
4. **Check** without a daemon, each context and all together:

   ```sh
   runy check --context hub
   runy check --context worker
   runy check --context integrator
   runy check --context hub --context worker --context integrator
   ```

5. **Commit and push** the files. Each vm clones the repository from the forge and its daemon reads the contexts from that clone, so a vm sees only what the forge has.
6. **Load** the hub's context, once; the daemon remembers it:

   ```sh
   runy load --context hub
   runy sources                   # .runy/agents/hub, origin `context hub`
   ```

7. **Build** the template. The build clones through the gateway, so it needs both secrets set:

   ```sh
   runy build worker --wait
   ```

   The integrator vm starts once there is a build. Enable its agent's namespace inside it, once:

   ```sh
   runy ns enable integrator -m integrator
   ```

8. **Work.** Make a vm for a ticket; it joins the pipeline `tickets`:

   ```sh
   runy ticket add "Search by tag"                    # ACME-12
   runy vm run --ticket ACME-12
   runy agent log -m acme-12 worker                   # what the worker does
   ```

   When requests are reviewed, tell the integrator:

   ```sh
   runy agent send -m integrator integrator/integrator "Land pull requests 12 and 14."
   ```

   A message wakes the integrator vm when it sleeps. A process on the hub that polls the forge and sends such a message is the next step; it depends on the forge's API.

## What each agent may do

Both agents run with `permissions.mode: all`: every tool, unasked. runy accepts that mode only in a vm whose hub confirms it over the link, and refuses it on a host. The vm is the boundary:

- **No token enters a vm.** Both secrets are granted with `proxy: true`: a process in the vm sends its requests to `http://claude.secret.localhost` or `http://forge.secret.localhost`, and the hub adds the header on the way. `CLAUDE_CODE_OAUTH_TOKEN` in the agents' `env` is a stand-in.
- **The forge is the only remote.** The clone's `origin` is the gateway's URL. The worker pushes its ticket's branch there and opens the pull request through the forge's API.
- **`main` moves only through `land`.** The integrator vm is granted the hub's task `land` and nothing else; the ticket vms are granted no task. `land` takes a 40-digit commit and a branch `integrate/<n>`, checks that the branch is at that commit and that it fast-forwards `main`, and pushes. The vm chooses the two values and nothing of the command.
- **The deny rules are guardrails.** They refuse a push to `main`, a forced push, a deleted ref and tags, so a mistake is refused and the agent is told. They are not the boundary: the `forge` token itself can push `main`, since `land` uses it. For a hard line, give the vms a second, weaker token (`forge_vm`, with `proxy: true` in the template) that may push branches and comment but not push `main`, protect `main` on the forge, and keep `forge` for `land` alone.
- **Nothing runs on the hub's checkout** but `land`, which fetches into it and pushes from it.

The worker reaches the board on the hub through its vm's link (`runy ticket ... -w <id>`), and writes there as `worker`. The integrator's runs are journaled on the hub with the caller `machine:integrator` (`runy task runs land`).

## Your own forge

- `hub/forge.secret.yaml`: `inject.hosts` is the forge's host, and `header` and `value` the authentication it expects on git and API requests (`Authorization: token {value}` here; many forges take `Bearer {value}`). The gateway forwards to the first host only: a forge whose API is on another host than git needs a second secret for it.
- The clone URL `http://forge.secret.localhost/acme/app.git` in `hub/worker.yaml` (build) and `hub/integrator.yaml` (`land`): the repository's path on the forge.
- The prompts in `worker/agent.yaml` and `integrator/agent.yaml` say to use "the forge's API". Name the calls for opening, commenting on and closing a pull request, or a command-line client the build installs.
- The image and `build` steps: install what the project's tests need, so an agent can run them.
- `GIT_AUTHOR_EMAIL` and `GIT_COMMITTER_EMAIL`: an address the forge accepts.

## As a recipe

The folder is shaped to become a recipe of [proposal 0008](../../proposals/0008-recipes.md): `recipe.json` names it and lists the two secrets with their `inject`. Two things differ from what the proposal allows today. A recipe has no `secret` document, since `runy recipe add` writes the stubs itself, so the two `.secret.yaml` files would go. And a recipe is added as one source or into one context, while this one spans three contexts, one of them with a namespace; the proposal would need a way for a recipe to name its contexts.
