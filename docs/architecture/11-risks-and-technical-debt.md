# 11. Risks and technical debt

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R1 | Root `CLAUDE.md` and `ARCHITECTURE.md` are out of date. | They say the repo has no source code and no manifest, but `Nodejs01 Setput/package.json` and `Nodejs01 Setput/index.js` exist. Both also use machine-specific absolute paths. | Update or regenerate them from the current tree. |
| R2 | Install instruction does not match the manifest. | `Nodejs01 Setput/Readme.md` says `npm install lodash`. `Nodejs01 Setput/package.json` lists no dependencies, and `Nodejs01 Setput/index.js` does not require lodash. | Add lodash to `Nodejs01 Setput/package.json` if it is needed, or remove the instruction. |
| R3 | Node.js version statements disagree. | Root `README.md` says v16 or higher. `Nodejs01 Setput/package.json` `engines` says 18.0.0 or higher. | Align both statements. |
| R4 | The topic folder named in the README is missing. | Root `README.md` names `Test 1 (Global Object Module)`. The folder is not in the repo. | Add the folder with its code, or change the README. |
| R5 | `npm start` prints nothing. | `Nodejs01 Setput/index.js` only exports the function. | Add a small runner that prints the messages, or document the app as a library only. |
| R6 | The test script names one test file. | `test` script in `Nodejs01 Setput/package.json` lists `Nodejs01 Setput/test/index.test.js` only. | Use a glob pattern or list each new test file. |
