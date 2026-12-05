# Architecture Decision Records

This folder records the significant technical decisions of the Nodejs01 Setput demo app in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-commonjs-modules.md) | Use CommonJS modules | accepted | 2026-10-09 |
| [0003](0003-use-node-test-runner.md) | Use the built-in node:test runner | accepted | 2026-10-11 |
| [0004](0004-export-messages-from-pure-function.md) | Export messages from a pure function | accepted | 2026-10-11 |

The dates are the earliest git evidence for each decision (see "More Information" in each record).

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
