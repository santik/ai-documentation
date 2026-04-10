---
title: "Writing & Content Rules"
doc_type: guide
status: draft
last_updated: 2026-04-10
parent: "[AI-Readable Documentation Best Practices](../ai-docs-best-practices.md)"
---

> **Guide:** [Index](README.md)


## 1. Text & Prose Guidelines

### 1.1 Writing Style

**DO:**
- Keep sentences direct — **prefer 15–25 words; avoid sentences over 35 words.** Long sentences are harder to chunk cleanly and harder to read.
- Use active voice: *"The service authenticates the user"* not *"The user is authenticated by the service."*
- Define acronyms on first use: *"Application Programming Interface (API)"*
- Use a **single canonical term** for every concept throughout prose. Avoid ambiguous alternatives that refer to the same thing by a different name — "payment option", "billing method", and "charge object" all cause retrieval failures when your canonical term is `PaymentMethod`. Three acceptable variations:
  - **Lowercase prose form**: `` `PaymentIntent` `` → "a payment intent" (lowercase, no backticks) is acceptable in flowing prose after the term is established
  - **Contextual shorthand**: "the payment" is acceptable as a pronoun-like shorthand immediately after "the PaymentIntent" in the same sentence or paragraph — but never across sections, where the chunk boundary may strip that context
  - **`llms.txt` blockquote only**: synonym variants (e.g. "billing", "checkout", "payment gateway") belong in the `llms.txt` opening blockquote for search discoverability (see section [21](04-governance.md)) — never in prose documentation
- Use second-person ("you") for procedural content: "Navigate to Settings > Webhooks."
- **Keep each section to roughly 300–500 tokens** (approximately 225–375 words). Most embedding models use chunk windows in this range; sections significantly longer risk being split at arbitrary boundaries, separating related facts. The exact right size depends on your RAG configuration — if you know your chunk window, target staying within it. When in doubt, err shorter and use sub-sections.
- **Keep related information physically close.** Put constraints, caveats, and context in the same paragraph as the statement they qualify — not in a later section.

**DON'T:**
- Use vague references: *"as mentioned above"*, *"see the previous section"*, *"this"* without a clear antecedent.
- Write walls of text. If a paragraph exceeds 5 lines, restructure it.
- Use idioms or metaphors.
- Use ambiguous quantifiers: *"some"*, *"many"*, *"a few"* — be specific.
- Write robotic or overly formal prose. Natural, human writing is easier for LLMs to interpret.

### 1.2 The Proximity Principle

This is one of the most impactful and least obvious rules. Because chunk boundaries cannot be perfectly predicted, **the closer related information is in the source text, the more likely it stays together after chunking**.

❌ **Fragile — related facts are separated:**

```
Authentication tokens expire after 24 hours by default.

The system provides several configuration options for different environments.

When implementing the login flow, ensure you handle this appropriately.
```

When this gets chunked, the middle sentence may cause a split. The final sentence — "handle this appropriately" — loses all context about what "this" is.

✅ **Robust — related facts are co-located:**

```
Authentication tokens expire after 24 hours by default. When implementing
the login flow, ensure you handle token expiration by refreshing tokens
before the 24-hour limit or implementing error handling for expired token responses.

The system provides several configuration options for different environments,
including custom token expiration periods.
```

### 1.3 Glossary

Every repository must have a `docs/glossary.md`. This is the single source of truth for terminology.

```markdown
# Glossary

## PaymentMethod
A stored representation of a user's payment instrument (credit card, bank account, or wallet).  
**Type:** Object  
**See also:** `PaymentIntent`, `Charge`  
**Used in:** [Payment Flow](../business/requirements/payment-flow.md), [POST /payments](../api/endpoints/payments-post.md)

## Idempotency Key
A client-generated unique string that prevents duplicate operations if a request is retried.  
**Type:** `string (UUID v4)`  
**Required for:** `POST /payments`, `POST /refunds`
```

### 1.4 FAQs

Add a FAQ section to complex documents — Q&A format is one of the most reliably retrieved formats by LLMs.

- Include 5–10 questions per document where appropriate.
- Source questions from real developer questions and support tickets.
- Each FAQ must be **self-contained** — answerable without reading the rest of the document.
- Keep answers direct and concise.

```markdown
## FAQ

### What happens if I submit a payment request without an Idempotency-Key header?
The API returns a `400` error with code `missing_idempotency_key`. All `POST /payments` requests require this header.

### Can I use the same Idempotency-Key for different payment amounts?
No. Reusing an Idempotency-Key with a different request body returns a `409` error with code `idempotency_conflict`.
```

