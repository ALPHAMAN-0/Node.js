# C4 Level 3: Component, per container

Level 3 shows the parts inside a container. Neither container has enough internal structure to
diagram, so there is no component diagram.

## Demo App and Unit Test Suite

Neither container has a large internal structure. The diagram lists the components each one
contains, so the names match [C4 Level 2](02-container.md).

```mermaid
flowchart LR
    subgraph appBoundary ["Demo App [Container]"]
        build["<b>buildMessages</b><br/>[Component: CommonJS function]<br/>Returns three greeting strings"]
    end
    subgraph testBoundary ["Unit Test Suite [Container]"]
        t1["<b>Three greeting lines test</b><br/>[Component: node:test case]<br/>Checks count, type and first and last entries"]
        t2["<b>Non-empty strings test</b><br/>[Component: node:test case]<br/>Checks that each entry is a non-empty string"]
    end

    t1 -->|"Calls<br/>[require]"| build
    t2 -->|"Calls<br/>[require]"| build

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class build,t1,t2 c4component
    style appBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
    style testBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| buildMessages | Component | CommonJS function | Returns three greeting strings | `Nodejs01 Setput/index.js` |
| Three greeting lines test | Component | `node:test` case | Checks count, type and first and last entries | `Nodejs01 Setput/test/index.test.js` |
| Non-empty strings test | Component | `node:test` case | Checks that each entry is a non-empty string | `Nodejs01 Setput/test/index.test.js` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Three greeting lines test | buildMessages | Calls the function | `require` |
| Non-empty strings test | buildMessages | Calls the function | `require` |

## Database and other data stores

No data stores exist, so there is nothing to diagram at this level.

**Evidence:** `Nodejs01 Setput/index.js`, `Nodejs01 Setput/test/index.test.js`
