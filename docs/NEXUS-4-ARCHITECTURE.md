# NEXUS 4.0 — Architecture Baseline

## Product goal
Build a mobile-first Chinese web control plane for personal AI projects. NEXUS coordinates work; it does not pretend to be an AI model or silently execute unrestricted actions.

## Existing baseline (audited 2027-01-01)
- Repository: `zyue2725-hash/zynb666`, default branch `main`.
- Current app: NEXUS 2.0 single-page frontend prototype.
- Existing modules: overview, strategy lab, prompt builder, local task list, decision simulator, event log/export.
- Current persistence: browser localStorage only.
- No connected model provider, authentication, shared database, agent runtime, or real task execution is currently wired.
- Existing GitHub Pages workflow publishes static files. GitHub Pages is suitable for the public frontend, not for secrets or a long-running private agent backend.
- Previous Railway deployment was blocked by an expired trial; do not assume Railway is available.

## Architecture principles
1. Reuse maintained components where they fit; do not rewrite agent runtimes without evidence.
2. Keep the UI, orchestration API, worker runtime, database, and model-provider adapters separate.
3. Treat model output and retrieved web/file content as untrusted input.
4. Require explicit human approval for external side effects (publishing, sending, deleting, spending, changing infrastructure).
5. Store secrets only in server-side environment variables or a secrets manager. Never commit API keys, tokens, passwords, or private connection strings.
6. Log task state transitions, tool calls, approvals, errors, and cost/usage metadata without logging secrets.
7. Design for mobile-first Chinese UX and graceful recovery after interrupted jobs.
8. Token budget is a ceiling, not a target. Measure quality and useful deliverables, not raw token consumption.

## Proposed logical components
- **Web console:** responsive Chinese interface; projects, tasks, agents, approvals, logs, usage.
- **Control API:** authentication, project/task CRUD, policy checks, provider routing.
- **Orchestrator:** explicit state-machine workflows, retries, checkpoints, cancellation, approval pauses.
- **Workers:** isolated task executors with least-privilege tools and bounded runtime.
- **Model adapters:** provider-neutral interface; Muse can only be connected if Muse exposes an authorized API or supported integration. An in-app token balance must not be assumed to be an API credential or transferable quota.
- **Data layer:** relational database for durable records; object storage for larger artifacts; optional search/vector index only when a concrete use case requires it.
- **Observability:** structured logs, task traces, error reporting, usage/cost estimates, backup/restore.

## Candidate building blocks to evaluate
- LangGraph for stateful orchestration, checkpoints, and human-in-the-loop workflows.
- OpenHands for software-engineering agent workflows and agent backends.
- n8n for event-driven integrations and deterministic business workflows.
These are candidates, not dependencies already installed. Select only after a small proof-of-concept and a review of license, hosting, security, model compatibility, and maintenance.

## Initial security boundaries
- Default agent permissions: read-only.
- Writes to GitHub, deployment, data deletion, external messages, purchases, and account changes require explicit approval.
- Per-project tool allowlists and resource limits.
- No arbitrary shell or browser access from the public frontend.
- Rate limits, audit logs, backups, and a kill switch before enabling background execution.

## First milestone: reliable project control plane
Deliver a working mobile-first console with:
- project registry
- task board with durable states
- agent/worker registry (initially mock adapters)
- approval queue
- execution log
- settings page with provider status placeholders (no fake connected status)
- clear "prototype / connected / unavailable" capability labels

## Acceptance criteria
- Existing NEXUS 2.0 functions remain available until replacements are tested.
- No secrets are present in Git history or static frontend assets.
- UI works at narrow Android viewport widths.
- Task state is not presented as persistent/cloud-backed until a backend is connected.
- Every simulated action is explicitly labelled as a simulation.
- A user can inspect, approve, reject, cancel, and export task records.