---

## 2. Headings & Hierarchy

### 2.1 Rules

- Use **one `H1` per file** — the document title.
- Use **`H2` for major sections**, `H3` for subsections, `H4` sparingly.
- **Number top-level sections** (`## 1. Overview`, `## 2. Authentication`) — makes cross-referencing unambiguous.
- **Every heading must be a complete, descriptive phrase.** `## Error Handling` ✅ — `## Errors` ⚠️ — `## Overview` ❌ (unless scoped: `## PaymentAPI Overview` ✅)
- **Never repeat the same heading** within a document.
- Add a **summary sentence** immediately after each `H2`, before any subsections.
- **Include your product or feature name in headings** where the section could be ambiguous without it.

### 2.2 Semantic Discoverability

LLMs find content by matching user queries to section content. If a chunk does not contain the terms a user will search for, it will not be retrieved — even if it contains the right answer.

❌ Generic heading — poor retrieval:
```markdown
## Configure timeouts

Configure custom timeout settings and retry logic for improved reliability.
```

✅ Product-specific heading — better retrieval:
```markdown
## Configure PaymentAPI timeouts

Configure custom PaymentAPI timeout settings and retry logic for improved reliability in production environments.
```

---

## 3. JSON Examples, Schemas & OpenAPI Specs

JSON and OpenAPI are among the most LLM-friendly formats in your documentation — they are structured, typed, and machine-readable by design. Done right, they are the single most powerful input for Copilot code generation. Done poorly (missing descriptions, no examples, inconsistent naming), they actively mislead LLMs.

### 3.1 JSON Examples — Rules

Every JSON example in your documentation must follow these rules:

- **Use realistic values, not placeholders.** `"EUR"` not `"string"`. `"pm_01J8X2K4N..."` not `"id"`. LLMs learn from examples — placeholder values teach wrong patterns.
- **Always include the full object structure**, not a partial snippet. A chunk containing a partial JSON object is ambiguous — LLMs may hallucinate the missing fields.
- **Always specify the language tag** on code fences: ` ```json ` not ` ``` `. This tells LLMs (and syntax highlighters) the content is JSON.
- **Add a caption or intro sentence** before every JSON block explaining what it represents and in what context it appears.
- **Show both request and response examples** for every API interaction — never just one side.
- **Show error response examples** alongside success examples. LLMs generating error-handling code need to know the exact error shape.

**Full request + response + error example:**

```markdown
### Example: Create Payment

**Request headers:**

```
Idempotency-Key: a1b2c3d4-e5f6-7890-abcd-ef1234567890
Authorization: Bearer eyJhbGci...
```

**Request body:**

```json
{
  "amount": 4999,
  "currency": "EUR",
  "method_id": "pm_01J8X2K4N8VWXYZ"
}
```

**Success response (200):**

```json
{
  "payment_id": "pay_01J8Z9K4M2QRSTU",
  "status": "authorized",
  "amount": 4999,
  "currency": "EUR",
  "created_at": "2024-11-01T14:32:00Z"
}
```

**Error response (402 — payment_declined):**

```json
{
  "error": {
    "code": "payment_declined",
    "message": "The card issuer declined this payment.",
    "retryable": false,
    "details": {
      "decline_code": "insufficient_funds"
    }
  }
}
```
```

### 3.2 JSON Schema — Rules

JSON Schema is the most LLM-readable way to define data structures. Use it for all persistent object types (request bodies, response objects, webhook payloads, database entities).

**Required fields on every property:**

| Field | Why Required |
|---|---|
| `type` | Without a type, LLMs cannot generate correct code |
| `description` | The primary way LLMs understand what a field means |
| `example` or `examples` | Teaches LLMs correct values; prevents placeholder hallucination |
| `required` array | LLMs generating API calls must know which fields are mandatory |

