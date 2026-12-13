# Gogs

Gogs shares the same `/api/v1/` REST API as Forgejo and Gitea. The setup is identical except for the webhook signature header (`X-Gogs-*`), which gciwog handles automatically.

## 1. Create a bot account

Create a regular user that gciwog will act as (e.g. `gciwog-bot`). It needs at least **Write** access to every repository it should build.

## 2. Generate a personal access token

Sign in as the bot account. Go to **User Settings → Applications → Access Token** and create a token. Gogs does not have per-scope tokens; the token has full access to the account.

Note the token; it is shown only once.

## 3. Create a webhook

In each repository: **Settings → Webhooks → Add Webhook → Gogs**.

| Field | Value |
|---|---|
| Payload URL | `<public URL>/hooks/gogs` |
| Content type | `application/json` |
| Secret | a random string, e.g. `openssl rand -hex 32` |
| Trigger | Push events, Pull request events |

## 4. Set up OAuth2 (optional)

To enable sign in with Gogs:

In Gogs: **Site Administration → OAuth2 Applications → Create Application** (admin panel required).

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
  -e GOGS_URL=https://gogs.example.com \
  -e GOGS_WEBHOOK_SECRET=... \
  -e GOGS_TOKEN=... \
  -e GOGS_CLIENT_ID=...     `# optional` \
  -e GOGS_CLIENT_SECRET=... `# optional` \
  ghcr.io/cl8dep/gciwog:latest
```

See [[Docker Compose]] for a complete example with a runner included.
