# Forgejo (and Gitea)

Forgejo and Gitea share the same REST API and webhook format. The same gciwog forge implementation covers both.

## 1. Create a bot account

Create a regular user that gciwog will act as (e.g. `gciwog-bot`). It needs at least **Write** access to every repository it should build.

## 2. Generate a personal access token

Sign in as the bot account. Go to **Settings → Applications → Access Token** and create a token with these permissions:

| Permission | Access |
|---|---|
| `issue` | Read |
| `repository` | Read and write |
| `user` | Read |

Note the token; it is shown only once.

## 3. Create a webhook

In each repository: **Settings → Webhooks → Add Webhook → Gitea** (Forgejo shows the same form).

| Field | Value |
|---|---|
| Target URL | `<public URL>/hooks/forgejo` (Forgejo) or `<public URL>/hooks/gitea` |
| HTTP method | POST |
| Content type | `application/json` |
| Secret | a random string, e.g. `openssl rand -hex 32` |
| Trigger | Push events, Pull request events |

> **Gitea note:** Gitea v28+ blocks webhook deliveries to private IPs. If gciwg runs on the same machine or a private network, start Gitea with `GITEA__security__ALLOWED_HOST_LIST=<gciwg-ip>`, or set `GITEA__webhook__EGRESS_MODE=lax` for development only.

## 4. Set up OAuth2 (optional)

To enable sign in with Forgejo or Gitea:

In Forgejo/Gitea: **Settings → Applications → OAuth2 Applications → Create OAuth2 Application**.

| Field | Value |
|---|---|
| Application name | gciwog |
| Redirect URI | `<public URL>/auth/callback` |

Note the **Client ID** and **Client Secret**.

## 5. Start gciwog

```sh
docker run -d --name gciwog -p 8080:8080 \
  -v gciwog:/data \
  -e PUBLIC_URL=https://ci.example.com \
  -e FORGEJO_URL=https://forgejo.example.com \
  -e FORGEJO_WEBHOOK_SECRET=... \
  -e FORGEJO_TOKEN=... \
  -e FORGEJO_CLIENT_ID=...     `# optional` \
  -e FORGEJO_CLIENT_SECRET=... `# optional` \
  ghcr.io/cl8dep/gciwog:latest
```

For Gitea, use the same variable names — the implementation is identical.

See [[Docker Compose]] for a complete example with a runner included.
