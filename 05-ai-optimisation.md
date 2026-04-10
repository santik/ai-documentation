---
title: "AI Optimisation"
doc_type: guide
status: draft
last_updated: 2026-04-10
parent: "[AI-Readable Documentation Best Practices](../ai-docs-best-practices.md)"
---

> **Guide:** [Index](README.md)


## 1. On-Demand Documentation and the Wiki Pattern

> This section addresses a fundamental shift in how AI tools consume documentation:
> they increasingly read documents **by request** rather than in full at ingestion time.
> Karpathy's [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (April 2026)
> articulates the core idea and is directly relevant to documentation corpora of any size.

### 1.1 RAG vs. On-Demand Reading — The Difference

Most documentation guidance assumes a RAG pipeline: content is chunked, embedded, stored in a vector database, and retrieved by semantic similarity at query time. This works at scale but has a structural weakness — the LLM rediscovers knowledge from raw fragments on every query. Nothing compounds. A question requiring five related sections to be synthesized requires all five to be independently retrieved and re-combined.

The alternative is on-demand reading against a structured index: the LLM reads a lightweight index file first, identifies which documents are relevant, then reads only those documents in full. This is the pattern that tools like GitHub Copilot, Claude Code, and Cursor actually use when operating on a repository — they do not embed the whole codebase; they navigate it.

| Approach | How it works | Strength | Weakness |
|---|---|---|---|
| RAG | Embed all content; retrieve chunks by similarity | Scales to large corpora | No accumulation; re-derives on every query |
| On-demand index | LLM reads index, fetches full relevant files | Synthesizes across documents; compounds over time | Requires a well-maintained index |
| Hybrid | Index for navigation; full files for depth | Best of both | Requires discipline to maintain both layers |

For a documentation repository of moderate size (dozens to low hundreds of files), the on-demand index approach is simpler and more reliable than a full RAG pipeline. The index is the investment; the documents are the payoff.

### 1.2 The Index File — Navigation Layer for AI

Every documentation corpus needs an `index.md` at its root. This is not a table of contents for humans — it is the file an AI tool reads first to understand what exists and where.

**What the index must contain:**

- Every document listed with: a link, a one-line summary of what it covers, and what it does **not** cover
- Documents grouped by type (architecture, requirements, runbooks, ADRs, etc.)
- A brief description of the overall domain at the top — enough context for the LLM to orient itself

```markdown
# Documentation Index

This repository documents the PaymentAPI system — REST API for payment authorization,
capture, and refund. Does not cover identity/auth (see auth-service repo) or reporting.

## Architecture

- [System overview](architecture/overview.md) — C4 context diagram, service boundaries, external dependencies
- [Authentication flow](architecture/auth-flow.md) — OAuth 2.0 token lifecycle, not user-facing login
- [Payment state machine](architecture/payment-states.md) — status transitions from pending to refunded

## Business Requirements

- [Payment retry rules](requirements/payment-retry.md) — BR-PAY-007: which errors are retryable and under what conditions
- [Idempotency requirements](requirements/idempotency.md) — BR-PAY-012: duplicate prevention rules

## Decisions (ADRs)

- [ADR-001: Use Idempotency-Key header](decisions/001-idempotency-key.md) — why header not body field
- [ADR-002: Minor currency units](decisions/002-minor-units.md) — why integer cents not decimal amounts

## Runbooks

- [Deploy payment service](runbooks/deploy-payment-service.md) — blue/green deployment steps
- [Rollback payment service](runbooks/rollback-payment-service.md) — rollback procedure and decision criteria
```

**The "does not cover" annotation is as important as the description.** When an AI tool retrieves an index entry to answer a query, it needs to know whether this file can answer the question before reading the full document. A "does not cover" note prevents the LLM from retrieving and reading a file that turns out to be irrelevant.

### 1.3 The Log File — Chronological Record

A `log.md` at the repository root provides a chronological record of significant changes, decisions, and ingest events. It serves two purposes: it gives a human reviewer a timeline of the repository's evolution, and it gives an AI tool context about what has changed recently.

