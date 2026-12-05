# 10. Quality requirements

The quality scenarios below are the ones the code can show. No quality target is stated in the
repo, so each measure is either a test or a manifest value.

## Quality tree

```mermaid
flowchart LR
    Quality --> Maint["Maintainability"]
    Quality --> Port["Portability"]
    Quality --> Simp["Simplicity"]
    Maint --> Test["Testability"]
    Test --> Q1["Q1"]
    Port --> Ver["Node.js version range"]
    Ver --> Q2["Q2"]
    Simp --> NoDeps["No runtime dependencies"]
    NoDeps --> Q3["Q3"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| Q1 | Testability | Source: a developer. Stimulus: runs `npm test` in `Nodejs01 Setput/`. Response: the suite checks `buildMessages()`. | Two tests in `Nodejs01 Setput/test/index.test.js`. Whether they pass is not verified by this docs set. | FR-01, FR-02 ([RTM](../05-rtm/README.md)) |
| Q2 | Portability | Source: a developer. Stimulus: runs the app on an older Node.js release. Response: the app should run. | Declared range 18.0.0 or newer (`Nodejs01 Setput/package.json`). Target not defined beyond the declaration. Behaviour on other versions is not checked. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| Q3 | Simplicity | Source: a maintainer. Stimulus: adds a feature. Response: no package is added without a decision. | No `dependencies` field in `Nodejs01 Setput/package.json`. Target not defined. | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

**Evidence:** `Nodejs01 Setput/package.json`, `Nodejs01 Setput/test/index.test.js`
