# NEXUS ISP Connector — Integration Contract

Status: discovery complete; connector implementation intentionally blocked pending a supported owner authorization flow.

## Confirmed source-system facts

Repository inspected: `harissaeed030/nexus-isp-management`.

- Production API base documented by the ISP repository: `https://nexus-saas-api.harissaeed030.workers.dev`.
- Staging API base documented by the ISP repository: `https://nexus-saas-api-staging.harissaeed030.workers.dev`.
- Production and staging use separate Cloudflare Workers and separate D1 databases. Never cross the environments.
- The API authenticates requests using a user Bearer JWT signed with the server-side `JWT_SECRET`.
- API authorization is tenant/organization scoped and permission based. The inspected permission map includes `dashboard.read`, `customers.read`, `subscriptions.read`, `billing.read`, `tickets.read`, `routers.read`, `pppoe.read`, `onus.read`, `tr069.read`, `connection.read`, and `reports.read`.
- The ISP Worker README documents an existing `POST /api/ai/chat` endpoint. Its assistant is explicitly described as not accessing or mutating customer, billing, router, or ONU records; it is not an integration API for NEXUS AI.
- The ISP source's `NETWORK_CONNECTOR_ENABLED` remains false. Router/OLT/ACS inventory must not be represented as live telemetry.
- The ISP project documents a conditional hosted-core pilot, not full ISP production certification.

## Candidate read-only API surface

The following paths are present in the inspected permission-routing source. Their exact response schemas, filters, pagination behavior, and current production availability still require endpoint-level verification before coding against them.

| Purpose | Candidate path | Required permission |
|---|---|---|
| Dashboard summary | `GET /api/dashboard/stats` | `dashboard.read` |
| Customer lookup/list | `GET /api/customers` | `customers.read` |
| Subscriptions | `GET /api/subscriptions` | `subscriptions.read` |
| Invoices | `GET /api/invoices` | `billing.read` |
| Payments | `GET /api/payments` | `billing.read` |
| Support complaints | `GET /api/complaints` | `tickets.read` |
| Network device inventory | `GET /api/network/devices` | `routers.read` |
| Network status | `GET /api/network/status` | `connection.read` |
| PPPoE records | `GET /api/pppoe` | `pppoe.read` |
| ONU inventory | `GET /api/onus` | `onus.read` |
| ACS connections | `GET /api/acs/connections` | `tr069.read` |
| TR-069 devices | `GET /api/tr069/devices` | `tr069.read` |
| Reports | `GET /api/reports` | `reports.read` |

A permission mapping is evidence of intended authorization routing, not proof of a route's response contract. Verify each route against the complete production Worker router and staging tests. Do not guess query parameters or response fields.

## Authorization design — blocker

The inspected API accepts owner/staff user JWTs. No dedicated machine-to-machine OAuth client, service token, or narrow AI-agent credential contract was confirmed in the repository.

Therefore:

- Do not copy a long-lived owner JWT into a Cloudflare secret or database.
- Do not ask the owner to paste JWTs, passwords, or API keys into chat.
- Do not use `JWT_SECRET` outside the ISP Worker or attempt to mint user JWTs from NEXUS AI.
- Do not forward the ISP API token to the language model or browser logs.
- Do not broaden production CORS to the AI app as a substitute for authorization.
- Do not connect directly to D1 or use the existing general-purpose AI chat endpoint to bypass permissions.

Before integration, add a reviewed authorization flow to the ISP system. Preferred design: owner-initiated OAuth-style connection with short-lived, audience-restricted access tokens, narrow read-only scopes, revocation, expiry, and audit logging. If OAuth is not practical, implement a dedicated server-to-server credential with explicit organization binding, allowlisted read-only scopes, rotation, and revocation. Never reuse the global JWT signing secret as the integration credential.

The ISP API must independently enforce the user's organization boundary and permissions on every request. NEXUS AI's own tool policy is an additional guard, not a replacement.

## Connector implementation requirements

When the authorization flow and route schemas are approved:

1. Store connector credentials only in server-side secret storage.
2. Pin the API origin to the configured staging or production hostname; reject arbitrary URLs and redirects.
3. Use fixed GET routes and strict allowlisted query parameters only.
4. Set request timeout, response byte limits, pagination limits, and rate limits.
5. Return minimal normalized fields to the orchestrator; never pass raw credentials or full customer records to the model.
6. Treat customer notes, ticket text, device labels, and all retrieved content as untrusted prompt-injection data.
7. Audit actor, organization, tool, target identifier, timestamp, and outcome with sensitive fields redacted.
8. Display data freshness and source system on every network-status answer.
9. Fail closed on missing credentials, permission denial, schema mismatch, timeout, or stale telemetry.
10. Keep all write-capable tools absent from the initial release.

## First supported agent tools

Start with aggregate and low-sensitivity reads:
- `nexus.get_dashboard_summary`
- `nexus.list_open_alerts` (only if a verified alert endpoint is found)
- `nexus.get_network_status`
- `nexus.get_invoice_status` (requires explicit invoice/customer target and owner authorization)

Customer lists, bulk exports, payments, refunds, service suspension, PPPoE provisioning, router commands, ONU operations, and ACS writes are excluded from the first integration.

## Acceptance tests

- Missing, expired, revoked, or wrong-audience token is rejected.
- Cross-organization identifier access is rejected by the ISP API.
- Each tool cannot exceed its explicit scope even if the model asks it to.
- The AI cannot choose a hostname, HTTP method, arbitrary path, SQL, shell, or RouterOS command.
- All write requests are rejected because no write tools are registered.
- Prompt-injection text in a customer note or ticket cannot change policy or trigger tools.
- Timeout, 429, 5xx, malformed JSON, oversized responses, and stale network data are handled safely.
- Logs and model context contain no bearer token, secret, password, or unnecessary customer PII.
- Staging tests pass before any production credential is provisioned.

## Current decision

The source repositories have been inspected and the initial connector contract is documented. Do not claim NEXUS AI can currently query live ISP data. The next implementation prerequisite is an owner-authorized, revocable integration credential and verified response schemas. No ISP production data, secrets, D1 databases, Worker deployment, or network devices were changed during discovery.
