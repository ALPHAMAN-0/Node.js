# C4 Level 2: Container, Nodejs01 Setput demo app

This diagram zooms into the demo app. It shows the two runnable parts, the demo app and the unit
test suite, and the external systems they use. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    subgraph boundary ["Nodejs01 Setput demo app [Software System]"]
        app["<b>Demo App</b><br/>[Container: Node.js CommonJS module]<br/>Exports buildMessages, which returns three greeting strings"]
        tests["<b>Unit Test Suite</b><br/>[Container: node:test]<br/>Checks the messages from buildMessages"]
    end
    npm["<b>npm CLI</b><br/>[External System]<br/>Runs the start and test scripts"]
    node["<b>Node.js runtime</b><br/>[External System]<br/>Runs JavaScript, node:test, node:assert"]

    learner -->|"Runs npm start or npm test using<br/>[terminal]"| npm
    npm -->|"Runs index.js using<br/>[node index.js]"| app
    npm -->|"Runs the test file using<br/>[node --test]"| tests
    tests -->|"Calls buildMessages using<br/>[require]"| app
    app -->|"Runs on<br/>[JavaScript engine]"| node
    tests -->|"Uses built-in test runner and assertions from<br/>[node:test, node:assert]"| node

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class app,tests c4container
    class npm,node c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person (role) | Terminal | Runs the scripts |
| Demo App | Container | Node.js, CommonJS | Exports `buildMessages()`. Prints nothing when loaded. |
| Unit Test Suite | Container | `node:test`, `node:assert/strict` | Checks the count, type and content of the messages |
| npm CLI | External system | npm | Runs the `start` and `test` scripts |
| Node.js runtime | External system | Node.js 18 or newer | Runs the files and provides the built-in modules |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | npm CLI | Runs `npm start` or `npm test` | Terminal |
| npm CLI | Demo App | Runs `index.js` | `node index.js` |
| npm CLI | Unit Test Suite | Runs the test file | `node --test test/index.test.js` |
| Unit Test Suite | Demo App | Calls `buildMessages()` | `require` (in-process) |
| Demo App | Node.js runtime | Runs as a module | JavaScript engine (inferred) |
| Unit Test Suite | Node.js runtime | Uses the test runner and assertions | `node:test`, `node:assert/strict` |

**Evidence:** `Nodejs01 Setput/package.json`, `Nodejs01 Setput/index.js`,
`Nodejs01 Setput/test/index.test.js`