**Complete schema example:**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "PaymentMethod",
  "description": "A stored representation of a user's payment instrument. Used in POST /payments as the method_id field.",
  "type": "object",
  "required": ["id", "type", "currency", "status"],
  "properties": {
    "id": {
      "type": "string",
      "pattern": "^pm_[A-Za-z0-9]+$",
      "description": "Unique identifier for this PaymentMethod. Prefix: pm_ followed by an alphanumeric string.",
      "example": "pm_01J8X2K4N8VWXYZ"
    },
    "type": {
      "type": "string",
      "enum": ["card", "bank_account", "wallet"],
      "description": "Payment instrument type. Determines which additional fields are present.",
      "example": "card"
    },
    "currency": {
      "type": "string",
      "pattern": "^[A-Z]{3}$",
      "description": "ISO 4217 currency code. Must match the currency used at PaymentMethod creation.",
      "example": "EUR"
    },
    "status": {
      "type": "string",
      "enum": ["active", "expired", "cancelled"],
      "description": "Current status of the PaymentMethod. Only active methods can be used in POST /payments.",
      "example": "active"
    },
    "last_four": {
      "type": "string",
      "pattern": "^[0-9]{4}$",
      "description": "Last four digits of the card number. Present only when type is 'card'.",
      "example": "4242"
    }
  }
}
```

**Schema placement rules:**
- Store schemas as standalone `.json` files in `docs/schemas/` and reference them from endpoint docs and Markdown tables.
- Embed the schema (or a link to it) directly in the endpoint doc that uses it — do not require readers to navigate separately.
- The `title` and `description` at the schema root are read by LLMs first — they must be accurate and complete.

### 3.3 Markdown Field Tables — Companion to JSON Schema

Use a Markdown table as a human-scannable companion to the JSON Schema. The table and the schema must always agree.

| Field | Type | Required | Description | Example |
|-------|------|----------|-------------|---------|
| `id` | `string (prefix: pm_)` | ✅ | Unique PaymentMethod identifier | `"pm_01J8X2K4N..."` |
| `type` | `enum: card, bank_account, wallet` | ✅ | Instrument type — determines additional fields | `"card"` |
| `currency` | `string (ISO 4217)` | ✅ | 3-letter currency code, set at creation | `"EUR"` |
| `status` | `enum: active, expired, cancelled` | ✅ | Only `active` methods usable in payments | `"active"` |
| `last_four` | `string (4 digits)` | ❌ | Last 4 card digits. Present only when `type: card` | `"4242"` |

### 3.4 OpenAPI Specifications

OpenAPI (formerly Swagger) is the standard for machine-readable API contracts. It is one of the highest-value inputs for LLM-powered developer tools — Copilot, API clients, and test generators all consume it. Quality here has an outsized impact.

#### 3.4.1 File Location & Format

- Store the spec at `docs/api/openapi.yaml` (YAML preferred over JSON for readability and comments).
- Reference it from `README.md`, `llms.txt`, and `.github/copilot-instructions.md`.
- Keep it in the repo — not only on a hosted portal. Copilot can read files in the workspace; it cannot read external portals.

```
docs/
└── api/
    ├── openapi.yaml          ← primary spec
    ├── openapi.json          ← generated JSON version (optional, for tooling)
    └── overview.md           ← narrative companion
```

#### 3.4.2 Info Object — LLMs Read This First

The `info` block is what LLMs use to orient themselves before reading any endpoint. Make it complete.

```yaml
openapi: "3.1.0"
info:
  title: PaymentAPI
  version: "2.0"
  description: |
    REST API for payment authorization, capture, and refund.
    
    ## Authentication
    All requests require a Bearer token in the Authorization header.
    Obtain tokens via POST /auth/token. Tokens expire after 1 hour.
    
    ## Idempotency
    All POST endpoints require an Idempotency-Key header (UUID v4).
    Reusing a key with a different request body returns 409.
    
    ## Error Format
    All errors return a JSON object with three fields:
    { "code": "string", "message": "string", "retryable": boolean }
    The `code` field is a machine-readable string (e.g. `payment_declined`).
    The `retryable` field indicates whether the same request may be retried safely.
    
    ## Rate Limits
    1,000 requests/hour per API key. Headers: X-RateLimit-Remaining, X-RateLimit-Reset.
  contact:
    name: Payments Team
    email: payments-eng@example.com
  x-llms-hint: |
    Key concepts: PaymentMethod (stored card/account), PaymentIntent (authorization attempt),
    Charge (captured payment). Always check PaymentMethod.status === "active" before use.
