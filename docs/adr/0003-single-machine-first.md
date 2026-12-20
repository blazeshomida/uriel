# 3. Single machine first, node ownership in the model

Status: Accepted (2026-12-20)

## Context

The first slice needs one machine, but splitting later must not change the data model.

## Decision

Build single-machine first (hub and node in one process); node ownership is in the model from the start.

## Consequences

Moving an account to another machine is configuration, not a migration.
