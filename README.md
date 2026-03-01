# Context Nest Spec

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
- Context packs for reusable query bundles
- Checksum integrity verification (SHA-256)
- Works with MCP (Model Context Protocol), CLI tools, or direct file reads

**For organizations that care about AI governance:**
- Every document has an author, version history, and publication status
- AI only sees published content — drafts are invisible by default
- Full audit trail: what was served, when, to which agent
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
├── packs/                  # Saved queries (reusable bundles)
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

## Selector Grammar

Query your vault with composable selectors:

```bash
# By tag
#onboarding

# By document URI
contextnest://engineering/api-design

# By type or status
type:document
status:published

# Compose with AND (+), OR (|), NOT (-)
#onboarding + type:document - #deprecated

# Group with parentheses
(#brand | #glossary) + status:published

# Use saved packs
pack:onboarding.basics
```

## Context Packs

Save and share reusable query bundles:

```yaml
# packs/onboarding-basics.yml
id: pack:onboarding.basics
label: "Onboarding Basics"
query: "#onboarding + type:document - #deprecated"
includes:
  - "contextnest://nodes/company-glossary"
excludes:
  - "contextnest://nodes/internal-roadmap"
```

## Addressable Context

Every document is URI-addressable:

```
contextnest://nodes/api-design              # Document by path
contextnest://nodes/api-design#auth         # Section within a document
contextnest://nodes/api-design@7            # Pinned at checkpoint 7
contextnest://tag/onboarding                # All docs with a tag
contextnest://search/rate+limiting          # Full-text search
```

## Key Features

| Feature | Description |
|---------|-------------|
| **Plain markdown** | Standard `.md` files with YAML frontmatter — works with VS Code, Obsidian, any editor |
| **Selector grammar** | Composable query language with AND, OR, NOT, grouping |
| **Context packs** | Saved queries as YAML — version-controlled, shareable |
| **Addressable URIs** | `contextnest://` scheme for documents, tags, sections, search |
| **Version history** | `.versions/` directory with numbered snapshots and `history.yaml` |
| **Integrity verification** | SHA-256 checksums on documents, Merkle-root checkpoints on vaults |
| **Namespace federation** | Multiple nests can cross-reference via namespace prefixes |
| **Obsidian compatible** | Works as a flat Obsidian vault or a structured `nodes/` layout |
| **MCP ready** | First-class support for Model Context Protocol tool servers |
| **Node types** | `document`, `snippet`, `glossary`, `persona`, `prompt`, `tool`, `reference` |

## Ecosystem

| Component | License | Description |
|-----------|---------|-------------|
| **[Specification](CONTEXT_NEST_SPEC.md)** | Apache-2.0 | This protocol spec |
| **Context Engine** | AGPL-3.0 | Reference implementation — selector parser, resolver, storage providers |
| **MCP Server** | AGPL-3.0 | Model Context Protocol server for Claude, Cursor, and other MCP clients |
| **CLI** | Apache-2.0 | `ctx` command-line tool for querying, validating, and managing vaults |
| **Editor Extensions** | Apache-2.0 | TipTap extensions for wiki links, tags, mentions, task checkboxes |

## Getting Started

### Create a vault

```bash
npx @contextnest/cli init my-knowledge-base
```

### Query it

```bash
ctx overview --vault ./my-knowledge-base
ctx list --type document
ctx search "api design"
ctx resolve "#onboarding + type:document"
```

### Connect to Claude or Cursor via MCP

```bash
npx @contextnest/mcp-server --vault ./my-knowledge-base
```

## Who's Behind This

Context Nest is developed by [PromptOwl](https://promptowl.ai) — the AI context governance platform. We believe context quality, not model capability, is the binding constraint on enterprise AI.

The specification is open and free to implement. We want every AI tool, every editor, and every platform to speak the same context language.

**Build with us:**
- Read the [full specification](CONTEXT_NEST_SPEC.md)
- Star this repo to follow updates
- [hoot@promptowl.ai](mailto:hoot@promptowl.ai) — questions, partnerships, enterprise
- [promptowl.ai](https://promptowl.ai) — the platform

## License

This specification and all files in this repository are licensed under [Apache-2.0](LICENSE).
