# Configuration

gciwog reads a YAML settings file and environment variables. Secrets go in environment variables only.

## Command line

| Flag | Default | Meaning |
|---|---|---|
| `-config` | `gciwog.yaml` | Settings file. Optional, unless the flag is given. |
| `-addr` | `:8080` | Listen address. |
| `-version` | | Print the version and exit. |
| `-repo`, `-ref`, `-sha`, `-ci` | | Local mode: build one commit of `-repo` with the pipeline file `-ci`. |

## Settings file

```yaml
# Pipelines, jobs, logs, runners and sessions. A SQLite file path, created on first
# start, or a PostgreSQL URL such as postgres://user:pass@host:5432/gciwog?sslmode=disable.
database: data/gciwog.db

# Uploaded job artifacts. Each one is deleted after its expire_in (30 days by default).
artifacts_dir: data/artifacts

retention:
  # Days to keep job logs after a job finishes. Pipelines and jobs stay. 0 keeps logs forever.
  logs_days: 30

# GitHub logins that see every pipeline and manage runners. Needs sign in.
admins: []
```

Unknown keys are an error, so a typo never falls back to a default silently. Relative paths are relative to the working directory (`/data` in the Docker image).

## Environment variables

| Variable | Meaning |
|---|---|
| `PUBLIC_URL` | The URL people and GitHub use to reach gciwog, such as `https://ci.example.com`. Used for webhooks, the sign in callback, links in commit statuses and the URL given to runners. Defaults to `http://localhost<addr>`. |
| `GITHUB_APP_ID` | The GitHub App's ID. Setting it enables GitHub. |
| `GITHUB_APP_KEY` | Path to the App's private key (`.pem`). |
| `GITHUB_WEBHOOK_SECRET` | The App's webhook secret. |
| `GITHUB_CLIENT_ID` | The App's client ID. With the secret below, enables sign in. |
| `GITHUB_CLIENT_SECRET` | The App's client secret. |

## Access

With sign in enabled, people sign in with GitHub and gciwog reads which repositories they can reach through the App:

| Access on GitHub | In gciwog |
|---|---|
| Read (pull) | See pipelines, jobs, logs and artifacts. |
| Write (push) | Also run manual jobs, retry and cancel. |
| Listed in `admins` | Everything, in every repository, and manage runners. |

Someone without access to any repository where the App is installed cannot sign in, unless they are an admin. Repositories they cannot read answer "not found".

Sessions last 8 hours. Repository access is read at sign in, so a change on GitHub applies at the next sign in.

Without `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`, gciwog runs in local mode: no sign in, and the UI only answers requests from the same machine.

## Database

SQLite needs nothing else and suits a single server. PostgreSQL suits larger installs and backups you already run. The schema is created and updated on start.

## Back up

Back up the database and `artifacts_dir`. With SQLite, copy the file while gciwog is stopped, or use `sqlite3 data/gciwog.db ".backup backup.db"`.
