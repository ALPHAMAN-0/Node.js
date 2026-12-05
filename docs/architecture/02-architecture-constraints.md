# 2. Architecture constraints

## Technical constraints

- Runtime: Node.js 18.0.0 or newer, declared in `Nodejs01 Setput/package.json` (`engines`). The root README says "v16 or higher", so the two disagree.
- Module system: CommonJS. `Nodejs01 Setput/package.json` has no `"type": "module"` field.
- Test runner: built-in `node --test`. No test framework is listed.
- npm scripts: `start` (runs `Nodejs01 Setput/index.js`) and `test` (runs `Nodejs01 Setput/test/index.test.js`).
- The package is marked `"private": true`, so it is not meant to be published.

## Organisational constraints

Not applicable: the repository has no CI workflow, release process or team rules.

## Conventions

- Each JavaScript file starts with `'use strict';`.
- Single quotes and two-space indentation (observed).
- Test names are plain sentences in `test('...')` calls.
