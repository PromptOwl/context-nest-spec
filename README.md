# Context Nest Protocol

**The open standard for delivering structured knowledge to AI agents.**

AI models are only as good as the context they receive. Today, most teams copy-paste documents into prompts, stuff RAG chunks into system messages, or hope the model "just knows." The result: hallucinations, stale information, and zero accountability for what the AI was told.

Context Nest fixes this. It's a portable, file-based protocol for organizing knowledge that AI agents can query, trust, and trace — built on plain markdown and YAML frontmatter that works with any editor, any tool, any model.

## Why Context Nest

**For teams shipping AI products:**
- Give your agents a governed knowledge base instead of scattered documents
- Know exactly what context was injected into every LLM call
- Version your knowledge and control what the AI sees (draft vs. published)
- Query context with a composable selector grammar — not keyword search

**For developers building AI tools:**
- A well-defined format to read and write against — no proprietary APIs
- URI-addressable documents: `contextnest://engineering/api-design`
- Selector grammar for programmatic queries: `#onboarding + type:document - #deprecated`
- Checksum integrity verification (SHA-256)
- Works with MCP, CLI tools, or direct file reads — it's just markdown

**For organizations that care about AI governance:**
- Every document has an author, version history, and publication status
- AI only sees published content — drafts are invisible by default
- Full traceability: what context was served, when, to which agent
- Checkpoints for point-in-time vault snapshots
- No vendor lock-in — it's markdown files in a folder

## What a Context Nest Looks Like

```
my-context-nest/
├── CONTEXT.md              # Vault identity & AI instructions
├── context.yaml            # Auto-generated index and graph
├── nodes/                  # Context documents
│   ├── api-design.md
│   ├── brand-guidelines.md
│   └── onboarding-overview.md
├── packs/                  # Saved selector queries
│   └── onboarding-basics.yml
└── INDEX.md                # Human-readable document index
```

Each document is standard markdown with YAML frontmatter:

```yaml
---
title: "API Design Guidelines"
type: document
tags:
  - "#engineering"
  - "#api"
status: published
version: 3
author: jane@example.com
checksum: "sha256:a1b2c3..."
---

# API Design Guidelines

See [Architecture Overview](contextnest://engineering/architecture-overview) for context.
Maintained by @jane.smith with oversight from @team:engineering.
```

## What the Spec Defines

| Chapter | What It Covers |
|---------|----------------|
| **Document Format** | Frontmatter schema, node types, inline syntax (links, tags, mentions, tasks), file naming |
| **Selector Grammar** | Composable query language — `#tag`, `type:X`, `status:X`, AND/OR/NOT, grouping |
| **Context Packs** | Saved selector queries as YAML — reusable, version-controlled bundles |
| **Addressable Context** | `contextnest://` URI scheme for documents, sections, tags, folders, search |
| **Context Index** | `context.yaml` — auto-generated graph with relationships, hub scores, statistics |
| **Version History** | `.versions/` directory with numbered snapshots and `history.yaml` metadata |
| **Checkpoints** | Point-in-time vault snapshots with Merkle-root integrity verification |
| **Context Injection** | How context flows into AI agents — tracing headers, provenance metadata |
| **Validation** | JSON Schema definitions for frontmatter, packs, and configuration |
| **Extension Points** | Custom node types, metadata fields, URI patterns, selector atoms |

Read the [full specification](CONTEXT_NEST_SPEC.md).

## Who's Behind This

Context Nest is created by [PromptOwl](https://promptowl.ai) — the AI context governance platform. We believe context quality, not model capability, is the binding constraint on enterprise AI.

This specification is open and free to implement. We want every AI tool, every editor, and every platform to speak the same context language.

- [hoot@promptowl.ai](mailto:hoot@promptowl.ai) — questions, feedback, partnerships
- [promptowl.ai](https://promptowl.ai) — the platform

## License

This specification is licensed under [Apache-2.0](LICENSE).
