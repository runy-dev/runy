# 0006: Contexts

## Summary

A workspace config names sets of sources, `contexts`, that a daemon loads only when it is told to: `runy load --context <name>` on a daemon, or `contexts: [<name>]` on a vm, whose daemon then loads them in the workspaces the host registers there. One config serves the desk, the vms it hosts and any other role, and each daemon runs only its part.

## Motivation

Every daemon that registers a checkout loads all of the config's `sources`. A repository whose resources differ by role (what runs on the desk that hosts the vms, what runs inside a sandbox vm, what a service vm runs) has to keep the role-specific folders out of `sources` and load them by hand with `runy load` on each daemon, by path. A vm cannot say which of them its daemon loads, so a new vm starts with none until someone loads them inside it, and renaming or adding a folder means repeating `runy load` everywhere.

## Behaviour

```json
{
  "sources": [".runy/workspace"],
  "contexts": {
    "desk": [".runy/desk"],
    "sandbox": [".runy/sandbox", { "path": "services/web/.runy", "namespace": "web" }]
  }
}
```

- `contexts` maps a name to a list of entries of the shape of `sources`. A name is a lowercase letter, then lowercase letters, digits and `-`, at most 63 characters. A bad name or entry makes the config invalid. A folder that does not exist is a warning, as for `sources`.
- `runy load --context <name>` loads a context and `runy unload --context <name>` stops it, removing the resources of its folders that nothing else wants. The daemon remembers a loaded context by name across restarts and reads its entries from the config each time it reads it, so an edit of the entries applies when the workspace starts, on its `restart` signal and on every load or unload of a context.
- A name the config does not define is refused at load: ``the workspace config defines no context `x` (contexts: desk, sandbox)``. A loaded context the config later drops loads nothing, and the workspace shows ``context `x` is loaded but the workspace config does not define it; it loads nothing``.
- A folder named with the same namespace by `sources` and a context, or by two contexts, is read once and kept while any of them wants it. Other overlaps are dropped with a warning, as between sources.
- `runy unload <dir>` refuses a folder that comes from a context and names `runy unload --context`. `runy sources` shows each folder's origins (`.runy.json`, `context <name>`, `loaded`) and the loaded contexts with who loaded them.
- A `vm.instance` or `vm.template` takes `contexts: [<name>, ...]`, which needs `daemon: true`. Every registration of the vm's `workspaces` sends the list, and the contexts the host loads in each of them become exactly those; the ones loaded inside the machine by hand stay. An instance's or a branch's own `contexts` replaces the template's or the source's. A change closes the link and opens it again, without touching the machine.
- `runy check --context <name>` (repeatable) checks the sources with those contexts' folders, so a reference to a resource that only another context declares is an error. A name the config does not define is a usage error.
- Nothing loads a context by itself, a reference to one of its resources included.

## Compatibility

A config without `contexts` behaves as before. An older runy ignores `contexts` in a config (its `runy check` warns about an unknown key) and loads only `sources`. An older host does not know the vm key and reports it as an unknown key of the spec. A guest daemon follows the host's build, so the host and the daemon it registers workspaces on agree.

## Alternatives

- Keeping role folders out of the config and loading them by path: what this replaces.
- Selecting folders by the daemon's host name or a label in the config: ties the config to the names of computers, and a vm's role does not follow from its name.
- A reference loading the context that declares its target: makes what runs depend on what is read, and a typo would start a whole role.

## Open questions

None.

## Status

Accepted (2026-12-19). In the nightly channel.
