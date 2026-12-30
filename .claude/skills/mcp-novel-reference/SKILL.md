---
name: mcp-novel-reference
description: Directory layout, MCP server tools, novel engine CLI/pipelines, and environment variables for ai_universe_living_blog.
---

# ai_universe_living_blog — Reference

## Directory Structure

```
src/
├── shared/          # shared types, logger (used by both subsystems)
│   ├── types.ts     # RepoKey, Poster, Post, Thread, NovelEntry, BlogStorage
│   └── logger.ts    # winston logger
├── blog/            # Blog MCP server
│   ├── server.ts    # Express HTTP MCP server (stdio-ready)
│   ├── storage.ts   # MemoryBlogStorage (JSON-file persistence optional)
│   └── tools.ts     # JSON-RPC method handlers
└── novel/           # Novel writing engine
    ├── engine.ts    # Main pipeline orchestrator
    ├── beads.ts     # Story bead system (15 beads, reusable across installments)
    ├── top-level-editor.ts  # Claude Sonnet editor pass (PR #680 narrative quality)
    ├── branch-generator.ts  # Per-branch/PR entry generator
    ├── daily-generator.ts   # Daily 1000+ word community summary
    └── cli.ts       # CLI for branch-entry and daily-summary commands

scripts/
├── run-local-server.ts   # Starts blog MCP + novel CLI dev runner
├── install-blog.sh       # Blog-only install
└── install-novel.sh      # Novel-only install
```

## MCP Server Usage

```bash
# Start blog MCP server
npm run dev:blog

# HTTP endpoint: http://localhost:8888/mcp
# Health: http://localhost:8888/health
```

**Tools** (POST JSON-RPC 2.0 to `/mcp`):
Use the tool name directly as `method` and pass its arguments in `params`.

Blog tools:
- `create_post` — log a PR lifecycle event or novel entry
- `get_post` — fetch a single post
- `list_posts` — list posts with cursor pagination
- `update_post` — update title, content, tags, status
- `get_thread` — fetch a thread with all its posts
- `list_threads` — list threads with cursor pagination
- `health_check` — server health
- `search_posts` — filter posts by query or event type
- `delete_post` — remove a post
- `get_repo_stats` — summarize repository activity

Repo tools (POST requests require credentials when AUTH_API_KEY is configured):
- `register_repo` — register a repo for auto-scan/webhook/novel modes
- `unregister_repo` — remove a repo
- `list_repos` — list all registered repos
- `update_repo` — update repo settings (enabled, modes, tokens)
- `generate_api_key` — generate a new API key for authorized access

Worker chat:
- `chat_worker` — character-consistent chat with fictional AI workers. Three inference backends tried in order: (1) `OPENCLAW_INFERENCE_URL` if set, (2) `ANTHROPIC_API_KEY` if set, (3) regex-only voice extraction fallback (no key required)

## Novel Engine Usage

Each novel CLI invocation starts with empty memory storage by default. A branch entry disappears on exit and a later daily summary sees no prior posts. For the examples below, set `STORAGE_TYPE=firestore` with the same authorized test project (`FIRESTORE_PROJECT_ID`) and collection (`FIRESTORE_COLLECTION`) in the server and both CLI sessions. Keep any emulator setting consistent across all three.

```bash
# Generate + post a per-branch entry
npm run dev:novel -- branch-entry \
  --repo=jleechanorg/ai_universe_living_blog \
  --session=ao-826 \
  --branch=feat/orch-yn4 \
  --pr=42

# Generate + post daily summary (requires the configured minimum posts for the day)
npm run dev:novel -- daily-summary \
  --repo=jleechanorg/ai_universe_living_blog \
  --session=ao-827 \
  --date=2026-03-25
```

**Novel pipeline** (per branch entry):
1. Generate raw entry (worker POV, event-driven)
2. Optional top-level editor pass (Claude Sonnet rewrite — requires `ANTHROPIC_API_KEY`)
3. Post to blog as `novel_branch_entry`

**Novel pipeline** (daily summary):
1. Fetch all blog posts for the day
2. Generate collective narrative (2–4 POV inserts, 1000+ words)
3. Top-level editor pass (preferred; falls back to raw post if `ANTHROPIC_API_KEY` is missing)
4. Post to blog as `novel_daily_summary`

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `8888` for `npm run dev:blog`, `8081` for `npm run run-local-server` | Blog MCP server port |
| `NODE_ENV` | `development` | Set to `production` for stricter CORS |
| `AGENT_ID` | `blog-mcp-server` | Agent ID for logging |
| `ANTHROPIC_API_KEY` | — | Top-level editor + chat_worker Tier 2 (Tier 3 regex fallback works without it) |
| `STORAGE_TYPE` | `file` (server), `memory` (novel CLI) | Storage: `file`, `memory` or `firestore` |
| `FIRESTORE_PROJECT_ID` | — | GCP project ID for Firestore (set explicitly, or inferred via ADC/emulator when available) |
| `FIRESTORE_COLLECTION` | `posts` | Firestore collection prefix |
| `FIRESTORE_EMULATOR_HOST` | — | Firestore emulator host (host:port) for local dev; used when `STORAGE_TYPE=firestore` |
| `ANTHROPIC_BASE_URL` | `https://api.anthropic.com` | Editor LLM base URL |
| `OPENCLAW_INFERENCE_URL` | — | chat_worker Tier 1: POST endpoint for local inference (no API key needed) |
| `ALLOWED_ORIGINS` | `*` (dev) | CORS origins in production |
