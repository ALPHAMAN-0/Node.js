---
status: accepted
date: 2026-10-09
decision-makers: project maintainers
---

# Use CommonJS modules

## Context and Problem Statement

The app is a small Node.js learning project. `Nodejs01 Setput/index.js` uses `module.exports`,
and the test file uses `require()`. `Nodejs01 Setput/package.json` has no `"type": "module"`
field, so Node.js loads `.js` files as CommonJS. The root README teaches `require()` and
`module.exports` as core topics. Which module system should the app and its tests use?

## Decision Drivers

* The root README teaches the CommonJS module system.
* No extra configuration should be needed to run the code.

## Considered Options

* CommonJS (`require()` and `module.exports`)
* ES modules (`import` and `export`)

## Decision Outcome

Chosen option: "CommonJS", because the learning topics use it and it needs no extra
configuration in `Nodejs01 Setput/package.json`.

### Consequences

* Good, because it matches the module topics in the root README.
* Good, because no extra configuration is needed.
* Bad, because CommonJS is the older syntax, so learners also need to read ESM code elsewhere.

### Confirmation

`Nodejs01 Setput/package.json` has no `"type": "module"` field, and the `.js` files in
`Nodejs01 Setput/` (`index.js`, `test/index.test.js`) use `require()` or `module.exports`.
A change to ES module syntax without a manifest change would break `npm test`.

## Pros and Cons of the Options

### ES modules (`import` and `export`)

* Good, because it is the current JavaScript module standard.
* Bad, because it needs `"type": "module"` in `Nodejs01 Setput/package.json` or `.mjs` file names.
* Bad, because the repo teaches CommonJS (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Nodejs01 Setput/package.json` (added in commit `19a8cd0`, 2026-10-09, no `type` field),
`Nodejs01 Setput/index.js` and `Nodejs01 Setput/test/index.test.js` (commit `565e9a1`,
2026-10-11). The original reasoning was not recorded; points marked (inferred) are reconstructed.
