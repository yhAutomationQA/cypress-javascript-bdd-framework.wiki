# Reporting

The framework produces two report types. Generate all reports with:

```bash
npm run report:generate
```

## Allure Report

Rich BDD-compatible dashboard with steps, attachments, timelines, and trends. Requires **Java 8+**.

```bash
npm run report:allure:generate
npm run report:allure:open
```

## Mochawesome Report

Standalone HTML report with embedded screenshots and charts — no server needed.

```bash
npm run report:mochawesome:full
```

## Report Artifacts

| Artifact | When | Format |
|----------|------|--------|
| Screenshots | On test failure (with retry) | PNG (full-page) |
| Videos | Entire test run | MP4 |
| API logs | Every `cy.request()` | Allure steps + Cypress console |

## Directory Layout

```
reports/
├── allure-results/          # Raw data (input for Allure generator)
├── allure-report/           # Generated Allure HTML dashboard
├── mochawesome/             # Per-spec JSON files from test run
├── mochawesome-report/      # Merged HTML report
├── screenshots/             # Failure screenshots
├── videos/                  # Test recordings
└── logs/                    # Execution logs
```

## Clean Reports

```bash
npm run report:clean
```
