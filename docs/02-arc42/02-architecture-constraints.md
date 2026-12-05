# 2. Architecture constraints

The constraints below come from the manifest, the test script and the repo layout.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Node.js 18.0.0 or newer | `engines.node` in `Nodejs01 Setput/package.json`. The root README says "v16 or higher", so the two disagree (R3). |
| CommonJS modules | No `"type": "module"` in `Nodejs01 Setput/package.json`. See [ADR-0002](../04-adr/0002-use-commonjs-modules.md). |
| Built-in test runner | `test` script runs `node --test`. No test framework is listed. See [ADR-0003](../04-adr/0003-use-node-test-runner.md). |
| npm scripts | `start` runs `node index.js`. `test` runs `node --test test/index.test.js`. |
| Private package | `"private": true` in `Nodejs01 Setput/package.json`, so the package is not meant to be published. |
| No runtime dependencies | No `dependencies` field in `Nodejs01 Setput/package.json`. The lock file has no installed packages. |

## Organisational constraints

Not applicable: the repository has no CI workflow, release process or team rules, and no
assignment or deadline is stated in the repo.

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| `'use strict';` at the top of each JavaScript file | `Nodejs01 Setput/index.js`, `Nodejs01 Setput/test/index.test.js` |
| Single quotes and two-space indentation | Observed in the same files (observed) |
| Test names are plain sentences in `test('...')` calls | `Nodejs01 Setput/test/index.test.js` |
| Folder name with spaces (`Nodejs01 Setput/`) | Repo layout. npm commands run from inside that folder. |

**Evidence:** `Nodejs01 Setput/package.json`, `Nodejs01 Setput/index.js`,
`Nodejs01 Setput/test/index.test.js`, `Nodejs01 Setput/package-lock.json`, `README.md`
