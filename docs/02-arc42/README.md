# arc42 architecture index

The system is a small Node.js learning project. Its only code is a CommonJS module,
`Nodejs01 Setput/index.js`, that exports `buildMessages()`, which returns three greeting strings.
A test file, `Nodejs01 Setput/test/index.test.js`, checks that function with the built-in
`node:test` runner. There is no server, no database and no deployment. The root README describes
wider Node.js learning topics, but the code for them is not in the repository.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A demo app and its tests; three quality goals: testability, portability, simplicity |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Node.js 18 or newer, CommonJS, built-in test runner, private package |
| 3 | [Context and scope](03-context-and-scope.md) | A learner runs npm scripts; no network, no database |
| 4 | [Solution strategy](04-solution-strategy.md) | Plain modules, no dependencies, built-in test runner, pure function for messages |
| 5 | [Building block view](05-building-block-view.md) | Demo app, unit tests, manifest, lock file, root README |
| 6 | [Runtime view](06-runtime-view.md) | Two scenarios: `npm test` and `npm start` |
| 7 | [Deployment view](07-deployment-view.md) | Runs on a developer machine only; no build, hosting or CI |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | CommonJS style, `node:test` testing; no auth, logging or persistence |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Four accepted MADR records |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and two quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Stale root notes, a dependency mismatch, injected code in history |
| 12 | [Glossary](12-glossary.md) | Terms used in these docs |

## Quick tour

Read §1 (goals), §3 (context), §4 (strategy) and §5 (building blocks) for a ten-minute overview.
The C4 diagrams are in [03-c4-model](../03-c4-model/README.md). Decisions are in the
[ADR index](../04-adr/README.md). Requirements are in the [RTM](../05-rtm/README.md).

**Evidence:** `README.md`, `Nodejs01 Setput/index.js`, `Nodejs01 Setput/package.json`,
`Nodejs01 Setput/test/index.test.js`
