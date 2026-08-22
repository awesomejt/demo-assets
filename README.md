# Asset Manager

An AI-assisted personal asset inventory for understanding what you own, where it
is, what it is worth, and which records belong with it.

This repository is a software-development demo. It currently contains the
product and engineering foundation; the application stack has not been selected
or implemented.

## Product direction

The first useful version should let a person:

- record physical and digital assets;
- organize assets by category, owner, and location;
- attach receipts, warranties, photos, and notes;
- track purchase details, condition, and estimated value;
- search and filter the inventory; and
- use AI to extract draft asset details from documents or images.

AI-generated values and extracted fields must remain suggestions until a user
reviews them. The product is an inventory tool, not a custody service, appraisal,
or source of financial advice.

## Repository status

**Foundation stage.** Requirements, architecture, technology choices, and data
handling rules should be refined before feature implementation begins.

## Documentation

- [Product brief](docs/product.md) — users, scope, requirements, and success
  criteria
- [Architecture](docs/architecture.md) — domain model, boundaries, and
  invariants
- [Development guide](docs/development.md) — workflow and quality expectations
- [Agent instructions](AGENTS.md) — repository-specific guidance for coding
  agents

## Getting started

There are no build or runtime commands yet. When the initial stack is chosen,
add reproducible setup, test, and run instructions here and in the development
guide.

## Contributing

Keep changes small and reviewable. Record meaningful product or architecture
decisions in `docs/`, add tests with behavior, and never commit real personal
records, credentials, or documents.
