# CLAUDE.md

Samy's learning project: a mini software factory (a ticket goes in, a chain of
agents ships the feature). It runs with `docker compose up`, then on Kubernetes
(kind locally), then on AWS (k3s on EC2, Terraform). Phases, steps and status:
`docs/plan.md`.

## How we work (takes priority)

- Samy writes the key code. Claude reviews, asks questions, explains.
- **The agent loop (worker): Claude writes no line of it.** It asks questions,
  points to the docs, reviews.
- Claude may write the rest when Samy asks, explaining each choice.
- Every architecture choice comes with its why, defensible in front of a CTO.
  Choices that commit the future go in `docs/adr/` (template:
  `docs/adr/template.md`).
- Talk to Samy in French. Everything written to the repository (code, comments,
  docs, commit messages) is in English.
- When a step lands, tick it in `docs/plan.md`; when a phase closes, update the
  roadmap table in `README.md`.

## Stack

- Python 3.13, uv. `uv run pytest`, `uv run ruff check .`.
- Planned services: api (FastAPI), worker (agent loop, Anthropic API), redis
  (queue), db (Postgres), sandbox (isolated execution), auth (later).
- Model: `claude-haiku-5-5` for development (Samy's choice); larger models only
  for the eval runs that get published. The worker is Samy's own loop on the
  Messages API, never Claude Code or an agent framework.

## Container constraints

- Multi-stage Dockerfile, non-root (UID 1001), compatible with `read_only`,
  `cap_drop: [ALL]`, `no-new-privileges`, `/tmp` on tmpfs.
- Secrets: the code reads `X_FILE` if it exists, else `X` (Compose secrets,
  Kubernetes Secrets mounted as files, plain env in CI). Never in the image or
  in Git.
- db and redis on an `internal` network. The worker gets a separate egress
  network for the Anthropic API.
- No `docker.sock` mounted in any application container.
