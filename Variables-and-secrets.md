# Variables and secrets

Admins define CI variables and secrets in gciwog's UI, and gciwog injects them into every job they apply to. Use them for values that should not live in `.gitlab-ci.yml`, such as registry URLs, deploy targets and tokens.

- A **variable** is stored in plain text. Admins can read its value in the UI.
- A **secret** is encrypted at rest, masked in job logs, and never returned by the API or shown in the UI. Secrets need a [secret key](Configuration#secret-key) in the settings file.

Only users listed in `admins` can see or change variables and secrets.

## Scopes

Each variable or secret belongs to one scope:

| Scope | Applies to | Where to manage it |
|---|---|---|
| Forge | Every repository on that forge | Admin → Forges → Settings → Variables tab |
| Organization | Every repository in that organization | Admin → Organizations → Settings → Variables tab |
| Repository | That repository | Admin → Repositories → Settings → Variables tab |
| Environment | Jobs of that repository whose `environment:` matches | Admin → Repositories → Settings → Environments tab → expand the environment |

Organizations and repositories show up in the admin lists after the first webhook from them. You can also add them by hand.

## Precedence

A job receives every value whose scope contains it. When the same key is set in more than one place, the most specific one wins:

1. Environment value of the repository
2. Repository value
3. Organization value
4. Forge value

Admin values also override `variables:` from `.gitlab-ci.yml`, as GitLab's project and group variables do. Predefined `CI_*` variables cannot be overridden, because keys `CI` and `CI_*` are reserved.

If a key is both a variable and a secret at the same scope, the secret wins.

Variables set when [running a pipeline by hand](Pipelines#running-a-pipeline-by-hand) or through a [trigger token](Pipelines#trigger-tokens) override all of these.

Secrets reach the runner as literal values, as `expand: false` variables do: a `$` in a password is not expanded.

The UI shows these relations:

- **Overrides**: this value replaces one from a parent scope.
- **Overridden in `<environment>`**: an environment replaces this repository value for its jobs.
- **Overrides repository**: this environment value replaces the repository value.
- The eye button next to a scope shows the values inherited from its parents, struck through when something replaces them.

### Example

| Scope | `REGISTRY` | `DEPLOY_TOKEN` |
|---|---|---|
| Forge | `registry.example.com` | |
| Organization `acme` | | secret `org-token` |
| Repository `acme/api` | `registry.internal` | |
| Environment `production` of `acme/api` | | secret `prod-token` |

| Job in `acme/api` | `REGISTRY` | `DEPLOY_TOKEN` |
|---|---|---|
| no `environment:` | `registry.internal` | `org-token` (masked) |
| `environment: production` | `registry.internal` | `prod-token` (masked) |
| `environment: staging` | `registry.internal` | `org-token` (masked) |

A job in another `acme` repository gets `registry.example.com` and `org-token`.

## Environments

An environment is a name and a description defined per repository. A variable or secret scoped to an environment reaches only jobs whose `environment:` name equals it exactly. The comparison is case-sensitive.

```yaml
deploy:
  environment: production        # or environment: { name: production, url: ... }
  script: ./deploy.sh "$DEPLOY_TOKEN"
```

- Define the environment before you scope values to it.
- An environment that still has variables or secrets cannot be deleted. Delete them first.
- Child pipelines (`trigger:project`) get the values of the downstream repository, not of the parent.

## Keys

Keys must look like shell variable names: letters, digits and `_`, not starting with a digit. `CI` and keys starting with `CI_` are rejected.

## ID tokens (OIDC)

Instead of storing a cloud key as a secret, a job can ask for an OpenID Connect ID token and exchange it for short-lived credentials: workload identity federation on GCP, `AssumeRoleWithWebIdentity` on AWS, federated credentials on Azure, JWT auth on Vault. gciwog is the identity provider, as GitLab is:

```yaml
deploy:
  id_tokens:
    AWS_TOKEN:
      aud: sts.amazonaws.com
  script:
    - >
      aws sts assume-role-with-web-identity --role-arn "$ROLE_ARN"
      --role-session-name "gciwog-$CI_JOB_ID" --web-identity-token "$AWS_TOKEN"
```

Each `id_tokens` entry becomes a masked variable holding a signed JWT with the `aud` given (a string or a list). `default:id_tokens` applies to every job, and a job's own `id_tokens` replace it.

**Set up the cloud.** Register gciwog as an OIDC provider with issuer URL = `public_url`. The cloud fetches `<public_url>/.well-known/openid-configuration` and the keys at `<public_url>/oauth/discovery/keys`, so gciwog must be reachable from the internet over HTTPS. Then trust tokens by their claims, for example `sub` = `project_path:acme/app:ref_type:branch:ref:main`.

**Claims.** The same names as GitLab's: `sub`, `aud`, `project_path`, `namespace_path`, `ref`, `ref_type` (`branch` or `tag`), `ref_path`, `ref_protected` (always `"false"`), `sha`, `pipeline_id`, `pipeline_source`, `job_id`, `environment`, `user_login`, `user_id`, `runner_id`, `runner_environment` (`self-hosted`), `ci_config_ref_uri`, `ci_config_sha`. `environment` and `environment_protected` (always `"false"`) are set only when the job has an `environment:`. `user_id` and `user_login` are missing when the pipeline has no forge account behind it, such as one started from the UI or with a trigger token, and `user_login` is never set on Bitbucket. A token is valid for the job's timeout plus five minutes.

**Requirements and limits.**

- `secret_key` is required: the signing key is created on first start and stored encrypted with it. A job that asks for tokens without it fails and says so.
- The signing key is never rotated. If it is lost with the `secret_key`, every cloud must be set up again with the new keys.
- Pipelines from forks get no tokens, even approved: a fork's branch called `main` would otherwise pass for this repository's `main`.
- Branches cannot be protected yet ([#38](https://github.com/cl8dep/gciwog/issues/38)), so trust a branch only if the forge limits who can push to it. A trust condition on `ref_protected` never matches.

## Security

- Branches cannot be protected yet ([#38](https://github.com/cl8dep/gciwog/issues/38)). Anyone who can push to a repository can run a job that reads its secrets, including environment secrets, because a job chooses its own `environment:`.
- All runners can take jobs from any repository. A secret reaches whatever runner takes the job.
- A pull request from a fork gets secrets only when someone with write access approves its pipeline. See [Pull requests from forks](Pipelines#pull-requests-from-forks).
- ID tokens are a better fit than stored secrets for clouds: see [ID tokens](#id-tokens-oidc).
- Masking hides the exact value in logs. A job can still leak a transformed value, such as base64.

Give each secret the least privilege it needs, and keep secrets at the narrowest scope.
