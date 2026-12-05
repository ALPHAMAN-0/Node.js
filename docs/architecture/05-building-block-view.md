# 5. Building block view

## Level 1

```mermaid
flowchart TD
    Manifest["Manifest package.json"]
    App["Demo app index.js"]
    Tests["Unit tests index.test.js"]
    Manifest -->|"start script runs"| App
    Manifest -->|"test script runs"| Tests
    Tests -->|"require buildMessages"| App
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Demo app | Exports `buildMessages()`, which returns three strings | `Nodejs01 Setput/index.js` |
| Unit tests | Check the count, type and content of the messages | `Nodejs01 Setput/test/index.test.js` |
| Manifest | Names the package, the npm scripts and the Node.js range | `Nodejs01 Setput/package.json` |
| Lock file | Pins the npm dependency tree (contents not reviewed here) | `Nodejs01 Setput/package-lock.json` |
| Root README | Describes the wider learning repository | `README.md` |

## Level 2

Not applicable: the app is one file with one exported function.
