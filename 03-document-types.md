---
title: "Document Types"
doc_type: guide
status: draft
last_updated: 2026-04-10
parent: "[AI-Readable Documentation Best Practices](../ai-docs-best-practices.md)"
---

> **Guide:** [Index](README.md)


## 1. API Documentation

### 1.0 Do You Need Separate Markdown Docs If You Have a Complete OpenAPI Spec?

Short answer: **it depends on how complete and annotated your OpenAPI spec is.**

A well-annotated OpenAPI spec — with full `description` fields on every operation and property, realistic `example` values, `x-llms-hint` extensions, and an `info.description` that covers auth, idempotency, error format, and rate limits — already contains everything an AI tool needs to generate correct integrations. In that case, separate Markdown endpoint docs are redundant and create a maintenance burden: two sources of truth that will drift.

**Use the OpenAPI spec as the primary source when:**
- The spec is stored in the repository (not only on an external portal)
- Every operation has a multi-line `description` covering preconditions, async behavior, and retry rules
- Every property has `type`, `description`, and `example`
- All error responses are documented with `$ref` to a shared Error schema
- The spec passes the quality rules in §6.4.9

**Add Markdown docs alongside the spec when:**
- The spec exists but has sparse descriptions (existing spec you cannot easily annotate)
- You need narrative explanation that does not fit YAML multi-line strings cleanly
- You need to document SDK usage alongside the raw HTTP API
- You need FAQ sections for common integration mistakes
- You are serving developers who will read docs directly rather than use AI tools

**JSON Schema files separately — are they needed?**

If your OpenAPI spec defines all schemas in `components/schemas` with full descriptions and examples, separate standalone `.json` Schema files are also redundant. Do not maintain both. Decide on one authoritative location and reference it everywhere:

```
Option A: OpenAPI spec is the source of truth
  → All schemas live in openapi.yaml components/schemas
  → JSON Schema files are generated from the spec if needed by other tooling
  → Markdown tables in docs are generated or kept in sync with the spec

Option B: Standalone JSON Schema files are the source of truth
  → openapi.yaml $ref references the .json files
  → Markdown tables derive from the .json files
  → Never duplicate schema content in both places
```

The worst outcome is having three representations of the same schema (OpenAPI, JSON Schema file, Markdown table) that are all slightly different. Pick one authoritative source. The guide uses Option A throughout its examples.

### 1.1 File Structure per Endpoint

Each endpoint (or tight group) gets its own file when Markdown docs are warranted (see §11.0):

```markdown
# POST /payments

## Purpose
Creates a new payment intent and initiates authorization with the card issuer.
Requires an `Idempotency-Key` header to prevent duplicate charges on retry.

## Authentication
Bearer token required. See [Authentication](../overview.md#authentication).

## Request

### Headers

| Header | Value | Required |
|---|---|---|
| `Authorization` | `Bearer {token}` | ✅ |
| `Idempotency-Key` | `string (UUID v4)` | ✅ |
| `Content-Type` | `application/json` | ✅ |

### Body Fields

| Field | Type | Required | Description | Example |
|---|---|---|---|---|
| `amount` | `integer` | ✅ | Amount in smallest currency unit (cents for EUR/USD) | `4999` |
| `currency` | `string (ISO 4217)` | ✅ | Payment currency | `"EUR"` |
| `method_id` | `string (uuid)` | ✅ | ID of a stored, active PaymentMethod | `"pm_01J8X2K..."` |

### Example Request
```json
{
  "amount": 4999,
  "currency": "EUR",
  "method_id": "pm_01J8X2K..."
}
```

## Response

### Success — 200

| Field | Type | Description |
|---|---|---|
| `payment_id` | `string (uuid)` | Unique payment identifier |
| `status` | `enum` | Initial status — one of: `pending`, `authorized` |

### Error Codes

| Code | HTTP Status | Cause |
|---|---|---|
| `payment_declined` | `402` | Issuer declined the charge |
| `invalid_currency` | `422` | Currency not supported in user's region |
| `missing_idempotency_key` | `400` | `Idempotency-Key` header missing |
| `idempotency_conflict` | `409` | Idempotency-Key reused with different request body |

## FAQ

### What unit is the `amount` field in?
The smallest unit of the specified currency. For EUR and USD, this is cents. `4999` means €49.99 or $49.99.

### Can I retry a failed request with the same Idempotency-Key?
Only for network errors (5xx). Do not retry `payment_declined` (it will not succeed) or `idempotency_conflict` (it indicates a request body mismatch).

## Related
- [PaymentMethod schema](../schemas/payment-method.md)
- [Payment status lifecycle](../architecture/diagrams/payment-states.md)
- [Retry logic — BR-PAY-007](../business/requirements/payment-retry.md)
```

