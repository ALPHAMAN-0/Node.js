# 4. Solution strategy

The app is one module with one exported function, tested by the built-in runner. It has no
dependencies and no build step.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Messages must be testable | Return data from an exported function and print nothing on load. Met by the test checking the return value (§1 testability). | [ADR-0004](../04-adr/0004-export-messages-from-pure-function.md) |
| Learners need the CommonJS module system | Files use `require()` and `module.exports`, with no `"type": "module"` field. | [ADR-0002](../04-adr/0002-use-commonjs-modules.md) |
| Tests must run without installs | The `test` script runs `node --test` with `node:assert/strict`. | [ADR-0003](../04-adr/0003-use-node-test-runner.md) |
| Decisions must be recorded | MADR records in `docs/04-adr/`, kept with the code. | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Portability (§1) | The manifest declares Node.js 18.0.0 or newer. Not checked by any test (NFR-01). | `Nodejs01 Setput/package.json` (no ADR) |
| Simplicity (§1) | No runtime dependencies. | `Nodejs01 Setput/package.json` (no ADR) |
| Deployment | Not applicable: the app is run from a terminal, not deployed. | [§7](07-deployment-view.md) |

Not recorded as ADRs: the use of npm scripts and the committed lock file. They are standard npm
usage with no visible alternative weighed.

**Evidence:** `Nodejs01 Setput/package.json`, `Nodejs01 Setput/index.js`,
`Nodejs01 Setput/test/index.test.js`