```

The `x-llms-hint` extension field is a community convention — not part of the official OpenAPI specification — for embedding LLM-specific context that does not fit standard OpenAPI fields. It was popularised through the OpenAPI + LLM tooling community as a pragmatic way to add machine-readable hints for AI code generators. Because it is a custom extension (`x-` prefix), it is ignored by standard OpenAPI validators and tools. Use it for domain concepts, critical gotchas, and usage patterns that LLMs need but humans typically infer from context.

#### 3.4.3 Endpoint Descriptions — The Most Impactful Field

The `description` field on each operation is the primary source of context for LLMs. Treat it as a mini-document.

❌ Minimal — LLM has no context for when or how to use this:
```yaml
paths:
  /payments:
    post:
      summary: Create payment
      description: Creates a payment.
```

✅ Complete — LLM can generate correct usage code:
```yaml
paths:
  /payments:
    post:
      operationId: createPayment
      summary: Create and authorize a payment
      description: |
        Creates a new PaymentIntent and initiates authorization with the card issuer.
        
        The PaymentMethod referenced by method_id must have status: active.
        Use GET /payment-methods/{id} to verify status before calling this endpoint.
        
        This endpoint is idempotent. Supply the same Idempotency-Key to safely retry
        on network failure. Do NOT retry on payment_declined (402) — the issuer has
        already made a decision.
        
        On success, the payment starts in status: pending and transitions to
        authorized or declined asynchronously. Subscribe to the payment.authorized
        and payment.declined webhook events to receive the final status.
      tags: [Payments]
```

#### 3.4.4 Parameters & Request Bodies — Every Field Must Be Documented

```yaml
requestBody:
  required: true
  content:
    application/json:
      schema:
        type: object
        required: [amount, currency, method_id]
        properties:
          amount:
            type: integer
            description: |
              Payment amount in the smallest currency unit.
              For EUR and USD this is cents: 4999 = €49.99 or $49.99.
              Must be greater than 0.
            minimum: 1
            example: 4999
          currency:
            type: string
            pattern: "^[A-Z]{3}$"
            description: ISO 4217 currency code. Must match the PaymentMethod currency.
            example: EUR
          method_id:
            type: string
            description: |
              ID of the PaymentMethod to charge. Must have status: active.
              Obtain active method IDs from GET /payment-methods.
            example: pm_01J8X2K4N8VWXYZ
      examples:
        card_payment_eur:
          summary: Standard card payment in EUR
          value:
            amount: 4999
            currency: EUR
            method_id: pm_01J8X2K4N8VWXYZ
        minimum_payment:
          summary: Minimum valid payment
          value:
            amount: 1
            currency: USD
            method_id: pm_01J8X2K4NABC123
```

#### 3.4.5 Response Objects — Document All Status Codes

```yaml
responses:
  "200":
    description: Payment created and authorization initiated.
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/PaymentIntent'
        example:
          payment_id: pay_01J8Z9K4M2QRSTU
          status: authorized
          amount: 4999
          currency: EUR
          created_at: "2024-11-01T14:32:00Z"
  "402":
    description: |
      Payment declined by the card issuer.
      Do not retry — the issuer has made a final decision.
      Prompt the user to use a different payment method.
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Error'
        example:
          error:
            code: payment_declined
            message: The card issuer declined this payment.
            retryable: false
            details:
              decline_code: insufficient_funds
  "409":
    description: |
      Idempotency conflict. The supplied Idempotency-Key was previously used
      with a different request body. Do not retry with the same key.
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Error'
        example:
          error:
            code: idempotency_conflict
            message: This Idempotency-Key was used with a different request body.
            retryable: false
```

#### 3.4.6 Components — Reusable Schemas with Full Descriptions

Define all reusable schemas in `components/schemas`. Every schema needs a description at the root level explaining what it represents and where it is used.

```yaml
components:
  schemas:
    PaymentIntent:
      description: |
        Represents a payment authorization attempt. Created by POST /payments.
        Status transitions: pending → authorized | declined → captured | cancelled → refunded.
      type: object
      required: [payment_id, status, amount, currency, created_at]
      properties:
        payment_id:
          type: string
          description: Unique identifier. Prefix pay_. Use in GET /payments/{id} and webhook payloads.
          example: pay_01J8Z9K4M2QRSTU
        status:
          type: string
          enum: [pending, authorized, declined, captured, cancelled, refunded]
          description: Current payment status. See Payment Status Lifecycle diagram.
          example: authorized
    Error:
      description: |
        Standard error response returned by all PaymentAPI endpoints on 4xx and 5xx status codes.
        Use the `code` field for error handling logic. Use `retryable` to decide whether to retry.
      type: object
      required: [error]
      properties:
        error:
          type: object
          required: [code, message, retryable]
          properties:
            code:
              type: string
              description: Machine-readable error code. Use this for error handling logic, not the message field.
              example: payment_declined
            message:
              type: string
              description: Human-readable error description. Do not parse this field programmatically.
              example: The card issuer declined this payment.
            retryable:
              type: boolean
              description: |
                Whether the request can be safely retried with the same Idempotency-Key.
                false for payment_declined and idempotency_conflict.
                true for network_timeout and server_error (5xx).
              example: false
