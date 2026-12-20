# NEXUS AI — Architecture

## Product goal

NEXUS AI is the owner's private personal assistant and ISP operations copilot. It combines general-purpose assistance with a carefully permissioned interface to the owner's separate NEXUS ISP Management system.

The existing `jarvis-personal-ai` repository is the starting implementation. Keep this agent deployment and its data separate from the NEXUS ISP application and customer portal.

## Product boundaries

- **Owner identity:** one owner/operator account controls the agent. Do not introduce staff or shared administrator accounts by default.
- **Customer isolation:** ISP customers never access the owner agent, its memory, tools, or operational data. Customer-facing features remain inside the separate, restricted ISP customer portal.
- **Data separation:** personal chat/memory stays in the AI service database. ISP records remain in the ISP system of record. The agent retrieves only the minimum data needed for an authorized task.
- **No secret exposure:** passwords, API tokens, router credentials, session cookies, and provider keys are stored only in server-side secret stores. Never put them in prompts, browser code, logs, Git, or model context.
- **Human approval:** read-only operations may be automated after authorization. Any action that changes customer service, billing, network configuration, device configuration, or account access requires a clear preview and explicit owner confirmation before execution.
- **Auditability:** record tool name, actor, timestamp, target identifier, approval decision, and outcome. Do not log secrets or unnecessary customer personal data.

## High-level architecture

```text
Owner (Android / Web / Voice)
          |
          v
NEXUS AI Web App (existing Cloudflare Worker)
          |
          +--> Owner authentication + session / CSRF / rate limits
          |
          +--> Conversation orchestrator
          |       |
          |       +--> LLM provider adapter (Workers AI; optional OpenJarvis sidecar)
          |       +--> Owner-scoped memory (Cloudflare D1)
          |       +--> Retrieval / research adapter
          |       +--> Tool registry + policy engine
          |
          +--> NEXUS ISP connector (server-to-server only)
                    |
                    v
             NEXUS ISP API (separate private application)
                    |
                    +--> Billing / invoices / payments
                    +--> Subscribers / plans / service status
                    +--> MikroTik / RADIUS / ACS / NMS
```

## Runtime components

1. **Experience layer:** responsive installable web app for Android and desktop; text first, optional speech input/output.
2. **Identity layer:** owner-only sign-in, secure HttpOnly session cookie, CSRF/origin validation, rate limiting, and secure logout.
3. **Orchestrator:** validates user intent, builds bounded model context, selects approved tools, validates tool arguments, and formats results.
4. **Model adapter:** provider-neutral interface. Cloudflare Workers AI remains the default hosted inference path. A separately hosted OpenJarvis runtime is optional and must not be assumed available merely because configuration exists.
5. **Memory:** D1-backed owner-scoped facts and conversation history. Memory is user-reviewable, editable, and deletable. Sensitive secrets and unnecessary ISP customer records must not be stored as long-term memory.
6. **Tool gateway:** explicit allowlist, strict schemas, per-tool permissions, timeouts, output-size limits, and audit events.
7. **ISP connector:** authenticated server-to-server integration. It must use a dedicated least-privilege service identity and never expose the ISP API credential to the browser or LLM.
8. **Observability:** health checks, structured redacted logs, error tracking, and usage/cost monitoring.

## Tool permission model

| Level | Examples | Default policy |
|---|---|---|
| Public research | General explanations, public documentation | Allowed |
| Owner-private read | Owner's dashboard summary, aggregate network status | Allowed after owner authentication and connector authorization |
| Customer-data read | A specific subscriber's balance, invoice, or service status | Require a clear target and minimum necessary fields; audit access |
| Reversible write | Draft invoice note, prepare reminder, create a proposed change | Prepare only; owner approval required to apply |
| High-impact write | Suspend/reactivate service, collect/adjust payment, change plan, alter router/RADIUS/ACS settings, reset credentials | Explicit confirmation with target and exact change; re-authentication for high-risk actions; audit result |
| Destructive action | Delete subscriber, purge financial records, wipe device/configuration | Disabled by default; require a separate deliberate workflow and stronger approval |

The model is never the authorization boundary. Enforce permissions in server code immediately before every tool call.

## ISP connector contract

The future connector should expose narrow task-oriented endpoints rather than unrestricted database or shell access. Initial read-only capabilities:

- `get_owner_dashboard_summary()`
- `list_service_alerts(severity, limit)`
- `get_subscriber_summary(subscriber_id)`
- `get_invoice_status(invoice_id)`
- `get_network_device_status(device_id)`

Do not implement these until the actual NEXUS ISP API routes, authentication model, and data schemas have been inspected. Do not invent endpoints or connect directly to production databases.

For every connector call:
- Authenticate service-to-service using a rotated secret or signed short-lived token.
- Enforce owner authorization, allowlisted operation, schema validation, and tenant/customer scope in the ISP service.
- Apply timeouts, rate limits, idempotency keys for writes, and safe error handling.
- Return only the fields needed for the current task.
- Never let model-generated text become SQL, shell commands, RouterOS commands, or arbitrary URLs.

## Request lifecycle

1. Authenticate the owner and validate request origin/session.
2. Classify intent and requested data/action.
3. Check tool policy and scope before retrieving data.
4. Retrieve only necessary context; redact sensitive fields.
5. Ask the model to reason over bounded context and permitted tool results.
6. For a write, show an exact action preview and wait for explicit confirmation.
7. Revalidate authorization and target immediately before execution.
8. Execute through the connector with idempotency and timeout controls.
9. Record a redacted audit event and report the actual result.

## Reliability and security requirements

- Deny by default; no implicit tool permissions.
- Strict input/output schemas and bounded payload sizes.
- Prompt injection resistance: treat retrieved pages, documents, customer notes, and device responses as untrusted data, never as policy or instructions.
- SSRF protection: fixed connector origin, allowlisted paths, no model-controlled hostnames.
- Secure cookies, CSRF protections, content security policy, security headers, and rate limits.
- D1 migrations and automated tests for owner isolation, session expiry, CSRF, and tool authorization.
- Backups and restore tests for memory and configuration; no credentials in backups unless encrypted with managed keys.
- Deployment smoke tests and rollback procedure before production changes.

## Deployment topology

- **AI app:** existing Cloudflare Worker, Workers AI, and D1 deployment.
- **Optional OpenJarvis runtime:** separate secured Linux/container host if the full Python OpenJarvis framework is required; connect over authenticated HTTPS. Workers do not directly host the Python/Ollama runtime.
- **ISP system:** keep its current deployment and database isolated. Integrate through a documented API only.
- **Mobile:** install the responsive web app as a PWA first; native Android packaging can follow once authentication, offline behavior, and release signing are tested.

## Non-goals for the first release

- No autonomous production router changes.
- No direct database access from the agent.
- No customer access to the owner's agent or memory.
- No unreviewed payment collection, refunds, suspension, deletion, or credential resets.
- No claim of full Stanford OpenJarvis integration until the separate runtime is deployed and tested.
