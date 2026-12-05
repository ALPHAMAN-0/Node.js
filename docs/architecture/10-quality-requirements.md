# 10. Quality requirements

## Quality tree

- Quality
  - Testability
    - Message function is exported and unit tested (Q1)
  - Portability
    - Node.js version range is declared (Q2)
  - Simplicity
    - No runtime dependencies (inferred from `Nodejs01 Setput/package.json`)

## Quality scenarios

| ID | Quality | Scenario | Measure |
|----|---------|----------|---------|
| Q1 | Testability | A developer runs `npm test` in `Nodejs01 Setput/`. | The suite has two tests in `Nodejs01 Setput/test/index.test.js`. Pass or fail is not verified in this docs set. |
| Q2 | Portability | A developer runs the app on an older Node.js release. | The declared range is 18.0.0 or newer. Behaviour on other versions is not checked. |
