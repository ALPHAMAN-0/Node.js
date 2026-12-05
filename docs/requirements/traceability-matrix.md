# Requirements traceability matrix

## 1. Sources and status legend

Requirements come from the root `README.md`, from `Nodejs01 Setput/package.json` (description, scripts and `engines`), and from behaviour inferred from the code. The repo has no issue tracker or requirements document.

| Status | Meaning |
|--------|---------|
| Implemented | Code exists and an automated test covers it. |
| Partial | Code exists but part of the requirement is missing. |
| Not implemented | Described in docs but missing in code. |
| Unverified | Cannot be confirmed by static reading. |

## 2. Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | `buildMessages()` returns an array of three greeting lines, starting with "Hello, World!". | `Nodejs01 Setput/package.json` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-export-messages-from-pure-function.md) | `Nodejs01 Setput/index.js` | `Nodejs01 Setput/test/index.test.js` | Implemented |
| FR-02 | Each message is a non-empty string. | Inferred from code | [§10](../architecture/10-quality-requirements.md) | `Nodejs01 Setput/index.js` | `Nodejs01 Setput/test/index.test.js` | Implemented |
| FR-03 | `npm start` runs the app entry point. | `Nodejs01 Setput/package.json` | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-export-messages-from-pure-function.md) | `Nodejs01 Setput/index.js` | None (no automated test) | Partial |
| FR-04 | The repo demonstrates the global object, `__dirname`, `__filename`, `require`, `module.exports` and built-in modules. | `README.md` | [§3](../architecture/03-context-and-scope.md) | None in repo | None (no automated test) | Not implemented |
| NFR-01 | The app declares support for Node.js 18.0.0 or newer. | `Nodejs01 Setput/package.json` | [§2](../architecture/02-architecture-constraints.md), [§10](../architecture/10-quality-requirements.md) | `Nodejs01 Setput/package.json` | None (no automated test) | Unverified |

Notes:
- FR-03 is partial because `Nodejs01 Setput/index.js` exports the function and prints nothing. The `start` script runs without error but shows no output (observed from the code).
- FR-04 is described in `README.md` only. The topic folder it names is not in the repository.
- NFR-01 is a declaration. Nothing in the repo tests it on a real Node.js version.

## 3. Coverage summary

- Requirements: 5 in total, 4 functional (FR) and 1 non-functional (NFR).
- With automated tests: 2 (FR-01, FR-02).
- Partial: 1 (FR-03). Not implemented: 1 (FR-04). Unverified: 1 (NFR-01).

## 4. Gaps

- Requirements without automated tests: FR-03, FR-04 (no code), NFR-01.
- Documented features missing from the code: FR-04 (global object, `__dirname`, `__filename`, `require`, and built-in module topics).
- Code behaviour not described in any requirement: none found.
