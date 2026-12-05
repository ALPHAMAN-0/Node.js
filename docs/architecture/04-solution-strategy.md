# 4. Solution strategy

| Choice | Why (observed or inferred) | Record |
|--------|----------------------------|--------|
| CommonJS modules (`require`, `module.exports`) | Files use CommonJS syntax. The README teaches this module system. | [ADR-0002](../adr/0002-use-commonjs-modules.md) |
| Built-in `node:test` runner | The `test` script runs `node --test`, so no test framework is installed. | [ADR-0003](../adr/0003-use-node-test-runner.md) |
| Message data returned from an exported function | `buildMessages()` returns an array and prints nothing, so tests can call it directly. | [ADR-0004](../adr/0004-export-messages-from-pure-function.md) |
| Decisions recorded as ADRs | Repository convention for this docs set. | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

Not recorded as ADRs: the use of npm scripts and the committed lock file. They are standard npm usage with no visible alternative weighed.
