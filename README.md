# AI-Readable Documentation Best Practices

> **Status:** Draft v0.8 — split into focused sub-documents  
> **Primary consumers:** GitHub Copilot, LLMs via API  
> **Format:** Markdown + Mermaid/PlantUML diagrams in repository  
> **Audience:** Software engineers, DevOps teams, Product contributors  
> **Last updated:** 2026-04-10

This guide explains how to write documentation that works well for both humans
and AI tools. It is split into five focused documents. Start with Foundation;
refer to the others as needed.

---

## Documents

### [01 — Foundation](01-foundation.md)
**Sections 1–3** · Why AI-readable documentation matters, core principles,
and recommended repository structure.

Covers: motivational framing, AI failure modes, RAG mechanics, human vs AI
reading model, bad vs good examples, core principles table, folder layout,
`copilot-instructions.md` template.

---

### [02 — Writing & Content Rules](02-writing-rules.md)
**Sections 1–7** · The rules that apply to every document regardless of type.

Covers: prose style (§1), headings (§2), JSON examples and OpenAPI specs (§3),
tables (§4), diagrams-as-code (§5), images and screenshots (§6),
external and cross-repository links (§7).

---

### [03 — Document Types](03-document-types.md)
**Sections 1–7** · Type-specific guidance for each kind of document your
team produces.

Covers: API documentation — including when Markdown adds value over OpenAPI alone (§1),
architecture docs and ADRs (§2), onboarding and runbooks (§3),
business requirements (§4), code-level docs (§5),
SDK documentation (§6), API versioning strategy (§7).

---

### [04 — Governance](04-governance.md)
**Sections 1–4** · How to keep documentation accurate, consistent, and
auditable over time.

Covers: documentation linting — Vale rules, CI checks, GitHub Actions workflow (§1),
metadata and frontmatter (§2), anti-patterns reference table (§3),
documentation quality audit checklist scored 0–100 (§4).

---

### [05 — AI Optimisation](05-ai-optimisation.md)
**Sections 1–3** · Advanced patterns for maximising AI discoverability
and navigability.

Covers: on-demand documentation and the wiki pattern — `index.md`, `log.md`,
tiered content depth, periodic lint (§1), AI discoverability infrastructure —
`llms.txt`, `.md` URL convention, `llms-full.txt`, DocsAgent Score (§2),
documentation format reference — Markdown, YAML, JSON, XML, HTML, PDF (§3).

---

## Quick Reference

| I want to… | Go to |
|---|---|
| Understand why this matters | [01 — Foundation §1](01-foundation.md) |
| Check the core principles | [01 — Foundation §2](01-foundation.md) |
| Set up the repo folder structure | [01 — Foundation §3](01-foundation.md) |
| Improve prose and section structure | [02 — Writing Rules §1–2](02-writing-rules.md) |
| Write JSON examples or OpenAPI specs | [02 — Writing Rules §3](02-writing-rules.md) |
| Add diagrams to documentation | [02 — Writing Rules §5](02-writing-rules.md) |
| Handle images and screenshots | [02 — Writing Rules §6](02-writing-rules.md) |
| Manage external and cross-repo links | [02 — Writing Rules §7](02-writing-rules.md) |
| Document an API endpoint | [03 — Document Types §1](03-document-types.md) |
| Decide if Markdown docs are needed alongside OpenAPI | [03 — Document Types §1.0](03-document-types.md) |
| Write an ADR | [03 — Document Types §2](03-document-types.md) |
| Write business requirements | [03 — Document Types §4](03-document-types.md) |
| Document an SDK method | [03 — Document Types §6](03-document-types.md) |
| Handle API versioning and deprecation | [03 — Document Types §7](03-document-types.md) |
| Set up documentation linting in CI | [04 — Governance §1](04-governance.md) |
| Add frontmatter to a document | [04 — Governance §2](04-governance.md) |
| Run a documentation quality audit | [04 — Governance §4](04-governance.md) |
| Understand the on-demand wiki pattern | [05 — AI Optimisation §1](05-ai-optimisation.md) |
| Set up `llms.txt` | [05 — AI Optimisation §2](05-ai-optimisation.md) |
| Choose between Markdown, YAML, PDF, HTML | [05 — AI Optimisation §3](05-ai-optimisation.md) |