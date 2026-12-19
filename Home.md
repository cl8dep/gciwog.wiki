# gciwog

gciwog runs `.gitlab-ci.yml` pipelines for repositories on GitHub, Forgejo, Gitea, Gogs or Bitbucket Cloud, using the official `gitlab-runner` and a web UI modeled on GitLab's CI pages. It is not affiliated with or endorsed by GitLab Inc.

```mermaid
flowchart LR
    forge["GitHub / Forgejo\nGogs / Bitbucket"] -- webhook --> gciwog
    gciwog -- commit status --> forge
    runner[gitlab-runner] -- job API --> gciwog
    runner --> executor["Docker · shell · k8s · …"]
    browser -- UI --> gciwog
```

A push or pull request arrives as a webhook. gciwog reads `.gitlab-ci.yml` at that commit, builds the pipeline, and hands jobs to `gitlab-runner`. Results appear in the UI and as commit statuses on the forge.

## Pages

- [[Installation]] — get gciwog running and connected to your forge (Docker Compose, binary, or source)
- [[Configuration]] — settings file and environment variables
- [[Variables and secrets]] — CI variables and encrypted secrets per forge, organization, repository and environment
- [[Runners]] — register `gitlab-runner` and route jobs with tags
- [[Pipelines]] — supported `.gitlab-ci.yml` keywords and pipeline behavior
- [[CLI Reference]] - command line flags and the `runner` command
- [[Feature support]] — what is supported compared with GitLab CI, and what is not yet
- [[Known limits]] - what does not work, or differs from GitLab
- [[Why gciwog]] — motivation and design decisions