```

#### 3.4.7 Webhooks — Document as First-Class API Consumers

Webhook payloads are often underdocumented — they are not request bodies, so they are easy to overlook. LLMs generating event handlers need the same level of documentation as request/response schemas.

```yaml
webhooks:
  payment.authorized:
    post:
      summary: Payment authorized
      description: |
        Sent when a PaymentIntent transitions to status: authorized.
        This is the primary signal to fulfil an order or provision access.
        
        Retry policy: PaymentAPI retries up to 3 times with exponential backoff (1, 2, 4 min).
        Respond with HTTP 200 to acknowledge. Any non-200 response triggers a retry.
        
        Verify the webhook signature using the X-PaymentAPI-Signature header
        before processing. See Webhook Security docs.
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PaymentWebhookEvent'
            example:
              event_id: evt_01J9A2K4M8NOPQR
              event_type: payment.authorized
              created_at: "2024-11-01T14:32:05Z"
              data:
                payment_id: pay_01J8Z9K4M2QRSTU
                status: authorized
                amount: 4999
                currency: EUR
```

#### 3.4.8 OpenAPI Quality Rules Summary

| Rule | Why It Matters for LLMs |
|---|---|
| Every operation has `operationId` | LLMs reference operations by ID in generated code |
| Every operation has a multi-line `description` | Summary alone is insufficient for usage context |
| Every property has `type`, `description`, and `example` | Fields without these cause hallucinated values |
| All status codes documented (not just 200) | LLMs generating error handlers need the full error contract |
| Error responses use `$ref` to a shared `Error` schema | Consistent error shape trains correct handling patterns |
| `components/schemas` has root `description` on every schema | LLMs use this to understand when and how to use the type |
| Named `examples` (plural) on request bodies | Multiple examples teach diverse correct usage patterns |
| Webhooks documented at same quality level as endpoints | Event-driven code needs the same contract clarity |
| Spec stored in repo at `docs/api/openapi.yaml` | Copilot reads workspace files — not external portals |
| `x-llms-hint` extension on `info` block | Embeds LLM-specific guidance that doesn't fit standard fields |

---

## 4. Tables & Grids

### 4.1 When to Use Tables

| ✅ Good for tables | ❌ Not for tables |
|---|---|
| Field definitions with type + required + description | Sequential steps (use numbered lists) |
| Configuration options with defaults | Narrative explanations |
| Error codes with causes and remedies | Simple lists with one attribute per item |
| Comparison of components | Content where rows have unequal attributes |

### 4.2 Table Rules

- **Always include a header row** with clear, unambiguous column names.
- **First column = primary identifier** (field name, error code, component name).
- **Keep cells atomic** — one fact per cell. No paragraphs inside cells.
- **Use code formatting** (backticks) for all technical values: `string`, `true`, `404`.
- **Add an intro sentence** before every table explaining what it represents.
- **Avoid merged/spanned cells** — these break LLM and screen reader parsing.
- **Fill all cells.** Do not use `Y/N`, `—`, or emoji as cell content. Write it out.

### 4.3 When Tables Break: Use Structured Sections Instead

Standard Markdown tables (like the error code table in 7.4) are fine and should stay as tables — each row is self-contained and the meaning survives without visual layout.

The anti-pattern is a table where **meaning depends on visual structure** rather than cell content. Two specific cases:

**Case A — Mid-table group headers.** A row like `**API Limits**` spanning the full width acts as a visual section divider. When converted to plain text for chunking, it becomes an orphaned bold string with no structural relationship to the rows below it. The LLM sees a string, not a grouping.

❌ Mid-table group header — breaks on text conversion:

| Plan | Detail |
|---|---|
| Basic | 5 users, 1GB storage |
| Standard | 25 users, 10GB storage |
| **API Limits** | |
| Basic | 100 req/hr, basic endpoints |
| Standard | 1,000 req/hr, all endpoints |

When this is chunked and read as plain text, the second "Basic" and "Standard" rows have no connection to "API Limits". The grouping exists only in the visual layout — strip that, and the table is ambiguous.

**Case B — Colspan/rowspan merging.** HTML tables with `colspan` or `rowspan` collapse into flat text with no way to recover the original cell relationships. Even in Markdown, visually implied groupings (bold rows acting as sub-headers) produce the same problem.

✅ Structured subsections — self-contained, no layout dependency:

```markdown
### Basic Plan
- **Users:** 5
- **Storage:** 1GB
- **API limit:** 100 requests/hour, basic endpoints only

