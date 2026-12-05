# 8. Crosscutting concepts

Only concepts the code has are described. The rest are not applicable.

| Concept | Status |
|---------|--------|
| Module style | CommonJS with `'use strict';` in each file. See [ADR-0002](../04-adr/0002-use-commonjs-modules.md). |
| Testing | Built-in `node:test` runner and `node:assert/strict`. See [ADR-0003](../04-adr/0003-use-node-test-runner.md). |
| Messages as data | `buildMessages()` returns the messages and prints nothing. See [ADR-0004](../04-adr/0004-export-messages-from-pure-function.md). |
| Authentication and authorisation | Not applicable: no users and no network service. |
| Validation | Not applicable: `buildMessages()` takes no input. |
| Error handling | Not applicable: the code has no error paths. Tests fail through `node:assert/strict`. |
| Logging | Not applicable: the code writes no output. |
| Persistence | Not applicable: no files or database are written. |
| Configuration | Not applicable: no environment variables or config files are read. |
| Internationalisation | Not applicable: the messages are English literals. |

**Evidence:** `Nodejs01 Setput/index.js`, `Nodejs01 Setput/test/index.test.js`,
`Nodejs01 Setput/package.json`