```markdown
# Documentation Log

## [2026-03-15] Updated ADR-002 to reflect v3 API integer unit requirement
## [2026-02-28] Added runbook: rollback-payment-service
## [2026-02-14] BR-AUTH-001 accepted — added acceptance evidence
## [2026-01-30] Initial documentation structure created
```

Use a consistent prefix format (`## [YYYY-MM-DD]`) so the log is parseable with simple tools:

```bash
grep "^## \[" log.md | tail -10   # last 10 entries
grep "ADR" log.md                  # all ADR-related entries
```

### 1.4 Tiered Content Depth

Not all content is equally important to load on every query. The AI-Context-OS project (a community implementation of the wiki pattern) introduced a useful convention: YAML frontmatter depth levels that signal to the AI which content to load first.

```yaml
---
title: "Payment Retry Rules"
depth: L0   # L0 = essential, always load | L1 = standard | L2 = detailed, load on request
---
```

Applied to documentation:

| Depth | Load when | Examples |
|---|---|---|
| `L0` | Always — critical context | Glossary, core constraints, canonical terminology |
| `L1` | On relevant query | Architecture overviews, primary business rules |
| `L2` | On explicit request | Detailed runbooks, historical ADRs, evidence records |

This is optional but valuable when the documentation corpus is large enough that loading all `L1` content on every query becomes expensive.

### 1.5 Filing Answers Back as Documents

A pattern from Karpathy's gist that directly applies to documentation workflows: **good answers should be filed back into the corpus as new documents.**

When a developer asks a question and the AI synthesizes an answer from multiple sources, that synthesis is valuable — it represents knowledge that was previously only implicit in the relationships between documents. File it as a new document in the corpus.

```
A developer asks: "What is the correct retry strategy for payment_declined errors
given our idempotency requirements?"

The AI synthesizes BR-PAY-007, ADR-001, and the error schema.

→ File the answer as:
  docs/guides/payment-error-retry-strategy.md
  (and add it to index.md)
```

The index grows. The corpus accumulates synthesis. Future queries retrieve the already-synthesized answer directly rather than re-deriving it.

### 1.6 Documentation Health — Periodic Lint

The wiki pattern includes a periodic "lint" operation — asking the AI to health-check the corpus. For a documentation repository this means:

- **Orphan documents**: files not referenced in `index.md`
- **Stale cross-references**: links to files that have moved or been renamed
- **Contradictions**: two documents stating conflicting facts about the same system behavior
- **Coverage gaps**: concepts mentioned in multiple documents but lacking their own dedicated page
- **Index drift**: documents that exist but whose index entry no longer accurately describes their content

This is distinct from the structural CI lint (Vale, link checking) in §18. That lint catches format violations automatically. This lint is a periodic AI-assisted semantic review — run it quarterly or after a major documentation sprint.

```
Prompt: "Read index.md and then scan all documents it references.
Report: (1) any documents in the repo not in the index,
(2) any cross-references that appear broken,
(3) any pair of documents that state contradictory facts,
(4) any concept mentioned in 3+ documents without its own dedicated page."
```

---


## 2. AI Discoverability Infrastructure

> This section covers repo-level and site-level artifacts that help AI agents — not just Copilot, but any LLM crawler or RAG pipeline — find, index, and understand your documentation. As of 2026, developers increasingly ask AI before reading docs directly. If your docs are not AI-readable, you are invisible to a growing share of your audience.

### 2.1 The Three Layers of AI-Readable Docs

There are three things to implement, in order of impact:

| Layer | What It Is | Effort | Impact |
|---|---|---|---|
| 1. Markdown versions | Serve a `.md` version of every page | Medium | High |
| 2. `llms.txt` | Summary index file for AI to navigate your site | Low | Medium |
| 3. `llms-full.txt` | Complete documentation in one concatenated file | Medium | High |

### 2.2 Layer 1: Markdown Versions of Every Page

