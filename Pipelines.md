# Pipelines

## What starts a pipeline

| Event on GitHub | Pipeline | `CI_PIPELINE_SOURCE` |
|---|---|---|
| Push to a branch | Branch pipeline | `push` |
| Push of a tag | Tag pipeline, with `CI_COMMIT_TAG` and `CI_COMMIT_TAG_MESSAGE` | `push` |
| Pull request opened, updated or reopened | Merge request pipeline | `merge_request_event` |
| **Run pipeline** in the UI | [Manual pipeline](#running-a-pipeline-by-hand) for a branch or tag | `web` |
| **Run** in the UI on a manual job, **Retry**, **Cancel** | Acts on an existing pipeline | |

Pull requests follow GitLab's merge request semantics:

- Jobs without `rules`, `only` or `except` run only in branch pipelines, as in GitLab. Use `rules` to run jobs in merge request pipelines.
- Merge request pipelines get the `CI_MERGE_REQUEST_*` variables (IID, title, source and target branches, target commit, labels, draft) and no `CI_COMMIT_BRANCH`.
- Branch pipelines get `CI_OPEN_MERGE_REQUESTS` when the branch has open pull requests, so the usual `workflow:rules` that avoid duplicate pipelines work.
- `rules:changes` in a merge request pipeline compares against the target branch.
- Pull requests from forks follow the [fork policy](#pull-requests-from-forks).

Commit statuses are named `gciwog/<job>` for branch pipelines and `gciwog-mr/<job>` for merge request pipelines.

## Running a pipeline by hand

**Pipelines → Run pipeline** starts a pipeline on the latest commit of a branch or tag, as GitLab's *Run pipeline* page does. It needs write access to the repository, and the repository must have sent gciwog at least one webhook.

- Leave the branch empty to use the default branch.
- The form lists the top-level `variables:` that have a `description`, with their default `value`. Those with `options` show a list, and the value must be one of them.
- **Add variable** sets any other key. Pipeline variables override the file's and the [admin's](Variables-and-secrets#precedence) values, for this pipeline only.
- Use `$CI_PIPELINE_SOURCE == "web"` in `rules` for jobs that only run by hand. If `workflow:rules` filter out the pipeline, the form says so and nothing is created.

```yaml
variables:
  DEPLOY_ENV:
    value: staging
    options: [staging, production]
    description: Where to deploy
```

## Pull requests from forks

A pull request from a fork runs code written by someone outside the repository. The fork policy decides what happens. Admins set it in the **Settings** tab of a forge, an organization or a repository (Admin → Forges, Organizations or Repositories → **Settings**). Each level inherits from the one above.

| Policy | What a fork's pull request does |
|---|---|
| **Never** (default) | Nothing: no pipeline. |
| **Approval** | Creates a pipeline that waits, without reading anything from the fork. Someone with write access reviews the changes and clicks **Approve and run**. Only then does gciwog read the fork's `.gitlab-ci.yml`, and the jobs get the repository's variables and secrets. |
| **Always** | Runs at once, with no variables or secrets from the admin, and its trigger jobs cannot start other projects' pipelines. |

- Each push to the pull request makes a new pipeline, which waits for its own approval.
- Waiting pipelines report a pending `gciwog-mr` status on the pull request. If the rules leave no job once approved (jobs without `rules` only run in branch pipelines), the pipeline is skipped, not failed.
- On Forgejo, a pull request pushed with AGit (`git push origin HEAD:refs/for/main`) counts as a fork, since anyone who can read the repository can open one.
- `CI_MERGE_REQUEST_SOURCE_PROJECT_PATH` is the fork. Runners fetch the commit from the repository's `refs/pull/<n>/head`.
- GitHub, Forgejo, Gitea and Gogs support it. Bitbucket keeps a fork's commits out of the destination repository, so its fork pull requests still do not run.

## Releases

A job with `release` publishes a release on the forge once its script passes, as GitLab's release step does. The job log ends with the release's URL, and a release that cannot be created fails the job.

```yaml
release:
  stage: deploy
  rules:
    - if: $CI_COMMIT_TAG
  script: echo "Releasing $CI_COMMIT_TAG"
  release:
    tag_name: $CI_COMMIT_TAG
    name: Release $CI_COMMIT_TAG
    description: CHANGELOG.md
```

- `tag_name` is required. When the tag does not exist, it is created at `ref` (default: the pipeline's commit), annotated with `tag_message` when given.
- `description` is text, or the path of a file in the repository at the pipeline's commit.
- `assets:links` are listed at the end of the release notes.
- On a forge that does not publish releases, the release is skipped with a note in the log and the job passes. GitHub publishes them as GitHub Releases.

The GitHub App needs Contents: Read and write for this.

## Cancel and auto-cancel

Canceling a running job tells its runner to stop: the runner runs `after_script` and reports the job as canceled. Pending jobs are canceled at once. Canceling a pipeline cancels its running and pending jobs and its downstream pipelines; jobs with `when: always` still run.

A new commit on the same branch or pull request cancels the older pipeline, following `workflow:auto_cancel:on_new_commit`:

- `conservative` (default): only while no job that is not `interruptible` has started.
- `interruptible`: only its `interruptible` jobs.
- `none`: never.

`workflow:auto_cancel:on_job_failure: all` cancels the pipeline as soon as a job fails.

## Delayed jobs

A job with `when: delayed` waits in the `scheduled` state. Its page shows a countdown with **Run job now**, and the Jobs page lists it in the **Scheduled** tab.

- The time counts from when the jobs it depends on finish, not from the start of the pipeline.
- Retrying a delayed job that already ran starts it at once.

## Needs on other pipelines and projects

- `needs:pipeline:job` works in child pipelines and reaches only jobs of the same parent-child hierarchy. `pipeline` is a pipeline ID, which may use variables such as `$PARENT_PIPELINE_ID`; the parent passes it with `trigger:variables`.
- The target job must already have finished successfully when the job starts. The job does not wait for it.
- `needs:project` takes artifacts from the latest successful run of `ref` in a plain push pipeline (not a tag, manual, child, merge request or fork pipeline, and none with pipeline variables). It needs `artifacts: true`, allows up to five jobs, and cannot be combined with `trigger`.
- `needs:project` needs the author's read access to the project, decided from their gciwog sign in sessions. An author who never signed in to gciwog is denied; a project's own repository needs no check. See [[Known limits]].
- A job can have at most 50 `needs` entries on other pipelines or projects.

## Supported syntax

gciwog accepts what is listed here and rejects anything else with an error that names the keyword, so a pipeline never passes while skipping part of what it asked for.

### Global

| Keyword | Notes |
|---|---|
| `stages` | `.pre` and `.post` included. |
| `variables` | Plain values, or `value` with `description`, `options` and `expand`. |
| `workflow` | `rules` (with `variables` and `auto_cancel`), `name`, `auto_cancel`. |
| `default` | `image`, `services`, `cache`, `before_script`, `after_script`, `artifacts`, `tags`, `timeout`, `retry`, `interruptible`, `id_tokens`. |
| `include` | `local` (with wildcards), `template`, `remote`, `project` (with `ref` and `file`), `artifact` with `job` for child pipelines, `rules` and `inputs`. |
| `spec:inputs` | `default`, `type`, `options`, `regex`, `description`. |
| `image`, `services`, `cache`, `before_script`, `after_script` | Deprecated at the top level in GitLab, accepted as defaults. |

YAML anchors, `extends`, `!reference` and hidden jobs (`.name`) work as in GitLab. GitLab's CI templates (`include:template`) are bundled, as they are; see [[Known limits]] for the ones that do not work.

### Jobs

| Keyword | Notes |
|---|---|
| `script`, `before_script`, `after_script` | |
| `stage` | |
| `image`, `services` | Passed to the runner as is. |
| `variables` | |
| `tags` | Picks the runner; see [[Runners]]. |
| `rules` | `if`, `changes` (with `paths` and `compare_to`), `exists`, `when`, `allow_failure`, `variables`. |
| `only`, `except` | `refs`, `variables`, `changes`. |
| `when` | `on_success`, `on_failure`, `always`, `manual`, `delayed`, `never`. |
| `start_in` | See [Delayed jobs](#delayed-jobs). |
| `manual_confirmation` | The message shows in a confirmation modal before the job runs, as plain text clipped to 500 characters. Not allowed in `default:`. |
| `allow_failure` | `true`, `false` or `exit_codes`. |
| `needs` | `job`, `artifacts`, `optional`, `parallel:matrix`, `pipeline` and `project`. `needs: []` starts at once. See [Needs on other pipelines and projects](#needs-on-other-pipelines-and-projects). |
| `dependencies` | |
| `artifacts` | Paths, `exclude`, `name`, `untracked`, `when`, `expire_in`, `reports`. Downloadable from the UI. |
| `cache` | Including `key:files` and `key:prefix`. |
| `parallel` | A number or `matrix`. |
| `retry` | `max` from 0 to 2, `when`, `exit_codes`. |
| `resource_group` | |
| `id_tokens` | See [ID tokens](Variables-and-secrets#id-tokens-oidc). |
| `timeout` | |
| `interruptible` | Used by auto-cancel. |
| `inherit` | `default` and `variables`. |
| `environment` | Sets the `CI_ENVIRONMENT_*` variables and selects the repository's [environment-scoped variables](Variables-and-secrets#environments). |
| `release` | `tag_name`, `tag_message`, `name`, `description`, `ref`, `assets:links`. See [Releases](#releases). |
| `trigger` | Child pipelines (`include`) and multi-project pipelines (`project`, `branch`), with `strategy: depend` and `forward`. With sign in, `trigger:project` needs the author's read access to the target; see [[Known limits]]. |

See [[Feature support]] for the keywords that are not supported yet.

## Predefined variables

Jobs get GitLab's predefined variables for the project, commit, pipeline and job (`CI_COMMIT_SHA`, `CI_COMMIT_REF_NAME`, `CI_PIPELINE_ID`, `CI_JOB_ID`, `CI_PROJECT_PATH`, `CI_SERVER_URL`, ...), with values from the forge. `CI_SERVER_URL` is gciwog's public URL, and `CI_JOB_URL` and `CI_PIPELINE_URL` point to its UI.
