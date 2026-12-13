# gciwog wiki

gciwog runs `.gitlab-ci.yml` pipelines for repositories hosted outside GitLab, on the official `gitlab-runner`, with a web UI modeled on GitLab's CI pages. Supported forges: GitHub, Forgejo, Gitea, Gogs, and Bitbucket Cloud.

gciwog is not affiliated with or endorsed by GitLab Inc.

## Pages

- [[Installation]]: get the binary or the Docker image, create the GitHub App and start the server.
- [[Configuration]]: the settings file and the environment variables.
- [[Runners]]: register `gitlab-runner` and route jobs with tags.
- [[Pipelines]]: what gciwog does with a push or a pull request, and the supported `.gitlab-ci.yml` syntax.
- [[Known limitations]]: what does not work yet.

## How it fits together

```mermaid
flowchart LR
    forge["GitHub / Forgejo / Gogs\nBitbucket Cloud"] -- webhook --> gciwog
    gciwog -- commit status --> forge
    runner[gitlab-runner] -- job API --> gciwog
    runner --> executor["your executor<br/>(Docker, shell, ...)"]
    browser -- UI --> gciwog
```

1. A push or pull request reaches gciwog as a webhook.
2. gciwog reads `.gitlab-ci.yml` at that commit and builds the pipeline.
3. `gitlab-runner` asks gciwog for jobs, runs them and sends back logs and artifacts.
4. gciwog sets a commit status per job on GitHub and shows everything in the UI.
