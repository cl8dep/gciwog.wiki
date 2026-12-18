# Known limitations

gciwog is young. Keywords that are not supported are rejected with an error; nothing is silently skipped.

Legend: ✅ supported · ⚠️ partial · ❌ not supported

## Pipeline structure

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `stages` | ✅ | ✅ | |
| `variables` (top-level) | ✅ | ✅ | |
| `variables:expand: false`, `options:` | ✅ | ⚠️ | Accepted; variables always expand and `options` is not enforced |
| `workflow:rules`, `name`, `auto_cancel` | ✅ | ✅ | |
| `default:` (image, services, cache, scripts, artifacts, tags, timeout, interruptible) | ✅ | ✅ | |
| `default:retry` | ✅ | ❌ | Planned (see [#29](https://github.com/cl8dep/gciwog/issues/29)) |
| `default:id_tokens` | ✅ | ❌ | Not planned. Depends on `secrets:` and an identity provider (see [discussion #28](https://github.com/cl8dep/gciwog/discussions/28)) |

## Job keywords

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| `script`, `before_script`, `after_script` | ✅ | ✅ | |
| `stage`, `image`, `services`, `tags` | ✅ | ✅ | |
| `when: on_success / on_failure / always / manual / never` | ✅ | ✅ | |
| `when: delayed` + `start_in` | ✅ | ❌ | Planned (see [#30](https://github.com/cl8dep/gciwog/issues/30)) |
| `allow_failure`, `timeout`, `retry`, `retry:when` | ✅ | ✅ | |
| `variables` (job-level), `inherit` | ✅ | ✅ | |
| `needs`, `needs:artifacts` | ✅ | ✅ | |
| `needs:pipeline:job` | ✅ | ❌ | Planned (see [#31](https://github.com/cl8dep/gciwog/issues/31)) |
| `needs:project` | ✅ | ❌ | Not planned. Requires forge-specific artifact APIs with no uniform interface across GitHub, Forgejo and Bitbucket |
| `dependencies`, `interruptible` | ✅ | ✅ | |
| `resource_group` | ✅ | ✅ | |
| `coverage` | ✅ | ❌ | Planned (see [#33](https://github.com/cl8dep/gciwog/issues/33)) |
| `pages` | ✅ | ❌ | Not planned. Requires built-in static site hosting |
| `secrets:`, `id_tokens:` | ✅ | ❌ | Not planned short-term (see [discussion #28](https://github.com/cl8dep/gciwog/discussions/28)). Without this, Vault, GCP and AWS secrets cannot be fetched from the pipeline |
| `manual_confirmation` | ✅ | ❌ | Planned (see [#34](https://github.com/cl8dep/gciwog/issues/34)) |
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
| `artifacts:expose_as` | ✅ | ❌ | Not planned. Requires per-forge MR UI integration |
| `artifacts:reports:junit` | ✅ | ✅ | Rendered in the pipeline Tests tab |
| `artifacts:reports:coverage_report` | ✅ | ⚠️ | Stored; not rendered. Planned (see [#39](https://github.com/cl8dep/gciwog/issues/39)) |
| `artifacts:reports:sast`, `secret_detection`, `dependency_scanning` and others | ✅ | ⚠️ | Stored; not rendered. Planned (see [#37](https://github.com/cl8dep/gciwog/issues/37)) |
| `artifacts:reports:terraform` | ✅ | ✅ | Rendered in the pipeline Terraform tab (visual and raw diff) |
| `artifacts:reports:dotenv`, `cyclonedx` | ✅ | ⚠️ | Stored; not rendered. Not planned short-term |
| `artifacts:access` | ✅ | ❌ | Not planned. Requires protected branches and per-project roles |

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
| Scheduled pipelines | ✅ | ❌ | Planned (see [#25](https://github.com/cl8dep/gciwog/issues/25)) |
| API trigger | ✅ | ❌ | Planned (see [#42](https://github.com/cl8dep/gciwog/issues/42)) |
| Manual pipeline from UI | ✅ | ❌ | Planned (see [#43](https://github.com/cl8dep/gciwog/issues/43)) |
| Fork PR | ✅ | ❌ | Planned (see [#24](https://github.com/cl8dep/gciwog/issues/24)). Requires an approval policy to avoid running untrusted code on privileged runners |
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
| `id_tokens` (OIDC JWT) | ✅ | ❌ | Not planned short-term (see [discussion #28](https://github.com/cl8dep/gciwog/discussions/28)) |

## Runners

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Tag matching | ✅ | ✅ | |
| Instance runners | ✅ | ✅ | All runners behave as instance runners |
| Group / project runners | ✅ | ❌ | Not planned. No scope distinction; all runners can pick jobs from any repository |
| Runner pause and per-runner job limit from UI | ✅ | ❌ | Planned (see [#41](https://github.com/cl8dep/gciwog/issues/41)). For now use `concurrent` and `limit` in the runner's `config.toml` |
| Fork PR isolation / approval policy | ✅ | ❌ | Planned (see [#24](https://github.com/cl8dep/gciwog/issues/24)) |

## Forges

| Forge | GitLab CI | gciwog | Notes |
|---|---|---|---|
| GitHub | ✅ | ✅ | |
| Forgejo / Gogs | — | ✅ | |
| Bitbucket Cloud | — | ✅ | |
| GitLab (as a forge) | ✅ | ❌ | Not planned. gciwog uses GitLab CI syntax but cannot use GitLab as the forge |

## Server and platform

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| Pipeline, job and log pagination | ✅ | ✅ | |
| Virtual scroll for large logs | ✅ | ✅ | Windowed 2 MB fetch; only visible rows in the DOM |
| Log retention | ✅ | ✅ | |
| Real-time log streaming (SSE) | ✅ | ✅ | Server-sent events for logs and pipeline/job events |
| Report rendering (JUnit, coverage, security) | ✅ | ❌ | Planned (see [#35](https://github.com/cl8dep/gciwog/issues/35), [#37](https://github.com/cl8dep/gciwog/issues/37), [#39](https://github.com/cl8dep/gciwog/issues/39)) |
| Deployment environments UI | ✅ | ❌ | Not planned |
| Container / package registry | ✅ | ❌ | Not planned. Jobs that push images need their own registry |
| Protected branches | ✅ | ❌ | Planned (see [#38](https://github.com/cl8dep/gciwog/issues/38)) |
| Horizontal scaling (multiple replicas) | ✅ | ❌ | Planned (see [#36](https://github.com/cl8dep/gciwog/issues/36)). Requires migrating from SQLite to a multi-writer database |

## Access and administration

| Feature | GitLab CI | gciwog | Notes |
|---|---|---|---|
| 8-hour sessions; forge permissions cached | ✅ | ⚠️ | A permission revoked on the forge still applies in gciwog until the session expires |
| Admins configured in the settings file | ✅ | ⚠️ | No UI to manage them |
| Local mode (no sign-in) | — | ⚠️ | Accepts requests from the same machine only; does not work from the Docker image |
