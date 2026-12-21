# AGENTS.md — ai_universe_living_blog

- **Startup file cap & symlinks:** Keep `AGENTS.md` **<=200 lines and <24,000 bytes** (extract detailed specs/checklists into repo-local `.claude/skills/<name>/SKILL.md`). Keep `CLAUDE.md` and `GEMINI.md` directly symlinked to `AGENTS.md`; edit `AGENTS.md` only.

<!-- agent-harness:start -->
## Agent Navigation

Start here for any task. Read only the docs relevant to your goal.

**Read first:**
- `docs/agent/index.md` — full doc index and reading order

**Task routing:**
- Building a feature or refactoring → `docs/agent/architecture.md` + `docs/agent/quality.md`
- Runtime issue or debugging → `docs/agent/reliability.md`
- Security concern or secrets → `docs/agent/security.md`
- Current plans and open work → `docs/agent/plans.md`

**Validation before merge:**
```bash
npm test && python3 scripts/agent_repo_check.py
```

**This repo uses an AGENTS.md agent instructions file** — agents should read this as the primary instructions (with `CLAUDE.md` and `GEMINI.md` symlinked to it).
<!-- agent-harness:end -->

---

## Project Overview

AO worker living blog + novel engine. Per-repo PR lifecycle feed (blog) surfaced via MCP, with serialized AI worker fiction (novel) auto-generated per branch/PR and daily.

**Architecture**: TypeScript ESM, Express + JSON-RPC 2.0 over HTTP, memory storage with zero-config dev mode. Pattern-compatible with `ai_universe_convo_mcp`.

See `docs/agent/index.md` for the full doc index.

## Key Design Decisions

- **JSON dev storage**: zero Firebase credentials needed — `MemoryBlogStorage` is the default
- **Storage factory**: swap to Firestore via `--storage=firestore` or `--storage firestore` flag (blog server CLI arg) or `STORAGE_TYPE` env var; `FirestoreBlogStorage` and `--storage` CLI wiring are implemented; set `FIRESTORE_PROJECT_ID` explicitly, or leave unset to infer via ADC (production) or `FIRESTORE_EMULATOR_HOST` (local dev)
- **MCP over HTTP**: Express + JSON-RPC 2.0 — same pattern as `ai_universe_convo_mcp`
- **Traceability + narrative**: branch entries prioritize traceability; daily summaries prioritize narrative quality
- **Bead system**: 15 reusable story beads tracked across installments — add new beads to `beads.ts`
- **Editor pass is graceful**: if `ANTHROPIC_API_KEY` is missing, raw content is posted without editing

## PR Evidence Standard — /4layer Required

Every PR to this repo must include **4-layer evidence** before merge:
1. **Layer 1: Unit Tests** (`npm test`)
2. **Layer 2: Integration / End-to-End Tests** (`npm test -- --reporter=verbose`)
3. **Layer 3: MCP/HTTP API Tests (Real Local Server)** (`npm run dev:blog`, `/health`, JSON-RPC `POST /mcp`)
4. **Layer 4: Visual Evidence (Screenshots + Video) — REQUIRED** (minimum 3 captioned screenshots + 1 captioned ~30–60s screen recording in `docs/evidence/<branch>/`)

Full templates, directory structure, and commands: `.claude/skills/pr-evidence-4layer/SKILL.md`.

## MCP Server, Novel Engine & Env Reference

Directory layout (`src/shared`, `src/blog`, `src/novel`, `scripts/`), all 13 MCP tools (`create_post`, `get_post`, `list_posts`, `update_post`, `get_thread`, `list_threads`, `health_check`, `register_repo`, `unregister_repo`, `list_repos`, `update_repo`, `generate_api_key`, `chat_worker`), novel CLI pipelines (`branch-entry`, `daily-summary`), and all environment variables: `.claude/skills/mcp-novel-reference/SKILL.md`.
