# 0008: Recipes

## Summary

A recipe is a folder of resource files published in a git repository: a vm in the cloud, a pipeline, a gateway for a token. `runy recipe add github:acme/recipes/cloud-vm@v1.2.0` fetches it at a pinned version, shows what its resources would run, mount, read and grant, and after a confirmation copies it into the checkout, where it is a source like any other. The config records where each recipe came from, so `runy recipe update` can show what a newer version changes before it replaces the files, and `runy recipe rm` what removing it destroys.

## Motivation

The recipes in the documentation are pages to read: a user copies YAML out of them by hand, renames things, and has no way to learn that a recipe was corrected later. Somebody who wants to share a setup with others (a template for a team's sandbox, a pipeline with its tasks) can only point at a repository and say which files to copy.

Copying by hand also skips the one moment a review is cheap. A resource file can run commands on the user's computer, mount its folders into a machine, hand a secret to a machine and let an agent act without being asked. A user who pastes forty lines sees the YAML and not what it amounts to.

## Behaviour

### A recipe

A recipe is a folder in a git repository with a `recipe.json` and resource files:

```
cloud-vm/
  recipe.json
  README.md
  cloud.yaml
```

```json
{
  "name": "cloud-vm",
  "description": "A vm on the smol machines cloud, reached over ssh and by name",
  "runy": "1.4.0",
  "namespace": "_",
  "secrets": [
    { "name": "smol", "description": "The API key of the cloud account" },
    { "name": "forge", "description": "A token that may read the repository", "inject": { "hosts": ["git.example.com"] } }
  ]
}
```

| key | default | meaning |
|---|---|---|
| `name` | required | the recipe's name: a lowercase letter, then lowercase letters, digits and `-`, at most 63 characters. It MUST be the folder's name |
| `description` | required | one line, shown by `show`, `add` and `list` |
| `runy` | none | the oldest version of runy the recipe works with. An older runy refuses to add it |
| `namespace` | the name, with `-` written `_` | the namespace its documents get when the user names none. `_` is the top level |
| `secrets` | `[]` | the secrets its resources read and the user has to provide: `name`, `description`, and optionally `inject`, as in a `secret`'s spec |

An unknown key is an error. The metadata is JSON so that a source, which reads every YAML file of its folder, does not read it as a resource.

A recipe's resource files follow these rules, which `runy recipe check <dir>` reports for an author, with the same output and exit codes as `runy check`:

- No document has a `namespace:` key: the user chooses the namespace.
- No `secret` document: a secret's value and its file belong to the user. Each secret an expression reads is listed in `secrets`.
- No resource name has a `-` (it would not be readable as `${ kind.name }`).
- The files pass `runy check` as a source of their own, with the listed secrets declared.
- Any other file of the folder (a script a `file` resource reads) is part of the recipe and is copied with it.

### References

```
github:<owner>/<repo>[/<path>][@<ref>]
<directory>
```

- `<path>` is the recipe's folder in the repository; without it the recipe is the repository's root.
- `<ref>` is a tag or a full commit id. A branch is refused: `` `main` is a branch: pin a tag or a commit ``. Without `@<ref>` the reference means the highest tag of the form `v<major>.<minor>.<patch>`; a repository without one is an error that says to name a commit.
- A directory is a recipe on this computer, for its author. It is added at its current content, with no `ref` or `commit`.

Whatever the reference, runy resolves it to a commit id and records that.

### Looking at a recipe

```
$ runy recipe show github:acme/recipes/cloud-vm@v1.2.0
cloud-vm v1.2.0 (commit 3f9c2e17, sha256 ab12f0c4)
A vm on the smol machines cloud, reached over ssh and by name

files:      cloud.yaml, README.md
declares:   vm.instance/cloud
namespace:  _ (the top level: its resources start as soon as they are added)

runs on this computer:   nothing
writes on this computer: nothing
machines:
  cloud  driver smolcloud, debian:bookworm-slim, 2 cpus, 4096 MiB, open network
    mounts of this computer: none
    hooks.create:
      apt-get update && apt-get install -y git openssh-server
      git clone https://git.example.com/acme/app.git /work/app
    hooks.start:
      git -C /work/app pull -q --ff-only
secrets:
  smol   read by vm.instance/cloud (the driver's API key)   not set
tasks granted to machines: none
agents: none
ports and domains: none
```

The summary is computed from the recipe's parsed documents, never from what `recipe.json` or the README say. It lists:

| section | what it shows |
|---|---|
| runs on this computer | every command a resource runs on the host, verbatim: a `process`, a `task`, a `watcher`, a `secret` that reads a `command`, with its `cwd` |
| writes on this computer | every `file` path, every `folder` and `worktree` |
| machines | each `vm.instance`, `vm.template` and `box`: driver, image, size, network and egress policy, host folders it mounts and whether read-only, host ports, and its hooks and build steps verbatim |
| secrets | each secret read, by which resource, and how it reaches a machine: `resource` (the value enters the machine), `proxy` (the gateway, the value stays on the host) or `credential` |
| tasks granted to machines | each `tasks` entry: which machine may start which host command |
| agents | each `agent.template` and `agent.instance`: harness, model, `permissions.mode`, the `allow` and `deny` rules, and where it runs |
| ports and domains | each `port` with its `domains` |

A section with nothing to show says `none` or `nothing`; none is left out. A command is shown as written: runy does not judge what a shell line does. An expression is shown unrendered.

### Adding

```
$ runy recipe add github:acme/recipes/cloud-vm@v1.2.0
... the summary above ...
adds:    .runy/recipes/cloud-vm/ (2 files), as part of the source .runy
writes:  .runy/smol.secret.yaml (a stub: set its value with `runy secret set smol`)
Add? [y/N] y
added cloud-vm v1.2.0
next: runy secret set smol < key.txt
```

```
runy recipe add <REF> [--name <NAME>] [--ns <NAME>] [--dir <DIR>] [--context <NAME>] [--yes]
```

- Nothing is written before the confirmation. Without a terminal the command needs `--yes`, and fails without it: `not a terminal: pass --yes to add without the confirmation`. With `--yes` the summary is still printed.
- The files are copied unchanged to `--dir`, by default `.runy/recipes/<name>` under the workspace's root. `--name` adds the recipe under another name (a second copy of one recipe).
- The namespace is `--ns`, else the recipe's `namespace`.
- When the destination is inside a folder that `sources` or a context already names, the recipe is part of that source and the config's `sources` and `contexts` do not change. Its namespace is then that source's: asking for another is refused with `` .runy/recipes/cloud-vm is inside the source .runy, whose namespace is `_`: pass --ns _ or a --dir outside it ``.
- Otherwise the destination becomes an entry `{ "path", "namespace" }` of `sources`, or of the context `--context` names, which is created when the config has none of that name. A daemon that has not loaded that context does not load the recipe.
- For each of the recipe's `secrets` no document of the workspace declares in that namespace, `add` writes a stub `<name>.secret.yaml` outside the recipe's folder, in the source `runy secret set` would choose, with the `inject` the recipe gives and no value. It prints the `runy secret set` command for each. A resource that reads a secret without a value is in `Error` until it is set. A secret that exists is left as it is, and named in the summary as `set` or `not set`.
- Before anything is written, the workspace is checked with the recipe in place, over `sources` and every context. An id the workspace already declares is refused: ``vm.instance/cloud is already declared by .runy/cloud.yaml: add the recipe in another namespace (--ns)``. Any other error of the check is refused the same way, with the check's line.
- A recipe whose `runy` is newer than this runy is refused: `cloud-vm needs runy 1.4.0 or newer (this is 1.3.2)`.
- `add` contacts no daemon. A daemon that watches the checkout reads the new files as it reads any edit. Resources at the top level start then; a namespace stays as it was, and a new one is off until `runy ns enable`. `add` never enables a namespace; it prints the command.

`add` records the recipe in the config:

```json
{
  "sources": [".runy"],
  "recipes": {
    "cloud-vm": {
      "from": "github:acme/recipes/cloud-vm",
      "ref": "v1.2.0",
      "commit": "3f9c2e17a0b94c5d8e6f71a2b3c4d5e6f7a8b9c0",
      "sha256": "ab12f0c4...",
      "path": ".runy/recipes/cloud-vm",
      "namespace": "_"
    }
  }
}
```

`sha256` is over the recipe's files, by path and content. A daemon ignores `recipes`: it reads the files through the sources, and only the `runy recipe` commands read the key. The files and the config are meant to be committed, so the recipe reaches every clone of the repository, a vm's included, without a download.

### Listing

```
$ runy recipe list
NAME      FROM                          REF     NAMESPACE  STATE
cloud-vm  github:acme/recipes/cloud-vm  v1.2.0  _          pinned
tickets   github:acme/recipes/tickets   v1.1.0  tickets    edited
```

`STATE` is `pinned` (the files match `sha256`), `edited` (they do not) or `missing` (the folder is gone). `--latest` asks each repository for its highest tag and adds a `LATEST` column; without it nothing is fetched.

### Updating

```
runy recipe update <NAME> [--to <REF>] [--force] [--yes]
```

- Without `--to` it moves to the repository's highest version tag.
- It prints the documents added, changed and removed, the changed lines of each, and the summary's sections that differ, marked `new` and `gone`: a version that begins to grant a task to a machine or to run a command on the host says so on a line of its own.
- Each removed document is named with what removing it destroys: `removes vm.template/sandbox: its builds are deleted`, `removes vm.instance/cloud: its machine and disk are deleted`, `removes worktree/review: its folder is deleted`. A document that only moved to another file of the recipe is not removed.
- Edited files are refused: `cloud-vm was edited since it was added (cloud.yaml): pass --force to replace the edits, or keep them and update by hand`. `--force` prints the edits it discards.
- The confirmation, `--yes` and the check of the result are as for `add`. On yes the folder's content is replaced and the config's entry rewritten. Secret stubs and the user's own files are not touched; a secret a new version adds gets its stub.

### Removing

`runy recipe rm <NAME> [--yes]` prints every resource the recipe declares with what removing it destroys, as `update` does, asks, then deletes the folder, the config's entry, and the `sources` or context entry `add` made. Secret documents stay, and the command names them.

### Trust

- A recipe is added by one person, who sees the summary, and reaches everybody else as files in the repository's history. Nothing asks again on a clone: a checkout's resource files are trusted as a whole, as before this proposal.
- The summary is a reading aid and not a boundary. It shows every command and grant, and does not analyse shell text or what an image contains.
- runy does not verify who published a repository. The pin is to a commit id, so a moved tag does not change what an existing lock means, and `update` shows the commit it moves to.
- An agent with `permissions.mode: all` is accepted only where runy accepts it today, in a vm; the summary prints the mode and the place.

### Errors

| situation | message |
|---|---|
| the reference does not parse | `` `x` is not a recipe reference: github:<owner>/<repo>[/<path>][@<tag or commit>] or a directory `` |
| the folder has no `recipe.json` | `github:acme/recipes/cloud at v1.2.0 is not a recipe: it has no recipe.json` |
| the repository or the ref cannot be fetched | `cannot fetch github:acme/recipes at v9: <the answer>` |
| the name is taken | `a recipe cloud-vm is already added (v1.2.0): update it, or add this one with --name` |
| the destination exists | `.runy/recipes/cloud-vm exists and is not a recipe's folder` |
| `update` or `rm` of an unknown name | `no recipe x (recipes: cloud-vm, tickets)` |

## Compatibility

New commands and one new config key. An older runy ignores `recipes` (its `runy check` warns about an unknown key) and runs an added recipe's files like any others, as long as it knows their kinds. Existing resource files and configs are unchanged. A folder copied from a recipe by hand, without a `recipes` entry, keeps working and is simply not a recipe to the commands.

## Alternatives

- **A live remote source** (`sources: ["github:acme/recipes/cloud-vm@v1.2.0"]`, fetched by the daemon). Set aside: removing a document deletes what its resource made, so a repository that drops a file would delete a user's machine at the next fetch; a daemon in a vm without a way out could not load its workspace; a change would reach every daemon without anyone seeing a summary; and the daemon would gain a network dependency at start. A vendored copy can still be compared with its origin at any time.
- **Applying a recipe into the daemon** (`runy apply` from a URL). Applied documents are not in the repository, so they do not reach a clone or a vm, and `runy secret set` and `runy check` do not cover them. It may still suit trying a recipe out, see the open questions.
- **Text templating of the YAML** with values, as chart tools do. Resource files already have expressions, and a rendered copy differs from its origin, which makes `edited` meaningless and every update a merge.
- **Parameters at add time** (`-p region=eu`). The same problem: the copy would differ from the origin. See the `value` kind below.
- **Git submodules or subtrees.** They work today and pin a commit, but nothing shows what the files amount to, and a submodule is absent from a clone until it is initialised.
- **A registry of packaged recipes.** More to run and to trust than a git host, with no gain for a folder of text files.
- **Asking every daemon to trust a recipe's content hash before it reconciles it.** Needed for a live source. For files in a checkout it would be a second trust model beside the existing one, and a vm's daemon has nobody to ask.

## Open questions

- Parameters. This proposal has none: a user edits the copy, which makes it `edited`. A later proposal could add a `value` kind (`kind: value`, read as `${ value.region }`) with a recipe declaring the values it reads and `add` writing their stubs beside the secret stubs, so the recipe's files stay identical to their origin.
- One repository with many recipes shares its version tags. Should a tag be able to name one recipe (`cloud-vm/v1.2.0`)?
- The default destination is inside the source of a workspace whose source is `.runy` itself, which fixes the namespace to that source's. Is another default better there?
- Should `runy check` warn about an `edited` or `missing` recipe, or is `runy recipe list` enough?
- Hosts other than GitHub: a general `git:<url>` reference, and private repositories.
- `runy recipe search`, over an index a recipes repository generates.
- A try-out without a checkout: `runy recipe add --apply`, which stores the documents in the daemon instead of in files.
- Should a publisher be able to sign a version, and `add` to name the signer?

## Status

Draft (2026-12-19)

The number 0007 is taken by a proposal on template layering that is being written.
