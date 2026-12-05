# 1. Introduction and goals

## Purpose

A Node.js learning repository. Its code is a small demo app in `Nodejs01 Setput/`. The package description in `Nodejs01 Setput/package.json` reads: "Node.js setup demo with testable buildMessages() module."

## Key features

- `buildMessages()` returns three greeting lines (`Nodejs01 Setput/index.js`).
- `npm start` loads the entry file.
- `npm test` runs two unit tests (`Nodejs01 Setput/test/index.test.js`).
- The root README lists planned topics: the global object, the module system and built-in modules. Their code is not in the repository (see FR-04 in the [traceability matrix](../requirements/traceability-matrix.md)).

## Quality goals

1. **Testability**: the message function is exported and tested without console or file I/O.
2. **Simplicity**: no runtime dependencies (inferred: `Nodejs01 Setput/package.json` has no `dependencies` field).
3. **Portability**: the app declares Node.js 18 or newer.

## Stakeholders

| Role | Interest |
|------|----------|
| Repository owner and learner | Learns Node.js basics (inferred from the README) |
| Reviewers | Read the code and the docs before merging changes |
