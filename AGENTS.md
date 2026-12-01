# ExWalmart

Elixir client for the [Walmart Affiliate API](https://walmart.io/docs/affiliates/v1/introduction):
search the Walmart.com catalogue, look up live price and availability, locate stores,
and build add-to-cart links (including one link for a whole basket).

Built like the sibling clients: Req + Jason, a small client struct, `{:ok, _}` / `{:error, _}`,
`Req.Test`-backed tests. README has installation and endpoint coverage.


## Conventions

- HTTP with `Req`, JSON with `Jason`. Return `{:ok, value}` or `{:error, reason}`.
- Tests must not hit the network: use `Req.Test` or `Mimic` stubs already in the suite.
- Do not add dependencies unless asked. Keep the public API stable.
- Run `mix test` and `mix format --check-formatted` before committing.

