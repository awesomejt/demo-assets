# Repository Agent Instructions

## Purpose and status

Build an AI-assisted personal asset manager. The repository is currently in its
foundation stage, so do not assume a framework, database, or deployment target
until one is selected and documented.

## Before changing code

- Read `README.md` and the relevant files in `docs/`.
- Inspect the current tree, Git status, and existing project commands.
- Preserve user work and keep unrelated changes out of the task.
- Clarify or document decisions that materially change the product scope, data
  model, trust boundary, or operating cost.

## Product rules

- Treat AI extraction, categorization, and valuation as reviewable suggestions.
- Preserve provenance for imported values and uploaded records.
- Keep physical and digital assets distinguishable without duplicating shared
  behavior.
- Never present estimated values as certified appraisals or financial advice.
- Do not use real personal documents or identifying data in fixtures or tests.

## Engineering rules

- Keep domain logic separate from storage, UI, AI providers, and file processing.
- Validate data at system boundaries and make authorization checks explicit.
- Prefer reversible schema changes and deterministic migrations.
- Add focused tests for changed behavior, especially ownership, permissions,
  document handling, money, and AI review flows.
- Update documentation when setup, commands, behavior, or architecture changes.

## Validation and completion

Use the repository's actual formatter, linter, type checker, and test commands
once they exist. A change is complete when relevant checks pass, sensitive data
is absent, user-facing behavior and failure paths are covered, and the docs
match the implementation. Report commands run and any residual risk.
