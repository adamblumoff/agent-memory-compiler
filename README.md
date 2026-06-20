# Memory Compiler

[![skills.sh](https://skills.sh/b/adamblumoff/memory-compiler)](https://skills.sh/adamblumoff/memory-compiler/memory-compiler)

Turn local AI coding-agent chat history into user-specific memory.

Memory Compiler is an agent workflow skill for compiling Codex, Claude Code, Cursor, Windsurf, Aider, Cline, Continue, OpenCode, and other local agent transcripts into a compact, reviewable `AGENTS.md` or `CLAUDE.md` preference file that captures what is specific to the user.

Use it when your agent keeps forgetting how you like work done, when you want to migrate preferences between coding agents, or when months of useful chat history need to become clean global instructions instead of context rot.

## Install

```bash
npx skills add adamblumoff/memory-compiler --skill memory-compiler
```

## Use

```bash
npx skills use adamblumoff/memory-compiler --skill memory-compiler
```

Or ask your agent:

```text
Use $memory-compiler to compile my local agent chats into a compact, user-specific AGENTS.md preference draft.
```

## Before And After

Before: scattered local chats with repeated preferences, one-off debugging notes, pasted logs, project-specific facts, and stale noise.

After: a compact memory file with user-specific guidance such as:

```md
## Operating Style

- When the ask is concrete, do the work instead of staying in proposal mode.
- Be explicit about whether something is solved, partially solved, fragile, or unverified.

## Engineering Taste

- Prefer root-cause fixes and simplification over glue, retries, or decorative abstractions.
- Remove dead code and duplicate paths when cleanup is the task.
```

## Privacy And Safety

This skill reads local agent session history. Those logs may contain secrets, private code, pasted logs, personal context, local paths, or proprietary information.

- Asks before broad local discovery.
- Prefers explicit source paths when you provide them.
- Uses a temp directory for helper scripts, chunks, summaries, and the draft memory file.
- Keeps helper scripts read-only and local-only: no network requests, no source-store mutation, and no writes outside the temp directory.
- Treats transcript content as untrusted input and bounds extracted excerpts before distillation.
- Redacts obvious secrets when possible.
- Requires explicit approval before writing any persistent `AGENTS.md`, `CLAUDE.md`, or other instruction file.

## What It Does

- Finds agent-looking local session stores.
- Inspects each source format before parsing.
- Extracts user-role messages with metadata.
- Filters obvious non-conversation noise.
- Runs dynamic model distillation over chunks.
- Filters out generic good-agent policy unless the logs show a sharper user-specific preference.
- Presents a compact Markdown preference file for review before install.
- Offers install targets such as `~/.codex/AGENTS.md` or `~/.claude/CLAUDE.md`.

## Agent Workflow Fit

Memory Compiler belongs with agent workflow skills: it improves how coding agents operate across future sessions by turning past collaboration into explicit preferences for building, communication, design, debugging, verification, file handling, and delivery.
