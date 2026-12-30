---
name: pr-evidence-4layer
description: Mandatory 4-layer PR evidence standard (unit, integration, live MCP/HTTP API, and visual screenshots+video) for ai_universe_living_blog.
---

# PR Evidence Standard — /4layer Required

Every PR to this repo must include **4-layer evidence** before merge. Adapted for TypeScript/Node.js:

### Layer 1: Unit Tests
```bash
npm test
# Vitest — all tests must pass. Attach: test output (pass/fail counts, timing)
```

### Layer 2: Integration / End-to-End Tests
```bash
# Run any integration tests (tests/ directory)
npm test -- --reporter=verbose
# Attach: full test output with file paths
```

### Layer 3: MCP/HTTP API Tests (Real Local Server)

Use an isolated test environment. Supply the same temporary test-only `AUTH_API_KEY` through the process environment in both terminals before capture. Disable shell tracing and keep the key out of recordings, logs and command arguments. Use a fresh run directory because memory storage does not isolate the registry.

```bash
# Terminal 1, at the candidate revision, with local in-memory storage
: "${AUTH_API_KEY:?missing test key}" "${OUTPUT_ROOT:?missing run directory}"
mkdir -m 700 "$OUTPUT_ROOT/registry" &&
  DATA_DIR="$OUTPUT_ROOT/registry" AUTO_SCAN_ENABLED=false PORT=8888 STORAGE_TYPE=memory npm run dev:blog
```

Wait for **this launch** to print `Blog MCP server running on port 8888` from
the successful listen callback. Stop on a bind failure, exit or restart, even
if the watcher stays alive. Never use responses from a pre-existing listener.
Keep the server in the foreground during capture and stop it with Ctrl-C afterward.

```bash
# Terminal 2. Pipe the same header into every MCP call, including create and list.
set -eo pipefail
curl -fsS http://localhost:8888/health | jq -e 'select(.status == "ok")'
printf 'x-api-key: %s\n' "${AUTH_API_KEY:?missing test key}" |
  curl -fsS -H @- http://localhost:8888/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"health_check","params":{}}' |
  jq -e 'select(.result.isError == false and (.result.content[0].text | fromjson | .status == "healthy"))'
# Attach server logs and responses, including create_post and list_posts below.
```

### Layer 4: Visual Evidence (Screenshots + Video) — REQUIRED
**This layer is mandatory for every PR.** Must include:

1. **Screenshots with captions** (minimum 3):
   - Server startup log (caption: "Server started on port 8888")
   - Health endpoint response in terminal (caption: "Health check returns OK")
   - At least one MCP tool call response (caption: "create_post tool call succeeds")

2. **Screen recording with captions** (minimum 1, ~30–60 seconds):
   - Record the full flow: start server → health check → create_post → list_posts
   - Narrate in captions what each step demonstrates
   - Save as `.mp4` or `.gif` in `docs/evidence/<branch>/`

**Evidence directory structure:**
```
docs/evidence/<branch-name>/
  layer1-tests.txt          # npm test output
  layer2-integration.txt    # integration test output
  layer3-api/
    health.json             # curl /health response
    create_post.json        # tool call response
    list_posts.json         # tool call response
  layer4-visual/
    01-server-startup.png   # caption in filename or companion .md
    02-health-check.png
    03-mcp-tool-call.png
    demo.mp4                # screen recording with captions
  evidence.md               # summary linking all artifacts
```

**Evidence summary template** (`evidence.md`):
```markdown
## PR Evidence — <branch>

### Layer 1: Unit Tests
- Result: PASS / FAIL
- Output: [layer1-tests.txt](layer1-tests.txt)

### Layer 2: Integration Tests
- Result: PASS / FAIL
- Output: [layer2-integration.txt](layer2-integration.txt)

### Layer 3: API Tests (Real Server)
- Health: [health.json](layer3-api/health.json)
- create_post: [create_post.json](layer3-api/create_post.json)

### Layer 4: Visual Evidence
- Screenshots: 01-server-startup.png, 02-health-check.png, 03-mcp-tool-call.png
- Recording: [demo.mp4](layer4-visual/demo.mp4) — shows full flow: start → health → create_post → list_posts
```
