# Why gciwog exists

## GitLab CI is the best CI I've used

By some margin.

The pipeline model is cleaner than the alternatives. `needs:` with artifacts creates a real DAG: downstream jobs start the moment their specific upstream artifacts are ready, not when the whole stage finishes. `rules:` lets you express complex conditional logic without chaining `if:` expressions that become unreadable. `include:` with `spec:inputs` lets you write parameterized pipeline templates that work like functions. The web UI renders pipelines as a visual graph. Artifacts are browsable. Logs stream in real time.

The problem is that GitLab CI comes attached to GitLab. To use it, your code has to live there.

## The alternatives are unsatisfying

**Migrate.** Move all repos to GitLab. This solves everything but costs money on GitLab's side and time migrating issues, pull requests, integrations, and institutional knowledge. For a solo developer or a small team, the friction is high.

**Mirror.** Keep repos on GitHub, mirror to GitLab, run CI there, pipe commit statuses back. This actually works and some teams do it. But you're now paying for two platforms, managing mirror lag, and explaining to anyone new why the CI lives somewhere else.

**Use GitLab CI without GitLab.** This is the option that didn't exist, so gciwog was built.

## The other problem: AI triples your CI bill

When you have an assistant that opens pull requests at the rate a human opens issues, every push triggers a full CI run. Multiply that across a dozen repos and you go from spending a reasonable amount per month on CI to getting usage warnings.

The obvious next step is self-hosted runners. GitHub Actions self-hosted runners work, but autoscaling is entirely your problem. The standard answer is Actions Runner Controller on Kubernetes — fine for a team with an existing cluster, overkill for a solo developer or a small project.

`gitlab-runner` has a cleaner model: register one runner binary, it polls for jobs, done. No Kubernetes required unless you want it.

## What gciwog does

gciwog is a server that sits between your forge and your `gitlab-runner`. When you push a commit, the forge sends a webhook to gciwog. gciwog fetches your `.gitlab-ci.yml`, resolves includes, evaluates rules, expands matrices, and hands the resulting jobs to your runners. When each job finishes, gciwog writes a commit status back to the forge.

The runner never knows it is not talking to GitLab. gciwog implements the job API endpoints `gitlab-runner` calls.

The key thing gciwog gives you is forge independence. The CI and the forge become separate concerns. You can be on GitHub, Forgejo, Gogs, or Bitbucket Cloud and still use the pipeline format and runner you already know.
