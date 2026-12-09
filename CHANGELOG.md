# Changelog

All notable changes to `pastir` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.0.2] - 2026-12-09

### Added
- **Antigravity (`agy`) CLI support for subagents**: Added `agy` as a supported CLI in `bin/subagent` for any role (`PLANNER_CLI`, `IMPLEMENTER_CLI`, `REVIEWER_CLI`). Passes `--model` when configured, `--disable-slash-commands` when supported by the installed `agy` CLI, role-specific `*_FLAGS`, and the full assembled prompt over stdin while writing stdout to `NN-role.out.md`.
- **Antigravity (`agy`) CLI support for the orchestrator**: Added `ORCHESTRATOR_CLI` (`claude` or `agy`, defaulting to `claude`) and `ORCHESTRATOR_FLAGS` in `config/roles.conf` and `bin/pastir`. Supports both interactive (`agy -i`) and unattended `--headless` (`agy -p` with combined `orchestrator.prompt.md` on stdin) runs, and exits with an error if `ORCHESTRATOR_CLI` is set to an unsupported value.
- **Google/Antigravity environment propagation**: Extended the `env.sh` allowlist in `bin/subagent` to preserve `GEMINI_*`, `GOOGLE_*`, `ANTIGRAVITY_*`, and `AGY_*` environment variables when launching subagents.
- **Installer and documentation updates**: Updated `install.sh` to check for optional `agy` availability and documented `agy` prerequisites, quick-check commands, and role/orchestrator configuration examples in `README.md`.
- **Smoke tests for `agy`**: Expanded `tests/smoke.sh` with coverage for `agy` subagents (flag ordering, stdin prompt delivery, conditional `--disable-slash-commands` and `--model`, reviewer verdict extraction), `env.sh` allowlist propagation, `agy` orchestrator invocation, invalid `ORCHESTRATOR_CLI` handling, and default fallback to `claude`.

## [0.0.1] - 2026-11-20

### Added
- **One-prompt plan → implement → review loop** (`bin/pastir`, `bin/subagent`, `prompts/*.md`):
  - Single-command workflow (`pastir "<task>"` or `pastir -f <file>`) driven by a Claude Code orchestrator (defaulting to Sonnet) coordinating a read-only planner (Claude Opus), an implementer (Claude Sonnet), and an independent read-only reviewer (Codex / GPT-6.2 Sol) until `VERDICT: APPROVE` or `--max` iterations.
  - Interactive mode (allowing live steering) and unattended `--headless` mode.
  - Full per-run audit trail stored under `.pastir/runs/<timestamp>/` (`task.md`, `plan.md`, `NN-role.prompt.md`, `NN-role.out.md`, `NN-role.log`, `NN-role.console`, `review-latest.md`, and `summary.md`).
- **Role and CLI configuration** (`config/roles.conf`):
  - Configurable `*_CLI`, `*_MODEL`, and `*_FLAGS` per role, supporting `claude`, `codex`, and optional `omp` (Oh My Pi).
- **Git branch handling and safety guardrails**:
  - Creates a fresh `pastir/<timestamp>` branch per run by default, or works on the checked-out branch with `--current-branch` / `NEW_BRANCH=no` (overrideable with `--new-branch`).
  - Refuses to start with uncommitted changes (`--allow-dirty` permitted only in new-branch mode) or on a detached HEAD in current-branch mode, verifies branch identity before committing, and never pushes.
- **Herdr and Windows/PowerShell + WSL integration** (`install.sh`, `windows/pastir.ps1`):
  - Opens each subagent in its own Herdr terminal (`pastir-<run>-NN-role`) when `hc` is reachable from WSL, with automatic inline fallback and `USE_HC=yes|no` override.
  - PowerShell launcher (`pastir -C <path> "<task>"`) supporting WSL, UNC, and Windows paths with base64-encoded argument forwarding, hardened PowerShell 7 and 5.1 profile installation, and `config/path.env` capture for non-login shells.
- **Token usage optimizations**:
  - `LEAN_CLAUDE=yes` (default) disables MCP servers, Chrome MCP, and slash commands/skills on the orchestrator and Claude subagents (with enterprise `managed-mcp.json` detection and `--disallowedTools 'mcp__*'` fallback) and restricts orchestrator built-in tools.
  - `OUTPUT_PREVIEW_LINES=80` (default) caps subagent output returned to the orchestrator while keeping full transcripts in `NN-role.out.md` and preserving reviewer blocking/major findings.
  - Inline subagent output redirected to `NN-role.console`, lockfiles and minified assets filtered out of reviewer diff bodies (while still shown in diff stat), and concise role prompts.
- **Smoke test suite and documentation** (`tests/smoke.sh`, `README.md`, `logo.png`):
  - Automated smoke tests covering lean Claude flags, output previews, reviewer verdict extraction, and lockfile diff filtering.
  - Project documentation and logo covering installation, usage, Herdr/PowerShell setup, model configuration, token usage, and safety notes.
