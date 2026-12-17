# Installation

gciwog ships as a single static binary and as a Docker image. Both include the web UI.

## 1. Get gciwog

**Using Docker** — pull the image:

With Docker Compose (recommended — includes a runner):

```sh
curl -O https://raw.githubusercontent.com/cl8dep/gciwog/main/compose-example.yml
curl -O https://raw.githubusercontent.com/cl8dep/gciwog/main/gciwog-example.yaml
cp compose-example.yml compose.yml
cp gciwog-example.yaml gciwog.yaml
docker compose up -d
```

With Docker (standalone):

```sh
docker volume create gciwog-data
docker run --restart unless-stopped -p 8080:8080 -v gciwog-data:/data -v ./gciwog.yaml:/data/gciwog.yaml:ro -v ./app.private-key.pem:/run/secrets/github-app.pem:ro ghcr.io/cl8dep/gciwog:latest
```

Important: the .pem file should be available only if you use GitHub. If you don't, remove the `-v ./app.private-key.pem:/run/secrets/github-app.pem:ro` part. This is discussed in the Connect a forge section.

**Binary** — download from the [releases page](https://github.com/cl8dep/gciwog/releases) (Linux and macOS, amd64 and arm64):

```sh
tar -xzf gciwog_v*_linux_amd64.tar.gz
./gciwog -version
```

**From source** — requires Go 1.27+, Node 24 and pnpm:

```sh
git clone https://github.com/cl8dep/gciwog.git && cd gciwog
(cd web && pnpm install && pnpm build)
CGO_ENABLED=0 go build -o bin/gciwog ./cmd/gciwog
```

## 2. Give it a public URL

Your forge must reach gciwog's webhook endpoint, and people must reach its UI. In production, put gciwog behind a reverse proxy with HTTPS. For a quick test you can use Cloudflare Tunnel:

```sh
cloudflared tunnel --url http://localhost:8080
```

A quick-tunnel URL changes on every run; update the forge webhook URL when it does.

## 3. Connect a forge

Each forge needs a webhook to deliver push and pull request events, and a token for gciwog to call the forge API. OAuth2 credentials are optional and enable sign in. All fields can be set in `gciwog.yaml` or as environment variables. See [[Configuration]].

You can connect more than one forge at the same time.

### GitHub

**Create a GitHub App** — Settings → Developer settings → GitHub Apps → New GitHub App:

| Field | Value |
|---|---|
| Webhook URL | `<public URL>/hooks/github` |
| Webhook secret | random string, e.g. `openssl rand -hex 32` |
| Callback URL | `<public URL>/auth/callback` |
| Expire user authorization tokens | on |
| Repository permissions | Contents: Read and write · Commit statuses: Read and write · Metadata: Read-only · Pull requests: Read-only |
| Subscribe to events | Push · Pull request |

> Contents needs Write only if you use the `release` keyword. Read-only is enough otherwise.

After creating the App, note the **App ID** and **Client ID**, generate a **private key** (`.pem`) and a **Client Secret**. Keep the private key out of any repository. Then go to **Install App** and select the repositories gciwog should build.

In `gciwog.yaml`:

```yaml
github:
  app_id: "123456"
  app_key: /run/secrets/github-app.pem
  webhook_secret: ...
  client_id: ...      # optional — enables sign in
  client_secret: ...  # optional
```

### Forgejo / Gitea

**Create a bot account** (e.g. `gciwog-bot`) with at least Write access to every repository it should build.

**Generate a personal access token** — Settings → Applications → Access Token:

| Permission | Access |
|---|---|
| `issue` | Read |
| `repository` | Read and write |
| `user` | Read |

**Create a webhook** in each repository — Settings → Webhooks → Add Webhook → **Forgejo** (on Forgejo) or **Gitea** (on Gitea):

| Field | Value |
|---|---|
| Target URL | `<public URL>/hooks/forgejo` (Forgejo) or `<public URL>/hooks/gitea` (Gitea) |
| Content type | `application/json` |
| Secret | random string |
| Trigger | Custom events... |

Under **Repository events** check **Push**. Under **Pull request events** check **Modification** and **Synchronized**. Alternatively, select **All events** — gciwog ignores events it does not handle.

![Forgejo/Gitea custom events](forgejo-webhook-custom-events.png)

> Gitea v28+ blocks deliveries to private IPs. If gciwog is on the same host, start Gitea with `GITEA__security__ALLOWED_HOST_LIST=<gciwog-ip>`, or `GITEA__webhook__EGRESS_MODE=lax` for development only.

**OAuth2** (optional) — Settings → Applications → OAuth2 Applications → Create, with Redirect URI `<public URL>/auth/callback`.

In `gciwog.yaml`:

```yaml
forgejo:
  url: https://forgejo.example.com
  token: ...
  webhook_secret: ...
  client_id: ...      # optional
  client_secret: ...  # optional
```

For Gitea, use the same fields — the implementation is identical.

### Gogs

Setup is identical to Forgejo except Gogs does not have per-scope tokens (the token has full account access), and the webhook path is `/hooks/gogs`.

**Create a bot account**, generate a token (User Settings → Applications → Access Token), and add a webhook in each repository — Settings → Webhooks → Add Webhook → **Gogs**:

| Field | Value |
|---|---|
| Payload URL | `<public URL>/hooks/gogs` |
| Content Type | `application/json` |
| Secret | random string |
| Trigger | Let me choose what I need |

Check **Push** and **Pull Request**. Alternatively, select **I need everything**.

![Gogs custom events](gogs-webhook-custom-events.png)

**OAuth2** (optional) — requires admin: Site Administration → OAuth2 Applications, with Redirect URI `<public URL>/auth/callback`.

In `gciwog.yaml`:

```yaml
gogs:
  url: https://gogs.example.com
  token: ...
  webhook_secret: ...
  client_id: ...      # optional
  client_secret: ...  # optional
```

### Bitbucket Cloud

**Create a repository access token** — Repository settings → Security → Access tokens:

| Scope | Access |
|---|---|
| Repositories | Read and Write |
| Pull requests | Read |

> For multiple repositories, a workspace access token (Bitbucket Cloud Premium) with the same scopes covers all of them. Set `bitbucket.username` to your Atlassian username when using a workspace token.

**Create a webhook** — Repository settings → Workflow → Webhooks → Add webhook:

| Field | Value |
|---|---|
| URL | `<public URL>/hooks/bitbucket` |
| Secret | random string |
| Triggers | Push · Pull request: Created · Pull request: Updated |

**OAuth2** (optional) — Workspace settings → Apps and features → OAuth consumers → Add consumer, with Callback URL `<public URL>/auth/callback` and permissions: Account (Email + Read), Repositories (Read + Write), Pull requests (Read).

In `gciwog.yaml`:

```yaml
bitbucket:
  token: ...
  webhook_secret: ...
  client_id: ...      # optional
  client_secret: ...  # optional
```

## 4. Start gciwog

**Docker Compose** (recommended):

```sh
curl -O https://raw.githubusercontent.com/cl8dep/gciwog/main/compose-example.yml
curl -O https://raw.githubusercontent.com/cl8dep/gciwog/main/gciwog-example.yaml
cp compose-example.yml compose.yml
cp gciwog-example.yaml gciwog.yaml
# Edit gciwog.yaml with your forge credentials
docker compose up -d
```

> Files in `/data` inside the container must be readable by user `65532`. If using GitHub, also mount the private key and point `github.app_key` to its path inside the container.

**Binary:**

```sh
./gciwog                        # reads gciwog.yaml in the current directory
./gciwog -config /path/to/file  # explicit config path
```

## 5. Add a runner and push

Create a runner token in **Admin → Runners → New runner**. Then register `gitlab-runner`:

```sh
gitlab-runner register \
  --non-interactive \
  --url http://<gciwog-host>:8080 \
  --token <runner-token> \
  --executor docker \
  --docker-image alpine:latest
```

**See [[Runners]] for all executor options and advanced configuration.**

Then push a `.gitlab-ci.yml` to any installed repository. Each job appears in the UI and as a `gciwog/<job>` commit status on the forge.

## Local mode

Without forge config, gciwog runs with no sign in and only accepts requests from the same machine. It can build one commit of any public repository:

```sh
./gciwog -ci examples/.gitlab-ci.yml \
  -repo https://github.com/octocat/Hello-World.git \
  -ref master -sha 7fd1a60b01f91b314f59955a4e4d4e80d8edf11d
```

Local mode does not work from the Docker image: container requests arrive from the Docker network, not from the machine itself.
