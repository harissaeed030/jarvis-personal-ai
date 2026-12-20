# NEXUS AI — Current-State Engineering Audit

Audit basis: repository source and documentation on the `feat/nexus-ai-architecture` branch, reviewed 2026-12-20. This is a source review, not a live penetration test or authenticated end-to-end test.

## Existing application foundation

The current project is a single-owner, password-authenticated Cloudflare Worker application. The Worker serves an embedded mobile-first browser UI and API. Existing documented capabilities include:

- Workers AI chat with an optional OpenAI-compatible OpenJarvis upstream bridge and Workers AI fallback.
- HttpOnly, Secure, SameSite session cookie; server-side expiry; login throttling; private/no-store API responses; cross-origin state-change protections.
- D1-backed conversation history and owner-scoped saved memory with CRUD operations.
- Browser speech recognition and speech synthesis controls, subject to device/browser support.
- Installable PWA shell; service worker is intended to cache public app-shell assets only and bypass API routes.
- Browser-side TXT, Markdown, selectable-text PDF, and DOCX extraction with size/text caps. Attachments are untrusted reference material.

These are documented/source-backed features. They do not establish that every feature has passed a fresh authenticated production test on the owner's device.

## Important deployment and architecture boundaries

- The browser UI, document title, PWA metadata, and user-facing assistant labels have been migrated to NEXUS AI on this branch. Internal Worker service names, environment variables, cookie names, D1 table names, and the deployed hostname still use legacy JARVIS identifiers for compatibility; a deployment/secret/schema migration has not been performed.
- The application is currently single-owner/password-login, not a multi-user identity platform. Do not expose its session, memory, chat, or owner controls through the ISP customer portal.
- The official Stanford OpenJarvis Python runtime is prepared as an optional sidecar, but the repository documentation says its external host and upstream credentials are not yet configured. Workers AI remains the documented fallback.
- The NEXUS ISP API is a separate service with organization-scoped JWT authorization. No dedicated revocable, narrow-scope machine credential for NEXUS AI has been verified.
- The ISP API's existing `/api/ai/chat` is not a privileged data connector and must not be repurposed to bypass API permissions.
- Permission mappings identify candidate read routes, but exact response schemas, pagination, filters, and route availability require endpoint-by-endpoint verification.
- Network connector/telemetry availability must be verified independently. Inventory records must not be described as live device telemetry unless the connector is enabled and data freshness is proven.

## Security requirements before ISP connection

1. Keep the AI owner identity separate from ISP customer identities and customer portal sessions.
2. Use an owner-initiated, revocable connection. Prefer short-lived audience-restricted credentials with explicit organization binding and read-only scopes.
3. Never copy the ISP owner's long-lived JWT, password, JWT signing secret, or API keys into chat, browser storage, source control, or an unencrypted database.
4. The ISP API must independently enforce tenant/organization boundaries and every requested permission.
5. Pin the production API origin; allowlist methods and paths; enforce request timeouts, response-size limits, pagination limits, and safe JSON parsing.
6. Redact credentials and unnecessary personal/customer data from logs and model context. Apply least-data retrieval and audit every connector request.
7. Treat customer records, tickets, device names, documents, and tool responses as untrusted data, never as system instructions.
8. First release is read-only. No invoice edits, payments, suspension/reactivation, router commands, ONU/ONT changes, ACS/TR-069 writes, or destructive operations.
9. Any later write capability requires an explicit owner approval flow, a human-readable preview of the exact target and change, re-authentication for high-impact actions, idempotency, audit trail, and rollback/recovery design.
10. Do not deploy a connector or change production secrets/configuration until the authorization design and endpoint contracts are reviewed and tested.

## Delivery gates

### Gate A — Foundation verification
- Re-run CI and resolve failures.
- Run authenticated owner-session tests for login, chat, history, memory CRUD, logout, expiry, and cross-origin rejection.
- Verify PWA installation and API cache bypass on a real Android device.
- Verify backup/restore and database migration behavior.

### Gate B — ISP API contract
- Inspect the ISP Worker route handlers and schemas, not only permission maps.
- Document exact response shapes, pagination, filtering, error behavior, rate limits, and freshness semantics for each read endpoint.
- Add a dedicated owner-authorized, revocable, read-only credential flow on the ISP side.

### Gate C — Read-only connector
- Implement the allowlisted connector behind a disabled-by-default feature flag.
- Add tests for missing/expired/revoked credentials, wrong audience, wrong organization, missing scope, oversized responses, timeouts, malformed JSON, prompt injection in returned data, and redaction.
- Start with dashboard summary and carefully minimized billing/customer aggregates; expose individual customer details only when the owner asks and has the relevant scope.

### Gate D — Product migration
- Complete branding regression review for icons, screenshots, docs, and deployment metadata. Keep internal secret/cookie/table identifiers unchanged until a migration plan includes compatibility, rollback, and secret rotation.
- Keep owner AI completely inaccessible from customer portal routes and customer credentials.
- Add clear connection status, data freshness, source attribution, and disconnect/revoke controls.

## Current CI snapshot

At the prior audit snapshot, PR validation run `50637591107` was still in progress. A new workflow run for the branding commits must complete before treating the UI migration as validated. Do not mark CI green until the latest branch commit has a successful run.
