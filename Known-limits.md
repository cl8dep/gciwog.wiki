# Known limits

- `Code-Quality` template: does not work, because the codeclimate images it uses are gone upstream.
- `License-Scanning`: removed by GitLab, so no template is bundled.
- `Dependency-Scanning` template: the latest version expects `GITLAB_FEATURES`, which gciwog does not set.
- Secret detection: the Security tab never stores the secret value, but the downloadable raw report artifact still contains it.
- Security tab: at most 500 findings per report, the most severe first.
- Licenses tab: gemnasium's SBOM carries no license data, so every component shows `Unknown` with GitLab's own analyzer. GitLab fills them from its license database, which gciwog does not have.
- Licenses tab: lists at most 1000 components and shows a notice when it cuts the list. An SPDX expression counts as one license entry.
- `needs:project`: the pipeline's author must have signed in to gciwog with read access to the project. An author who never signed in is denied.
- `trigger:project`: with sign in configured, the author must have read access to the target project, from their last sign in. Pipelines with no signed-in author, no author or a bot author fail the trigger job.
