# 11. API spec generated from Rust types

Status: Accepted (2026-12-20)

## Context

One source of truth, no hand-written spec drifting from the code.

## Decision

The API spec is generated from the Rust server's types (OpenAPI for REST, AsyncAPI for WebSocket), and TypeScript client types are generated from the spec.

## Consequences

Rust types are the contract; changing them changes the spec.
