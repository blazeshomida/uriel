# 8. MarketData and Brokerage provider capabilities

Status: Accepted (2026-12-20)

## Context

Market data should be kept apart from account data and execution.

## Decision

Providers expose two capabilities: MarketData, and Brokerage (account data and execution). Each provider in `providers/<name>` implements one or both. An account may take data from one provider and trade through another.

## Consequences

Replaces the `adapter-*` crates proposed in an earlier draft of the model. Each provider declares a capability record.
