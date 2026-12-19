# Known limits

- **Code-Quality template**: `include: template: Code-Quality.gitlab-ci.yml` does not work, because the codeclimate images it uses are gone upstream.
- **License-Scanning**: GitLab removed it, so no template is bundled.
- **Dependency-Scanning**: the latest template expects `GITLAB_FEATURES`, which gciwog does not set.
- **SAST and other reports**: the scanners run, but only some reports are rendered. See [[Feature support]].
- **Secret detection**: findings in the Security tab never store the secret value, but the downloadable raw report artifact still contains it. Limit who can download artifacts accordingly.
- **Security findings**: the Security tab shows at most 500 findings per report, the most severe first.
- **Delayed jobs**: `start_in` is limited to 1 second to 1 week.
