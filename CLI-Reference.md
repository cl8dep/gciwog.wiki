# CLI Reference

```
gciwog [flags]
gciwog [--config file] runner create --name NAME [--tags a,b] [--run-untagged]
gciwog [--config file] runner list
gciwog [--config file] runner delete ID
```

Flags take one or two dashes: `-config` and `--config` are the same.

## Flags

| Flag | Default | Description |
|---|---|---|
| `--version` | | Print the version and exit. |
| `--config` | `gciwog.yaml` | Settings file. When the default file is missing, gciwog starts with the built-in defaults and environment variables. When you pass `--config` and the file is missing, it exits with an error. |
| `--addr` | `:8080` | Listen address. Also used for the default public URL, `http://localhost<addr>`, when neither `public_url` nor `PUBLIC_URL` is set. |

Every settings field falls back to its environment variable when empty, so the file and env vars can be mixed. See [[Configuration]].

### Local mode

Builds one commit without a forge. The server still starts, so you follow the pipeline in the UI and run it on a registered runner.

| Flag | Default | Description |
|---|---|---|
| `--repo` | | Git URL to build. Setting it turns local mode on. |
| `--ref` | `main` | Branch. Also used as the default branch. |
| `--sha` | | Commit. |
| `--ci` | `.gitlab-ci.yml` | Pipeline file, read from disk. Local `include` and `rules:exists` see the files in its directory. |

## runner

Creates, lists and deletes runners from the command line, for automation or for instances where the UI cannot change anything. Global flags go before `runner`: `gciwog --config /etc/gciwog.yaml runner list`.

- It writes straight to the database the settings point to, so it works on a [read-only](Configuration#read-only-mode) instance.
- It needs no `secret_key`.
- Run it with the server's settings: from the server's directory, or with the server's `--config` and environment. It uses the same `database`, and the same `public_url` (or `PUBLIC_URL`) for the URL in the register command. Without one, that URL falls back to `http://localhost<addr>`, like the server.
- With SQLite, it refuses to run when the database file does not exist, instead of creating an empty one the server never reads. PostgreSQL is not checked.
- A running server accepts a new runner at once. A runner deleted with the CLI keeps working for up to a minute, because the server rereads runners from the database every minute. Deleting from the UI takes effect immediately.

### runner create

| Flag | Description |
|---|---|
| `--name` | Runner name. Required. |
| `--tags` | Comma-separated tags. Duplicates and blanks are dropped. |
| `--run-untagged` | Also run jobs without tags. Required when `--tags` is empty, or the runner never gets a job. |

It prints a `gitlab-runner register` command with the runner's token. Run it on the runner machine. The token is shown only once. See [[Runners]] for executors and Docker.

### runner list

Prints ID, name, tags and last contact for every runner. `(untagged)` in the tags means the runner also runs untagged jobs; `never` means it has not contacted gciwog yet. The server saves last contact about every 30 seconds, so it can lag that much behind a runner that is polling.

### runner delete

Deletes the runner with that ID, or fails with `no runner ID`. Jobs it is already running can finish. Then unregister it on the runner side with `gitlab-runner unregister`.

## Example

```console
$ gciwog runner create --name build-1 --tags docker,linux
Runner 3 created. Register it on the runner machine; the token is not shown again:

gitlab-runner register --non-interactive --url https://ci.example.com --token glrt-... --executor docker --docker-image alpine:latest --name build-1

$ gciwog runner list
ID    NAME                     TAGS                     LAST CONTACT
3     build-1                  docker,linux             never

$ gciwog runner delete 3
Runner 3 deleted; a running server stops accepting it within a minute.
```
