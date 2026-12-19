# Known limits

- `Code-Quality` template: does not work, because the codeclimate images it uses are gone upstream.
- `License-Scanning`: removed by GitLab, so no template is bundled.
- `Dependency-Scanning` template: the latest version expects `GITLAB_FEATURES`, which gciwog does not set.
- Secret detection: the Security tab never stores the secret value, but the downloadable raw report artifact still contains it.
- Security tab: at most 500 findings per report, the most severe first.
