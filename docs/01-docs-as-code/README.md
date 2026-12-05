# Docs as Code: how this documentation is maintained

This documentation is treated like code. It lives in this repository next to the code it
describes, is written in Markdown with Mermaid diagrams, is versioned by git, and changes in the
same commit (or pull request) as the code.

## Principles

1. **Same repository, same change.** A code change that changes behaviour, structure or a
   decision updates the docs in the same commit (or pull request).
2. **Plain text only.** Markdown for text, Mermaid for diagrams. No Word files, no images of
   diagrams that cannot be edited.
3. **Single source of truth.** Each fact lives in one place and is linked from elsewhere.
   Diagrams live in `03-c4-model/`; arc42 links to them instead of copying them.
4. **Decisions are history.** An accepted ADR is never rewritten. A new decision supersedes it.
5. **Traceable requirements.** Every requirement has an ID in the RTM, and that ID never changes
   or gets reused.
6. **Reviewed like code.** Docs changes get the same review as code changes.
7. **Truthful and current.** Docs describe the code as it is. Anything inferred is marked
   `(inferred)`. Outdated docs are a bug.
8. **No secrets.** Docs name environment variables, never their values. The repo reads none.

## Where things live

| Folder | Pillar | Contents |
|--------|--------|----------|
| [02-arc42](../02-arc42/README.md) | arc42 | The full architecture, 12 sections |
| [03-c4-model](../03-c4-model/README.md) | C4 model | System context, container, component, code and deployment diagrams |
| [04-adr](../04-adr/README.md) | ADR (MADR) | One file per architectural decision |
| [05-rtm](../05-rtm/README.md) | RTM | Requirements traceability matrix |

## When code changes, update the docs

| Change in the code | Update |
|--------------------|--------|
| New feature or user-visible behaviour | RTM: new row. arc42 §6 if it adds an important flow. |
| Feature removed | RTM: status `Removed` (keep the row). Remove it from arc42 and C4. |
| New or changed test | RTM: Verification column. |
| New framework, library, database or service | New ADR. arc42 §4. C4 Level 2. |
| New external system or API | C4 Level 1. arc42 §3. |
| New module, layer or major component | C4 Level 3. arc42 §5. |
| New entity or schema change | C4 Level 4 (domain model), arc42 §8 persistence. |
| Manifest script or Node.js range change | arc42 §2, §7. RTM NFR-01. |
| New risk or shortcut taken | arc42 §11. |
| New domain term | arc42 §12 glossary. |

## Workflow

1. Change the code and the affected docs (table above) in the same commit. The owner commits
   straight to `main`. If a pull request is used, the docs go in the same pull request as the
   code change.
2. For an architectural decision, copy [template.md](../04-adr/template.md) to the next number,
   set `status: proposed`, and include it in the same commit or pull request.
3. Set the ADR to `accepted` when the change is merged, and add its row to the ADR index and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. Check the docs with the skill's checker before committing.

## Writing an ADR

- Write one when a decision is hard to reverse, affects structure or quality, or someone will
  later ask "why did we do it this way?".
- File name: `NNNN-short-title-in-kebab-case.md`, next free number, never reused.
- Use the MADR template. Keep it readable in about two minutes.
- Status flow: `proposed` → `accepted` (or `rejected`) → later `deprecated` or
  `superseded by ADR-NNNN`.
- Never edit the content of an accepted ADR. Write a new one and mark the old one superseded.

## Updating the RTM

- New requirement: a new row with the next free `FR-` or `NFR-` number.
- Fill Design (arc42 or ADR link), Implementation (source paths) and Verification (test paths, or
  the words None (no automated test)).
- Status: `Implemented`, `Partial`, `Not implemented`, `Unverified` or `Removed`.
- Update the coverage summary and the gaps list.

## Diagrams

- Mermaid code blocks only, so diagrams render on GitHub and diff in reviews.
- Follow the C4 notation in [03-c4-model](../03-c4-model/README.md): every box has a name, type,
  technology and one-line responsibility; every arrow has a label.
- Use the same names for the same things in every diagram and page.

## Style guide

- Plain English, short sentences, present tense.
- Relative links between docs files. Repository paths in backticks: `Nodejs01 Setput/index.js`.
- Mark anything not confirmed by code or a document as `(inferred)`.
- No secrets, personal names, private emails or phone numbers. Use roles.
- If a section does not apply, write `Not applicable:` and the reason.

## Review checklist

- [ ] Docs affected by this change are updated (see the table above).
- [ ] A new decision has a new ADR; no accepted ADR was rewritten.
- [ ] New or changed requirements are in the RTM with code and test paths.
- [ ] Diagrams still match the code; names are consistent.
- [ ] All links work and all paths in the RTM exist.
- [ ] No secrets or personal data.

## Automated checks

Not set up in the repository: the repo has no CI workflow. The skill's checker
(`check_docs.py`) runs by hand. Optional tools that fit this setup:

| Check | Tool | Command |
|-------|------|---------|
| Markdown style | markdownlint-cli2 | `npx markdownlint-cli2 "docs/**/*.md"` |
| Broken links | lychee | `lychee docs/` |
| Diagram syntax | mermaid-cli | `npx -p @mermaid-js/mermaid-cli mmdc -i <file>.md -o <out>.md` |
| Leaked secrets | gitleaks | `gitleaks dir docs` |
