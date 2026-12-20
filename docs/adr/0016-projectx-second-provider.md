# 16. ProjectX is the second provider

Status: Accepted (2026-12-20)

## Context

Of the options researched (ProjectX, Lucid Trading, My Funded Futures), it fits futures prop trading best, and its account-unique order tag can prevent duplicate orders.

## Decision

ProjectX (TopstepX) is the second provider. Its provider crate is built first against mocks written from its public docs; real orders come only from a home node, once a Topstep account is set up (planned).

## Consequences

Topstep reportedly forbids placing orders from a VPS and keeps live funded accounts off the API, so that account's node runs at home. Evaluation account rules are unconfirmed (see [Open questions](README.md#open-questions)).
