# 6. Runtime view

## Scenario 1: run the unit tests

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Npm as npm
    participant Runner as node test runner
    participant Test as index.test.js
    participant App as index.js
    Dev->>Npm: npm test
    Npm->>Runner: node --test test/index.test.js
    Runner->>Test: load test file
    Test->>App: require the module
    Test->>App: call buildMessages
    App-->>Test: array of three strings
    Test-->>Runner: assertions pass or fail
```

## Scenario 2: npm start

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Npm as npm
    participant Node as Node.js
    participant App as index.js
    Dev->>Npm: npm start
    Npm->>Node: node index.js
    Node->>App: load module
    App-->>Node: exports object, no output
```

Observed from the code: `npm start` loads the module and exits. It prints nothing, because `Nodejs01 Setput/index.js` does not call `buildMessages()` or `console.log`. See risk R5 in the [risks section](11-risks-and-technical-debt.md).
