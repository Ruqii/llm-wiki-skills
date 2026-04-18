# llm-wiki-skills

Three Claude Code skills for building and maintaining a personal LLM wiki — a persistent, interlinked collection of markdown files that accumulates knowledge over time.

Inspired by [Andrej Karpathy's LLM wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## Skills

### `/ingest`
Process a new source (article, paper, URL, file, pasted text) and integrate it into the wiki. Updates entity/concept pages, adds a source summary, updates `index.md`, and appends to `log.md`. A single ingest typically touches 5–15 wiki pages.

### `/query`
Answer questions by reading the wiki — not by guessing, but by finding relevant pages, synthesizing what they say, and citing sources. Optionally persists valuable synthesized answers back into the wiki.

### `/lint`
Health-check the wiki for contradictions, broken wikilinks, orphan pages, stale claims, concept stubs, and missing cross-references. Produces a prioritized report and offers to fix housekeeping issues.

## Installation

```bash
# Install each skill into Claude Code
cp -r ingest ~/.claude/skills/
cp -r query ~/.claude/skills/
cp -r lint ~/.claude/skills/
```

Then reload skills in Claude Code (`/reload-plugins` or restart).

## Wiki structure

These skills expect the following layout (created automatically on first ingest if missing):

```
your-wiki/
├── raw/           # Immutable source documents
├── wiki/
│   ├── sources/   # One page per ingested source
│   ├── entities/  # People, orgs, tools, models
│   └── topics/    # Synthesis pages on themes
├── schema.md      # Wiki conventions (the "constitution")
├── index.md       # Catalog of all pages
└── log.md         # Append-only operation history
```

## Usage

```
/ingest https://example.com/article
/ingest path/to/document.pdf
/query what do I know about LLM agents?
/lint
```
