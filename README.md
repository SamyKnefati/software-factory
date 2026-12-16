# Software Factory

A request goes in, a chain of agents turns it into a tested change, a human approves it, and it ships to production.

I am building it alone and in public, one layer at a time. Coding agents now write a growing share of the code. The goal is to learn to own everything around it: the spec, the sandbox, the evaluation, the infrastructure, security and operations.

> **Status:** Phase 0 of 4 (local harness) is in progress. Nothing is live yet.
>
> **One-page overview:** [samyknefati.github.io/software-factory](https://samyknefati.github.io/software-factory/)

## Target architecture

```mermaid
flowchart LR
    V(["Visitor"]) -->|request| API["api"]
    API --> IA["intake agent"]
    IA -->|spec| G1{{"I approve the spec"}}
    G1 --> Q[("queue")]
    Q --> W["worker: coding agent"]
    W -->|runs tests| SB["sandbox<br/>no network, no secrets"]
    W -->|pull request| GH["demo app repository"]
    GH --> CI["CI: tests and evals"]
    CI -->|failures| W
    CI --> G2{{"I review and merge"}}
    G2 --> D["deploy"]
    D -->|link to the change| V
    API --> DB[("Postgres<br/>tasks, steps, costs")]
    W --> DB
```

There are two human gates: I approve the spec before any code is written, and I review the pull request before it ships. The agents never merge. Every step is logged with its tokens, cost and duration.

## Roadmap

| Phase | What it proves | Status |
|---|---|---|
| 0. Local harness | The stack runs with one command under production constraints; a first agent loop reads code and runs tests in a sandbox | In progress |
| 1. Ticket in, pull request out | A ticket becomes a pull request on a demo app; an eval suite measures pass rate and cost per ticket | Planned |
| 2. Kubernetes, locally | The same system on a local cluster: one sandbox job per run, network policies, autoscaling, tracing | Planned |
| 3. Cloud | AWS with Terraform on a small budget: least privilege, no long-lived keys, GitOps deploys | Planned |
| 4. Public demo | Anyone can request a change in a chat and follow it to production | Planned |

The steps, demos and decisions of each phase are in [docs/plan.md](docs/plan.md).

## How I work

- **The agent loop is written by hand** on the raw Messages API, with no agent framework, so that I understand what a framework would hide.
- **Autonomy is earned in steps:** read-only first, then writing inside a sandbox and opening pull requests. Merging stays human.
- **Decisions are written down.** Every choice that commits the future gets a record in [docs/adr/](docs/adr/).
- **Production constraints start with the first container:** non-root, read-only filesystem, secrets as files, no Docker socket in any service.
- **Results are measured, not just demoed:** pass rate, cost and duration per ticket, from Phase 1 on.
- **Cheap by default:** development runs on Haiku 5.5, at a few cents per ticket. Larger models only run for the evals I publish, and the cloud stack is off between work sessions.

## Repository

| Path | Content |
|---|---|
| `src/factory/` | The services (api, worker), in progress |
| `docs/plan.md` | The action plan |
| `docs/adr/` | Architecture decision records |
| `docs/log.md` | Learning log |
| `site/` | Content of the project site |

## Stack

Python 3.13 with uv, FastAPI, Postgres, Redis, Docker Compose and the Anthropic API. Later phases add Kubernetes, Terraform, AWS, GitHub Actions and Argo CD.
