# C4 model

The C4 model shows the software architecture as maps at different zoom levels, like map tiles.
Each level answers a different question. These pages are the single source: arc42 links here
instead of copying the diagrams.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The system as one box, its people and the external systems it uses | Everyone |
| 2 | [Container](02-container.md) | The runnable parts (demo app, test suite) and how they talk | Technical people |
| 3 | [Component](03-component.md) | The parts inside one container, where it has any | Developers |
| 4 | [Code](04-code.md) | Classes or entities of one component, only where it helps | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run | Developers, operators |

Names used on every page: **Learner** (role), **Nodejs01 Setput demo app** (system),
**Demo App** (container, `Nodejs01 Setput/index.js`), **Unit Test Suite** (container,
`Nodejs01 Setput/test/index.test.js`), **npm CLI** and **Node.js runtime** (external systems).

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. At most about 15 to 20 elements per diagram.
5. The same names are used on every level, in arc42, in the ADRs and in the RTM.
6. Only what exists. Each element and arrow is backed by code or manifest files. An arrow that
   only platform behaviour explains is marked `(inferred)`.

**Evidence:** `Nodejs01 Setput/index.js`, `Nodejs01 Setput/test/index.test.js`,
`Nodejs01 Setput/package.json`
