# Requirements Traceability Matrix

The requirements below come from the root `README.md`, from `Nodejs01 Setput/package.json`
(description, scripts and `engines`), and from behaviour the code clearly shows. The repo has no
issue tracker or requirements document. Traced against commit `5b6571e` (code as of `030518c`,
2026-12-06).

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | `buildMessages()` returns an array of three greeting lines, starting with "Hello, World!". | `Nodejs01 Setput/package.json` (description) | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-export-messages-from-pure-function.md) | `Nodejs01 Setput/index.js` | `Nodejs01 Setput/test/index.test.js` | Implemented |
| FR-02 | Each message is a non-empty string. | Inferred from code | [arc42 §10](../02-arc42/10-quality-requirements.md) | `Nodejs01 Setput/index.js` | `Nodejs01 Setput/test/index.test.js` | Implemented |
| FR-03 | `npm start` runs the app entry point. | `Nodejs01 Setput/package.json` | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-export-messages-from-pure-function.md) | `Nodejs01 Setput/index.js` | None (no automated test) | Partial |
| FR-04 | The repo demonstrates the global object, `__dirname`, `__filename`, `require`, `module.exports` and built-in modules. | `README.md` | [arc42 §3](../02-arc42/03-context-and-scope.md) | None in repo | None (no automated test) | Not implemented |
| FR-05 | `npm test` runs the node:test suite in `Nodejs01 Setput/test/index.test.js`. | `Nodejs01 Setput/package.json` (scripts) | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-use-node-test-runner.md) | `Nodejs01 Setput/package.json` | None (no automated test of the script itself) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The app declares support for Node.js 18.0.0 or newer. | `Nodejs01 Setput/package.json` | [arc42 §2](../02-arc42/02-architecture-constraints.md), [arc42 §10](../02-arc42/10-quality-requirements.md) | `Nodejs01 Setput/package.json` | None (no automated test) | Unverified |
| NFR-02 | The package is marked private and lists no runtime dependencies. | `Nodejs01 Setput/package.json` | [arc42 §4](../02-arc42/04-solution-strategy.md), [arc42 §10](../02-arc42/10-quality-requirements.md) | `Nodejs01 Setput/package.json` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 7 (5 FR, 2 NFR) |
| With an automated test | 2 (FR-01, FR-02) |
| Implemented / Partial / Not implemented / Unverified / Removed | 4 / 1 / 1 / 1 / 0 |

## Gaps

- **No automated test:** FR-03, FR-04 (no code), FR-05, NFR-01, NFR-02.
- **Stated but not implemented:** FR-04 (the root README names global object, module and built-in
  module topics; the topic folder `Test 1 (Global Object Module)` is not in the repo).
- **Partial:** FR-03 (`npm start` runs the entry file, but the module prints nothing since
  `eff0b8b`).
- **Unverified:** NFR-01 (declared, not tested on any Node.js version).
- **Conflicting statement:** `Nodejs01 Setput/Readme.md` says `npm install lodash`, but the manifest
  has no lodash dependency (see R2 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).
- **Requirement not in the code:** none found beyond the list above.
