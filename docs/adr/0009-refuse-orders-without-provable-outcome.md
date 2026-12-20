# 9. Refuse automated orders where outcomes can't be proven

Status: Accepted (2026-12-20)

## Context

Without a lookup, a timeout can leave a real position nobody knows about.

## Decision

Automated orders are refused on providers that cannot prove an order's outcome (no lookup by our own ID) unless the user opts in for that account. With opt-in, an Unknown outcome holds the account.

## Consequences

Opt-in is per account and recorded. The hold is the safety net.
