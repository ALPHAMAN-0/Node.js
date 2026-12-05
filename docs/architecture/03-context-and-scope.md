# 3. Context and scope

## Business context

A learner or developer runs the demo scripts to learn Node.js basics. The app has no business logic and no users beyond the person who runs it.

## Technical context

```mermaid
flowchart LR
    Learner["Learner or developer"] -->|"runs npm start or npm test"| Npm["npm CLI"]
    Npm -->|"runs script with"| Node["Node.js runtime"]
    Node -->|"loads"| App["Demo app Nodejs01 Setput/index.js"]
    Runner["node test runner"] -->|"loads and runs"| Tests["Unit tests Nodejs01 Setput/test/index.test.js"]
    Tests -->|"require"| App
```

| Channel | Direction | Notes |
|---------|-----------|-------|
| Terminal | Learner to npm | `npm start`, `npm test` run from `Nodejs01 Setput/` |
| File system | App and tests read repo files | Only `require` calls between local files |
| Network | None | The code makes no network calls |
| Database | None | No database is used |

## Out of scope

The topic folder named in the root README (`Test 1 (Global Object Module)`) is not in the repository.
