# 12. Glossary

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short, numbered note on one decision. |
| arc42 | A template for architecture documentation with 12 sections. |
| C4 model | A set of diagrams at four zoom levels: context, container, component and code. |
| CommonJS | The Node.js module system that uses `require()` and `module.exports`. |
| Container (C4) | Anything that runs or stores data separately, such as the demo app or the test suite. Not the same as a Docker container. |
| `__dirname`, `__filename` | Node.js globals that give the current folder and file path. Named in the README; not used in the code. |
| Engines | The `engines` field in `Nodejs01 Setput/package.json`. It declares the supported Node.js range. |
| FR, NFR | Functional and non-functional requirement. IDs are in the [RTM](../05-rtm/README.md). |
| Lock file | `Nodejs01 Setput/package-lock.json`. It records the exact npm dependency tree. |
| MADR | Markdown Architectural Decision Records, the ADR format used in `docs/04-adr/`. |
| Mermaid | A text syntax for diagrams that GitHub renders. |
| node:test | The built-in Node.js test runner, loaded with `require('node:test')`. |
| npm script | A named command in `Nodejs01 Setput/package.json`, run with `npm run` or a shortcut such as `npm start`. |
| RTM | Requirements traceability matrix. Links each requirement to design, code and tests. |

**Evidence:** `Nodejs01 Setput/package.json`, `Nodejs01 Setput/package-lock.json`,
`Nodejs01 Setput/index.js`, `README.md`