### Standard Plan
- **Users:** 25
- **Storage:** 10GB
- **API limit:** 1,000 requests/hour, all endpoints
```

Each subsection is a complete, independent chunk. No context is lost if it is retrieved without the others.

**The test:** cover the table with your hand and read one row aloud in isolation. If it becomes ambiguous without seeing the rows around it or the group header above it — the table has a layout dependency. Restructure it.

### 4.4 Example — Error Code Table

The following errors may be returned by the Payment API:

| Error Code | HTTP Status | Cause | Recommended Action |
|---|---|---|---|
| `payment_declined` | `402` | Card declined by issuer | Prompt user to use a different payment method |
| `insufficient_funds` | `402` | Insufficient card balance | Prompt user to top up or use another card |
| `invalid_currency` | `422` | Currency not supported | Show supported currencies from `GET /config/currencies` |
| `idempotency_conflict` | `409` | Duplicate key with different request body | Do not retry — log and alert |
| `missing_idempotency_key` | `400` | `Idempotency-Key` header absent | Add a UUID v4 `Idempotency-Key` header |

---

## 5. Diagrams & Flows

### 5.1 Diagrams-as-Code Preferred

Always use **Mermaid** (primary) or **PlantUML** (secondary) over image files (PNG, SVG, screenshots).

**Why:** Image files are opaque to LLMs. Mermaid/PlantUML source is plain text — readable, reasoned about, regenerated, and version-controlled.

### 5.2 Always Provide a Text Equivalent

Every diagram must be accompanied by a prose or numbered-list description of its content. The diagram is a visual supplement — the text carries the information for LLMs.

```markdown
## PaymentAPI Workflow

The integration follows this sequence:

1. **Authentication**: Send API credentials to `/auth/token` — receive access token
2. **Data preparation**: Format data according to the PaymentAPI schema
3. **Upload**: POST data to `/payments` with access token in header
4. **Status polling**: Poll `GET /payments/{id}` until `status: captured` or `status: declined`
5. **Error handling**: If `status: failed`, inspect `error_code` and retry if eligible per BR-PAY-007

```mermaid
sequenceDiagram
    title PaymentAPI Workflow
    ...
```
_Figure 1: Visual representation of the workflow steps above._
```

### 5.3 Diagram Types and When to Use Them

| Diagram Type | Mermaid Keyword | Use For |
|---|---|---|
| Flowchart | `flowchart LR` | Decision logic, conditional flows |
| Sequence | `sequenceDiagram` | API calls, service interactions over time |
| Entity-Relationship | `erDiagram` | Data models, database schemas |
| State | `stateDiagram-v2` | Object lifecycle, status transitions |
| C4 Context | `C4Context` | System-level architecture overview |
| Class | `classDiagram` | Code structure, domain model |

### 5.4 Diagram Rules

- **Every diagram must have a title** (use Mermaid's `title:` field or a heading above it).
- **Every diagram must have a prose or list description** — the text carries meaning for LLMs.
- **Keep diagrams focused** — one concept per diagram.
- **Node names must match the exact terms** used in prose and schemas.
- **Embed diagrams as ` ```mermaid ` code fences directly in `.md` files** — this is the most common and portable approach. For complex diagrams that are reused across multiple documents, consider storing the source as standalone `.mmd` files in `docs/architecture/diagrams/` and embedding or linking from `.md` files. This is optional; inline embedding is fine for most cases.

### 5.5 Examples

**Sequence diagram — Payment Authorization Flow:**

```mermaid
sequenceDiagram
    title Payment Authorization Flow
    actor User
    participant Client
    participant PaymentAPI
    participant Issuer

    User->>Client: Submit payment form
    Client->>PaymentAPI: POST /payments {amount, method_id}
    PaymentAPI->>Issuer: Authorize charge
    Issuer-->>PaymentAPI: Authorization result
    alt Authorized
        PaymentAPI-->>Client: 200 {payment_id, status: "authorized"}
        Client-->>User: Show success screen
    else Declined
        PaymentAPI-->>Client: 402 {error: "payment_declined"}
        Client-->>User: Show decline message
    end
```

