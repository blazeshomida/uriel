# Glossary

The terms Uriel uses for its domain. Code, docs and the API use these words with these meanings. Decision records live in [docs/adr/](docs/adr/README.md).

| Term | Meaning |
| --- | --- |
| Provider | A company or API Uriel connects to, such as MFP (MyFundedPerps) or ProjectX. Implements MarketData, Brokerage or both. |
| Account | One trading account at a provider. Owned by exactly one node. |
| Node | A running `uriel` process that owns accounts: it keeps their journal and keys and alone sends their orders. |
| Hub | A running `uriel` process that clients talk to. It reads node state and forwards commands, and never trades. |
| Strategy | Code that decides what to trade. Built in and written in Rust for now. |
| Deployment | A strategy plus settings, attached to one or more accounts, with per-account overrides. |
| Job | A saved unit of work made of steps, written before anything is sent. It can be recovered after a restart and can hold its account. Replaces mfp_bot's "operation". |
| Step | One order request inside a job, such as an entry or the close of what the entry opened. |
| Hold | The block on new jobs for an account while a job is unresolved. |
| Release | An operator's audited assertion that ends an unresolved job as not executed or possibly executed. |
| Unknown | The state of a step that may have reached the provider but has no proof either way. |
