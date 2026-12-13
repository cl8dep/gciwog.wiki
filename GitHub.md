# GitHub

gciwog integrates with GitHub through a GitHub App. The App receives webhooks, reads repository contents, reports commit statuses, and optionally handles sign in via OAuth2.

## 1. Create a GitHub App

On GitHub: **Settings → Developer settings → GitHub Apps → New GitHub App** (or the same under an organization).

| Field | Value |
|---|---|
| Webhook URL | `<public URL>/hooks/github` |
| Webhook secret | a random string, e.g. `openssl rand -hex 32` |
| Callback URL | `<public URL>/auth/callback` |
| Expire user authorization tokens | on |
| Repository permissions | Contents: Read and write, Commit statuses: Read and write, Metadata: Read-only, Pull requests: Read-only |
| Subscribe to events | Push, Pull request |

> Contents needs Write only if you use the `release` keyword, which creates tags and releases. Read-only is enough otherwise.

After creating the App, note the **App ID** and **Client ID**, generate a **private key** (`.pem` file) and a **Client Secret**. Keep the private key out of any repository.

## 2. Install the App

On the App's page: **Install App** → select the repositories gciwog should build.

## 3. Start gciwog

```sh
docker run -d --name gciwog -p 8080:8080 \
  -v gciwog:/data \
  -v /path/to/gciwog.yaml:/data/gciwog.yaml:ro \
  -v /path/to/app.private-key.pem:/run/secrets/github-app.pem:ro \
  -e PUBLIC_URL=https://ci.example.com \
  -e GITHUB_APP_ID=123456 \
  -e GITHUB_APP_KEY=/run/secrets/github-app.pem \
  -e GITHUB_WEBHOOK_SECRET=... \
  -e GITHUB_CLIENT_ID=...     `# optional, for OAuth2 login` \
  -e GITHUB_CLIENT_SECRET=... `# optional, for OAuth2 login` \
  ghcr.io/cl8dep/gciwog:latest
```

The files mounted into `/data` must be readable by user `65532`.

See [[Docker Compose]] for a complete example with a runner included.
