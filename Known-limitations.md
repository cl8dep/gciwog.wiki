# Known limitations

gciwog is young. This page lists what does not work yet, so you can tell before you try. Keywords that are not supported are rejected with an error that names them; nothing is silently skipped.

## Forges and events

- **GitHub only.** The forge sits behind an interface, but GitHub is the only implementation.
- **Pushes and pull requests only.** Scheduled pipelines, pipelines started from the UI or an API, and pipeline triggers do not exist yet, so `rules` that test for those sources never match.
- **No pull requests from forks.** They would run untrusted code on your runners; they need an approval policy first.
- **No merged results or merge trains.** Merge request pipelines run on the pull request's head commit.

## Pipeline syntax

Not supported yet:

| Keyword | Notes |
|---|---|
| `when: delayed`, `start_in` | |
| `resource_group` | |
| `pages` | |
| `coverage` | |
| `hooks`, `manual_confirmation`, `run` | |
| `rules:needs` | |
| `retry` under `default` | `retry` works on jobs. |
| `secrets`, `id_tokens` | Need CI/CD variables and an identity provider first. |
| `identity`, `dast_configuration` | GitLab-specific integrations. |
| `include:component` | CI/CD components and the catalog. |
| `variables` with `expand: false` or `options` | Accepted; variables are always expanded and `options` is not enforced. |

Partly supported:

- `environment` sets the `CI_ENVIRONMENT_*` variables, but deployments and environments are not tracked or shown.
- `release`: `milestones` and `released_at` are not supported. A `description` file must be in the repository; a file the job writes is not seen. Asset links go in the release notes, not as GitHub assets.
- `artifacts:reports` are stored as artifacts; the UI does not render test, coverage or security reports.

## Variables and secrets

- **No CI/CD variables.** There is no place yet to store project or group variables, so secrets for jobs (registry passwords, deploy keys) must come from the runner's configuration (`environment` in `config.toml`) for now.
- No protected branches or protected variables.

## Server

- **Everything is also held in memory**, logs included. Memory grows with history until log retention (`retention.logs_days`) trims it, and the UI does not paginate yet. Keep retention on for busy installs.
- **One server.** gciwog cannot run several replicas behind a load balancer.
- The UI refreshes by polling every 2 seconds while something runs; logs do not stream.
- No container registry, package registry or dependency proxy. Jobs that push images need a registry of their own.

## Access

- Repository access is read when someone signs in and kept for the 8 hours of the session. A permission removed on GitHub still applies in gciwog until then.
- Admins are listed in the settings file; there is no UI to manage them.
- Local mode (no sign in) answers only requests from the same machine, so it does not work from the Docker image.

## Runners

- No instance, group or project runner distinction: every runner can take jobs from every repository, subject to tags.
- No runner pausing or per-runner job limits from the UI; use the runner's own `concurrent` and `limit`.
