# Installation

gciwog ships as a single static binary and as a Docker image. Both contain everything, the UI included.

## 1. Get gciwog

### Docker image

```sh
docker pull ghcr.io/cl8dep/gciwog:latest
```

The image is built `FROM scratch`: it holds the static binary and CA certificates, nothing else. It runs as user `65532` and keeps its data in the `/data` volume, which is also its working directory, so a settings file at `/data/gciwog.yaml` is read on start.

### Binary

Download the archive for your system from the [releases page](https://github.com/cl8dep/gciwog/releases) (Linux and macOS, amd64 and arm64), check it against `checksums.txt` and unpack it:

```sh
tar -xzf gciwog_v*_linux_amd64.tar.gz
./gciwog -version
```

### From source

With Go 1.27 or newer:

```sh
git clone https://github.com/cl8dep/gciwog.git && cd gciwog
CGO_ENABLED=0 go build -o bin/gciwog ./cmd/gciwog
```

## 2. Give it a public URL

GitHub must reach gciwog's webhook, and people must reach its UI. In production, put gciwog behind your reverse proxy with HTTPS. For a test, a Cloudflare quick tunnel is enough:

```sh
cloudflared tunnel --url http://localhost:8080
```

A quick tunnel's URL changes on every run; update the App's webhook and callback URLs when it does.

## 3. Create the GitHub App

On GitHub: **Settings → Developer settings → GitHub Apps → New GitHub App** (or the same under an organization).

| Field | Value |
|---|---|
| Webhook URL | `<public URL>/hooks/github` |
| Webhook secret | a random string, e.g. `openssl rand -hex 32` |
| Callback URL | `<public URL>/auth/callback` |
| Expire user authorization tokens | on |
| Repository permissions | Contents: Read and write, Commit statuses: Read and write, Metadata: Read-only, Pull requests: Read-only |
| Subscribe to events | Push, Pull request |

Contents needs write access only for the `release` keyword, which creates tags and releases; Read-only is enough otherwise.

After creating it, note the **App ID** and the **Client ID**, then generate a **private key** (a `.pem` file) and a **client secret**. Keep the key out of any repository.

Install the App on the repositories gciwog should build: **Install App** on the App's page.

## 4. Start gciwog

Put your GitHub login under `admins` in the settings file, so you can manage runners once signed in:

```yaml
# gciwog.yaml
admins: [your-github-login]
```

With Docker:

```sh
docker volume create gciwog
docker run -d --name gciwog -p 8080:8080 \
  -v gciwog:/data \
  -v /path/to/gciwog.yaml:/data/gciwog.yaml:ro \
  -v /path/to/app.private-key.pem:/run/secrets/github-app.pem:ro \
  -e PUBLIC_URL=https://ci.example.com \
  -e GITHUB_APP_ID=123456 \
  -e GITHUB_APP_KEY=/run/secrets/github-app.pem \
  -e GITHUB_WEBHOOK_SECRET=... \
  -e GITHUB_CLIENT_ID=... \
  -e GITHUB_CLIENT_SECRET=... \
  ghcr.io/cl8dep/gciwog:latest
```

The files you mount must be readable by user `65532`.

With the binary, set the same environment variables and run `./gciwog` from the directory that holds `gciwog.yaml`, or pass `-config /path/to/gciwog.yaml`.

Open the public URL and sign in with GitHub. The log shows the webhook and callback URLs gciwog expects.

## 5. Add a runner and push

Create a runner in **Admin → Runners** and start `gitlab-runner` with its token, as described in [[Runners]]. Then add a `.gitlab-ci.yml` to an installed repository and push. Each job shows on the commit as a `gciwog/<job>` status whose Details link opens the job in the UI.

## Trying it without GitHub

Without the GitHub variables, gciwog runs in local mode: no sign in, and the UI answers only requests from the same machine, as admin. It can build one commit of any public repository:

```sh
./gciwog -ci examples/.gitlab-ci.yml \
  -repo https://github.com/octocat/Hello-World.git -ref master \
  -sha 7fd1a60b01f91b314f59955a4e4d4e80d8edf11d
```

Local mode needs the binary: from a container, requests arrive from the Docker network rather than from the machine itself, so the UI refuses them.
