# C4 Level 1: System Context, Nodejs01 Setput demo app

This diagram shows the demo app as one box, the learner who runs it and the external systems it
depends on. It is for everyone.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs the demo and its tests"])
    demo["<b>Nodejs01 Setput demo app</b><br/>[Software System]<br/>Returns three greeting lines and tests them"]
    npm["<b>npm CLI</b><br/>[External System]<br/>Runs the start and test scripts"]
    node["<b>Node.js runtime</b><br/>[External System]<br/>Loads and runs the JavaScript files, built-in node:test and node:assert"]

    learner -->|"Runs npm start and npm test in<br/>[terminal]"| npm
    npm -->|"Runs index.js and the test file with<br/>[child process]"| node
    node -->|"Loads and runs<br/>[CommonJS]"| demo

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class demo c4system
    class npm,node c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person (role) | Terminal | Runs the scripts and reads the output |
| Nodejs01 Setput demo app | Software system | Node.js, CommonJS | Returns the greeting lines and tests them |
| npm CLI | External system | npm | Runs the `start` and `test` scripts from `Nodejs01 Setput/package.json` |
| Node.js runtime | External system | Node.js 18 or newer | Runs the files, and provides `node:test` and `node:assert/strict` (the test file requires them) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | npm CLI | Runs `npm start` or `npm test` | Terminal |
| npm CLI | Node.js runtime | Starts `index.js` or the test file | Child process (inferred) |
| Node.js runtime | Nodejs01 Setput demo app | Loads and runs the module | CommonJS |

The network and databases are not used. No data store is shown.

**Evidence:** `Nodejs01 Setput/package.json`, `Nodejs01 Setput/index.js`,
`Nodejs01 Setput/test/index.test.js`