**State diagram — Payment Status Lifecycle:**

```mermaid
stateDiagram-v2
    title Payment Status Lifecycle
    [*] --> pending: Payment created
    pending --> authorized: Issuer approves
    pending --> declined: Issuer declines
    authorized --> captured: Merchant captures
    authorized --> cancelled: Merchant cancels
    captured --> refunded: Refund issued
    captured --> [*]
    declined --> [*]
    refunded --> [*]
```

---

## 6. Images & Screenshots

### 6.1 The Core Rule: Text Carries the Meaning, Images Reinforce It

AI tools, screen readers, terminals, and developers copy-pasting into a chat window all share one limitation — they cannot see images. The surrounding prose and alt text carry the entire informational content. An image without adequate text around it is documentation with a single point of failure.

**The test:** delete the image mentally. Does the paragraph still tell the reader what to do or what is true? If yes, the image is a useful supplement. If no, the image is carrying information that belongs in prose.

```markdown
<!-- ❌ Bad — the image IS the documentation -->
See the screenshot below for configuration:
![screenshot](config.png)

<!-- ✅ Good — the text IS the documentation; the image reinforces it -->
Navigate to **Settings → API Keys → Webhooks**. Set the endpoint URL to your
server address and select the `payment.completed` and `payment.failed` events.

![Webhook configuration screen with endpoint URL field and event checkboxes
highlighted](../images/dashboard-webhook-config.png)
```

### 6.2 When Images Are Justified

Use images only when the visual content cannot be adequately represented in text or code.

| Justified | Not justified — use text or code instead |
|---|---|
| Onboarding step requiring a specific UI interaction | A table of configuration options |
| A specific error state in a visual interface | An architecture diagram (use Mermaid) |
| A third-party UI your team does not control | Your own API response (use a JSON code block) |
| A before/after UI comparison | A list of steps (use a numbered list) |
| Evidence of a state at a point in time | A data structure or schema |

### 6.3 Instructional Screenshots

Instructional screenshots guide a reader through a UI interaction. They must stay current — a stale instructional screenshot actively misleads.

**Rules:**
- Every instructional screenshot must be preceded by prose that states the action in text. The screenshot shows, the prose tells.
- Alt text must describe what is shown and what is significant — not just "screenshot of the dashboard."
- Add `screenshots_verified` to the file's frontmatter and update it whenever you verify the screenshot still matches the current UI.

```yaml
---
title: "Webhook Configuration"
status: stable
last_updated: 2026-03-13
screenshots_verified: 2026-03-13
---
```

**Alt text — before/after:**

```markdown
<!-- ❌ — describes nothing -->
![screenshot](img.png)
![Dashboard screenshot](img.png)

<!-- ✅ — describes what is shown and what matters -->
![Webhook settings page with endpoint URL field set to https://example.com/hooks
and the payment.completed event checkbox selected](../images/webhook-config.png)

![Error modal showing error code "payment_declined" and a "Try another card"
button in the lower right](../images/error-payment-declined.png)
```

### 6.4 Evidence Screenshots

Evidence screenshots document that a specific state existed at a specific point in time: a test result, an approval in a UI, a metric reading, a bug reproduction. Unlike instructional screenshots, **staleness is not a problem** — the screenshot is not supposed to reflect the current UI. It is supposed to prove that something was true at a specific moment.

The caption underneath the image is the machine-readable record. If the image is ever unavailable, the caption must still document who, what, and when.

```markdown
<!-- ✅ Self-contained evidence record -->
BR-AUTH-001 was accepted by the security review board on 2026-02-14.

![Jira ticket PAY-1234 showing status "Done" and resolution date 2026-02-14,
approved by J. Smith](../evidence/pay-1234-approval-2026-02-14.png)

*Captured: 2026-02-14 | Approver: J. Smith | Source: https://jira.example.com/browse/PAY-1234*
```

The source link is important: it allows independent verification if the screenshot is ever disputed. A PNG in a Git repo proves the file existed at a commit date, but does not prove the image content is unmodified. A link to the authoritative source system provides that verification path.

**Evidence screenshots do not need `screenshots_verified` in frontmatter** — they are permanent records, not living documentation.

