# NEXUS AI — Delivery Roadmap

This roadmap starts from the existing Cloudflare Worker assistant in this repository. It does not assume that planned integrations are already operational.

## Phase 0 — Baseline and safety

- [x] Identify existing Worker, Workers AI, D1, owner login, conversation history, and memory implementation.
- [x] Document separation from the NEXUS ISP system.
- [x] Define owner-only operation and customer-portal boundary.
- [x] Define tool permission levels and approval requirements.
- [ ] Run the current CI workflow and live health checks; capture results.
- [ ] Review current authentication, memory ownership, and deployment configuration against the architecture.

## Phase 1 — NEXUS AI identity and assistant foundation

- [ ] Rename visible product branding from JARVIS to NEXUS AI consistently (Worker-served UI, PWA metadata, manifest, and documentation).
- [ ] Verify Roman Urdu, Urdu, and English prompts and responses.
- [ ] Verify text chat, optional voice dictation, and speech playback on supported Android browsers.
- [ ] Add owner-visible settings for model/provider status, memory controls, and usage.
- [ ] Add conversation export and safe memory review/edit/delete flows.
- [ ] Add automated tests for session security, owner isolation, and memory lifecycle.

## Phase 2 — Tool gateway

- [ ] Add a server-side tool registry with explicit JSON schemas.
- [ ] Add policy checks independent of model output.
- [ ] Add redacted audit events and per-tool timeouts.
- [ ] Add a confirmation UI for every write-capable tool.
- [ ] Add tests proving that unauthenticated requests and model-only instructions cannot execute tools.

## Phase 3 — NEXUS ISP read-only copilot

- [x] Inspect the private NEXUS ISP repository and deployed API configuration before defining connector routes.
- [x] Document the observed authentication model, permission map, candidate read-only routes, and integration blockers in [the connector contract](nexus-isp-connector-contract.md).
- [ ] Verify exact endpoint response schemas and current staging availability with authenticated, read-only tests.
- [ ] Add a revocable owner-authorized integration credential flow in the ISP system; no supported machine-to-machine flow is currently confirmed.
- [ ] Establish a dedicated least-privilege service identity.
- [ ] Implement read-only dashboard summary, alert, subscriber summary, invoice status, and device status tools only where supported by the actual ISP API.
- [ ] Verify customer-level access boundaries and redact unnecessary personal information.
- [ ] Test against staging or mocked data before production access.

## Phase 4 — Approved operations

- [ ] Add draft-only billing and customer communication workflows.
- [ ] Add explicit owner-approved reversible changes with idempotency and audit trails.
- [ ] Add re-authentication and stronger confirmation for high-impact network and billing actions.
- [ ] Keep destructive actions disabled unless a separate reviewed requirement authorizes them.

## Phase 5 — Production readiness

- [ ] Run dependency and security review.
- [ ] Verify backup and restore procedures.
- [ ] Add alerting for failures, latency, and usage/cost limits.
- [ ] Perform Android, desktop, and accessibility checks.
- [ ] Verify staging and production deployments, rollback, and recovery.
- [ ] Publish a release checklist and operator guide.

## Release gate

NEXUS AI is not production-ready for ISP operations until the tool gateway, server-side authorization, audit trail, connector contract, staging tests, and explicit write confirmations are implemented and verified. A configured health endpoint alone is not proof that end-to-end AI or ISP integrations work.
