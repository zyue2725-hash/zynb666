# NEXUS 4.0 — Delivery Roadmap

## Phase 0 — Audit and design (current)
- [x] Inspect the existing repository and current app.
- [x] Record the actual current capabilities and limitations.
- [x] Define a provider-neutral, approval-first architecture.
- [ ] Confirm the preferred deployment target for a real backend.
- [ ] Verify which Muse integration/API options are officially supported; do not assume in-app purchased tokens can be called from an external app.

## Phase 1 — Control-plane MVP
- [ ] Create a new NEXUS 4.0 interface while preserving the NEXUS 2.0 prototype.
- [ ] Add project, task, agent, approval, and audit-log views.
- [ ] Add clear simulated vs. live capability indicators.
- [ ] Add export/import and resilient local draft storage.
- [ ] Run mobile viewport and accessibility checks.

## Phase 2 — Durable backend
- [ ] Select a backend host and database after checking availability and cost.
- [ ] Add authentication and server-side secret management.
- [ ] Add task/project APIs and durable task state.
- [ ] Add backups, rate limits, logs, and health checks.

## Phase 3 — Agent orchestration
- [ ] Run a narrow proof-of-concept with one orchestrator and two specialist workers.
- [ ] Add checkpoints, bounded retries, cancellation, and human approval gates.
- [ ] Add provider adapters only for officially supported APIs.
- [ ] Add evaluation cases and regression tests before expanding agent count.

## Phase 4 — Specialist departments
- [ ] Software development and code review.
- [ ] Research and source verification.
- [ ] Document and long-form consistency audit.
- [ ] Data analysis and reporting.
- [ ] Workflow automation.

## Phase 5 — Operations and expansion
- [ ] Usage and cost observability.
- [ ] Multi-project scheduling and quotas.
- [ ] Disaster recovery and backup restore tests.
- [ ] Security review before any unattended external actions.

## Release rule
A phase is complete only when its acceptance tests pass and the interface does not claim capabilities that are not actually connected. Unused token budget remains unused.
