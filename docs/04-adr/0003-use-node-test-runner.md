---
status: accepted
date: 2026-10-11
decision-makers: project maintainers
---

# Use the built-in node:test runner

## Context and Problem Statement

The repo needs a `test` script that works without extra installs. `Nodejs01 Setput/package.json`
sets the `test` script to run the built-in Node.js test runner on
`Nodejs01 Setput/test/index.test.js`. The test file loads `node:test` and `node:assert/strict`.
No test framework appears in `Nodejs01 Setput/package.json`. Which test runner should the app use?

## Decision Drivers

* No test dependency to install or update.
* A `test` script that runs with the standard `npm test` command.

## Considered Options

* The built-in `node:test` runner with `node:assert/strict`
* Jest
* Mocha with Chai

## Decision Outcome

Chosen option: "The built-in `node:test` runner with `node:assert/strict`", because the repo has
no dependencies and the runner ships with Node.js.

### Consequences

* Good, because there are no test dependencies to install or update.
* Bad, because it has fewer matchers and reporters than Jest (inferred).

### Confirmation

The `test` script in `Nodejs01 Setput/package.json` runs `node --test test/index.test.js`, and
`Nodejs01 Setput/test/index.test.js` loads `node:test` and `node:assert/strict`. Adding a
framework dependency to `Nodejs01 Setput/package.json` would contradict this record.

## Pros and Cons of the Options

### Jest

* Good, because it is popular, with many matchers and reporters.
* Bad, because it adds a dev dependency and possibly config files.
* Bad, because the repo has no dependencies (inferred).

### Mocha with Chai

* Good, because both are established tools.
* Bad, because they add two extra dependencies.
* Bad, because the repo has no dependencies (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Nodejs01 Setput/package.json` (`test` script) and `Nodejs01 Setput/test/index.test.js`, both
added in commit `565e9a1` (2026-10-11). The original reasoning was not recorded; points marked
(inferred) are reconstructed. The script names one test file, so new test files need the script
updated (see R6 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).
