# Feature support

What gciwog supports compared with GitLab CI, and what it does not yet. Keywords that are not supported are rejected with an error; nothing is silently skipped.

Legend: ✅ supported · ⚠️ partial · ❌ not supported

## Pipeline structure

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `stages` | ✅ | ✅ | |
| `variables` (top-level) | ✅ | ✅ | |
| `variables:expand: false`, `options:` | ✅ | ✅ | |
| `workflow:rules`, `name`, `auto_cancel` | ✅ | ✅ | |
| `default:` (image, services, cache, scripts, artifacts, tags, timeout, retry, interruptible) | ✅ | ✅ | `inherit: default: false` opts out |
| `default:id_tokens` | ✅ | ✅ | |

## Job keywords

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `script`, `before_script`, `after_script` | ✅ | ✅ | |
| `stage`, `image`, `services`, `tags` | ✅ | ✅ | |
| `when: on_success / on_failure / always / manual / never` | ✅ | ✅ | |
| `when: delayed` + `start_in` | ✅ | ✅ | `start_in` from 1 second to 1 week, such as `30 seconds` or `1h 30m`. The job waits in the `scheduled` state, listed in the Jobs page's Scheduled tab. See [Pipelines](Pipelines#delayed-jobs) |
| `allow_failure`, `timeout`, `retry`, `retry:when` | ✅ | ✅ | |
| `variables` (job-level), `inherit` | ✅ | ✅ | |
| `needs`, `needs:artifacts` | ✅ | ✅ | |
| `needs:pipeline:job` | ✅ | ❌ | Planned (see [#31](https://github.com/cl8dep/gciwog/issues/31)) |
| `needs:project` | ✅ | ❌ | Not planned. Requires forge-specific artifact APIs with no uniform interface across GitHub, Forgejo and Bitbucket |
| `dependencies`, `interruptible` | ✅ | ✅ | |
| `resource_group` | ✅ | ✅ | |
| `coverage` | ✅ | ❌ | Planned (see [#34](https://github.com/cl8dep/gciwog/issues/34)) |
| `pages` | ✅ | ❌ | Not planned. Requires built-in static site hosting |
| `id_tokens:` | ✅ | ✅ | See [ID tokens](Variables-and-secrets#id-tokens-oidc). Not for pipelines from forks; `ref_protected` is always false |
| `secrets:` | ✅ | ❌ | Not planned short-term. A job can fetch them itself with an ID token |
| `manual_confirmation` | ✅ | ❌ | Planned (see [#33](https://github.com/cl8dep/gciwog/issues/33)) |
| `run` (Step Runner) | ✅ | ❌ | Not planned. Requires GitLab's separate Step Runner binary |
| `hooks:pre_get_sources_script` | ✅ | ❌ | Not planned |
| `identity`, `dast_configuration` | ✅ | ❌ | Not planned. GitLab SaaS-specific integrations |

## Rules

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `rules:if`, `changes`, `exists`, `when`, `allow_failure`, `variables`, `interruptible` | ✅ | ✅ | |
| `rules:needs` | ✅ | ❌ | Not planned |
| `only` / `except` | ✅ | ✅ | |

## Includes

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `include:local`, `remote`, `project`, `template`, `inputs` | ✅ | ✅ | |
| `include:component` | ✅ | ❌ | Not planned. Requires the GitLab CI/CD component catalog |

## Artifacts

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `artifacts:paths`, `exclude`, `name`, `untracked`, `when`, `expire_in` | ✅ | ✅ | |
| `artifacts:expose_as` | ✅ | ❌ | Accepted and ignored. Planned (see [#107](https://github.com/cl8dep/gciwog/issues/107)) |
| `artifacts:reports:junit` | ✅ | ✅ | Rendered in the pipeline Tests tab, with a drill-down per job. Extras planned (see [#111](https://github.com/cl8dep/gciwog/issues/111), [#112](https://github.com/cl8dep/gciwog/issues/112), [#113](https://github.com/cl8dep/gciwog/issues/113)) |
| `artifacts:reports:coverage_report` | ✅ | ✅ | `coverage_format: cobertura` or `jacoco` with `path`. Rendered in the pipeline Coverage tab |
| `artifacts:reports:cobertura`, `jacoco` (legacy form) | ✅ | ✅ | Rendered in the pipeline Coverage tab |
| `artifacts:reports:container_scanning`, `dependency_scanning`, `secret_detection` | ✅ | ✅ | Rendered in the pipeline Security tab. See [Reports in the UI](Reports-in-the-UI) |
| `artifacts:reports:browser_performance` (and legacy `performance`) | ✅ | ✅ | Rendered in the job page sidebar |
| `artifacts:reports:terraform` | ✅ | ✅ | Rendered in the pipeline Terraform tab (visual and raw diff) |
| `artifacts:reports:sast` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#39](https://github.com/cl8dep/gciwog/issues/39)) |
| `artifacts:reports:dast` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#49](https://github.com/cl8dep/gciwog/issues/49)) |
| `artifacts:reports:codequality` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#104](https://github.com/cl8dep/gciwog/issues/104)) |
| `artifacts:reports:dotenv` | ✅ | ⚠️ | Stored; the variables are not passed to later jobs. Planned (see [#105](https://github.com/cl8dep/gciwog/issues/105)) |
| `artifacts:reports:annotations` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#106](https://github.com/cl8dep/gciwog/issues/106)) |
| `artifacts:reports:metrics` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#108](https://github.com/cl8dep/gciwog/issues/108)) |
| `artifacts:reports:sarif` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#109](https://github.com/cl8dep/gciwog/issues/109)) |
| `artifacts:reports:api_fuzzing`, `coverage_fuzzing` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#110](https://github.com/cl8dep/gciwog/issues/110)) |
| `artifacts:reports:load_performance` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#53](https://github.com/cl8dep/gciwog/issues/53)) |
| `artifacts:reports:accessibility` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#54](https://github.com/cl8dep/gciwog/issues/54)) |
| `artifacts:reports:cyclonedx` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#56](https://github.com/cl8dep/gciwog/issues/56)) |
| `artifacts:reports:requirements` | ✅ | ⚠️ | Stored and downloadable; not rendered. Planned (see [#57](https://github.com/cl8dep/gciwog/issues/57)) |
| `artifacts:reports:license_scanning` | ❌ | ❌ | Removed by GitLab; no bundled template. [#51](https://github.com/cl8dep/gciwog/issues/51) is moot |
| `artifacts:access`, `public` | ✅ | ❌ | Accepted and ignored. Not planned. Requires protected branches and per-project roles |

## Cache

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `cache:key`, `key:files`, `paths`, `policy`, `when`, `fallback_keys` | ✅ | ✅ | |

## Environments

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `environment:name`, `url`, `action` | ✅ | ⚠️ | Injects `CI_ENVIRONMENT_*` variables and selects environment-scoped variables; deployments are not tracked or shown |
| `environment:on_stop`, `auto_stop_in`, `deployment_tier`, `kubernetes` | ✅ | ❌ | Not planned |

## Release

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `release:tag_name`, `name`, `ref`, `tag_message` | ✅ | ✅ | |
| `release:description` (file in repo) | ✅ | ✅ | |
| `release:description` (file written by the job) | ✅ | ⚠️ | The file must exist in the repo at the pipeline SHA; files generated during the job are not visible |
| `release:assets:links` | ✅ | ⚠️ | Added to release notes as text; not as GitHub release assets |
| `release:milestones`, `released_at` | ✅ | ❌ | Not planned |

## Parallel

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `parallel` (count), `parallel:matrix` | ✅ | ✅ | |

## Triggers and events

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Push to branch / tag | ✅ | ✅ | |
| Pull request / merge request | ✅ | ✅ | |
| `trigger:project`, `include`, `strategy`, `forward` (child pipelines) | ✅ | ✅ | |
| Scheduled pipelines (cron) | ✅ | ❌ | Planned (see [#25](https://github.com/cl8dep/gciwog/issues/25)) |
| API trigger | ✅ | ❌ | Planned (see [#43](https://github.com/cl8dep/gciwog/issues/43)) |
| Manual pipeline from UI | ✅ | ✅ | See [Pipelines](Pipelines#running-a-pipeline-by-hand) |
| Fork PR | ✅ | ✅ | Per [fork policy](Pipelines#pull-requests-from-forks). Forgejo AGit pull requests count as forks. Not on Bitbucket |
| Merge result pipeline | ✅ | ❌ | Not planned yet |
| Merge train | ✅ | ❌ | Not planned. Very high architectural complexity; requires sequential coordination across pipelines |

## Variables and secrets

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Predefined `CI_*` variables | ✅ | ✅ | |
| Project and group variables | ✅ | ✅ | Forge, organization, repository and environment scopes, managed by admins. See [[Variables and secrets]] |
| Instance-level variables | ✅ | ⚠️ | Forge-level variables apply to every repository on one forge |
| Masked variables | ✅ | ⚠️ | Secrets are encrypted and masked; plain variables cannot be masked |
| Protected variables | ✅ | ❌ | Planned as part of [#38](https://github.com/cl8dep/gciwog/issues/38) (protected branches). Until then, anyone who can push can read a repository's secrets |
| `secrets:` (Vault, GCP, AWS) | ✅ | ❌ | Not planned short-term (see [discussion #28](https://github.com/cl8dep/gciwog/discussions/28)) |
| `id_tokens` (OIDC JWT) | ✅ | ✅ | gciwog is the identity provider. See [ID tokens](Variables-and-secrets#id-tokens-oidc) |

## Runners

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Tag matching | ✅ | ✅ | |
| Instance runners | ✅ | ✅ | All runners behave as instance runners |
| Create runners from the command line | ✅ | ✅ | `gciwog runner create` prints the `gitlab-runner register` command. See [[CLI Reference]] |
| Group / project runners | ✅ | ❌ | Not planned. No scope distinction; all runners can pick jobs from any repository |
| Runner pause and per-runner job limit from UI | ✅ | ❌ | Planned (see [#37](https://github.com/cl8dep/gciwog/issues/37)). For now use `concurrent` and `limit` in the runner's `config.toml` |
| Fork PR isolation / approval policy | ✅ | ✅ | Unapproved fork pipelines share runners and caches with the rest |

## Forges

| Forge | GitLab CI | gciwog | Notes |
|---|---|---|---|
| GitHub | ✅ | ✅ | |
| Forgejo / Gogs | — | ✅ | |
| Bitbucket Cloud | — | ✅ | |
| SHA-256 repositories | ⚠️ | ✅ | Runners clone them with the repository's object format |
| GitLab (as a forge) | ✅ | ❌ | Not planned. gciwog uses GitLab CI syntax but cannot use GitLab as the forge |

## Server and platform

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Pipeline, job and log pagination | ✅ | ✅ | |
| Virtual scroll for large logs | ✅ | ✅ | Windowed 2 MB fetch; only visible rows in the DOM |
| Log retention | ✅ | ✅ | |
| Real-time log streaming (SSE) | ✅ | ✅ | Server-sent events for logs and pipeline/job events |
| Report rendering | ✅ | ⚠️ | JUnit, Terraform, coverage (Cobertura, JaCoCo), container scanning, dependency scanning, secret detection and browser performance are rendered. The other types are stored only; see Artifacts above and [[Reports in the UI]] |
| Scheduled jobs tab | ✅ | ✅ | The Jobs page lists jobs waiting on `when: delayed` |
| Pull request comment with report results | ✅ | ❌ | Planned (see [#103](https://github.com/cl8dep/gciwog/issues/103)) |
| UI on phones and tablets | ✅ | ✅ | The sidebar and the job details open on demand |
| Deployment environments UI | ✅ | ❌ | Not planned |
| Container / package registry | ✅ | ❌ | Not planned. Jobs that push images need their own registry |
| Protected branches | ✅ | ❌ | Planned (see [#38](https://github.com/cl8dep/gciwog/issues/38)) |
| Horizontal scaling (multiple replicas) | ✅ | ❌ | Planned (see [#41](https://github.com/cl8dep/gciwog/issues/41)). Requires migrating from SQLite to a multi-writer database |

## Known limits

See [[Known limits]].

## Access and administration

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| 8-hour sessions; forge permissions cached | ✅ | ⚠️ | A permission revoked on the forge still applies in gciwog until the session expires |
| Admins configured in the settings file | ✅ | ⚠️ | No UI to manage them |
| Local mode (no sign-in) | — | ⚠️ | Accepts requests from the same machine only; does not work from the Docker image |
