# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

MCP-Atlas is a benchmark for evaluating AI models' tool-use capabilities across 36 MCP servers. It has two main services:

| Service | Location | Port | Purpose |
|---|---|---|---|
| **agent-environment** | `services/agent-environment/` | 1984 | Docker container running MCP servers; exposes `/call-tool` and `/list-tools` |
| **mcp-completion** | `services/mcp_eval/` | 3000 | FastAPI agentic loop connecting LLMs to MCP servers via `/v2/mcp_eval/run_agent` |

### Lint, test, and build commands

- **Lint (agent-environment):** `cd services/agent-environment && uv run ruff check .`
- **Lint (mcp_eval):** `cd services/mcp_eval && uv run black --check .`
- **Test (agent-environment):** `cd services/agent-environment && uv run pytest tests/ -v`
- **Type check (agent-environment):** `cd services/agent-environment && uv run mypy .`

See the `Makefile` at the repo root for Docker build/run targets and `README.md` for the full quick-start guide.

### Running services

1. **agent-environment (Docker):** Copy `env.template` to `.env`, then:
   ```
   docker pull ghcr.io/scaleapi/mcp-atlas:1.2.5
   docker tag ghcr.io/scaleapi/mcp-atlas:1.2.5 agent-environment:latest
   docker run -d --name mcp-atlas -p 1984:1984 --env-file .env agent-environment:latest
   ```
   Wait ~50s for startup. Verify with: `curl -s http://localhost:1984/enabled-servers | jq -c`

2. **mcp-completion (port 3000):** Requires `LLM_API_KEY` set in `.env`. Start with `make run-mcp-completion` or:
   ```
   cd services/mcp_eval && uv run python -m mcp_completion.main
   ```

### Non-obvious caveats

- **Docker in this VM** requires `fuse-overlayfs` storage driver and `iptables-legacy`. The Docker daemon must be started manually: `sudo dockerd &>/tmp/dockerd.log &`. After starting, run `sudo chmod 666 /var/run/docker.sock` for non-root access.
- **agent-environment takes ~50 seconds** to fully initialize all 20 default MCP servers after `docker run`. Do not call endpoints until `curl -s http://localhost:1984/enabled-servers` returns HTTP 200.
- **mcp-completion will not start** without `LLM_API_KEY` in `.env`. Set a placeholder value if you only need the server running for non-LLM endpoint tests.
- The `Makefile` lists a `test` target in `.PHONY` but does not define a recipe for it. CI (`make test`) may fail. Use `uv run pytest` directly in `services/agent-environment/`.
- The `.env` file (created from `env.template`) is gitignored and must be recreated per session. 16 optional API keys control which of the 36 MCP servers start; 20 servers require no keys.
