# 3. Context and scope

The system has no users except the person who runs it. It has no business logic.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner | `npm start` and `npm test` commands in `Nodejs01 Setput/` | Test results in the terminal; nothing printed by `npm start` |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Terminal to npm | npm CLI commands | `npm start`, `npm test` run from `Nodejs01 Setput/` |
| npm to Node.js | Node.js command line | Runs `index.js` or the test file |
| Test file to app | CommonJS `require()` | Local file load |
| Test file to runtime | `node:test`, `node:assert/strict` built-in modules | Node.js runtime |
| Network | None | The code makes no network calls |
| Database | None | No database is used |
| Environment variables | None | The code reads no `process.env` values |

Diagram: [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope

**Inside the system:** `Nodejs01 Setput/index.js`, its test file, its `package.json` scripts and
its lock file.

**Outside the system:**

- The root README and its planned topics. The topic folder it names (`Test 1 (Global Object Module)`)
  is not in the repository (FR-04).
- The root `ARCHITECTURE.md`, `CLAUDE.md`, `Documentation.md` and `Instruction.md`. They describe
  the repo, but they are not part of the running system and are out of date (R1).

**Evidence:** `Nodejs01 Setput/package.json`, `Nodejs01 Setput/index.js`,
`Nodejs01 Setput/test/index.test.js`, `README.md`
