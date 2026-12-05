# 5. Building block view

The system is a single module and its tests, plus the manifest that runs them.

## Level 1: whitebox of the whole system

Zoom level: the repository. The diagram is in [C4 Level 2](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Demo app | Exports `buildMessages()`, which returns three strings. Prints nothing. | `Nodejs01 Setput/index.js` |
| Unit tests | Check the count, type and content of the messages | `Nodejs01 Setput/test/index.test.js` |
| Manifest | Names the package, the npm scripts and the Node.js range | `Nodejs01 Setput/package.json` |
| Lock file | Records the npm dependency tree. It has no installed packages. | `Nodejs01 Setput/package-lock.json` |
| Root README | Describes the wider learning repository | `README.md` |
| Ignore rules | Keeps logs, `node_modules` and editor files out of git | `Nodejs01 Setput/.gitignore`, `.gitignore` |

## Level 2: inside the important blocks

### Demo app

The container has one exported function, `buildMessages()`, and no internal structure to diagram
(see [C4 Level 3](../03-c4-model/03-component.md)).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| `buildMessages()` | Returns the three messages as an array of strings | `Nodejs01 Setput/index.js` |

### Unit tests

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Test: three greeting lines | Checks the array, its length and its first and last entries | `Nodejs01 Setput/test/index.test.js` |
| Test: non-empty strings | Checks that every entry is a non-empty string | `Nodejs01 Setput/test/index.test.js` |

## Important interfaces

- `buildMessages()` takes no input and returns `string[]`. It is the only export of
  `Nodejs01 Setput/index.js` (CommonJS `module.exports`).
- The `test` script names the test file directly, so the file list is part of the interface
  (R6).

**Evidence:** `Nodejs01 Setput/index.js`, `Nodejs01 Setput/test/index.test.js`,
`Nodejs01 Setput/package.json`, `Nodejs01 Setput/package-lock.json`, `README.md`,
`Nodejs01 Setput/.gitignore`, `.gitignore`
