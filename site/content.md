<!--
Content of the Software Factory site.
Draft, to be rewritten in my own words. Anything in [brackets] is still to write or check.
Rules: no internal detail from my employer, no crypto portfolio figure, "set up" rather than "built" for the data agent.
-->

# Hero

## Title
Software Factory: one engineer, end to end

## Tagline
Coding agents write more and more of the code. I'm learning to own everything around it: the spec, the architecture, the infrastructure, security, evaluation and production.

## Links
- GitHub: https://github.com/SamyKnefati
- LinkedIn: https://www.linkedin.com/in/samy-knefati-243673171/
<!-- No email on the site (spam); LinkedIn is the contact. -->

---

# Thesis

Coding agents now write a growing share of the code. That does not make engineers less useful, it moves the work. What agents cannot own yet is the part around the code: understanding the business problem, writing a spec precise enough to build on, choosing the architecture, running the infrastructure, keeping things secure, measuring whether the output is actually right, and fixing it when it breaks in production.

I think the developer of the next few years is autonomous on the whole stack and maintains what they ship, end to end. Not a specialist of one layer, but someone who can take a request from a user and carry it all the way to a running system, with agents doing a large part of the typing.

This site is where I build that skill in public: brick by brick, starting from the lowest layer, with every choice written down.

---

# What I already do

<!-- My current job ends on 2026-12-31: switch these two blocks to the past tense then ("that sales managers used every day", "I ran"). -->

## Data agent in daily use (at work)
I set up and rolled out a data agent (Claude, MCP tool calling) that sales managers use every day to query our data platform.
- Started with 3 managers, 6 versions in 6 weeks.
- Evaluated blind on 200+ values against our dashboards before rollout.
- Runs on a 5-page specification I wrote with the managers (KPIs, joins, pitfalls), which they can edit themselves.
- Every week, I review its wrong answers with them and add guardrails.

What it taught me: the model is the easy part. The spec, the evaluation and the feedback loop are what make people trust it.

## Data platform (at work)
I run a 13-source Snowflake and dbt platform behind ~12 dashboards read daily by 30 people, including the integrations with partner APIs and the debugging when a number looks wrong.

## crypto-tracker (personal, open source)
A multi-chain crypto ledger: Python, FastAPI, React, SQLite.
- 6 chains and an exchange pulled from 7 data sources, in one idempotent, incremental sync: a re-run only fetches what is new.
- Reconciled line by line against a ledger kept by hand since 2021, with every gap explained.
- 61 tests, every external API mocked; a refused API key now fails loudly instead of being retried and reported as success.
- Repo: https://github.com/SamyKnefati/crypto-tracker

---

# The Software Factory

## The idea
A visitor asks for an improvement to a small app (for example a ticket manager) in a chat. They follow their request live as it moves through the agents, and get notified when the change is in production.

## Target architecture
1. Chat intake: the visitor describes what they want.
2. Intake agent: turns the request into a spec, asks clarifying questions.
3. Human approval: I validate the spec before any code is written.
4. Coding agents in a Docker sandbox: no access to anything they don't need, short-lived credentials.
5. CI: tests and evals must pass; failures go back to the agents.
6. Human approval: I review before release.
7. Deploy to AWS.
8. Notification to the visitor, with a link to the change.

Cross-cutting: tracing and logs at every step, cost tracking, secrets never in code, audit log of what each agent did.

## Status
In progress. Nothing above is live yet. The roadmap below says exactly where I am.

---

# Now (learning log)

<!-- Shows the latest entries of docs/log.md, the only place where the log is written. -->

---

# Roadmap

<!-- Short version of docs/plan.md; keep both in step. -->

## Phase 0: Local harness [in progress]
The whole stack on my laptop with one command, built to production constraints: non-root containers, secrets as files, an isolated sandbox, and a first agent loop that reads code and runs tests.

## Phase 1: Ticket in, pull request out
The agent turns a ticket into a pull request on a small demo app, with my approval before and after, and an eval suite that measures pass rate and cost per ticket.

## Phase 2: Kubernetes, locally
The same system on a local cluster: one sandbox job per run, network policies, autoscaling on queue length, tracing.

## Phase 3: Cloud
AWS with Terraform on a small budget: least-privilege IAM, no long-lived keys, GitOps deploys, tested backups, a published monthly cost.

## Phase 4: Live demo
The public chat on this site: anyone can ask for a change and watch it go through the factory, within rate limits and cost caps.

---

# About

[1 or 2 sentences in my own voice, e.g.: Software engineer in data and AI, based in Singapore since September 2026. Open to roles where I can own agents and systems end to end.]
