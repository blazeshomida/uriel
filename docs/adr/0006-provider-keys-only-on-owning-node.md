# 6. Provider keys only on the owning node

Status: Accepted (2026-12-20)

## Context

A hub or a database copy must not leak trading access.

## Decision

Provider keys live only on the owning node: local config, the OS keychain or a 1Password reference. They are never stored in the database or sent to the hub.

## Consequences

Moving an account to another node means setting up its keys there.
