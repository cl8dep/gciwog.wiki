# Runners

gciwog runs jobs on the official, unmodified `gitlab-runner`. It speaks the same job API as GitLab, so every executor works: Docker, shell, Kubernetes, and the rest.

## Register a runner

In the UI, open **Admin → Runners → New runner**. Give it a description and, optionally, tags. Execute the command shown in the UI to register the runner with gciwog's URL and that token. 

If you want to run jobs in Docker, you must mount the Docker socket into the runner container:

```sh
docker volume create gciwog-runner
docker run --rm -v gciwog-runner:/etc/gitlab-runner gitlab/gitlab-runner:v19.6.2 \
  register --non-interactive --url https://ci.example.com --token glrt-... \
  --executor docker --docker-image alpine:latest --name my-runner
docker run -d --name gciwog-runner --restart unless-stopped \
  -v gciwog-runner:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gitlab/gitlab-runner:v19.6.2
```

When gciwog runs on the same machine, use `--url http://host.docker.internal:8080` (Docker Desktop) or the host's address on the Docker network.

## From the command line

`gciwog runner create`, `list` and `delete` manage runners without the UI. They write straight to the database, so they work on read-only instances and in automation. See [[CLI Reference]].

## Tags

A job with `tags` goes only to runners that have all of them. A job without tags goes only to runners set to run untagged jobs. Both are chosen when the runner is created in the UI.

## Concurrency

Each runner takes as many jobs at once as its `concurrent` setting in `config.toml` allows. Add runners or raise `concurrent` to run more jobs in parallel.

## Lost jobs

A runner reports on a running job at least every 30 seconds. If gciwog hears nothing about a running job for 10 minutes, it fails the job as stuck, so the pipeline does not wait forever.

## Removing a runner

Delete it in **Admin → Runners**. Its token stops working at once. If it is running jobs, gciwog warns first: they run to the end, but no new job starts on it. Then unregister it on the runner side with `gitlab-runner unregister`.
