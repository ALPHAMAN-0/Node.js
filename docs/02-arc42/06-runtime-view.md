# 6. Runtime view

Two scenarios matter: the test run, which checks the code, and `npm start`, the only run command
in the manifest.

## Scenario 1: run the unit tests

A developer runs the test suite from `Nodejs01 Setput/`.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Npm as npm
    participant Runner as node test runner
    participant Test as index.test.js
    participant App as index.js
    Dev->>Npm: npm test
    Npm->>Runner: node --test test/index.test.js
    Runner->>Test: load test file
    Test->>App: require the module
    Test->>App: call buildMessages
    App-->>Test: array of three strings
    Test-->>Runner: assertions pass or fail
```

Points to note:

- The test file loads the module with `require('../index.js')` (`Nodejs01 Setput/test/index.test.js`).
- Failures come from `node:assert/strict`. There is no custom reporter.
- The suite has two tests. Whether they pass is not verified by this docs set.

## Scenario 2: npm start

A developer runs the app with `npm start`.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Npm as npm
    participant Node as Node.js
    participant App as index.js
    Dev->>Npm: npm start
    Npm->>Node: node index.js
    Node->>App: load module
    App-->>Node: exports object, no output
```

Points to note:

- The module loads, exports `buildMessages`, and exits. It prints nothing
  (`Nodejs01 Setput/index.js`).
- An earlier version printed the three lines when run directly. Commit `eff0b8b` (2026-10-31)
  removed that block, and the `start` script no longer runs an extra `init` step (commit
  `030518c`). See R5 in [§11](11-risks-and-technical-debt.md).

**Evidence:** `Nodejs01 Setput/index.js`, `Nodejs01 Setput/test/index.test.js`,
`Nodejs01 Setput/package.json`