### 1.2 Troubleshooting: Quote Exact Error Messages

Users search by copying the exact error strings they encounter. If troubleshooting docs use paraphrased error messages, they will not be found by LLMs or search.

❌ Generic:
```markdown
## Connection problems
If the connection fails, check your network settings.
```

✅ Exact error text as heading:
```markdown
## Error: "Connection timeout after 30 seconds"
This error occurs when PaymentAPI cannot reach the issuer within the timeout window.  
**Cause:** Firewall blocking outbound HTTPS to `issuer.example.com` on port 443.  
**Fix:** Whitelist outbound traffic to `issuer.example.com:443`.

## Error: "Authentication failed (401)"
This indicates an invalid or expired Bearer token.  
**Fix:** Re-authenticate via `POST /auth/token` and use the new token.
```

---

## 2. Architecture & System Design Docs

### 2.1 Use Architecture Decision Records (ADRs)

ADRs capture *why* a decision was made — which is what an LLM cannot infer from code alone.

**File:** `docs/architecture/decisions/NNN-short-title.md`

```markdown
# ADR-001: Use PostgreSQL as Primary Database

## Status
Accepted — 2024-03-01

## Context
We need a relational database supporting ACID transactions for payment records.
The team has existing PostgreSQL expertise. Scale requirements are under 10,000 TPS.

## Decision
Use PostgreSQL 15 as the primary operational database.

## Consequences

| Outcome | Type |
|---|---|
| Strong consistency guarantees for financial data | ✅ Benefit |
| Full-text search available via `pg_trgm` | ✅ Benefit |
| Horizontal write scaling requires Citus or sharding | ❌ Limitation |
| Not suitable for high-cardinality time-series data — use InfluxDB | ❌ Limitation |

## Alternatives Considered

| Option | Rejected Because |
|---|---|
| MySQL | Weaker JSON support; team unfamiliar |
| MongoDB | No cross-document ACID transactions at time of decision |
```

### 2.2 System Context Diagram (C4 Level 1)

Every architecture doc should open with a C4 context diagram:

```mermaid
C4Context
    title System Context — Payment Platform
    Person(user, "Customer", "Pays for goods or services")
    System(platform, "Payment Platform", "Processes payments and manages payment methods")
    System_Ext(issuer, "Card Issuer", "Authorizes card transactions")
    System_Ext(bank, "Banking Network", "Settles funds between parties")

    Rel(user, platform, "Submits payment")
    Rel(platform, issuer, "Requests authorization")
    Rel(platform, bank, "Initiates settlement")
```

---

## 3. Onboarding & Runbooks

### 3.1 Runbook Template

Runbooks must be executable by someone unfamiliar with the system — including an AI agent. Each step is self-contained.

```markdown
# Runbook: Deploy to Production

## Trigger
Use this runbook when deploying a new release to the production environment.

## Prerequisites
Confirm all of the following before starting:
- [ ] PR merged to `main`
- [ ] CI pipeline green on commit to deploy
- [ ] Release tag created (`vX.Y.Z`)
- [ ] On-call engineer notified

## Steps

### 1. Create deployment
```bash
./scripts/deploy.sh --env production --version vX.Y.Z
```
**Expected output:** `Deployment initiated. ID: dep_XXXX`  
**If this fails:** See [Troubleshooting](#troubleshooting)

### 2. Monitor rollout
Check status every 2 minutes until complete:
```bash
./scripts/status.sh --id dep_XXXX
```
**Success state:** `status: complete, healthy: true`  
**Timeout:** Escalate after 15 minutes — see [Escalation](../escalation.md)

## Rollback
If deployment fails at any step:
```bash
./scripts/rollback.sh --env production
```

## Troubleshooting

| Symptom | Likely Cause | Action |
|---|---|---|
| `Error: auth_failed` | Expired deployment credentials | Run `./scripts/refresh-creds.sh` then retry |
| Pods not starting | Image pull failure | Check registry access — see [Registry Setup](../setup/registry.md) |
| `Error: health check timeout` | Slow application startup | Wait 5 minutes, re-run status check |
```

