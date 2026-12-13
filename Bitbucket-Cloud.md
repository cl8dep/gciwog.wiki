# Bitbucket Cloud

gciwog connects to Bitbucket Cloud using a repository access token for the bot and HMAC-SHA256 to verify incoming webhooks.

## 1. Create a repository access token

In each repository: **Repository settings → Security → Access tokens → Create access token**.

| Field | Value |
|---|---|
| Name | `gciwog-bot` (or any name) |
| Expiry | Up to 365 days |

Required scopes:

| Scope | Access |
|---|---|
| Repositories | Read and Write |
| Pull requests | Read |

Note the token; it is shown only once. The token is used as a **Bearer token** for all API calls and as `x-token-auth:<token>` for Git clone URLs.

> If you manage multiple repositories you can instead use a workspace access token (Bitbucket Cloud Premium) with the same scopes, and set `BITBUCKET_USERNAME` to skip per-repo tokens.

## 2. Create a webhook

In each repository: **Repository settings → Workflow → Webhooks → Add webhook**.

| Field | Value |
|---|---|
| Title | `gciwog` |
| URL | `<public URL>/hooks/bitbucket` |
| Secret | a random string, e.g. `openssl rand -hex 32` |
| Status | Active |
| Triggers | Push, Pull request: Created, Pull request: Updated |

## 3. Set up OAuth2 (optional)

To enable sign in with Bitbucket:

Go to **Workspace settings → Apps and features → OAuth consumers → Add consumer**.

| Field | Value |
|---|---|
| Name | gciwog |
| Callback URL | `<public URL>/auth/callback` |
| Permissions | Account: Email + Read; Repositories: Read + Write; Pull requests: Read |

Note the **Key** (client ID) and **Secret**.

## 4. Start gciwog

```sh
docker run -d --name gciwog -p 8080:8080 \
  -v gciwog:/data \
  -e PUBLIC_URL=https://ci.example.com \
  -e BITBUCKET_TOKEN=...           \
  -e BITBUCKET_WEBHOOK_SECRET=...  \
  -e BITBUCKET_CLIENT_ID=...     `# optional` \
  -e BITBUCKET_CLIENT_SECRET=... `# optional` \
  ghcr.io/cl8dep/gciwog:latest
```

See [[Docker Compose]] for a complete example with a runner included.