Modern AI systems can process HTML — they strip tags, parse the DOM, and remove navigation boilerplate. But the process is lossy: heading hierarchy flattens, code blocks lose language hints, and table relationships can break. JavaScript-rendered content is worse: if the page requires JS execution to produce its content, many crawlers and RAG pipelines will see a blank page. Plain Markdown avoids all of these failure modes, which is why it is the preferred source format. Offering a `.md` URL alongside your HTML page costs little and removes the risk entirely.

**The URL convention:**

For every documentation page, serve a Markdown version at the same URL with `.md` appended:

```
https://docs.example.com/api/auth         ← HTML version (humans)
https://docs.example.com/api/auth.md      ← Markdown version (AI agents)
```

For directory-style URLs without file extensions, append `index.html.md`:

```
https://docs.example.com/guides/
https://docs.example.com/guides/index.html.md
```

**Why this matters:** Many AI agents request Markdown by default via the `Accept: text/markdown` header. Without a Markdown version, they receive HTML cluttered with navigation, cookie banners, and boilerplate — all of which pollutes the content.

**Implementation options:**
- If using a docs platform (Mintlify, GitBook, Fumadocs, DocsAlot), Markdown serving is often handled automatically — check your platform settings.
- If using a static site generator, add a build step that outputs `.md` files alongside HTML.
- Alternatively, detect the `Accept` header and serve Markdown conditionally:

```javascript
if (request.headers.accept.includes('text/markdown')) {
  return serveMarkdown(page)
} else {
  return serveHTML(page)
}
```

### 2.3 Layer 2: `llms.txt` — Machine-Readable Doc Index

