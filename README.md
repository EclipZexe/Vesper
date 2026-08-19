# Vesper

A reference write-up on **Claude Code** — Anthropic's agentic coding tool — covering its core capabilities, extensibility model, and how it's evolving.

## Status

> 🚧 **Work in progress.** This repo is actively being researched and drafted. Content reflects Claude Code as of **August 18, 2026** (CLI version `2.1.235`) and will go stale as the tool ships new releases — treat it as a snapshot, not a permanent reference. Expect gaps, reorganization, and rewrites.

---

## What is Claude Code?

[Claude Code](https://code.claude.com/docs/en/overview) is Anthropic's agentic coding tool. It reads a codebase, edits files, runs shell commands, and integrates with developer tooling — available from the terminal, an IDE extension, a desktop app, or the browser. Rather than a single chat window bolted onto an editor, it's designed as a composable, Unix-style agent: you can pipe logs into it, script it in CI, or let it run unattended on a schedule.

It ships in several surfaces that all share the same underlying engine, config, and MCP servers:

- **Terminal** — the full-featured CLI (`claude`), installable via a native installer, Homebrew, WinGet, or Linux package managers (apt/dnf/apk)
- **VS Code / Cursor** — an extension with inline diffs, `@`-mentions, and plan review
- **JetBrains** — a plugin for IntelliJ, PyCharm, WebStorm, etc.
- **Desktop app** — a standalone app for reviewing diffs visually, running multiple sessions side by side, and scheduling recurring tasks
- **Web** (`claude.ai/code`) — no local setup, useful for long-running or parallel tasks and repos you don't have checked out locally
- **Mobile** — via the Claude app (iOS/Android), plus "Remote Control" to drive a local/desktop session from your phone

## Core capabilities

- **Build features & fix bugs** — describe a change in plain language; Claude Code plans an approach, edits across multiple files, and verifies the result. For bugs, it traces an error back through the codebase to a root cause and implements a fix.
- **Codebase navigation & Q&A** — understands and answers questions about a codebase it hasn't seen before.
- **Tedious-task automation** — writing tests for untested code, fixing lint errors, resolving merge conflicts, updating dependencies, writing release notes.
- **Git-native workflows** — stages changes, writes commit messages, creates branches, and opens pull requests directly.
- **CI/CD integration** — automates code review and issue triage via GitHub Actions or GitLab CI/CD; can post automatic reviews on every PR.
- **Scriptable CLI** — usable in pipelines, e.g. `tail -200 app.log | claude -p "Slack me if you see any anomalies"`.
- **Scheduling** — recurring tasks via cloud-hosted *Routines*, local *Desktop scheduled tasks*, or in-session `/loop` polling.
- **Multi-surface continuity** — start a task on the web or mobile, pull it into your terminal with `claude --teleport`; hand a terminal session off to the Desktop app with `/desktop`; keep working from your phone via Remote Control.
- **Chat integration** — mention `@Claude` in Slack with a bug report and get a pull request back.

## Extensibility model

Claude Code is built around a small set of primitives that developers compose together:

### CLAUDE.md & memory
A markdown file at the project root that Claude reads at the start of every session — coding standards, architecture decisions, preferred libraries, review checklists. Claude Code also builds **auto memory** as it works, saving things like build commands and debugging insights across sessions without being asked to.

### Skills
Packaged, reusable workflows (e.g. `/review-pr`, `/deploy-staging`) that a team can share so everyone gets the same procedure instead of re-explaining it each time.

### Subagents
Specialized Claude instances that run in their own context window, with their own system prompt, restricted tool access, and independent permissions. The main session delegates to a subagent when a task would otherwise flood the main conversation with search results, logs, or file contents that don't need to stick around — the subagent does the work and returns a summary.

Built-in subagents include:

| Agent | Purpose |
|---|---|
| `Explore` | fast, read-only codebase search (inherits the main session's model, capped at Opus on the Claude API) |
| `Plan` | read-only research used during plan mode, before a plan is presented |
| `general-purpose` | complex multi-step tasks needing both exploration and edits |
| `claude` | catch-all for anything that doesn't fit a more specific agent |
| `statusline-setup`, `claude-code-guide` | narrow helper agents for `/statusline` and Claude Code Q&A |

Custom subagents are just markdown files with YAML frontmatter (`name`, `description`, `tools`, `model`, system prompt) stored in `.claude/agents/`. As of v2.1.198, subagents can also "fork" — inheriting the full parent conversation and prompt cache rather than starting cold.

For a coordinated team of sessions Claude spawns and supervises, see agent teams; for many independent sessions monitored from one place, see background agents; for separate sessions passing messages to each other, see cross-session messaging.

### Slash commands
Shortcuts that control behavior during an interactive session (e.g. `/compact`, `/model`, `/permissions`, `/agents`). Connecting an MCP server automatically exposes its prompts as slash commands, in the form `/mcp__<server>__<prompt>`.

### Hooks
User-defined shell commands, HTTP endpoints, or LLM prompts that fire automatically at specific points in the session lifecycle — before/after a tool call, on session start/end, before/after context compaction, when a subagent starts or stops, and many more. Hooks fire identically across the terminal, IDE extensions, the Desktop app, and Claude Code on the web. Typical uses: auto-formatting after every file edit, blocking a dangerous shell command (`rm -rf`) before it runs, or running lint before a commit.

Hook events span three cadences:
- once per session — `SessionStart`, `SessionEnd`
- once per turn — `UserPromptSubmit`, `Stop`, `StopFailure`
- once per tool call — `PreToolUse`, `PostToolUse`, plus related events like `PermissionRequest`/`PermissionDenied`, `PostToolBatch`, `SubagentStart`/`SubagentStop`

### MCP (Model Context Protocol)
An open standard for connecting Claude Code to external tools and data — Google Drive docs, Jira tickets, Slack, internal APIs, custom tooling. The server handles the integration; Claude handles reasoning about what to do with it. Subagent and SDK MCP server connections are established in parallel rather than serially.

### Agent SDK
For fully custom agents built on the same tools and capabilities as Claude Code, with full control over orchestration, tool access, and permissions — useful when you want an agent that isn't just "Claude Code with different settings."

## How it's changing

Claude Code ships frequent, granular releases (multiple per week, versioned like `2.1.235`). Recent development themes, based on the public changelog, include:

- Remote Control & cross-device continuity — driving a session from a phone, handing sessions off between terminal/Desktop/web, more reliable reconnects
- Subagent/session infrastructure — subagent forking on by default, `@`-mentioning another named session and messaging it directly via `SendMessage`
- Security hardening — path-traversal and credential-leak fixes (e.g. Windows NT-namespace paths, Cygwin symlink bypasses), secret redaction for more token formats, sandboxing improvements
- Git host breadth — growing GitLab support (merge request badges, marketplace sources, token redaction) alongside existing GitHub integration
- Editor/TUI polish — markdown rendering, dialog behavior, vim mode, screen-reader support, session grouping in VS Code

For the authoritative, continuously-updated list, see the official changelog: https://code.claude.com/docs/en/changelog

## Sources

- Claude Code — Overview: https://code.claude.com/docs/en/overview
- Claude Code — Changelog: https://code.claude.com/docs/en/changelog
- Claude Code — Create custom subagents: https://code.claude.com/docs/en/sub-agents
- Claude Code — Hooks reference: https://code.claude.com/docs/en/hooks

## Contributing / roadmap

This is a personal reference repo, not an official Anthropic project. Planned next steps:
- [ ] Deep-dive page on MCP setup and server authoring
- [ ] Deep-dive page on hooks with worked examples
- [ ] Slash command reference table
- [ ] Keep the "How it's changing" section in sync with the changelog

---

*Unofficial. Not affiliated with or endorsed by Anthropic. For authoritative documentation, always defer to code.claude.com/docs.*
