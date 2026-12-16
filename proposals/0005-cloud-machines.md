# 0005: Machines on the smol machines cloud

## Summary

A `vm.instance` with `driver: smolcloud` runs its machine on the smol machines cloud instead of on the host. It is a machine of the local daemon like a local one: the same hooks, runy binary, link, routed names, console, secrets and mesh announcement. The account's API key is a secret the vm names.

## Motivation

A local vm needs a host with hardware virtualization and enough memory. A workspace that wants a machine of another architecture, more machines than the host holds, or a machine that keeps running while the laptop sleeps has no way to declare one. A hosted machine API exists, and the parts of a vm above the machine (hooks, the binary, the link, names) do not depend on where the machine runs.

## Behaviour

```yaml
kind: secret
name: smol
spec:
  encrypted: |
    ...
---
kind: vm.instance
name: cloud
spec:
  driver: smolcloud
  cpus: 1
  memory: 256
  storage: 1
  net: true
  daemon: true
  smolcloud:
    api_key: ${ secret.smol }
```

- The `smolcloud` block takes `api_key` (required, a secret: a key written into the file is an error), `url` (the API's base, `https://api.smolmachines.com` by default), `arch` (`amd64` by default, or `arm64`) and `bridge_port` (`7001`). The key's value is read when each request is made and never stored, logged, shown or part of an error.
- `image` defaults to `alpine:3.20` and an empty `cmd` to a command that sleeps, so the machine runs until stopped. `cpus`, `memory` and `storage` are the machine's resources; `cpus` changes in place, `memory` and `storage` grow in place and never shrink. Every other key is the identity.
- The machine has no host ports or host folders. `ports` and `volumes` are errors, and `daemon: true` is required: ssh and the services in the machine are reached through the link, by their routed names.
- The link goes over the API's authenticated tunnel to a port the guest's bridge listens on. Each time the hub links, it resumes a paused machine, writes a fresh token into the machine and starts the listener unless it runs; the listener serves a connection only after it sent that token.
- The guest runy binary follows the machine's architecture, not the host's.
- Branches and egress policies are not supported yet: each is an error naming the driver.
- A credential binding is a credential stored in the account for the machine alone, with the secret's hosts and, for a header, the formatted value the API sets as that header. Each start and wake stores the current value; deleting the machine deletes its stored credentials.
- A pack is the stopped machine exported to the account's registry; the pack file names the artifact, and a machine `from` it (a template's instance) starts from the artifact. Templates build in a cloud builder machine, which also gets the template's credential bindings.
- A cloud machine has no host folder to clone from, so its hooks and a template's build steps fetch through the hub's gateway (`proxy` entries of `secrets`). With `daemon: true` and such an entry (or a `resource` or `tasks` entry), a vm is linked before its hooks run and waits for the link, and a template's builder is linked while its steps run, granted only the `proxy` entries. The daemon inside holds its registered workspaces until the hooks passed, so its stacks do not start ahead of them. This holds for every driver.
- A size over the account's limits for one machine is an error naming the limit, before the API is asked.
- A refused API call is the resource's error with the call and the API's answer; an answer that says it may be retried is tried again after a short wait.

## Compatibility

New keys and a new driver only. Existing resource files are unchanged. The messages that list the known drivers now name `smolcloud` too.

## Alternatives

- Reaching the guest daemon through the API's exec with stdin: the exec answers once the command ends, so it carries no long-lived stream.
- Publishing guest ports on the host as smolvm does: the cloud's published ports are reachable only through its authenticated paths, and the link already routes every service by name.
- A bridge without a token: the port is published only behind the account's key, but anything else that reaches the guest port (another process in the machine, the platform's network) would then get a bridge, and with it the guest daemon's API.

## Open questions

- Whether a machine the platform stops while idle should be started again by the hub when something asks for it, as a sleeping vm is woken.
- Egress policies map to a feature the API has; they are left for a later change.
- The registry keeps every exported artifact: the API has no call that deletes one.

## Status

Accepted (2026-12-15). In the nightly channel.