`llms.txt` is a Markdown file at `/llms.txt` (repository or site root) that gives AI agents a structured entry point into your documentation. It is to AI crawlers what `robots.txt` is to web crawlers — a standard, machine-readable file that tells automated systems how to navigate your content. The specification is maintained at [llmstxt.org](https://llmstxt.org/).

**Who reads `llms.txt`:**

| Tool | How it uses `llms.txt` |
|---|---|
| Perplexity AI | Indexes linked `.md` pages for AI-powered search answers |
| ChatGPT Browse | Uses it to prioritize pages when crawling your docs site |
| Claude | Reads it when given your docs URL to understand the product before answering questions |
| Internal RAG pipelines | Use it as the authoritative document manifest for ingestion |
| Cursor / Copilot Chat | Reference it when `@docs` is pointed at your site |

Unlike `robots.txt` (which tells crawlers what to avoid), `llms.txt` tells AI tools what to read and in what order. The `## Optional` section is the inverse — content the AI can skip when its context window is tight.

**Exact format specification:**

```markdown
# Project Name

> One-sentence description. Include synonyms for the product's core function.
> e.g. "Acme provides payments (also known as: billing, checkout, payment processing, payment gateway)."

Important context AI needs before diving into details:
- All API calls require Bearer token authentication
- Rate limit: 1,000 requests/minute per API key
- Webhooks required for async payment confirmations
- NOT compatible with the legacy v1 API

## Getting Started

- [Quickstart](https://docs.acme.com/quickstart.md): Install SDK, create first payment in 5 minutes
- [Authentication](https://docs.acme.com/auth.md): How to generate and use API keys
- [Error Handling](https://docs.acme.com/errors.md): Common errors and how to fix them

## Core Concepts

- [Payments](https://docs.acme.com/payments.md): Create, capture, and refund payments
- [Customers](https://docs.acme.com/customers.md): Store and manage customer payment methods
- [Webhooks](https://docs.acme.com/webhooks.md): Receive real-time payment notifications

## API Reference

- [REST API](https://docs.acme.com/api/reference.md): Full endpoint documentation with request/response examples
- [SDK Reference](https://docs.acme.com/sdk/reference.md): Language-specific SDK docs for Python, Node, Ruby, Go

## Integrations

Works with these platforms out of the box:
- Stripe (payment fallback)
- Segment (analytics)
- Slack (notifications)

- [Stripe Integration](https://docs.acme.com/integrations/stripe.md): Use Stripe as backup processor
- [Segment Integration](https://docs.acme.com/integrations/segment.md): Send payment events to Segment

## Optional

- [Migration from v1](https://docs.acme.com/migration.md): Upgrading from legacy API
- [Changelog](https://docs.acme.com/changelog.md): Version history
```

**Key structural rules for `llms.txt`:**

| Element | Rule |
|---|---|
| `H1` | Project name — one per file |
| `> blockquote` | What the product does. Include synonym variants here so AI retrieval matches diverse query terms |
| Opening paragraphs | Explicit constraints, rate limits, authentication requirements, known incompatibilities — front-load this |
| Section `H2` | Add a sentence describing what the section covers, not just a label |
| Links | Must point to `.md` versions, not HTML. Must include a description after `:` |
| `## Optional` | Has a defined semantic meaning: content AI can skip if context window is tight. Use it for changelogs, migration guides, secondary content |

**The synonym rule for `llms.txt`:** Unlike prose documentation (where you use one canonical term), the opening blockquote of `llms.txt` should include synonym variants in parentheses. AI retrieval still benefits from this even if SEO does not:

```markdown
> Acme provides payments (also known as: billing, checkout, payment processing, payment gateway)
> for SaaS applications.
```

### 2.4 Layer 3: `llms-full.txt`

`llms-full.txt` is a single file containing your complete documentation concatenated — for RAG pipelines that want full context without making multiple HTTP requests.

**Use `llms-full.txt` when:**
- Total docs fit in an LLM context window (under ~100k tokens)
- You want AI to have full context in one file
- Content is relatively stable

**Skip `llms-full.txt` when:**
- Docs are large (megabytes of content)
- Content changes frequently (hard to keep in sync)

Generate it by following each link in `llms.txt` and concatenating the Markdown content.

### 2.5 DocsAgent Score — Auditing Your AI Readability

Use this scoring rubric to evaluate any documentation site or repo. A score of 80+ means AI agents can use your docs reliably.

**Availability (0–25 points)**

| Check | Points |
|---|---|
| `llms.txt` exists at `/llms.txt` | 10 |
| Markdown versions available (`.md` URLs work) | 10 |
| `llms-full.txt` exists | 5 |

**Structure (0–25 points)**

| Check | Points |
|---|---|
| `llms.txt` has correct format: H1, blockquote, sections | 10 |
| All links include descriptions | 5 |
| Sections are logically organized | 5 |
| `## Optional` section used appropriately | 5 |

**Content Quality (0–25 points)**

| Check | Points |
|---|---|
| Opening blockquote describes what the product does | 5 |
| Key constraints and requirements listed explicitly | 5 |
| Integrations documented | 5 |
| Error handling documented | 5 |
| Examples included | 5 |

**Accessibility (0–25 points)**

| Check | Points |
|---|---|
| Markdown versions load correctly (no broken `.md` URLs) | 10 |
| Fast page load — under 2 seconds | 5 |
| No JavaScript required to access content | 5 |
| Clean Markdown — no navigation or ads in `.md` output | 5 |

**Score interpretation:**

| Score | Meaning |
|---|---|
| 80–100 | Excellent — AI agents can use your docs effectively |
| 60–79 | Good — most AI tools will work, some rough edges |
| 40–59 | Fair — AI will struggle with some queries |
| Below 40 | Poor — largely invisible to AI tools |

### 2.6 Page Length and Focus

- **Keep individual doc pages under ~3,000 words.** Pages that try to cover everything are harder for AI to chunk and use than focused pages covering one thing well.
- If a page exceeds 3,000 words, split it into focused sub-pages (e.g. `auth.md`, `auth-token-refresh.md`, `auth-oauth.md`).
- This complements the per-section token limit (section 4.2): both the section level and the page level need size constraints.

### 2.7 Embedding Optimization

When docs are ingested into a vector database (as in GitHub Copilot workspace indexing), embedding quality determines retrieval accuracy:

- **Use plain, semantically rich language.** Embeddings work better on direct prose than on marketing language or heavy jargon.
- **Strip boilerplate from Markdown output.** Navigation, repeated footers, and legal disclaimers pollute embeddings without adding signal — ensure `.md` versions contain only content.
- **Front-load the important content.** The opening paragraph of each page and section is weighted most heavily by retrieval systems. Put your key information there, not at the end.

### 2.8 Examples as First-Class Content

Examples are the highest-value input for LLM code generation. An LLM that has seen a correct example reproduces the pattern accurately. Without one, it guesses.

**Rules:**
- Every abstract concept must have a concrete example.
- Every API endpoint must have a realistic request and response example.
- Every error code must have an example of the error response body.
- Examples must be copy-pasteable — no line numbers, no UI styling that breaks the code block.

❌ Too abstract:
```markdown
You can authenticate using an API key.
```

✅ With a concrete, copy-pasteable example:
```markdown
You can authenticate using an API key passed as a Bearer token:

```bash
curl -H "Authorization: Bearer sk_live_abc123..." \
     https://api.example.com/v1/payments
```
```


---

## 3. Documentation Format Reference

Different file formats serve different jobs in a documentation system. The key question is not "which format is best?" but "which format is right for this specific role?" — authoring source, delivery, structured data, or machine consumption.

### 3.1 Format Comparison

| Format | Authoring | LLM chunking | Boilerplate noise | Diff readability | Best role |
|---|---|---|---|---|---|
| **Markdown** `.md` | Low friction | Excellent | None | Excellent | Primary authoring source, all prose docs |
| **YAML** `.yaml` | Low friction | Good | None | Excellent | Config, OpenAPI specs, frontmatter |
| **JSON** `.json` | Medium | Good | Low | Fair | Schemas, API examples, structured data |
| **XML** `.xml` | High | Good (tagged) | Medium | Fair | Config formats, DITA, SOAP contracts |
| **HTML** `.html` (authored) | High | Poor–Fair | High | Poor | Avoid as authoring source |
| **HTML** (rendered/served) | — | Fair* | High* | — | Delivery only — pair with `.md` URLs |
| **PDF** | Medium | Poor | High | None | Avoid for primary docs — use for exports |

*HTML quality improves significantly when clean `.md` versions are also served at `.md` URLs (see Section 17).

### 3.2 Markdown — Default Choice

Markdown is the primary format for all prose documentation in a repository. It has the best combination of low authoring friction, excellent LLM chunking, and clean version control diffs.

**Use Markdown for:** all prose docs — API overviews, runbooks, onboarding, architecture docs, business requirements, READMEs, ADRs, glossary, `llms.txt`.

**Markdown limitations to work around:**
- Cannot express complex interactive content — embed HTML snippets or link to a separate file.
- Mermaid diagram source (`.mmd` files) lives alongside `.md` files but is embedded as code fences, not native Markdown.
- Metadata belongs in YAML frontmatter, not inline.

### 3.3 YAML — Structured Configuration and Specs

YAML is the best format for structured data that humans also need to author and review. It has minimal syntax noise compared to JSON or XML, diffs cleanly, and LLMs parse it accurately.

**Use YAML for:** OpenAPI specs (`openapi.yaml`), CI/CD pipelines, Kubernetes manifests, frontmatter in Markdown files, any config file that engineers also read and edit.

**Do not use YAML for:** prose documentation. YAML is for structured data, not narrative text.

### 3.4 JSON — Schemas and Examples

JSON is well-suited for machine-to-machine contracts: request/response schemas, JSON Schema definitions, and API examples embedded in documentation. LLMs parse JSON accurately when it is well-formed and includes `description` and `example` fields (see Section 6).

**Use JSON for:** JSON Schema files, API request/response examples, configuration payloads, data fixtures.

**Prefer YAML over JSON** for OpenAPI specs — YAML supports comments (`#`), which are valuable for documenting non-obvious decisions directly in the spec.

```yaml
# YAML supports comments — use them to explain non-obvious decisions
properties:
  amount:
    type: integer
    # Smallest currency unit: 4999 = €49.99. Never use floats for money.
    description: Amount in smallest currency unit (cents for EUR/USD)
```

```json
{
  "properties": {
    "amount": {
      "type": "integer",
      "description": "Amount in smallest currency unit (cents for EUR/USD)"
    }
  }
}
```

### 3.5 XML — When You Already Have It

XML is a high-friction authoring format but a structurally excellent one for LLMs — explicit tags give clear semantic boundaries that aid chunking. If your system already uses XML (DITA documentation, SOAP contracts, RSS/Atom feeds, Android manifests), keep it as XML. Do not convert it to Markdown just to follow a format preference.

**Use XML for:** existing DITA or DocBook documentation, SOAP/WSDL contracts, `sitemap.xml`, RSS/Atom feeds, Android `AndroidManifest.xml`, Spring/Maven config.

**Do not introduce XML** for new documentation in a Markdown-first repo. The authoring overhead is not justified when YAML or Markdown can serve the same purpose.

**If you have DITA XML:** ensure a Markdown or HTML rendering is also available for LLM consumption. Raw DITA with processing instructions and entity references is harder for LLMs to parse cleanly than rendered output.

### 3.6 HTML — Delivery Only, Not Authoring

HTML has two distinct roles in documentation and they should not be confused:

**HTML as delivery format (acceptable):** Your docs site renders Markdown to HTML for browsers. This is normal and unavoidable. The issue is whether AI agents also get clean content. Solve this by serving `.md` versions at `.md` URLs alongside HTML (see Section 17.2). The Markdown is the source of truth; HTML is the rendered output.

**HTML as authoring source (avoid):** Writing documentation directly in raw HTML files creates several problems for LLM consumption:
- Nav bars, footers, `<script>` tags, and class attributes inflate every chunk with noise.
- Diffs are difficult to review — a formatting change touches dozens of lines.
- Authoring friction means contributors write less, or write elsewhere and paste in messy exported HTML.
- LLMs asked to update or extend HTML documentation are more likely to make structural errors than with Markdown.

**Exception — interactive content:** If a documentation page needs a live interactive example (a code playground, a form demo, a widget), colocate an `.html` file in the repo and link to it from the parent Markdown doc. The Markdown doc remains the canonical documentation; the HTML file is an attachment.

```
docs/api/
├── authentication.md          ← canonical doc (Markdown)
└── authentication-demo.html   ← interactive example (HTML attachment)
```

### 3.7 PDF — Exports Only

PDF is a poor format for primary documentation because:
- Complex visual layout degrades machine text extraction significantly.
- Content cannot be updated without regenerating the full file.
- Diffs are meaningless — no line-level version control.
- AI crawlers often skip or misparse PDFs.

**Acceptable PDF use:** generated exports of Markdown docs for stakeholders who need a printable deliverable. The PDF is always derived from the Markdown source, never the other way around.

**Never store PDFs as the primary or only version of a document.** If a document exists only as a PDF, extract it to Markdown.

### 3.8 Format Decision Guide

When adding a new document or migrating an existing one, use this decision tree:

```
Is it prose documentation (narrative, instructions, reference)?
  → Markdown (.md)

Is it a structured API contract?
  → OpenAPI in YAML (openapi.yaml)
  → JSON Schema (.json) for individual object schemas

Is it a configuration file?
  → YAML if humans author it
  → JSON if it is machine-generated and machine-consumed

Is it an existing XML system (DITA, SOAP, feeds)?
  → Keep XML — also provide a rendered Markdown/HTML version

Is it an interactive example or widget?
  → HTML (.html) as an attachment alongside a Markdown doc

Is it a stakeholder export or printable deliverable?
  → PDF generated from Markdown — never authored directly in PDF
```
