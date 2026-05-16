# CI/CD

## GitHub Actions

Workflow: `.github/workflows/ci.yml`

**Triggers:** push (main, develop), PR (main), workflow_dispatch, schedule (weekdays 06:00 UTC)

**Pipeline:** lint → smoke (chrome + firefox) + regression (chrome × 3 parallel) → generate-report → GitHub Pages

| Stage | Details |
|-------|---------|
| **lint** | ESLint (0 errors) + Prettier check |
| **smoke** | Matrix: chrome + firefox, `@smoke` tag |
| **regression** | Chrome × 3 parallel, `@regression` tag, continues on error |
| **generate-report** | Consolidates artifacts, generates reports, deploys to `gh-pages` |

## Jenkins

Pipeline: `Jenkinsfile`

**Parameters:** ENVIRONMENT (dev/qa/staging), TEST_TAGS, PARALLEL_WORKERS (1-4), RUN_LINT

**Pipeline:** Setup → Lint (optional) → Smoke + Regression (parallel) → Generate Reports → Email notification

Jenkins uses NodeJS-20, Cypress Dashboard `--record --parallel` when PARALLEL_WORKERS > 1, Allure CLI plugin, and email notifications with report links.