---

## 4. Business Requirements

### 4.1 Structure Requirements as Testable Statements

LLMs can only verify code against requirements that are precise and unambiguous. Vague prose cannot be used for code review or test generation.

```markdown
# Business Requirement: Payment Retry Logic

## Requirement ID
BR-PAY-007

## Summary
Failed payments must be automatically retried with exponential backoff.

## Rules

| Rule ID | Statement | Condition |
|---|---|---|
| BR-PAY-007-1 | A failed payment MUST be retried at most 3 times | Always |
| BR-PAY-007-2 | Retry interval MUST double after each attempt: 1 min, 2 min, 4 min | Always |
| BR-PAY-007-3 | Retries MUST NOT occur for `payment_declined` errors | Error = `payment_declined` |
| BR-PAY-007-4 | The customer MUST be notified after the final failed retry | After 3rd failure |

## Acceptance Criteria
- [ ] Given a `network_timeout` error, the system retries after 1 minute
- [ ] Given 3 consecutive failures, no further retries are attempted
- [ ] Given a `payment_declined` error, no retry is attempted
- [ ] Given a 3rd failure, a customer notification is sent within 60 seconds

## Related
- [POST /payments](../api/endpoints/payments-post.md)
- [ADR-003: Retry strategy](../architecture/decisions/003-retry-strategy.md)
```

---

## 5. Code-Level Documentation

### 5.1 Inline Comments

- Comment *why*, not *what*. The code shows what. Comments explain intent, constraints, and non-obvious decisions.
- Reference requirement IDs: `// BR-PAY-007: max 3 retries with exponential backoff`
- Flag known limitations: `// NOTE: not thread-safe — caller must hold mutex`

### 5.2 Function/Method Docstrings

```typescript
/**
 * Initiates a payment authorization request with the card issuer.
 *
 * @param methodId - UUID of a stored, active PaymentMethod
 * @param amount   - Amount in smallest currency unit (e.g. 100 = €1.00 for EUR)
 * @param currency - ISO 4217 currency code (e.g. "EUR", "USD")
 * @returns PaymentIntent with initial status of "pending" or "authorized"
 * @throws {PaymentDeclinedError} Issuer declined — do not retry (BR-PAY-007-3)
 * @throws {NetworkError} Issuer unreachable — eligible for retry (BR-PAY-007)
 *
 * @see {@link https://docs.internal/api/payments POST /payments}
 */
async function authorizePayment(
  methodId: string,
  amount: number,
  currency: string
): Promise<PaymentIntent> { ... }
```

### 5.3 README.md per Package/Module

Every non-trivial subdirectory should have a `README.md`:

```markdown
# payments/

## What this module does
Handles payment authorization, capture, and refund lifecycle for the PaymentAPI.

## Key files

| File | Responsibility |
|---|---|
| `authorizer.ts` | Communicates with card issuer API |
| `retry.ts` | Implements BR-PAY-007 retry logic |
| `models.ts` | TypeScript types for the Payment domain |

## Dependencies
- `@internal/issuer-client` — Issuer API SDK
- `pg` — PostgreSQL client

## Constraints
- Do not call the issuer API directly — always use `authorizer.ts`
- Do not catch `PaymentDeclinedError` here — propagate it to the controller
```

---

## 6. SDK Documentation

AI tools frequently generate SDK usage rather than raw HTTP calls. If your SDK is undocumented or documented only in a README, AI tools will guess method signatures, parameter names, and return types — and get them wrong.

### 6.1 What to Document for Each SDK Method

Every public SDK method needs:

| Element | Why it matters for AI |
|---|---|
| Method signature with typed parameters | AI needs exact names and types — it cannot infer them from the endpoint alone |
| Return type with full schema | AI generates response-handling code from this |
| Exception/error types thrown | AI generates try/catch blocks from this |
| Required vs optional parameters | AI omits optional params that are actually required in common cases |
| Default values for optional params | AI uses wrong defaults if not stated |
| One realistic usage example per method | AI learns call patterns from examples more reliably than from descriptions |

### 6.2 Structure Per SDK Method

