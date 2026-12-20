# 12. Built-in Rust strategies behind one interface

Status: Accepted (2026-12-20)

## Context

Fewer moving parts while the runtime takes shape.

## Decision

Strategies are built-in Rust code behind one strategy interface. Scripts or WebAssembly come later.

## Consequences

Adding a strategy means a new build for now.
