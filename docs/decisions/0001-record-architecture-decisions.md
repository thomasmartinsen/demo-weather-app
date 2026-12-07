# ADR-0001: Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-07
- **Owners:** @thomasmartinsen

## Context

Important decisions about the demo's runtime topology, API contract, and data
source would otherwise be lost across issues, pull requests, and chat.

## Decision

Record significant architecture decisions as numbered Markdown files in this
directory using the ADR template.

## Alternatives considered

- Keep decisions only in issues or pull requests.
- Use the repository README as an append-only decision log.
- Do not formally record decisions.

## Consequences

### Positive

- Decisions remain versioned and reviewable.
- Contributors and agents can recover reasoning and constraints.
- Current architecture remains distinct from historical decisions.

### Negative or tradeoffs

- The owner must keep ADR status and references current.

## Validation

Changes to runtime topology, hosting boundaries, external providers, or public
contracts should reference a new or existing ADR.

## References

- Architecture overview: `docs/architecture/overview.md`
