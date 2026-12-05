# 7. Deployment view

The app is not deployed. It runs on a developer machine from a terminal. The diagram is in
[C4 deployment](../03-c4-model/05-deployment.md).

- **Build:** Not applicable: plain JavaScript with no build step.
- **Run locally:** from the `Nodejs01 Setput/` folder, run `npm start` or `npm test`. Node.js
  18.0.0 or newer is needed (`engines` in `Nodejs01 Setput/package.json`). Node.js is not
  checked against this range by any file in the repo (NFR-01).
- **Hosting:** Not applicable: no Dockerfile, hosting configuration or deployment workflow is in
  the repository.
- **Environments:** only the developer's machine is visible. Production is not defined.
- **CI:** Not applicable: no CI workflow file is in the repository (`.github/workflows/` does not
  exist).
- **Configuration:** none. The code reads no environment variables, so the table is empty.
- **Dependencies:** none listed in `Nodejs01 Setput/package.json`. The lock file has no installed
  packages.

**Evidence:** `Nodejs01 Setput/package.json`, `Nodejs01 Setput/package-lock.json`,
`Nodejs01 Setput/index.js`, `README.md`
