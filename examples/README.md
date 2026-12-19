# Examples

Resource files for whole setups, one folder each, with a README that says what the setup does, how to load it and what to change for your own repository. They use neutral names (`acme`, `git.example.com`) and contain no secret values: each secret is a stub that `runy secret set` fills in.

| folder | what it sets up |
|---|---|
| [`agents/`](agents/README.md) | coding agents in vms, one vm per ticket of the board, and an integrator agent in a vm of its own that lands their pull requests; the hub keeps the tokens behind its gateway and moves `main` through a task |

Each example passes `runy check` with every context it declares. The kinds and keys they use are documented at [runy.dev](https://runy.dev) and specified in [`spec/kinds/`](../spec/kinds/).
