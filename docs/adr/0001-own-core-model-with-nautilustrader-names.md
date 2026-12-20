# 1. Own small Rust core model, NautilusTrader names

Status: Accepted (2026-12-20)

## Context

mfp_bot's rules (Unknown never becomes Rejected, account holds) are stricter than NautilusTrader's defaults, and its engine is a large dependency before any real venue test.

## Decision

Uriel has its own small Rust core model and reuses NautilusTrader's names where they fit. NautilusTrader is not adopted.

## Consequences

A NautilusTrader bridge stays possible later. Uriel owns its reconciliation code.
