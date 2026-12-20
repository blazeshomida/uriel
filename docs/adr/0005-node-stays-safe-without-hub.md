# 5. A node stays safe without the hub

Status: Accepted (2026-12-20)

## Context

The hub is a convenience, not part of the safety path.

## Decision

A node that loses the hub keeps managing its accounts safely (recovery, holds) and refuses new commands until it reconnects.

## Consequences

Nodes need no hub to stay safe; the hub may restart freely.
