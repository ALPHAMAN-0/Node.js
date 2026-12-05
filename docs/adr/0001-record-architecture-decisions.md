# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. 2026-12-05 is the date this record was written.

## Context
The repository has a root README, a `CLAUDE.md`, an `ARCHITECTURE.md` and some notes. None of them records why the code has its current shape. The root `ARCHITECTURE.md` is already out of date. Decisions are easy to lose when they exist only in chat or in commit messages (inferred).

## Decision
We record architecture decisions as numbered ADRs in `docs/adr/`, in the Nygard format.

## Alternatives Considered
### Alternative 1: Keep decisions in the root README
- **Pros**: One file to read.
- **Cons**: The README covers learning topics. It has no place for a history of decisions.
- **Why not**: The README is for learners and has no decision history (inferred).

### Alternative 2: Keep decisions in a wiki
- **Pros**: Easy to edit in a browser.
- **Cons**: Not versioned with the code.
- **Why not**: The docs-as-code rule keeps docs in the repo (inferred).

## Consequences
### Positive
- Decisions are versioned with the code they describe.
- Each decision has a status, so a reader can tell what still applies.

### Negative
- Each decision needs an extra file and a row in the index.

### Risks
- ADRs go stale if they are not updated when the code changes.
