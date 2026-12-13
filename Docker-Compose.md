# Docker Compose

A minimal stack with gciwog and a gitlab-runner on the same host.

```yaml
# compose.yml
services:
  gciwog:
    image: ghcr.io/cl8dep/gciwog:latest
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - gciwog-data:/data
      - ./gciwog.yaml:/data/gciwog.yaml:ro
    environment:
      PUBLIC_URL: https://ci.example.com

      # GitHub — remove if not using GitHub
      GITHUB_APP_ID: "123456"
      GITHUB_APP_KEY: /run/secrets/github-app.pem
      GITHUB_WEBHOOK_SECRET: ""
      GITHUB_CLIENT_ID: ""
      GITHUB_CLIENT_SECRET: ""

      # Forgejo / Gitea — remove if not using Forgejo or Gitea
      FORGEJO_URL: https://forgejo.example.com
      FORGEJO_WEBHOOK_SECRET: ""
      FORGEJO_TOKEN: ""
      FORGEJO_CLIENT_ID: ""      # optional, for OAuth2 login
      FORGEJO_CLIENT_SECRET: ""  # optional, for OAuth2 login

      # Gogs — remove if not using Gogs
      GOGS_URL: https://gogs.example.com
      GOGS_WEBHOOK_SECRET: ""
      GOGS_TOKEN: ""
      GOGS_CLIENT_ID: ""      # optional, for OAuth2 login
      GOGS_CLIENT_SECRET: ""  # optional, for OAuth2 login
    secrets:
      - github-app.pem

  runner:
    image: gitlab/gitlab-runner:latest
    restart: unless-stopped
    volumes:
      - runner-config:/etc/gitlab-runner
      - /var/run/docker.sock:/var/run/docker.sock

volumes:
  gciwog-data:
  runner-config:

secrets:
  github-app.pem:
    file: ./app.private-key.pem  # GitHub App private key; remove if not using GitHub
```

## Register the runner

After starting the stack, register the runner against gciwog:

1. Create a runner token in the gciwog UI: **Admin → Runners → New runner**.
2. Register:

```sh
docker compose exec runner gitlab-runner register \
  --non-interactive \
  --url http://gciwog:8080 \
  --token <runner-token> \
  --executor docker \
  --docker-image alpine:latest
```

The runner talks to gciwog over the internal Docker network; `http://gciwog:8080` resolves inside the stack.

## Notes

- Keep secrets (webhook secrets, tokens, the GitHub App key) out of the compose file. Use environment files (`.env`) or Docker secrets.
- The gciwog image runs as user `65532`. Files mounted into `/data` must be readable by that user.
- For the GitHub App private key, the `secrets` block mounts the file at `/run/secrets/github-app.pem`; point `GITHUB_APP_KEY` there.