### 6.5 File Storage and Naming

Store images in a predictable location relative to the documents that reference them. Use relative paths so the docs remain portable if the site URL changes.

```
docs/
├── architecture/
│   └── authentication.md          ← references ../images/auth-flow-sequence.png
├── evidence/
│   └── pay-1234-approval-2026-02-14.png
└── images/
    ├── webhook-config.png          ← instructional screenshot
    └── error-payment-declined.png  ← instructional screenshot
```

**Naming convention:**
- Instructional: `{subject}-{what-it-shows}.png` — `webhook-config.png`, `error-payment-declined.png`
- Evidence: `{id}-{what}-{YYYY-MM-DD}.png` — `pay-1234-approval-2026-02-14.png`, `br-auth-001-test-pass-2026-01-30.png`

Use kebab-case. Never use spaces or generic names (`screenshot1.png`, `image.png`).

**Reference with relative paths:**

```markdown
<!-- ✅ Relative path — portable -->
![Alt text](../images/webhook-config.png)

<!-- ❌ Absolute URL — breaks if the domain changes -->
![Alt text](https://docs.example.com/images/webhook-config.png)
```

### 6.6 Format

Use PNG for screenshots. Use SVG for icons or logos where available — SVG scales without quality loss and is smaller. Avoid JPEG for UI screenshots (compression artefacts make text illegible). Avoid GIF except for short UI interactions where motion is essential to understanding.

---

## 7. External Links

### 1.1 Never Make External Links Load-Bearing

When an AI tool retrieves a chunk containing an external link, it cannot follow that link. If the linked content is necessary to understand the current section, the section is incomplete — the link is not a substitute for stating the fact.

```markdown
<!-- ❌ The instruction depends on following the link -->
Configure webhooks as described in the
[platform repo](https://github.com/org/platform/docs/webhooks.md).

<!-- ✅ The instruction is complete; the link adds depth -->
Set the endpoint URL to your server address and select the events to subscribe to.
Full webhook options are documented in the
[platform repo](https://github.com/org/platform/docs/webhooks.md).
```

### 1.2 Descriptive Link Text

Link text must identify the destination without the reader needing to read the surrounding sentence.

```markdown
<!-- ❌ -->
See [here](https://github.com/org/platform) for details.
Click [this link](https://github.com/org/platform) to read more.

<!-- ✅ -->
See [platform repo webhook configuration](https://github.com/org/platform/docs/webhooks.md).
```

Never use "here", "this link", "click here", or "this document" as link text.

### 1.3 Cross-Repository Links — Use Stable Refs

Links to `main` or `master` in another repository point to content that can change or move at any time. Link to a tagged release or a specific commit SHA instead.

```markdown
<!-- ❌ Links to main — content may change without notice -->
[Auth service API](https://github.com/org/auth-service/blob/main/docs/api.md)

<!-- ✅ Links to a tagged release — stable -->
[Auth service API v2.1](https://github.com/org/auth-service/blob/v2.1/docs/api.md)
```

If the target repository does not use tags, use a commit SHA:

```markdown
[Auth service API](https://github.com/org/auth-service/blob/a1b2c3d4/docs/api.md)
```

Document the linked version in the surrounding prose so readers know when to update the reference:

```markdown
The following behavior is documented in the
[auth service API v2.1](https://github.com/org/auth-service/blob/v2.1/docs/api.md).
Update this link when upgrading to a newer auth service version.
```

### 1.4 Link Rot — Run a Link Checker in CI

External links break silently. A link checker run in CI catches broken links before readers encounter them.

```yaml
# .github/workflows/link-check.yml
name: Link Check
on:
  schedule:
    - cron: '0 9 * * 1'   # every Monday
  pull_request:
    paths: ['docs/**', '*.md']

jobs:
  linkcheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: lycheeverse/lychee-action@v1
        with:
          args: --verbose --no-progress 'docs/**/*.md' '*.md'
```

Run it on pull requests to catch broken links before merge, and on a weekly schedule to catch links that broke after merge.

### 1.5 Internal Cross-Document Links

Links within the same repository use relative paths. Absolute URLs break when the repo is cloned, forked, or the docs site URL changes.

```markdown
<!-- ❌ Absolute URL — breaks on clone or domain change -->
[Authentication](https://docs.example.com/architecture/auth.md)

<!-- ✅ Relative path — always works -->
[Authentication](../architecture/auth.md)
```

The same rule applies to images (see section 9).

---


