# ADR-0003: Use the built-in node:test runner

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repo needs a `test` script that works without extra installs. `Nodejs01 Setput/package.json` sets the `test` script to run the built-in Node.js test runner on `Nodejs01 Setput/test/index.test.js`. The test file loads `node:test` and `node:assert/strict`. No test framework appears in `Nodejs01 Setput/package.json`.

## Decision
We test with the built-in `node:test` runner and `node:assert/strict`.

## Alternatives Considered
### Alternative 1: Jest
- **Pros**: Popular, with many matchers and reporters.
- **Cons**: An extra dev dependency and possibly config files.
- **Why not**: The repo has no dependencies (inferred).

### Alternative 2: Mocha with Chai
- **Pros**: Established tools.
- **Cons**: Two extra dependencies.
- **Why not**: The repo has no dependencies (inferred).

## Consequences
### Positive
- No test dependencies to install or update.

### Negative
- Fewer matchers and reporters than Jest (inferred).

### Risks
- The test file is named in the `test` script. New test files need the script updated (see R6 in the [risks section](../architecture/11-risks-and-technical-debt.md)).
