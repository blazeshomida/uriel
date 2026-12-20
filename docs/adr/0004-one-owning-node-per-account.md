# 4. One owning node per account

Status: Accepted (2026-12-20)

## Context

Two machines must never send orders for the same account. Some firms tie order placement to a machine (Topstep reportedly requires the trader's own device).

## Decision

Each account is owned by exactly one node. That node holds the account's journal and alone sends its orders. The hub reads state and forwards commands; it never trades.

## Consequences

Placing an account means choosing its node. A hub fault cannot cause a duplicate order.
