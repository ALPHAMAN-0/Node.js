# C4 Deployment: developer machine

The repository has no deployment evidence: no Dockerfile, hosting configuration, deployment
workflow or CI file. The diagram shows how the app runs locally. Production hosting is unknown.

```mermaid
flowchart TB
    subgraph dev ["Developer machine [Deployment node: local computer]"]
        subgraph term ["Terminal [Deployment node: shell]"]
            scripts["<b>npm scripts</b><br/>[Container: npm start, npm test]"]
        end
        subgraph rt ["Node.js 18 or newer [Deployment node: runtime]"]
            appI["<b>Demo App</b><br/>[Container: Node.js CommonJS module]"]
            testI["<b>Unit Test Suite</b><br/>[Container: node:test]"]
        end
    end
    scripts -->|"Runs index.js using<br/>[node]"| appI
    scripts -->|"Runs the test file using<br/>[node --test]"| testI
    testI -->|"Calls buildMessages using<br/>[require]"| appI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    style dev fill:none,stroke:#444444
    style term fill:none,stroke:#444444,stroke-dasharray:5 5
    style rt fill:none,stroke:#444444,stroke-dasharray:5 5
    class scripts,appI,testI c4container
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | Local computer | Where the code is cloned and run |
| Terminal | Deployment node | Shell | Runs the npm scripts from `Nodejs01 Setput/` |
| Node.js 18 or newer | Deployment node | Node.js runtime | Runs the demo app and the test file |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| npm scripts | Demo App | Runs `index.js` | `node index.js` |
| npm scripts | Unit Test Suite | Runs the test file | `node --test` |
| Unit Test Suite | Demo App | Calls `buildMessages()` | `require` |

**Evidence:** `Nodejs01 Setput/package.json`, `README.md`. No deployment files are in the repository.
