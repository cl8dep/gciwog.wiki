# Reports in the UI

A job's `artifacts:reports` show up in the pipeline page:

- **Tests**: JUnit results, with a drill-down per job and per suite (`?tab=tests&job=<id>` in the URL).
- **Security**: `container_scanning`, `dependency_scanning` and `secret_detection`, with counts by severity and a detail view per finding. Each report shows at most 500 findings, the most severe first. A secret finding never stores the secret value, but the raw artifact, which is downloadable, still contains it.
- **Coverage**: `coverage_report` with `coverage_format: cobertura` or `jacoco`. Reports from several jobs are combined by adding covered and total lines, with a list per file.
- **Artifacts**: every job's artifacts and reports, downloadable.
- **Terraform**: `terraform` plans, visual and raw.

`browser_performance` (and the older `performance`) show in the job page sidebar. The other report types are stored and downloadable but not rendered; see [[Feature support]] for each one.

```yaml
unit:
  script: make test
  artifacts:
    reports:
      junit: report.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
```

The **Jobs** page also has a **Scheduled** tab for [delayed jobs](Pipelines#delayed-jobs).
