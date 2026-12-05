# 8. Crosscutting concepts

| Concept | Status |
|---------|--------|
| Authentication and authorisation | Not applicable: no users and no network service. |
| Validation | Not applicable: `buildMessages()` takes no input. |
| Error handling | Not applicable: the code has no error paths. Tests fail through `node:assert/strict`. |
| Logging | Not applicable: the code writes no output. |
| Persistence | Not applicable: no files or database are written. |
| Internationalisation | Not applicable: the messages are English literals. |
| Module style | CommonJS with `'use strict';` in each file (see [ADR-0002](../adr/0002-use-commonjs-modules.md)). |
| Testing | Built-in `node:test` runner and `node:assert/strict` (see [ADR-0003](../adr/0003-use-node-test-runner.md)). |
