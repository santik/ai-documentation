---
title: "Foundation"
doc_type: guide
status: draft
last_updated: 2026-04-10
parent: "[AI-Readable Documentation Best Practices](../ai-docs-best-practices.md)"
---

> **Guide:** [Index](README.md)


## 1. Why AI-Readable Documentation Matters

Modern developer workflows increasingly route through AI tools before reaching documentation directly. A developer hitting a bug no longer necessarily searches your docs — they ask GitHub Copilot, Cursor, or an internal AI assistant. That tool reads your documentation on their behalf and generates an answer or a code snippet.

The AI tools that read your documentation include:

- **GitHub Copilot** — reads repo docs, READMEs, and inline comments to suggest code
- **Cursor** — uses workspace context including Markdown docs to answer questions and generate code
- **Internal RAG systems** — ingest your entire doc corpus and answer developer queries at scale
- **AI coding assistants** (Claude, ChatGPT, Gemini) — read pasted or linked docs to help with integration tasks
- **LLM crawlers** (Perplexity, ChatGPT Browse) — index public documentation for AI-powered search

If your documentation is ambiguous, inconsistent, or poorly structured, these tools will generate incorrect implementations — wrong parameter names, missing authentication headers, incorrect error handling — and developers will ship those mistakes without realizing the docs were the source of the error.

### 1.0 The core philosophy

**AI-readable documentation is simply good documentation.** The goal is not to write for machines — it is to write clearly enough that both humans and machines can understand it. Every recommendation in this guide — short sections, explicit relationships, consistent terminology, realistic examples — makes documentation better for human readers too. If a section is confusing to an LLM, it is almost certainly confusing to a new team member as well. Fix it once; both benefit.

### 1.1 How LLMs actually consume your documentation

When GitHub Copilot or any RAG-based AI system reads your documentation, it does **not** read it the way a human does — linearly, with memory of the whole document. Instead:

1. **Ingestion**: Your content is split into chunks (smaller sections) and stored in a vector database.
2. **Query**: When a developer asks a question, the system searches for chunks whose content semantically matches the query.
3. **Retrieval**: The most relevant chunks are returned — not the full document, not in original order.
4. **Generation**: The LLM uses those chunks as context to produce a response.

**Human reading model vs AI reading model:**

A human reads a document start-to-finish, builds up context, and remembers what came before. An AI retrieval system picks up disconnected fragments and must reconstruct meaning from them alone.

```
Human reads:    [Intro] → [Section 1] → [Section 2] → [Section 3] → [Conclusion]
                ← full context maintained throughout →

AI retrieves:   [Section 2 chunk]          ← no memory of Intro or Section 1
                [Section 3 chunk]          ← no memory of Section 2
                [Some subsection chunk]    ← retrieved in isolation
                ← each chunk must stand alone →
```

**What this means concretely:** If Section 2 says "use the token from the previous step" and the chunk for Section 2 is retrieved without Section 1, the AI has no idea what token is meant. The instruction must be self-contained: "use the Bearer token obtained from `POST /auth/token`."

**RAG chunk mechanics — what your writing must account for:**

- **Chunk size**: Most embedding models split content into chunks of 300–500 tokens. A section longer than this will be split — possibly mid-sentence or mid-table.
- **Overlap**: Some RAG systems add token overlap between adjacent chunks to preserve context across splits. You cannot rely on this being configured.
- **Semantic independence**: Each chunk is scored against the user's query independently. A chunk that lacks the key terms will not be retrieved even if it contains the right answer.
- **Heading anchoring**: Many chunking strategies use headings as split points. A strong, descriptive heading increases the chance that the right chunk is retrieved for the right query.
- **No cross-chunk inference**: The LLM generating the final answer sees only the retrieved chunks. It cannot follow a "see section 4" reference — that section is not in its context unless it was also retrieved.

This has concrete consequences for how you write:

