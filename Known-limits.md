# Known limits

- `Code-Quality` template: does not work, because the codeclimate images it uses are gone upstream.
- `License-Scanning`: removed by GitLab, so no template is bundled.
- `Dependency-Scanning` template: the latest version expects `GITLAB_FEATURES`, which gciwog does not set.
- Secret detection: the Security tab never stores the secret value, but the downloadable raw report artifact still contains it.
- Security tab: at most 500 findings per report, the most severe first.
- Licenses tab: gemnasium's SBOM carries no license data, so every component shows `Unknown` with GitLab's own analyzer. GitLab fills them from its license database, which gciwog does not have.
- Licenses tab: lists at most 1000 components and shows a notice when it cuts the list. An SPDX expression counts as one license entry.
- `needs:project`: with sign in configured, the user who ran the pipeline must have signed in to gciwog with read access to the project. That is the author, or whoever played or retried the job. A user who never signed in, or who signed in through another forge than the repository's, is denied.
- `trigger:project`: the same rule, from their last sign in. Pipelines with no signed-in author, no author or a bot author fail the trigger job.
- Trigger tokens: a pipeline started with one has no signed-in author, so `needs:project` and `trigger:project` from it are denied when sign in is configured. The endpoint has no rate limiting and accepts a body of up to 1 MiB.
