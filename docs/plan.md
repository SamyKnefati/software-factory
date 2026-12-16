# Plan

The factory is built in five phases, from containers on a laptop to a public demo. Each phase ends with a short demo, the decisions it forced and a number that shows how well it works. Steps are ticked as they land. The [README](../README.md#roadmap) has the one-line status of each phase.

**A phase is done when it has:**

- a demo of five minutes or less, recorded and linked from the README;
- its decision records accepted in [adr/](adr/);
- green tests in CI and, from Phase 1 on, a fresh eval run;
- an entry in the [learning log](log.md): what I learned, what I would do differently.

## Phase 0: Local harness on Docker Compose

**Outcome.** `docker compose up` starts the api, the worker, Postgres, Redis and a sandbox on my laptop, under production constraints. A first agent loop reads code and runs tests in the sandbox. It cannot write anything yet.

- [ ] api: FastAPI with `/health`, multi-stage non-root Dockerfile, image under 200 MB
- [ ] Postgres and Redis in Compose, `depends_on` on healthchecks, a named volume for the database
- [ ] Anthropic API key as a Compose secret, read through `ANTHROPIC_API_KEY_FILE`
- [ ] worker: the agent loop with two tools, read a file and run the tests, on a small sample project
- [ ] Tests run in the isolated `sandbox` container, never in the worker
- [ ] Three workers with `--scale`, each task handled by exactly one of them
- [ ] `db` and `redis` on an `internal` network; only the worker can reach the internet, for the Anthropic API
- [ ] Trivy scan of every image, HIGH and CRITICAL findings fixed
- [ ] `compose.override.yaml` for development: bind mount and auto reload
- [ ] GitHub Actions: lint and tests on every push, image pushed to GitHub Container Registry

**Decisions to record**

- Queue: Redis or Postgres (`SKIP LOCKED`), and why run Redis at all.
- Sandbox: how the worker gets tests run in a container with no network, without mounting the Docker socket.
- Secrets: the `*_FILE` convention, and what may stay a plain environment variable.

**Demo.** One command brings the stack up. A question sent with curl ("why does this test fail?") is picked up by one of three workers. The agent answers with the files it read and the test output. The Trivy report is clean.

## Phase 1: Ticket in, pull request out

**Outcome.** A ticket on a small demo app becomes a pull request with passing tests. I approve the ticket before any work starts and review the pull request before it ships. An eval suite measures how often the agent succeeds and what each ticket costs.

- [ ] Demo app: a small ticket manager in its own repository, with tests and CI. The factory changes it and never changes itself.
- [ ] Tools: list, read and write files inside an allowlist (application code and tests, never `.github/`), run the tests, finish with a summary
- [ ] Loop limits: maximum turns, a token budget and a timeout per ticket; every stop reason handled, refusals included
- [ ] Task lifecycle in Postgres (`queued`, `running`, `proposed`, `approved`, `merged`, `failed`) with an append-only step log: every model call and tool call, with tokens, cost and duration
- [ ] Crash safety: a worker killed mid-task loses nothing, and the retry opens no duplicate pull request
- [ ] Pull requests through a GitHub App limited to the demo repository. Its tokens expire within an hour and never reach the model or the sandbox. It has no permission on workflow files, so GitHub itself refuses any change to CI.
- [ ] Human gates: I approve each ticket before work starts, then review and merge the pull request
- [ ] Eval suite v1: about 20 tickets, each with hidden acceptance tests the agent never sees. A run reports pass rate, cost, duration and turns per ticket, and is committed alongside the commit it measured.
- [ ] Cost: Haiku 5.5 for development, larger models only for the eval runs I publish; prompt caching on the stable part of the prompt, verified in the step log; model and effort chosen per role from eval results
- [ ] Threat model v1 in `docs/security.md`: prompt injection through tickets, hostile code in the sandbox, leaked credentials, tampering with CI

**Decisions to record**

- The demo app as a separate repository.
- GitHub App or fine-grained personal access token.
- Tool design: whole-file writes or patches, and how much test output goes back to the model.
- Eval design: what counts as a pass, how many tickets, when a run is required.
- Task lifecycle: states, retries, idempotency.

**Demo.** I submit "add a priority field to tickets", approve it, follow each step in the log, open the resulting pull request and show the eval table.

## Phase 2: Kubernetes, locally

**Outcome.** The same system runs on a local kind cluster, where the platform enforces the isolation that Compose could only approximate.

- [ ] Manifests for the api, the worker, Postgres and Redis, one namespace per role
- [ ] Liveness and readiness probes, resource requests and limits, graceful shutdown on `SIGTERM` (the worker finishes or requeues its step)
- [ ] Kubernetes Secrets mounted as files, through the same `*_FILE` code path
- [ ] Sandbox: one Kubernetes Job per test run in a `sandbox` namespace, with a deny-all network policy, non-root user, read-only root filesystem, no capabilities, CPU and memory limits and a deadline. The worker's service account can only create and read Jobs there.
- [ ] A test proves it: a sandbox pod that tries to reach the internet or the api fails
- [ ] Workers scale on queue length (KEDA), shown with a load test
- [ ] Observability v1: structured logs, metrics, and traces that follow a ticket through the api, the queue, the worker, the model calls and the sandbox (OpenTelemetry), on one dashboard
- [ ] Evals rerun on the cluster: same pass rate as in Phase 1

**Decisions to record**

- Kustomize or Helm.
- Sandbox isolation: a Job with policies, or a stronger runtime (gVisor, Kata) for untrusted code.
- Autoscaling: KEDA on queue length, or HPA on a custom metric.

**Demo.** 50 tickets are queued: workers scale up, then back down. A sandbox escape attempt fails. One ticket is followed end to end in a trace.

## Phase 3: Cloud

**Outcome.** The system runs on AWS, can be rebuilt from code with one command and costs a known amount each month.

- [ ] Budget alarm at 15 USD a month and cost tags, set before the first resource
- [ ] Off between work sessions: the instance is stopped day to day, so only its disk is billed
- [ ] Terraform: network, one small EC2 instance running k3s, IAM roles, remote state with locking
- [ ] No long-lived AWS keys: GitHub Actions deploys through OIDC, with a role scoped to this project
- [ ] Secrets stored in AWS and delivered to the cluster as files
- [ ] GitOps: Argo CD syncs the cluster from Git, images are tagged by commit SHA, a rollback is a revert
- [ ] A domain with TLS; admin routes behind authentication
- [ ] Postgres backups to S3 with a retention period, and one restore actually tested
- [ ] Destroy and rebuild from scratch at each milestone, timed and documented
- [ ] Actual monthly cost published here
- [ ] To explore: replace the static Anthropic API key with short-lived credentials (workload identity federation)

**Decisions to record**

- Compute: k3s on EC2, ECS or EKS (the EKS control plane alone costs about 73 USD a month).
- Region and budget.
- Secrets: SSM Parameter Store or Secrets Manager, and how they reach the cluster.
- Deploys: GitOps with Argo CD, or a push from CI.

**Demo.** `terraform apply` from scratch. A merged pull request deployed by Argo CD. The monthly cost report.

## Phase 4: Public demo

**Outcome.** Anyone can ask for a change to the demo app in a chat on the site, follow it live and get a link once it is in production, without being able to harm the system or exhaust my budget.

- [ ] Chat intake on the site
- [ ] Intake agent: turns a request into a spec, asks clarifying questions, sends the spec to me for approval
- [ ] Live progress per step (server-sent events), and a notification with links to the pull request and the deployed change
- [ ] Abuse limits: requests per visitor, tickets per day, cost per ticket and per day, a kill switch
- [ ] Visitor data: messages deleted after a fixed period, no personal data in logs, a privacy note on the site (Singapore PDPA)
- [ ] Threat model v2 for public input; injection attempts against the intake agent run as tests, with published results
- [ ] Write-up: what broke, what it cost, what I would change, and my own loop compared with a managed agent platform on the same eval suite

**Decisions to record**

- Chat transport: server-sent events or WebSockets.
- Visitor identity: anonymous with limits, or sign-in.
- Retention period for visitor messages.
- Hosting once the demo must stay up: an always-on budget, or a small always-on front that starts the rest on demand.
- Build or buy: keep my loop or move to a managed platform, based on eval results.

**Demo.** The live link.

## The four pillars

| Pillar | Proven by | Phases |
|---|---|---|
| Robust | Idempotent steps, task leases, retries with backoff, timeouts, graceful shutdown, evals as a regression net | 0 to 2 |
| Scalable | A queue and stateless workers, scaling on queue length, shown with a load test | 0, 2 |
| Secure | A sandbox with no network and no secrets, least privilege (RBAC, IAM, GitHub App), short-lived credentials, image scanning, threat models | 0 to 4 |
| Compliant | An append-only audit log of every agent action, retention limits on visitor data, traceable cost and access | 1, 4 |