| LLM behavior | What it means for your docs |
|---|---|
| Processes chunks, not full documents | Each section must be self-contained and meaningful in isolation |
| Matches queries to content semantically | Use the exact terms users and developers will search for |
| May fail to infer unstated relationships reliably | State relationships explicitly — never rely on "as mentioned above" |
| Cannot assume prior knowledge | Define prerequisites within each procedural section |
| Loses visual layout during conversion | Never embed critical information in merged tables, position-dependent layouts, or images |

> **The core insight:** If a section becomes unclear when read in isolation — stripped of the sections before and after it — it will cause poor AI answers. Fix it so it stands alone.

### 1.2 The trust principle

The most important property of internal documentation is **trust**. If developers don't trust the docs are accurate and current, they won't read them — and they won't maintain them. The cycle compounds: bad docs → no trust → no maintenance → worse docs.

AI-readable docs are not a separate concern from trustworthy docs. They are the same thing. Clear, self-contained, explicitly structured content with ownership and status metadata is what both LLMs and humans need.

### 1.3 Use AI to validate your docs

Treat LLMs as a smoke-test for documentation quality:

- After writing a section, ask GitHub Copilot or Claude to answer a question the section should answer. If the response is wrong or incomplete, the documentation is ambiguous.
- Write functional test prompts for your API — phrases a developer would naturally type — and verify Copilot can navigate the API correctly from your docs alone.
- **If an AI cannot figure out how your API works from your documentation, neither can your users.**

### 1.4 Bad vs Good Documentation — Before/After

The difference between AI-readable and AI-hostile documentation is not length — it is specificity, completeness, and self-containment. The following example shows the same endpoint documented two ways.

❌ **Bad — vague, incomplete, context-dependent:**

```markdown
## Create a payment

POST /payment

Send card details. Returns a payment object.

Errors: 400, 402, 500
```

What goes wrong when an AI reads this:
- "Send card details" — no schema, no field names, no types. The AI will guess field names and get them wrong.
- `/payment` — no version prefix. The AI may generate `/v1/payment`, `/api/payment`, or `/payments`.
- No authentication — the AI will omit the required `Authorization` header.
- "Returns a payment object" — no fields, no types. The AI cannot generate correct response handling code.
- "Errors: 400, 402, 500" — no error schema, no `code` values, no retry guidance.

✅ **Good — specific, complete, self-contained:**

```markdown
## Create PaymentIntent

Creates a PaymentIntent representing a single payment authorization attempt.
Requires a Bearer token in the `Authorization` header and an `Idempotency-Key` header
to prevent duplicate charges on retry.

**Endpoint:** `POST /v1/payments`

**Required headers:**

| Header | Value |
|---|---|
| `Authorization` | `Bearer {token}` — obtain from `POST /auth/token` |
| `Idempotency-Key` | UUID v4 — reusing a key with a different body returns `409` |

**Request body:**

| Field | Type | Required | Description | Example |
|---|---|---|---|---|
| `amount` | integer | ✅ | Amount in minor currency units (e.g. cents) | `4999` |
| `currency` | string | ✅ | ISO 4217 code | `"EUR"` |
| `method_id` | string | ✅ | ID of a stored, active PaymentMethod | `"pm_01J8X2K4N8VWXYZ"` |

**Success response (200):**

\`\`\`json
{
"payment_id": "pay_01J8Z9K4M2QRSTU",
"status": "authorized",
"amount": 4999,
"currency": "EUR",
"created_at": "2026-01-15T09:32:00Z"
}
\`\`\`

**Error response (402 — card declined):**

\`\`\`json
{
"error": {
"code": "payment_declined",
"message": "The card issuer declined this payment.",
"retryable": false
}
}
\`\`\`
```

The good version is longer — but every additional line prevents a class of AI-generated bugs.

### 1.5 Common AI Failure Modes Caused by Poor Documentation

