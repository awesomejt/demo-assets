# Development Guide

## Current stage

No runtime stack is committed yet. Choose technology based on the product's
privacy, document-handling, accessibility, and portability requirements rather
than convenience alone.

## Expected workflow

1. Start from a user-visible requirement in `docs/product.md`.
2. Define acceptance cases, including authorization and failure paths.
3. Implement the smallest coherent vertical slice.
4. Add automated tests at the cheapest reliable layer.
5. Run formatting, static analysis, tests, and a focused manual check.
6. Update documentation and decision records in the same change.

## Baseline quality gates

Once the stack exists, provide single-command entry points for setup, format,
lint, type or static checking, unit tests, integration tests, and local run.
Continuous integration should run all non-destructive gates on every change.

## Test data

Use synthetic assets, documents, images, identities, and monetary values. Fixtures
must not contain real receipts, serial numbers, addresses, account data, or
credentials. AI-dependent tests should use recorded or fake provider responses
for deterministic behavior.

## Definition of done

Behavior has acceptance coverage, authorization is enforced, errors are useful
without leaking private data, relevant automated checks pass, migrations are
safe, observability is adequate, and public documentation reflects the change.
