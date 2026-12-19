# Reports in the UI

Where a job's `artifacts:reports` show up:

- **Tests** tab of the pipeline: `junit`, with a drill-down per job and suite.
- **Security** tab: `container_scanning`, `dependency_scanning` and `secret_detection`, with counts by severity and a detail view per finding. At most 500 findings per report, the most severe first.
- **Coverage** tab: `coverage_report` (Cobertura, JaCoCo). Reports from several jobs are combined by adding covered and total lines.
- **Artifacts** tab: every job's artifacts and reports, downloadable.
- **Terraform** tab: `terraform` plans.
- Job page sidebar: `browser_performance` and `performance`.

The other report types are stored and downloadable but not rendered; see [[Feature support]].
