# Variables and secrets

Admins define CI variables and secrets in gciwog's UI, and gciwog injects them into every job they apply to. Use them for values that should not live in `.gitlab-ci.yml`, such as registry URLs, deploy targets and tokens.

- A **variable** is stored in plain text. Admins can read its value in the UI.
- A **secret** is encrypted at rest, masked in job logs, and never returned by the API or shown in the UI. Secrets need a [secret key](#secret-key).

Only users listed in `admins` can see or change variables and secrets.

## Scopes

Each variable or secret belongs to one scope:

| Scope | Applies to | Where to manage it |
|---|---|---|
| Forge | Every repository on that forge | Admin → Forges → Variables |
| Organization | Every repository in that organization | Admin → Organizations → Variables |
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

## Secret key

Secrets are encrypted with AES-256-GCM using a 32-byte key, written as 64 hex characters. Generate one with:

```sh
openssl rand -hex 32
```

Set it in one of two ways, not both:

| YAML field | Environment variable | Value |
|---|---|---|
| `secret_key` | `SECRET_KEY` | The hex key |
| `secret_key_file` | `SECRET_KEY_FILE` | Path to a file that holds only the hex key. `chmod 600` it; gciwog warns when other users can read it. |

With neither, secrets are disabled: creating one fails and plain variables keep working.

gciwog refuses to start when:

- both are set;
- the key is not 64 hex characters;
- the key file is missing, unreadable or empty;
- stored secrets exist and there is no key;
- the key cannot decrypt a stored secret, for example after a key change.

Back up the key together with the database. Without it, stored secrets cannot be recovered. There is no key rotation yet: to change the key, delete the secrets, change the key, and create them again.

## Security

- Branches cannot be protected yet ([#38](https://github.com/cl8dep/gciwog/issues/38)). Anyone who can push to a repository can run a job that reads its secrets, including environment secrets, because a job chooses its own `environment:`.
- All runners can take jobs from any repository. A secret reaches whatever runner takes the job.
- Pull requests from forks do not start pipelines, so they never receive secrets.
- Masking hides the exact value in logs. A job can still leak a transformed value, such as base64.

Give each secret the least privilege it needs, and keep secrets at the narrowest scope.
