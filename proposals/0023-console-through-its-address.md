# 0023: The console reaches machines through its own address

## Summary

A console opened at a public address or on a phone shows machines and paired computers as one on the computer itself does. Its calls for them go to the address the page came from, and the daemon there passes them on.

## Motivation

The console calls the daemon of a machine at its API name, `api.sandbox.localhost`. That works on the computer that holds the machine and on its paired computers. A console behind a tunnel, at `https://runy.example.com`, cannot open any machine: the machine refuses a page it does not know, and on a phone `localhost` is the phone. The page then says only "Failed to fetch".

## Behaviour

A page at a local name (a loopback host, `runy.localhost`, `dev.runy.localhost`, an API name under `localhost`) calls the other daemons at their API names, as before. A page at any other address sends the call to `/to/<api name>/` at its own address. The daemon passes it on over the machine's link, or over the mesh to a paired computer or a machine of one.

The daemon does so only for a page of the same address that its API answers, only for calls a web page may make, and only to the API of a linked machine or a paired computer. Everything else is `403`. A machine is untrusted: it learns nothing of who the person is, and of its answer only that of the call is passed on.

When no answer comes, the page says so:

| cause | the page says |
|---|---|
| no answer from the address | `Cannot reach sandbox: no answer from runy.example.com. Check the connection, or reload the page to sign in again` |
| a page came instead of an answer: a sign-in's, or the console's from a daemon of an older version | `Cannot reach sandbox: runy.example.com answered with a page. Reload to sign in again, or, if runy there is too old to pass the call on, update it with: runy self upgrade` |
| the daemon is of an older version and has no console of its own | `Cannot reach sandbox: runy at runy.example.com is too old to pass the call on, update it with: runy self upgrade` |
| the machine is no longer connected | `Cannot reach sandbox: no machine and no paired computer is connected at api.sandbox.localhost` |

A console at a public address gives whoever opens it control of the daemon, its machines and its paired computers. runy asks for no sign-in of its own, so one MUST be in front of the address.

## Compatibility

Nothing changes at the local names, for resource files or for commands. A paired computer of an older version is reached as before.

## Alternatives

- **One way for every page.** A browser opens six connections to a host over HTTP/1.1. A tab that shows a machine's output holds five with one paired computer, so the page would stop answering with a second one.
- **The machine accepts the public address.** That does not help on a phone, and it loosens a rule that keeps untrusted pages out.
- **A header that names the machine.** A daemon of an older version would ignore it and run the call itself, on the wrong computer.

## Open questions

- Whether runy asks for a sign-in of its own at addresses that are not local.

## Status

Accepted, in the nightly channel (2026-12-31)
