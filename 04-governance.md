---
title: "Governance"
doc_type: guide
status: draft
last_updated: 2026-04-10
parent: "[AI-Readable Documentation Best Practices](../ai-docs-best-practices.md)"
---

> **Guide:** [Index](README.md)


## 1. Documentation Linting

Documentation linting applies the same discipline to prose that code linting applies to source code: automated, consistent, fast feedback before changes are merged. Without it, rules defined in this guide drift silently as the team grows.

### 1.1 Vale — Prose Linter

[Vale](https://vale.sh) is the standard prose linter for technical documentation. It runs in CI and in editors (VS Code extension available). It checks prose against configurable rule sets.

Install and configure in your repository:

```yaml
# .vale.ini (repository root)
StylesPath = .vale/styles
MinAlertLevel = warning

[*.md]
BasedOnStyles = Vale, PaymentAPI
```

### 1.2 Custom Vale Rules for This Guide

Create a `PaymentAPI` style package at `.vale/styles/PaymentAPI/` with rules that enforce this guide's specific requirements.

**Forbidden synonyms rule** — enforce canonical terminology:

```yaml
# .vale/styles/PaymentAPI/Synonyms.yml
extends: substitution
message: "Use '%s' instead of '%s' (canonical term rule — see docs/glossary.md)"
level: error
swap:
  payment option: PaymentMethod
  billing method: PaymentMethod
  payment object: PaymentIntent
  charge: payment
  card details: PaymentMethod
```

**Vague cross-references rule** — catch "as described above":

```yaml
# .vale/styles/PaymentAPI/VagueReferences.yml
extends: existence
message: "Avoid '%s' — sections may be retrieved out of order by AI tools. State the fact directly."
level: warning
tokens:
  - as described above
  - as mentioned earlier
  - see above
  - see below
  - in the previous section
  - in the next section
```

**Sentence length rule:**

```yaml
# .vale/styles/PaymentAPI/SentenceLength.yml
extends: occurrence
message: "Sentence exceeds 35 words. Split it."
level: warning
max: 35
token: '[^.!?]+'
```

### 1.3 Structural Checks — CI Script

Vale handles prose. Structural checks (missing frontmatter, empty table cells, missing code fence language tags) require a script. Run this as a CI step on every pull request touching `docs/`:

```bash
#!/usr/bin/env bash
# scripts/lint-docs.sh
set -e
ERRORS=0

for file in $(find docs -name "*.md"); do
  # Check frontmatter exists
  if ! head -1 "$file" | grep -q "^---"; then
    echo "MISSING FRONTMATTER: $file"
    ERRORS=$((ERRORS + 1))
  fi

  # Check for empty table cells (bare | |)
  if grep -qP '\|\s*\|' "$file"; then
    echo "EMPTY TABLE CELL: $file"
    ERRORS=$((ERRORS + 1))
  fi

  # Check for unlabelled code fences
  if grep -qP '^```\s*$' "$file"; then
    echo "UNLABELLED CODE FENCE: $file"
    ERRORS=$((ERRORS + 1))
  fi

  # Check for vague cross-references
  if grep -qiP 'see above|see below|as mentioned|in the previous section' "$file"; then
    echo "VAGUE CROSS-REFERENCE: $file"
    ERRORS=$((ERRORS + 1))
  fi
done

if [ $ERRORS -gt 0 ]; then
  echo "$ERRORS documentation issue(s) found."
  exit 1
fi
echo "Documentation lint passed."
```

### 1.4 Recommended CI Pipeline

```yaml
# .github/workflows/docs-lint.yml
name: Documentation Lint
on:
  pull_request:
    paths:
      - 'docs/**'
      - '*.md'

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Vale prose lint
        uses: errata-ai/vale-action@v2
        with:
          files: docs/
      - name: Structural checks
        run: bash scripts/lint-docs.sh
```

This catches terminology drift, vague references, missing metadata, and structural issues before they reach the main branch — and before they silently degrade AI tool output.

---

## 2. Metadata & Frontmatter

### 2.1 Add YAML Frontmatter to Every File

Frontmatter gives LLMs structured metadata before they read any prose.

```yaml
---
title: Payment Authorization Flow
doc_type: architecture          # api | architecture | runbook | onboarding | business | adr | glossary
status: stable                  # draft | review | stable | deprecated
last_updated: 2024-11-01
owner: payments-team
related:
  - docs/api/endpoints/payments-post.md
  - docs/architecture/decisions/003-retry-strategy.md
tags:
  - payments
  - authorization
  - core-flow
---
```

### 2.2 Document Status Labels

| Status | Meaning |
|---|---|
| `draft` | Work in progress — do not rely on this |
| `review` | Ready for review — content complete but not approved |
| `stable` | Approved and reflects current system state |
| `deprecated` | No longer accurate — kept for historical reference only |

---

## 3. What to Avoid

| Anti-Pattern | Why It's Harmful | Fix |
|---|---|---|
| Screenshots of diagrams | Opaque to LLMs — no parseable content | Use Mermaid/PlantUML source + text description |
| `See above` / `as mentioned` | LLMs receive chunks, not full docs | Repeat the information or link explicitly |
| Synonyms for the same concept | Retrieval fails when query terms don't match | Pick one term per concept and use it everywhere |
| Related facts in separate sections | Chunking splits them — context is lost | Co-locate constraints with the statement they qualify |
| Sections over ~500 tokens (~375 words) | Long sections risk bad chunk splits — exact limit depends on your RAG config | Break into focused sub-sections |
| Merged table cells / layout-dependent tables | Layout lost during text conversion | Use subsections with repeated context |
| Unstructured requirements | Cannot be mapped to code or tests | Use testable rule tables with acceptance criteria |
| Paraphrased error messages in troubleshooting | Users and LLMs search for exact error strings | Use exact error text as headings and in body |
| PDFs for primary documentation | Complex layout degrades parsing | Use Markdown or HTML |
| Docs outside the repo (Confluence, Notion) | Copilot cannot access them at coding time | Mirror critical docs to repo Markdown |
| Undated, unowned documents | LLM cannot assess whether info is still valid | Add frontmatter with `status`, `last_updated`, `owner` |
| Generic headings (`## Overview`, `## Introduction`) | Poor retrieval — no semantic signal | Use descriptive, product-specific headings |
| Empty table cells or `Y/N` placeholders | Parsed as missing or ambiguous information | Write out the value explicitly |
| Vague anchor text (`click here`, `this article`) | LLM cannot infer what the link relates to | Use descriptive anchor text |
| Pages over ~3,000 words | Too large to chunk effectively — AI struggles with broad pages | Split into focused sub-pages |
| JSON examples with placeholder values (`"string"`, `"foo"`, `null`) | LLMs learn from examples — placeholders teach wrong patterns | Use realistic values in every example |
| OpenAPI spec only hosted on a portal, not in repo | Copilot reads workspace files, not external portals | Store `openapi.yaml` at `docs/api/openapi.yaml` |
| OpenAPI operations with no `description` (only `summary`) | LLMs lack context for when and how to use the endpoint | Write multi-line `description` covering preconditions, async behaviour, retry rules |
| OpenAPI properties without `description` and `example` | LLMs hallucinate field values and meanings | Every property needs `type`, `description`, and `example` |
| Webhook payloads undocumented or absent from OpenAPI spec | LLMs generating event handlers have no contract to work from | Document all webhooks at the same quality level as REST endpoints |
| `llms.txt` links pointing to HTML not `.md` | AI agents get cluttered HTML instead of clean Markdown | All `llms.txt` links must end in `.md` |
| No `llms.txt` at repo/site root | AI crawlers have no structured entry point — may hallucinate or skip | Create `llms.txt` with H1, blockquote, linked sections |

---

## 4. Appendix: Documentation Quality Audit

Use these checklists to audit existing documentation and onboard new contributors. Run the AI Documentation Audit Checklist quarterly or after any major documentation sprint.

---

### AI Documentation Audit Checklist

A holistic audit checklist for the entire documentation corpus. Score each category: 1 point per checked item. Target score: 80/100+.

**Structure (25 points)**
- [ ] All top-level pages have a single H1 title
- [ ] All H2 sections have a summary sentence before subsections
- [ ] Sections are focused — one concept per section
- [ ] No sections significantly exceed 500 tokens (~375 words)
- [ ] All cross-references use descriptive anchor text (no "see above", "click here")
- [ ] YAML frontmatter exists on every file with title, status, owner, last_updated

**Content (25 points)**
- [ ] API examples include full request + response + error for every endpoint
- [ ] All field descriptions include type, required flag, and example value
- [ ] Error codes documented with schema, retryable flag, and recommended action
- [ ] Idempotency requirements documented at each relevant endpoint
- [ ] Authentication requirements co-located with every endpoint, not only in a separate guide
- [ ] SDK method signatures, parameter types, defaults, and exceptions documented

**Terminology (25 points)**
- [ ] Glossary exists at `docs/glossary.md` and is current
- [ ] All terms consistent with the glossary (no synonym drift)
- [ ] Canonical term used in all prose (no "payment option", "billing method", etc.)
- [ ] Deprecated fields clearly marked with replacement field and removal version
- [ ] Version prefix present in every endpoint URL example (e.g. `/v1/payments`, not `/payments`)

**AI Discoverability (25 points)**
- [ ] `llms.txt` exists at site root with correct format
- [ ] All links in `llms.txt` point to `.md` URLs
- [ ] `.md` version of every page accessible (e.g. `docs.acme.com/page.md`)
- [ ] `llms-full.txt` exists (if total docs < ~100k tokens)
- [ ] DocsAgent Score ≥ 80 (run at https://docsalot.dev)
- [ ] At least one LLM smoke test run per major doc section

**Scoring:**
- 90–100: Excellent — AI tools will generate accurate integrations
- 75–89: Good — minor gaps; prioritize the unchecked items
- 60–74: Fair — AI-generated code will have frequent errors; address structural issues first
- Below 60: Poor — significant rework needed before AI tools can be trusted

---

### Per-File Checklist

**Metadata**
- [ ] YAML frontmatter with `title`, `doc_type`, `status`, `last_updated`, `owner`
- [ ] `status` is one of: `draft`, `review`, `stable`, `deprecated`

**Metadata**
- [ ] YAML frontmatter with `title`, `doc_type`, `status`, `last_updated`, `owner`
- [ ] `status` is one of: `draft`, `review`, `stable`, `deprecated`

**Structure**
- [ ] Single `H1` title
- [ ] Table of contents (for docs with more than 5 sections)
- [ ] Numbered `H2` sections
- [ ] Summary sentence after each `H2` before any subsection
- [ ] Each section is roughly 300–500 tokens (~225–375 words); split if significantly longer

**Writing**
- [ ] All acronyms defined on first use
- [ ] All terms consistent with `docs/glossary.md`
- [ ] No vague references ("see above", "as mentioned", "this")
- [ ] Related information is co-located in the same paragraph
- [ ] Sentences prefer 15–25 words; none over 35 words
- [ ] FAQ section with 5–10 self-contained Q&As (for complex docs)

**Visuals & Tables**
- [ ] All diagrams are Mermaid/PlantUML with a text description below
- [ ] All tables have descriptive header rows and an intro sentence
- [ ] No merged table cells
- [ ] All table cells have explicit content (no `—`, `Y/N`, or emoji)
- [ ] All images have descriptive alt text and captions

**Schemas & APIs**
- [ ] All fields have type, required flag, description, and example value
- [ ] Troubleshooting sections use exact error message text as headings
- [ ] JSON examples show realistic values (not `"string"`, `"foo"`, `null`)
- [ ] Both request AND response AND error examples present for every API interaction
- [ ] All JSON code fences have the ` ```json ` language tag

**OpenAPI Spec (if applicable)**
- [ ] Spec stored at `docs/api/openapi.yaml` in the repo
- [ ] `info.description` covers auth, idempotency, error format, rate limits
- [ ] Every operation has `operationId` and a multi-line `description`
- [ ] Every property has `type`, `description`, and `example`
- [ ] All HTTP status codes documented (not just 200)
- [ ] Error responses use `$ref` to shared `Error` schema
- [ ] Webhooks documented at the same quality level as endpoints
- [ ] `components/schemas` has root `description` on every schema

**Links**
- [ ] All cross-references use descriptive anchor text
- [ ] No positional references ("above", "below", "next section")

### Per-Repository Checklist

- [ ] `README.md` at repo root links to all major doc sections
- [ ] `docs/glossary.md` exists, is maintained, and linked from `copilot-instructions.md`
- [ ] `.github/copilot-instructions.md` exists with project overview and key terms
- [ ] `llms.txt` exists at repo/site root with H1, blockquote, linked `.md` sections, constraints, and integrations
- [ ] `docs/api/openapi.yaml` exists in repo (not only on external portal)
- [ ] OpenAPI spec referenced from `copilot-instructions.md` and `llms.txt`
- [ ] All links in `llms.txt` point to `.md` URLs, not HTML
- [ ] `## Optional` section in `llms.txt` contains secondary content (changelogs, migration guides)
- [ ] `llms-full.txt` exists if total docs fit under ~100k tokens
- [ ] DocsAgent Score run — target 80+
- [ ] ADR directory exists for architecture decisions
- [ ] All docs have `status` frontmatter field
- [ ] No critical documentation exists only in Confluence, Notion, or PDF form
- [ ] Markdown files render without JavaScript
- [ ] URLs are semantic (`/docs/auth-tokens` not `/docs/page42`)
- [ ] At least one LLM smoke test has been run per major doc section

### AI Smoke Test Protocol

After publishing or significantly updating a document:

1. Open GitHub Copilot Chat or Claude.
2. Provide the document (or point Copilot at the repo).
3. Ask a question the document should answer — phrased as a developer would naturally ask it.
4. If the response is wrong, incomplete, or hedged, identify which section is ambiguous and restructure it.

Repeat until the LLM can answer accurately from the document alone.

---

*This guide itself follows the conventions it recommends.*  
*`doc_type: best-practices` | `status: draft` | `owner: TBD` | `last_updated: 2026-03-13` | Draft v0.7*

---

