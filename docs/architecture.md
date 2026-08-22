# Architecture Foundation

## Guiding shape

Keep the domain independent from delivery mechanisms and vendors. A practical
starting boundary is:

- **Presentation:** inventory, asset detail, import review, and settings flows.
- **Application:** use cases, authorization, orchestration, and transactions.
- **Domain:** assets, records, valuations, locations, and business rules.
- **Infrastructure:** persistence, object storage, search, AI extraction, and
  external integrations.

The implementation may be a modular monolith initially. Split services only
when operational or scaling evidence justifies the extra complexity.

## Core concepts

- **Asset:** a physical or digital item tracked by a user or household.
- **Category:** a classification used for browsing and reporting.
- **Location:** a physical or logical place associated with an asset.
- **Record:** a file or note related to an asset, including its source metadata.
- **Valuation:** an amount, currency, effective date, source, and review state.
- **Import:** source material plus proposed fields and their review outcome.

## Invariants

- Every asset belongs to an authorized principal.
- Monetary amounts always include a currency.
- An estimate includes an effective date and source.
- AI-proposed data is distinguishable from user-confirmed data.
- Deleting metadata does not silently orphan stored files.
- Archive, restore, and delete operations are intentionally distinct.

## Decisions to make before implementation

Document the chosen application stack, identity model, database, file storage,
search approach, supported import formats, AI provider boundary, encryption
strategy, retention policy, and deployment target. Record consequential choices
as short decision records under `docs/decisions/`.
