# 7. One SQLite database per node

Status: Accepted (2026-12-20)

## Context

mfp_bot's SQLite store already meets the durability needs (write-ahead log, full sync, one unresolved job per account).

## Decision

Each node keeps one SQLite database.

## Consequences

No database server to run. The hub reads node state through the API.