Understanding why AI tools produce wrong output helps you prioritize what to fix. These are the most common failure patterns and their documentation root causes.

| AI mistake | Root cause in documentation |
|---|---|
| Uses deprecated field names (e.g. `card_id` instead of `method_id`) | Old and new field names both appear in docs without clear deprecation markers |
| Omits required authentication header | Auth requirements documented in a separate page, not co-located with endpoint |
| Uses wrong endpoint path (e.g. `/payment` instead of `/v1/payments`) | Version prefix undocumented or inconsistent across examples |
| Sends idempotency key in the request body instead of as a header | Mixed examples — body and header versions both appear in different sections |
| Generates incorrect error handling (catches wrong status codes) | Error codes listed without schema; retryable vs non-retryable not distinguished |
| Paginates incorrectly (missing `cursor`, wrong `limit` default) | Pagination mechanics described in a global section, not repeated at endpoint level |
| Uses wrong units (e.g. `49.99` instead of `4999` for EUR amount) | Units stated in prose once, not in the field description or example value |
| Generates SDK call with wrong method signature | SDK docs exist only in README; parameter types and defaults not documented |
| Retries non-retryable errors (e.g. `payment_declined`) | `retryable` field not documented; retry guidance not co-located with error codes |
| Mixes v1 and v2 API calls in the same integration | Version differences not clearly marked; migration guide not linked from v1 docs |

Each row in this table maps to a specific rule elsewhere in this guide. These are not theoretical — they are the failure modes this guide is designed to prevent.

---

## 2. Core Principles

These principles apply to every documentation type. Everything else in this guide is a specific application of these.

| # | Principle | Why it matters for LLMs |
|---|---|---|
| 1 | **Explicit over implicit** | LLMs cannot infer unstated context the way a domain expert can |
| 2 | **Self-contained sections** | LLMs receive chunks, not full documents — each section must make sense alone |
| 3 | **Consistent terminology** | Use the exact same term for every concept, everywhere. Synonyms cause retrieval failures |
| 4 | **Proximity of related facts** | Keep related information in the same paragraph — chunk boundaries are unpredictable |
| 5 | **Structure over prose** | Structured content is predictably parseable; dense prose requires interpretation |
| 6 | **Machine-readable relationships** | Use explicit links and IDs — never rely on positional context |
| 7 | **Text over visuals for critical info** | Images are opaque to LLMs; diagrams-as-code and text equivalents are readable |
| 8 | **Human-first writing** | Natural, clear prose is easier for LLMs to parse than robotic, over-formal text |

---

## 3. File & Repository Structure

### 3.1 Choosing a Structure

There is no single correct way to organise documentation. The right structure depends on the type of project, the size of the team, and what already exists. Three well-established approaches are worth knowing:

