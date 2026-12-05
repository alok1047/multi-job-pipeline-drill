# Pipeline Audit Report

This document audits the broken GitHub Actions workflow in `.github/workflows/pipeline.yml` before remediation. It documents what each job is intended to do, what is currently broken or misconfigured, and the required fix.

---

## Workflow-Level Issues

1. **Branch Trigger Pattern (`on.push.branches: ['*']`)**:
   - **What is wrong**: In GitHub Actions, a single `*` wildcard does not match branch names containing slashes (`/`), such as `fix/pipeline-orchestration`. Pushes to slash-prefixed feature branches will not trigger the `push` workflow.
   - **Correct fix**: Change `branches: ['*']` to `branches: ['**']` so pushes to any branch (including branches with `/`) trigger CI.

2. **No Global Dependency Ordering**:
   - **What is wrong**: None of the seven jobs declare `needs:`, so GitHub Actions schedules all seven jobs concurrently on separate runners. Downstream jobs run before prerequisites finish, making CI signals unreliable and unsafe.
   - **Correct fix**: Define an explicit DAG using `needs:` across jobs:
     `lint` → (`unit-tests` ∥ `build`) → `integration-tests` (after `build`) → `deploy-staging` (after `unit-tests` and `integration-tests`, on `main` only) → `deploy-production` (after `deploy-staging`, on `main` only) → `notify` (always).

3. **No Timeouts Configured**:
   - **What is wrong**: No job sets `timeout-minutes:`, so every job falls back to GitHub's 360-minute (6-hour) default. A hung process can tie up runners and burn CI minutes.
   - **Correct fix**: Set explicit `timeout-minutes:` on every job (`lint`: 10, `unit-tests`: 15, `build`: 20, `integration-tests`: 30, `deploy-staging`: 15, `deploy-production`: 15, `notify`: 10).

---

## Job-by-Job Audit

### 1. `lint`
- **What the job is supposed to do**: Check out the repository, install dependencies, and run ESLint (`npm run lint`) as the first fast-fail quality gate before tests or builds run.
- **What is currently wrong**:
  - Missing `timeout-minutes:` configuration.
  - The repository ships with `eslint@^10.4.0` in `package.json`, which requires a flat configuration file (`eslint.config.js`), but only contains a legacy `.eslintrc.json`. Running `npm run lint` fails immediately with `ESLint couldn't find an eslint.config.(js|mjs|cjs) file`.
- **Correct fix**:
  - Add `timeout-minutes: 10`.
  - Add an `eslint.config.js` flat config file equivalent to `.eslintrc.json` so `npm run lint` executes and validates `src/` properly.

---

### 2. `unit-tests`
- **What the job is supposed to do**: Run the Jest unit test suite (`npm test`) after `lint` passes, executing in parallel with `build`.
- **What is currently wrong**:
  - Missing `needs: [lint]` — runs immediately in parallel with `lint`, wasting compute even when code fails linting.
  - Missing `timeout-minutes:` configuration.
- **Correct fix**:
  - Add `needs: [lint]` with an explanatory comment.
  - Add `timeout-minutes: 15`.

---

### 3. `build`
- **What the job is supposed to do**: Compile/bundle the application (`npm run build`, producing `dist/api.js`) after `lint` passes (in parallel with `unit-tests`), and upload `dist/` as a workflow artifact for downstream jobs.
- **What is currently wrong**:
  - Missing `needs: [lint]` — starts immediately without waiting for `lint` to succeed.
  - Missing `actions/upload-artifact@v4` step — the `dist/` directory created by `npm run build` lives only on this ephemeral runner and is discarded when the job finishes, so `integration-tests` never receives it.
  - Missing `timeout-minutes:` configuration.
- **Correct fix**:
  - Add `needs: [lint]` with an explanatory comment.
  - Add `timeout-minutes: 20`.
  - Add an `actions/upload-artifact@v4` step that uploads `dist/` with `name: app-build`.

---

### 4. `integration-tests`
- **What the job is supposed to do**: Retrieve the build output (`dist/`) produced by the `build` job and run integration tests (`npm run test:integration`, which verifies `dist/api.js` exists).
- **What is currently wrong**:
  - Missing `needs: [build]` — runs concurrently with `build` before the artifact has been created or uploaded.
  - Missing `actions/download-artifact@v4` step — because each job runs on a separate isolated VM, `dist/api.js` does not exist on this runner, causing `npm run test:integration` to fail with `Error: Build output not found.`.
  - Missing `timeout-minutes:` configuration.
- **Correct fix**:
  - Add `needs: [build]` with an explanatory comment.
  - Add `timeout-minutes: 30`.
  - Add an `actions/download-artifact@v4` step before `npm run test:integration` using `name: app-build` and `path: dist` so `dist/api.js` is restored in the expected location.

---

### 5. `deploy-staging`
- **What the job is supposed to do**: Deploy the verified build to the staging environment only after both `unit-tests` and `integration-tests` pass, and only when running on the `main` branch.
- **What is currently wrong**:
  - Missing `needs: [unit-tests, integration-tests]` — executes immediately in parallel with all validation jobs, deploying untested or broken code.
  - Missing `if: github.ref == 'refs/heads/main'` — runs and succeeds on every branch (including feature branches and pull requests), causing unintended staging deployments.
  - Missing `timeout-minutes:` configuration.
- **Correct fix**:
  - Add `needs: [unit-tests, integration-tests]` with an explanatory comment.
  - Add `if: github.ref == 'refs/heads/main'`.
  - Add `timeout-minutes: 15`.

---

### 6. `deploy-production`
- **What the job is supposed to do**: Deploy the application to production only after `deploy-staging` succeeds, and only on the `main` branch.
- **What is currently wrong**:
  - Missing `needs: [deploy-staging]` — runs in parallel with tests and staging, completely bypassing validation and staging verification.
  - Missing `if: github.ref == 'refs/heads/main'` — fires on every push to every branch, including unreviewed feature branches!
  - Missing `timeout-minutes:` configuration.
- **Correct fix**:
  - Add `needs: [deploy-staging]` with an explanatory comment.
  - Add `if: github.ref == 'refs/heads/main'`.
  - Add `timeout-minutes: 15`.

---

### 7. `notify`
- **What the job is supposed to do**: Run at the end of the pipeline to send a status notification regardless of whether upstream jobs succeeded, failed, or were skipped.
- **What is currently wrong**:
  - Missing `needs:` — runs immediately in parallel with all other jobs instead of waiting for the pipeline to conclude, so it reports completion before the pipeline actually finishes.
  - Missing `if: always()` — once `needs:` is added, GitHub Actions' implicit `if: success()` would skip `notify` whenever any upstream job fails or is skipped (such as skipped deploy jobs on feature branches).
  - Missing `timeout-minutes:` configuration.
- **Correct fix**:
  - Add `needs: [lint, unit-tests, build, integration-tests, deploy-staging, deploy-production]` with an explanatory comment so it waits for the entire pipeline to finish.
  - Add `if: always()` so it runs regardless of upstream pass/fail/skip outcomes.
  - Add `timeout-minutes: 10`.
