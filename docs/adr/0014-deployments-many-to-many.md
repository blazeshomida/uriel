# 14. Deployments link strategies and accounts many-to-many

Status: Accepted (2026-12-20)

## Context

Strategies and accounts should be many-to-many, so one bot can run across providers.

## Decision

A deployment is a strategy plus settings attached to any number of accounts at any providers, with per-account overrides such as size. A strategy can have several deployments. Each account's owning node runs its own copy of the strategy.

## Consequences

Coordination across accounts (for example hedging) is later and would need the hub.
