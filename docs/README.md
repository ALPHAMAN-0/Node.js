# Node.js repository docs

These docs describe the code in this repository. The code is a small Node.js demo app in the `Nodejs01 Setput/` folder, with unit tests. The root `README.md` describes the wider learning repository.

| Folder | What it holds |
|--------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, sections 01 to 12 |
| [adr/](adr/README.md) | Architecture Decision Records (ADRs) and the ADR template |
| [requirements/](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) |

## Docs as code

- Docs live in this repo next to the code. They are Markdown files with Mermaid diagrams.
- Docs change in the same pull request as the code they describe.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new one.
- Every new requirement gets a row in the traceability matrix.