**Diátaxis** ([diataxis.eu](https://diataxis.eu)) — organises all documentation into four types based on what the reader is trying to do:

| Type | Purpose | Examples |
|---|---|---|
| Tutorials | Learning-oriented — guide a beginner through a task | "Getting started with payments" |
| How-to guides | Task-oriented — solve a specific problem | "How to handle payment_declined errors" |
| Reference | Information-oriented — describe the system accurately | API endpoint docs, schemas, error codes |
| Explanation | Understanding-oriented — discuss concepts and decisions | Architecture overviews, ADRs |

Diátaxis is the most principled approach for public-facing or product documentation. It prevents the common failure mode where tutorials, reference, and rationale are mixed into the same page.

**Docs-as-code conventions** — used by most open source projects and developer tools (Docusaurus, MkDocs, Sphinx). The common pattern:

```
docs/
├── guide/          # tutorials and getting-started content
├── reference/      # API and schema reference
├── concepts/       # explanations and architecture
└── contributing/   # contributor-facing docs
```

This maps loosely to Diátaxis but is less strict. It works well when documentation is generated or published to a site.

**GitHub repository conventions** — the minimal structure used by most repositories regardless of size:

```
README.md           # project overview and quick start
ARCHITECTURE.md     # system design overview (optional)
CONTRIBUTING.md     # contributor guide (optional)
docs/               # everything else
```

GitHub Copilot, Cursor, and similar tools read `README.md` and files under `docs/` automatically. This is the lowest-friction starting point for repositories that do not need a full documentation site.

**For a documentation-only repository** (this guide's primary use case) — structure by document type, mirroring the Diátaxis types without the site tooling overhead:

```
docs/
├── index.md            # navigation index for AI tools (see §22)
├── glossary.md         # canonical terminology
├── architecture/       # system design and ADRs
├── requirements/       # business requirements
├── runbooks/           # operational procedures
├── reference/          # API and schema reference
└── .github/
    └── copilot-instructions.md
```

Whichever structure you choose, the rules in §3.2 apply regardless.

### 3.2 Rules

- **One concern per file.** Don't mix API docs with architecture decisions.
- **Filenames are semantic.** Use `kebab-case`, descriptive nouns: `payment-flow.md` not `doc3.md`.
- **Always have a `README.md` at repo root** that links to all major doc sections.
- **Use a `docs/` directory** — not scattered markdown files at root level.
- **Create a `.github/copilot-instructions.md`** — GitHub Copilot reads this as persistent repo-level context.
- **Prefer Markdown and HTML over PDF.** PDFs have complex visual layouts that degrade machine parsing significantly.

### 3.3 `copilot-instructions.md` — Full Template

GitHub Copilot reads `.github/copilot-instructions.md` automatically for every request in the repository. This file is the single most impactful documentation investment you can make for AI-assisted development: it establishes the vocabulary, constraints, and conventions Copilot needs before it generates a single line of code.

**Design principles for this file:**
- Every section must be self-contained — Copilot may read it as an isolated chunk
- Use explicit, canonical terms — the terms you define here are the terms Copilot will use in generated code and comments
- Keep each section under 400 tokens — this file is injected into Copilot's context window on every request; bloat crowds out your actual code
- Prefer lists and tables over prose — Copilot extracts structured facts more reliably than narrative paragraphs
- Update it when APIs, schemas, or conventions change — stale instructions are worse than none

The annotated template below is designed to be copied directly into `.github/copilot-instructions.md` and filled in. Comments (`<!-- -->`) explain the intent of each block and should be removed from the final file.

```markdown
# Copilot Instructions

<!-- ============================================================
  SECTION 1: PROJECT OVERVIEW
  What Copilot reads first. 2–4 sentences maximum.
  State: what the system does, its primary API surface,
  and one critical constraint Copilot must never violate.
  ============================================================ -->

## Project Overview

This repository contains [SYSTEM NAME] — [one sentence: what it does].
The primary API is a REST API versioned at `/v1/`. All external integrations
use the TypeScript SDK in `packages/sdk/`. The Python SDK in `packages/sdk-python/`
is a thin wrapper around the same REST API.

**Critical constraint:** Never generate code that calls the issuer API directly.
All payment operations must go through `packages/sdk/src/payments/authorizer.ts`.

<!-- ============================================================
  SECTION 2: CANONICAL TERMINOLOGY
  The most important section for code quality. Define every
  domain term Copilot must use consistently. Use the exact
  casing and format you want to appear in generated code.

  Rule: if a term is defined here, Copilot must use this form
  in variable names, comments, error messages, and log lines.
  Never use synonyms. Full glossary: docs/glossary.md
  ============================================================ -->

## Canonical Terminology

Use these exact terms in all generated code, comments, variable names, and log messages.

| Canonical term | Use in code as | Never use |
|---|---|---|
| `PaymentIntent` | `PaymentIntent`, `paymentIntent`, `payment_intent` | `charge`, `transaction`, `payment_object` |
| `PaymentMethod` | `PaymentMethod`, `paymentMethod`, `payment_method` | `card`, `payment_option`, `billing_method` |
| `capture` | `capture()`, `capturePayment()` | `settle`, `complete`, `finalize` |
| `decline` | `isDeclined`, `payment_declined` | `fail`, `reject`, `bounce` |
| `Idempotency-Key` | header name only — never a body field | `idempotency_key` in request body |
| `method_id` | field name in API calls | `card_id` (deprecated, removed in v2) |

Full glossary with types and relationships: [docs/glossary.md](../docs/glossary.md)

<!-- ============================================================
  SECTION 3: API CONVENTIONS
  Tell Copilot the non-obvious rules about your API surface.
  Focus on things that will cause silent runtime errors if wrong:
  auth patterns, required headers, idempotency, error shapes.
  ============================================================ -->

## API Conventions

**Authentication:** All API calls require a Bearer token in the `Authorization` header.
Obtain tokens via `POST /v1/auth/token`. Tokens expire after 1 hour. Never hardcode
tokens — read from `process.env.PAYMENT_API_TOKEN`.

**Idempotency:** Every `POST` request requires an `Idempotency-Key` header (UUID v4).
Generate with `crypto.randomUUID()`. Never reuse a key with a different request body —
this returns `409 idempotency_conflict`.

```typescript
// Always generate a fresh key per logical operation
const response = await client.post('/v1/payments', body, {
  headers: { 'Idempotency-Key': crypto.randomUUID() }
});
```

**Versioning:** Always include `/v1/` in every endpoint path. Never generate
`/payments` — always `/v1/payments`. The v2 API is in beta; do not generate
v2 calls unless the file being edited is in `packages/v2-client/`.

**Error shape:** All errors return this structure — never assume a flat `{ error: string }`:

```typescript
interface ApiError {
    error: {
        code: string;      // machine-readable, use for switch/catch logic
        message: string;   // human-readable, show to users
        retryable: boolean; // if true: safe to retry with same Idempotency-Key
    };
}
```

**Retry rules:**
- `retryable: true` → retry with the **same** `Idempotency-Key` (exponential backoff, max 3 attempts)
- `retryable: false` → do not retry; surface the `error.code` to the caller
- `payment_declined` and `idempotency_conflict` are never retryable

<!-- ============================================================
  SECTION 4: ARCHITECTURE & MODULE BOUNDARIES
  Copilot needs to know what calls what, and what must not
  call what. This prevents it from generating code that bypasses
  layering rules or uses the wrong entry point.
  ============================================================ -->

## Architecture & Module Boundaries

Full architecture: [ARCHITECTURE.md](../ARCHITECTURE.md) | Diagrams: [docs/architecture/](../docs/architecture/)

**Module responsibilities (do not cross these boundaries):**

| Module | Responsibility | May call | Must not call |
|---|---|---|---|
| `packages/sdk/src/payments/` | Payment lifecycle (create, capture, refund) | `authorizer.ts`, `retry.ts` | Issuer API directly |
| `packages/sdk/src/auth/` | Token acquisition and refresh | External auth endpoint | Payment endpoints |
| `packages/sdk/src/webhooks/` | Webhook signature verification and parsing | Internal models only | Any external API |
| `apps/api/` | REST API handlers | SDK packages only | Database directly |
| `apps/worker/` | Async job processing | SDK packages, database | External APIs directly |

**Key files Copilot should know:**

| File | Purpose |
|---|---|
| `packages/sdk/src/payments/authorizer.ts` | Single entry point for all issuer communication |
| `packages/sdk/src/payments/retry.ts` | Retry logic — implements BR-PAY-007 |
| `packages/sdk/src/models/` | TypeScript types for all domain objects |
| `docs/api/openapi.yaml` | Authoritative API schema — check here for field names and types |

<!-- ============================================================
  SECTION 5: CODING CONVENTIONS
  Patterns Copilot must follow when generating code in this repo.
  Focus on conventions that differ from general TypeScript/Python
  best practice — Copilot already knows the general rules.
  ============================================================ -->

## Coding Conventions

**Error handling:**
- Always catch `ApiError` by checking `error.error.code`, not `error.message`
- Always check `retryable` before deciding whether to retry
- Log `error.error.code` and `paymentId` together — never log one without the other

```typescript
// Correct pattern
try {
    const intent = await payments.createPaymentIntent(methodId, amount, currency, { idempotencyKey });
} catch (err) {
    if (err instanceof ApiError) {
        logger.error('payment_failed', { code: err.error.code, paymentId, retryable: err.error.retryable });
        if (!err.error.retryable) throw err; // surface to caller
        // else: retry logic handled by retry.ts
    }
    throw err;
}
```

**Amount handling:** Always use minor currency units (integer cents/pence). Never use
`49.99` for EUR — use `4999`. The `amount` field is always an integer.

**Currency:** Always use ISO 4217 uppercase codes (`"EUR"`, `"GBP"`, `"USD"`).
Never use symbols (`"€"`, `"£"`) or lowercase codes.

**IDs:** `PaymentIntent` IDs have prefix `pay_`. `PaymentMethod` IDs have prefix `pm_`.
If you see a raw UUID without a prefix, it is not a domain object ID.

**Comments:** Reference requirement IDs in comments when implementing business rules.
Example: `// BR-PAY-007: do not retry payment_declined errors`

<!-- ============================================================
  SECTION 6: DOCUMENTATION CONVENTIONS
  How Copilot should write doc comments, README sections,
  and inline documentation when generating or editing docs.
  ============================================================ -->

## Documentation Conventions

When generating or editing documentation in this repository:

- Use the canonical terms from the Terminology section above — in doc comments, JSDoc, and Markdown
- Every public function must have a JSDoc block with `@param`, `@returns`, and `@throws`
- `@throws` must list every error code the function can surface, not just the exception class
- Do not write "see above" or "see below" — state the fact directly in the current section
- Code examples must use realistic values: `"pm_01J8X2K4N8VWXYZ"` not `"string"` or `"id"`
- Every new endpoint doc must include a request example, a success response, and at least one error response
- Follow the doc structure in [docs/api/POST-payments.md](../docs/api/payments/POST-payments.md) as the canonical template

<!-- ============================================================
  SECTION 7: DO NOT
  Hard constraints. Use this section for things that have caused
  bugs in the past, security issues, or architectural violations.
  Keep this list short — if everything is on it, nothing stands out.
  ============================================================ -->

## Do Not

- **Do not** call the issuer API directly — always use `authorizer.ts`
- **Do not** generate `card_id` — it was removed in v2; the correct field is `method_id`
- **Do not** put `Idempotency-Key` in the request body — it is a header only
- **Do not** use `49.99` for currency amounts — always use integer minor units (`4999`)
- **Do not** retry after `payment_declined` or `idempotency_conflict` — these are `retryable: false`
- **Do not** catch errors by checking `error.message` — always use `error.error.code`
- **Do not** hardcode API tokens — read from `process.env.PAYMENT_API_TOKEN`
- **Do not** generate `/payments` without the version prefix — always `/v1/payments`
- **Do not** mix v1 and v2 API calls in the same file unless the file is explicitly a migration adapter
```

**What makes this template effective:**

- **Canonical terminology table** maps every synonym Copilot might otherwise generate to the correct term — this directly prevents the most common AI failure mode (wrong field names)
- **Error shape defined upfront** means Copilot generates correct `try/catch` structure from the first suggestion
- **Module boundary table** prevents Copilot from generating code that bypasses architectural layers
- **"Do Not" section** is kept short and specific — each item addresses a real class of bug, not a general principle
- **Inline code examples** teach Copilot the exact patterns to replicate, not just describe them in prose

---