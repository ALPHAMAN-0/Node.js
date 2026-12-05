---
status: accepted
date: 2026-10-11
decision-makers: project maintainers
---

# Export messages from a pure function

## Context and Problem Statement

The app must be testable. `Nodejs01 Setput/index.js` defines `buildMessages()` and exports it.
The function returns an array of strings and prints nothing. The test file calls the function
directly and checks the return value. How should the app make its messages available for testing?

## Decision Drivers

* Unit tests should check the messages without mocks or output capture.
* The messages should be plain data that the test can compare.

## Considered Options

* Return the messages from an exported function, and do not print them on load
* Print the messages when the module loads
* Read the messages from a file

## Decision Outcome

Chosen option: "Return the messages from an exported function, and do not print them on load",
because the tests can check the return value directly.

### Consequences

* Good, because unit tests need no mocks or stdout capture.
* Bad, because `npm start` prints nothing (see R5 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`Nodejs01 Setput/test/index.test.js` calls `buildMessages()` and asserts on its return value.
`Nodejs01 Setput/index.js` contains no `console.log` call.

## Pros and Cons of the Options

### Print the messages when the module loads

* Good, because `npm start` shows output.
* Bad, because tests would need to capture stdout.
* Bad, because the tests check return values, so output capture is not needed (inferred).

### Read the messages from a file

* Good, because messages can be edited without touching code.
* Bad, because it adds file I/O to the tests.
* Bad, because the code has no file I/O (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Nodejs01 Setput/index.js` and `Nodejs01 Setput/test/index.test.js`. `buildMessages()` first
appears in commit `565e9a1` (2026-10-11), which also added a block that printed the messages
when the file ran directly. Commit `eff0b8b` (2026-10-31) removed that block, so the module now
prints nothing. The original reasoning was not recorded; points marked (inferred) are
reconstructed. If a runner is added later, its output must match `buildMessages()`, and tests
must cover it.
