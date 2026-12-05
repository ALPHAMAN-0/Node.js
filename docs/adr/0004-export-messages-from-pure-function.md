# ADR-0004: Export messages from a pure function

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app must be testable. `Nodejs01 Setput/index.js` defines `buildMessages()` and exports it. The function returns an array of strings and prints nothing. The test file calls the function directly and checks the return value.

## Decision
The app returns its messages from an exported function. The module does not print them when it loads.

## Alternatives Considered
### Alternative 1: Print messages when the module loads
- **Pros**: `npm start` shows output.
- **Cons**: Tests would need to capture stdout.
- **Why not**: The tests check return values, so output capture is not needed (inferred).

### Alternative 2: Read messages from a file
- **Pros**: Messages can be edited without touching code.
- **Cons**: Adds file I/O to the tests.
- **Why not**: The code has no file I/O (inferred).

## Consequences
### Positive
- Unit tests need no mocks or stdout capture.

### Negative
- `npm start` prints nothing (see R5 in the [risks section](../architecture/11-risks-and-technical-debt.md)).

### Risks
- If a runner is added later and the tests do not cover it, the printed output can drift from `buildMessages()`.
