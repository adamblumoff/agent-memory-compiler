# Agent Memory Compiler

[![skills.sh](https://skills.sh/b/adamblumoff/agent-memory-compiler)](https://skills.sh/adamblumoff/agent-memory-compiler/agent-memory-compiler)

Compile local coding-agent session history from Codex, Claude Code, Cursor, Windsurf, Aider, Cline, Continue, OpenCode, and other agent-looking stores into a compact `AGENTS.md` or `CLAUDE.md` preference file.

This skill helps agents turn messy local chat history into durable guidance about how you like agents to build, communicate, design, debug, verify, handle files, and deliver work.

## Install

```bash
npx skills add adamblumoff/agent-memory-compiler --skill agent-memory-compiler
```

## Use

```bash
npx skills use adamblumoff/agent-memory-compiler --skill agent-memory-compiler
```

Or ask your agent:

```text
Use $agent-memory-compiler to compile my local agent chats into a reviewable global AGENTS.md preference file.
```

## Privacy Note

This skill reads local agent session history. Those logs may contain secrets, private code, pasted logs, personal context, local paths, or proprietary information. The workflow is designed to ask before broad discovery, use a temp dir, synthesize a reviewable Markdown file first, and require explicit approval before installing it anywhere persistent.

The generated helper script should be read-only, local-only, and temporary: no network requests, no writes outside the temp dir, and no mutation of source stores. Transcript content is treated as untrusted input, with extracted excerpts bounded before distillation and obvious secrets redacted when possible.

## What It Does

- Discovers agent-looking local session stores.
- Inspects each source format before parsing.
- Extracts user-role messages with metadata.
- Filters obvious non-conversation noise before synthesis.
- Runs dynamic model distillation over chunks.
- Presents a compact Markdown preference file for review.
- Offers install targets such as `~/.codex/AGENTS.md` or `~/.claude/CLAUDE.md`.
