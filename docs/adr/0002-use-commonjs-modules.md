# ADR-0002: Use CommonJS modules

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app is a small Node.js learning project. `Nodejs01 Setput/index.js` uses `module.exports`, and the test file uses `require()`. `Nodejs01 Setput/package.json` has no `"type": "module"` field, so Node.js loads `.js` files as CommonJS. The root README teaches `require()` and `module.exports` as core topics.

## Decision
We write the app and its tests as CommonJS modules, using `require()` and `module.exports`.

## Alternatives Considered
### Alternative 1: ES modules (`import` and `export`)
- **Pros**: The current JavaScript module standard.
- **Cons**: Needs `"type": "module"` in `Nodejs01 Setput/package.json` or `.mjs` file names.
- **Why not**: The repo teaches the CommonJS system (inferred).

## Consequences
### Positive
- Matches the module topics in the README.
- No extra configuration is needed.

### Negative
- CommonJS is the older syntax, so learners will also need to read ESM code elsewhere.

### Risks
- Mixing ESM code into the package later needs changes to `Nodejs01 Setput/package.json`.
