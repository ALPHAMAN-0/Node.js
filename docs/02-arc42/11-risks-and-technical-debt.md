# 11. Risks and technical debt

Highest priority first.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R7 | Files from an injected-code incident remain in git history. | Commits `eff0b8b` ("remove injected remote-code loader") and `030518c` ("remove injected malware") removed files, including `Nodejs01 Setput/init` and the VS Code settings and tasks files in the editor folder (both no longer in the tree). The `start` script ran `node init` before `030518c`. The removed file contents were not reviewed for these docs. | High if an old commit is checked out or run. The current tree has no such files. | Do not run files from history. Review the history before forking or publishing. Check the current tree with a secret and malware scan. |
| R2 | Install instruction does not match the manifest. | `Nodejs01 Setput/Readme.md` says `npm install lodash`. `Nodejs01 Setput/package.json` lists no dependencies (lodash was removed in `565e9a1`), and `Nodejs01 Setput/index.js` does not require lodash. | Confusing setup for learners. | Remove the instruction, or add lodash to the manifest if it is needed. |
| R3 | Node.js version statements disagree. | Root `README.md` says v16 or higher. `Nodejs01 Setput/package.json` `engines` says 18.0.0 or higher. | Learners may use a runtime the manifest excludes. | Align both statements. |
| R5 | `npm start` prints nothing. | `Nodejs01 Setput/index.js` only exports the function. Commit `eff0b8b` removed the print block that `565e9a1` added. | The demo shows no output. | Add a small runner that prints the messages, or document the app as a library only. |
| R6 | The test script names one test file. | `test` script in `Nodejs01 Setput/package.json` lists the single file `Nodejs01 Setput/test/index.test.js`. | A new test file is silently not run. | Use a glob pattern or list each new test file. |
| R1 | Root `CLAUDE.md` and `ARCHITECTURE.md` are out of date. | They say the repo has no source code and no manifest, but `Nodejs01 Setput/package.json` and `Nodejs01 Setput/index.js` exist. Both use machine-specific absolute paths. | Misleading notes for tools and readers. | Update or regenerate them from the current tree. |
| R4 | The topic folder named in the README is missing. | Root `README.md` names `Test 1 (Global Object Module)`. The folder is not in the repo. | The README promises content that is not there. | Add the folder with its code, or change the README. |

**Evidence:** `Nodejs01 Setput/package.json`, `Nodejs01 Setput/index.js`, `Nodejs01 Setput/Readme.md`,
`README.md`, `CLAUDE.md`, `ARCHITECTURE.md`, git history (`030518c`, `eff0b8b`, `565e9a1`)