```markdown
### `createPaymentIntent(methodId, amount, currency, options?)`

Creates a PaymentIntent and initiates authorization. Wraps `POST /v1/payments`.

**Parameters:**

| Parameter | Type | Required | Description | Example |
|---|---|---|---|---|
| `methodId` | `string` | ✅ | ID of a stored, active PaymentMethod | `"pm_01J8X2K4N8VWXYZ"` |
| `amount` | `number` | ✅ | Amount in minor currency units (cents/pence) | `4999` |
| `currency` | `string` | ✅ | ISO 4217 currency code | `"EUR"` |
| `options.idempotencyKey` | `string` | ✅ | UUID v4 — required to prevent duplicate charges | `"a1b2c3d4-..."` |
| `options.metadata` | `Record<string, string>` | ❌ | Key-value pairs stored on the PaymentIntent | `{ orderId: "ord_123" }` |

**Returns:** `Promise<PaymentIntent>`

**Throws:**
- `PaymentDeclinedError` — issuer declined; do not retry
- `IdempotencyConflictError` — key reused with different body; do not retry
- `NetworkTimeoutError` — safe to retry with the same `idempotencyKey`

**Example:**

\`\`\`typescript
const intent = await payments.createPaymentIntent(
  "pm_01J8X2K4N8VWXYZ",
  4999,
  "EUR",
  { idempotencyKey: crypto.randomUUID() }
);

if (intent.status === "authorized") {
  await payments.capturePaymentIntent(intent.paymentId);
}
\`\`\`
```

### 6.3 Multi-Language SDK Documentation

If your SDK supports multiple languages, document each language separately — do not mix languages in the same example block. AI tools generate code in a specific language; if examples mix Python, TypeScript, and Go in the same section, the AI may generate hybrid code that compiles in none of them.

Recommended structure:

```
docs/sdk/
├── python/
│   ├── overview.md
│   ├── authentication.md
│   └── payments.md
├── typescript/
│   ├── overview.md
│   ├── authentication.md
│   └── payments.md
└── go/
    ├── overview.md
    ├── authentication.md
    └── payments.md
```

Each language directory should be a complete, self-contained reference. Do not reference "the Python equivalent" from the TypeScript docs — the AI reading the TypeScript docs may not retrieve the Python page.

---

## 7. API Versioning Strategy

APIs change. AI tools generate integrations that must keep working after changes. Undocumented or ambiguous versioning is one of the most common causes of AI-generated code that worked at one point and silently broke later.

### 7.1 Version Every Endpoint Path

Include the version in every URL in every example, every table, and every code block. Never write `/payments` when you mean `/v1/payments`.

```
✅  POST /v1/payments
❌  POST /payments
```

AI tools trained on or retrieving your docs will generate the path they see in examples. If examples omit the version prefix, generated code will omit it and fail in production.

### 7.2 Document Deprecated Fields Explicitly

Never silently remove a field from documentation. Mark deprecated fields in every location where they appear:

```markdown
| Field | Type | Required | Description |
|---|---|---|---|
| `method_id` | `string` | ✅ | ID of a stored PaymentMethod |
| ~~`card_id`~~ | ~~`string`~~ | ~~❌~~ | **Deprecated in v2. Use `method_id` instead. Removed in v3.** |
```

Add a frontmatter `deprecated_fields` key to endpoint docs that have deprecated fields:

```yaml
deprecated_fields:
  - name: card_id
    removed_in: v3
    replacement: method_id
```

### 7.3 Version Migration Guides

Every breaking change between versions needs a dedicated migration guide. The guide must be co-located with the API reference, not on a separate blog post or changelog.

```
docs/api/
├── v1/
│   └── payments.md
├── v2/
│   └── payments.md
└── migrations/
    └── v1-to-v2.md     ← required for every breaking change
```

The migration guide must document:

- What changed (field renames, removed fields, new required fields)
- Why it changed (one sentence — this helps AI tools generate correct explanatory comments)
- The before/after code pattern for each change
- The deadline for v1 deprecation

### 7.4 Never Mix Versions in the Same Example

If you have a v1 and v2 endpoint, never show them in the same code block or the same request/response example. AI tools reading a mixed example will generate code that combines both versions.

```markdown
❌  The new `method_id` field replaces the old `card_id` used in v1.

✅  **v2 only:** Use `method_id`. See the [v1→v2 migration guide](migrations/v1-to-v2.md)
    if you are upgrading from v1.
```

---

