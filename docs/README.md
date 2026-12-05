# Node.js repository: documentation

These docs describe the code in this repository: a small Node.js demo app in `Nodejs01 Setput/`
that returns three greeting lines, with unit tests. The root `README.md` describes the wider
learning repository, and its topics are mostly not in the code.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code, test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

Outside `docs/`, at the repository root (not reviewed for this update; may be out of date):

- `ARCHITECTURE.md`, `CLAUDE.md`, `Documentation.md`, `Instruction.md`: earlier notes about the repo.
  `ARCHITECTURE.md` and `CLAUDE.md` describe a repo with no code. See R1 in
  [arc42 §11](02-arc42/11-risks-and-technical-debt.md).
- `Nodejs01 Setput/Readme.md`: install note (`npm install lodash`) that does not match the manifest (R2).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `5b6571e` | Whole repository. Code as of `030518c`, the last code change. Migrated from the 2026-12-05 layout. |
