# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Repository Purpose

This is a **knowledge base** (Obsidian vault) documenting:
- Claude Code features and commands
- Git workflows and best practices
- Development tools and techniques

The vault uses Obsidian-style wiki links (`[[Note]]`) for cross-references between documents.

---

## Directory Structure

```
dev-knowledge-base/
├── Claude/           # Claude Code documentation
│   ├── Commands.md   # Complete list of Claude Code CLI commands
│   ├── Skills.md     # Specialized skills/features
│   ├── Rules.md      # Behavioral rules
│   ├── Mcp.md        # MCP servers integration
│   ├── Usage.md      # Usage patterns
│   ├── Doc.md        # Additional documentation (empty)
│   ├── Git.md        # Git-related Claude features
│   └── multiagents.md # Multi-agent workflows
├── Git/              # Git documentation
│   ├── Readme.md     # Git overview
│   ├── Rebase.md     # Interactive rebase guide
│   ├── History.md    # Git history concepts
│   └── Commands.md   # Git commands reference
├── Templates/        # Obsidian templates for notes
└── README.MD         # Main vault documentation
```

---

## Common Tasks

### Adding New Documentation

1. Create a new `.md` file in the appropriate folder (`Claude/`, `Git/`, etc.)
2. Use Obsidian wiki-link syntax to reference related notes: `[[Note Name]]`
3. Follow the existing structure in similar files (use headers, tables, code blocks)
4. Link back from related files to maintain bidirectional references

### Updating Existing Content

- **Commands.md** (Claude folder): List of all Claude Code CLI commands, organized by category
- **Skills.md**: Specialized CLI skills (e.g., `/terraform_builder`, `/security-review`)
- **Rebase.md** (Git folder): Interactive rebase workflows and examples
- Use consistent formatting (tables for lists, code blocks for commands)

### Markdown Conventions

- Use `| --- | --- |` for table separators (not `|---|---|`)
- Avoid multiple consecutive blank lines
- Prefix sections with emoji numbering: `1️⃣`, `2️⃣`, etc.
- Use backticks for inline code: `` `command` ``
- Use triple backticks for code blocks with language specification

---

## Git Workflow for Vault Updates

When updating documentation:

```bash
# Stage changes
git add Claude/ Git/ *.md

# Commit with descriptive message
git commit -m "docs: add/update [topic] documentation"

# Push to remote
git push origin main
```

---

## Content Guidelines

- **Be concise**: Summarize key concepts without unnecessary length
- **Use examples**: Include real command examples and code snippets
- **Cross-reference**: Link related topics using `[[wiki-link]]`
- **Keep it current**: Update docs when features or workflows change
- **Consistency**: Match the formatting and style of existing documents

---

## Links to Knowledge Base

Key resources in this vault:
- [[Commands|Claude Commands]] — Complete CLI command reference
- [[Rebase|Git Rebase Guide]] — Interactive rebase workflows
- [[Git/Readme|Git Overview]] — Fundamental Git concepts

---

## Notes

- This vault is **documentation-focused**, not code — changes should be content updates, not features
- Obsidian-specific features (themes, plugins) are configured in `.obsidian/` but should not affect documentation tasks
- Future Claude instances should use this file to understand the vault's purpose and structure before making updates
