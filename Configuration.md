# Configuration

gciwog reads a YAML settings file. Every field falls back to its environment variable when empty, so YAML and env vars can be mixed freely — put stable values in the file and secrets in the environment, or use the file alone for full config-as-code.

Unknown keys are an error, so a typo never falls back to a default silently.

A commented example covering all fields is at [`gciwog-example.yaml`](https://github.com/cl8dep/gciwog/blob/main/gciwog-example.yaml) in the repository.

## Settings file

The default path is `gciwog.yaml` in the working directory (`/data` in the Docker image); override with `-config /path/to/file`.

```yaml
public_url: https://ci.example.com   # env: PUBLIC_URL

database: data/gciwog.db             # SQLite path, or postgres://...
artifacts_dir: data/artifacts

secret_key: ""        # env: SECRET_KEY, 64 hex chars; encrypts CI secrets
secret_key_file: ""   # env: SECRET_KEY_FILE, file holding the key instead

logging:
  level: info   # debug | info | warn | error

retention:
  runner_log_days: 30   # 0 keeps runner job logs forever
  delivery_days: 30     # 0 keeps webhook delivery records forever
  server_log_days: 30   # 0 keeps server log entries forever

admins:
  - github:your-login   # forge:login

read_only: false   # env: READ_ONLY

# github:
#   app_id: ""
#   app_key: /run/secrets/github-app.pem
#   webhook_secret: ""
#   client_id: ""      # optional — enables sign in
#   client_secret: ""  # optional

# forgejo:
#   url: https://forgejo.example.com
#   token: ""
#   webhook_secret: ""
#   client_id: ""      # optional
#   client_secret: ""  # optional

# gogs:
#   url: https://gogs.example.com
#   token: ""
#   webhook_secret: ""
#   client_id: ""      # optional
#   client_secret: ""  # optional

# bitbucket:
#   token: ""
#   webhook_secret: ""
#   username: ""       # optional
#   client_id: ""      # optional
#   client_secret: ""  # optional
```

## Command line flags

| Flag | Default | Description |
|---|---|---|
| `-config` | `gciwog.yaml` | Settings file path |
| `-addr` | `:8080` | Listen address |
| `-version` | | Print the version and exit |
| `-repo`, `-ref`, `-sha`, `-ci` | | Local mode: build one commit |

## Environment variables

Each variable is the fallback for the corresponding YAML field. `PUBLIC_URL` and the forge-activation variables are the ones most commonly set via the environment in production (e.g. in Docker or systemd); everything else can live in the YAML file.

### Common

| Variable | YAML field | Description |
|---|---|---|
| `PUBLIC_URL` | `public_url` | URL people and forges use to reach gciwog — webhook callbacks, commit status links, the URL given to runners. Defaults to `http://localhost<addr>`. |
| `SECRET_KEY` | `secret_key` | 32-byte key, hex-encoded, that encrypts CI secrets. Generate with `openssl rand -hex 32`. |
| `SECRET_KEY_FILE` | `secret_key_file` | Path to a file holding the key, instead of `SECRET_KEY`. Set one or the other. |
| `READ_ONLY` | `read_only` | `true` makes the instance [read-only](#read-only-mode). |

Without a key, secrets are disabled. gciwog refuses to start when the key is invalid or cannot decrypt stored secrets. See [Secret key](#secret-key).

### GitHub

| Variable | Description |
|---|---|
| `GITHUB_APP_ID` | App ID. Setting this enables GitHub. |
| `GITHUB_APP_KEY` | Path to the App's private key (`.pem`). |
| `GITHUB_WEBHOOK_SECRET` | Webhook secret set when creating the App. |
| `GITHUB_CLIENT_ID` | App client ID. With the secret, enables sign in with GitHub. |
| `GITHUB_CLIENT_SECRET` | App client secret. |

### Forgejo / Gitea

| Variable | Description |
|---|---|
| `FORGEJO_URL` | Instance base URL, e.g. `https://forgejo.example.com`. Setting this enables Forgejo/Gitea. |
| `FORGEJO_WEBHOOK_SECRET` | Webhook secret configured in the repository. |
| `FORGEJO_TOKEN` | Personal access token of the bot account. |
| `FORGEJO_CLIENT_ID` | OAuth2 client ID. With the secret, enables sign in. |
| `FORGEJO_CLIENT_SECRET` | OAuth2 client secret. |

### Gogs

| Variable | Description |
|---|---|
| `GOGS_URL` | Instance base URL, e.g. `https://gogs.example.com`. Setting this enables Gogs. |
| `GOGS_WEBHOOK_SECRET` | Webhook secret configured in the repository. |
| `GOGS_TOKEN` | Personal access token of the bot account. |
| `GOGS_CLIENT_ID` | OAuth2 client ID. With the secret, enables sign in. |
| `GOGS_CLIENT_SECRET` | OAuth2 client secret. |

### Bitbucket Cloud

| Variable | Description |
|---|---|
| `BITBUCKET_TOKEN` | Repository or workspace access token. Setting this enables Bitbucket Cloud. |
| `BITBUCKET_WEBHOOK_SECRET` | Webhook secret configured in the repository. |
| `BITBUCKET_USERNAME` | Optional. Atlassian username for workspace token auth (Basic instead of Bearer). |
| `BITBUCKET_CLIENT_ID` | OAuth2 consumer key. With the secret, enables sign in. |
| `BITBUCKET_CLIENT_SECRET` | OAuth2 consumer secret. |

Each forge handles only the webhooks sent to its own path (`/hooks/github`, `/hooks/forgejo`, `/hooks/gogs`, `/hooks/bitbucket`). Gitea uses `/hooks/forgejo`.

## Secret key

[[Variables and secrets]] marked as secrets are encrypted with AES-256-GCM using a 32-byte key, written as 64 hex characters. Generate one with:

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

The key also encrypts the key that signs jobs' [ID tokens](Variables-and-secrets#id-tokens-oidc). Back up the key together with the database. Without it, stored secrets and the token signing key cannot be recovered. There is no key rotation yet: to change the key, delete the secrets, change the key, and create them again.

## Access control

With OAuth2 configured, people sign in with any connected forge. gciwog reads their repository permissions at sign in:

| Forge access | gciwog access |
|---|---|
| Read (pull) | View pipelines, jobs, logs and artifacts |
| Write (push) | Also run manual jobs, retry and cancel |
| Listed in `admins` | Everything in every repository, plus runner management |

`admins` entries are `forge:login`, for example `github:octocat` or `forgejo:alice`, so a login on one forge never matches the same name on another. A bare login (`octocat`) counts only when exactly one forge with sign in is configured. With two or more, a bare entry matches nobody. At start gciwog logs a warning for each entry that matches nobody: a bare login with several forges, or a `forge:` whose forge has no sign in configured.

Manual runs, plays and retries use the signed-in user who clicked for access decisions, such as `needs:project`. See [[Known limits]].

Sessions last 8 hours. A permission change on the forge applies at the next sign in. Without OAuth2 credentials, gciwog runs open: every request is treated as an admin, so keep it off untrusted networks.

### Read-only mode

With `read_only: true`, gciwog serves a public CI for open source repositories: anyone sees pipelines, jobs, logs and artifacts of every repository without signing in, and nothing can be changed.

- The API rejects every request that is not a `GET`, and admin pages (runners, deliveries, server logs, forges, variables and secrets) are closed to everyone. Sign in is ignored, admins included.
- Webhooks and runners keep working, so pipelines still run. The trigger token endpoint answers 403.
- To change settings, restart without `read_only`.
- Logs and artifacts become public: secrets are masked in logs, but a job that prints them some other way exposes them.

## Database

SQLite needs no extra setup and suits a single server. PostgreSQL suits larger installs or when you need live backups. The schema is created and migrated on start.

To back up: copy the SQLite file while gciwog is stopped, or run `sqlite3 data/gciwog.db ".backup backup.db"`. Also back up `artifacts_dir`, and the secret key: without it, stored secrets cannot be recovered.
