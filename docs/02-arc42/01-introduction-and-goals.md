# 1. Introduction and goals

The system is a small Node.js demo in `Nodejs01 Setput/`, used to learn Node.js basics, with unit
tests.

## Requirements overview

- `buildMessages()` returns three greeting lines (`Nodejs01 Setput/index.js`). See
  [RTM](../05-rtm/README.md) FR-01 and FR-02.
- `npm test` runs the unit tests in `Nodejs01 Setput/test/index.test.js` (FR-05).
- `npm start` loads the entry file, but it prints nothing (FR-03, partial).
- The root README lists planned topics: the global object, `__dirname`, `__filename`, `require`,
  `module.exports` and built-in modules. Their code is not in the repository (FR-04).

The full list is in the [RTM](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Maintainability (testability) | The message function is exported and tested without console or file I/O. NFR: none. Tests: FR-01, FR-02 ([RTM](../05-rtm/README.md)). |
| 2 | Portability | The package declares Node.js 18.0.0 or newer. NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)). |
| 3 | Simplicity (no ISO 25010 term; closest is maintainability) | The package is private and lists no runtime dependencies (inferred from the manifest). NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)). |

Motivations are taken from the code and the manifest. The repo does not state them, so they are
inferred.

## Stakeholders

| Role | Interest |
|------|----------|
| Learner (repository owner) | Learns Node.js basics (inferred from the root README) |
| Maintainer | Keeps the code, tests and docs consistent |
| Reviewer | Reads code and docs before a change is merged |

**Evidence:** `Nodejs01 Setput/index.js`, `Nodejs01 Setput/package.json`,
`Nodejs01 Setput/test/index.test.js`, `README.md`
