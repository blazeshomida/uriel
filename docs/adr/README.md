# Decision records

Each record gives a decision, why it was taken and what follows from it. Terms are defined in the [glossary](../../GLOSSARY.md).

| # | Decision | Status |
| --- | --- | --- |
| [1](0001-own-core-model-with-nautilustrader-names.md) | Own small Rust core model, NautilusTrader names | Accepted |
| [2](0002-one-binary-for-hub-and-node.md) | One binary runs as hub, node or both | Accepted |
| [3](0003-single-machine-first.md) | Single machine first, node ownership in the model | Accepted |
| [4](0004-one-owning-node-per-account.md) | One owning node per account | Accepted |
| [5](0005-node-stays-safe-without-hub.md) | A node stays safe without the hub | Accepted |
| [6](0006-provider-keys-only-on-owning-node.md) | Provider keys only on the owning node | Accepted |
| [7](0007-sqlite-per-node.md) | One SQLite database per node | Accepted |
| [8](0008-marketdata-and-brokerage-capabilities.md) | MarketData and Brokerage provider capabilities | Accepted |
| [9](0009-refuse-orders-without-provable-outcome.md) | Refuse automated orders where outcomes can't be proven | Accepted |
| [10](0010-own-rest-and-websocket-api.md) | Own REST and WebSocket API | Accepted |
| [11](0011-api-spec-generated-from-rust.md) | API spec generated from Rust types | Accepted |
| [12](0012-built-in-rust-strategies.md) | Built-in Rust strategies behind one interface | Accepted |
| [13](0013-maintenance-is-an-ordinary-strategy.md) | Maintenance is an ordinary strategy | Accepted |
| [14](0014-deployments-many-to-many.md) | Deployments link strategies and accounts many-to-many | Accepted |
| [15](0015-first-slice-runtime-with-maintenance.md) | First slice: strategy runtime with maintenance against a mocked MFP | Accepted |
| [16](0016-projectx-second-provider.md) | ProjectX is the second provider | Accepted |

## Deferred

- **Engine-enforced account risk limits before every order.** Backlogged (Linear MAI-24), because providers don't all report account data at MFP's level of detail.

## Rejected

- **Hyperliquid as the second provider.** ProjectX was chosen instead ([16](0016-projectx-second-provider.md)).

## Open questions

Not decided yet. These are recorded so they aren't lost; none of them is a decision.

1. **Several deployments on one account:** whether two deployments may run on the same account at once, given that only one job per account can be unresolved.
2. **Topstep evaluation accounts:** whether they may place orders through the ProjectX API. Topstep's help page says live funded accounts may not, and that orders may not come from a VPS, VPN or remote server.
3. **Account risk limits:** when to revisit engine-enforced limits (MAI-24), since ProjectX reports no loss floors and a firm rules layer would have to compute them.
4. **Hub and node connection:** how the hub finds and trusts nodes across machines. Tailscale is the stated direction for remote access; the details are not designed.
5. **Later features:** coordination across accounts (needs the hub) and strategies outside the binary (scripts or WebAssembly).
