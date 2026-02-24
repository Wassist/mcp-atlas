# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

MCP-Atlas is a benchmark for evaluating AI models' tool-use capabilities across 36 MCP servers. It has two main services:

- **agent-environment** (port 1984): Docker container hosting 36 MCP servers, exposing `/call-tool`, `/list-tools`, `/enabled-servers` HTTP endpoints.
- **mcp_completion** (port 3000): FastAPI service providing `/v2/mcp_eval/run_agent` endpoint that connects LLMs to MCP servers via an agentic loop.

### Running services

1. **Start Docker daemon** (needed in cloud VM): `sudo dockerd &>/tmp/dockerd.log &` then wait ~3s.
2. **Start agent-environment**: `docker run --rm -d -p 1984:1984 --env-file .env --name agent-env agent-environment:latest` — takes ~40s to fully initialize. Wait for `curl -s http://localhost:1984/enabled-servers` to return 20 online servers.
3. **Start mcp_completion**: `cd services/mcp_eval && LLM_API_KEY=<key> uv run python -m mcp_completion.main` — requires `LLM_API_KEY` env var to start. Without a real API key, set a placeholder to start the server (LLM calls will fail but the service will run).

### Lint and tests

- **agent-environment lint**: `cd services/agent-environment && uv run ruff check .`
- **agent-environment tests**: `cd services/agent-environment && uv run pytest tests/`
- **mcp_eval lint**: `cd services/mcp_eval && uv run black --check .`

### Gotchas

- The Docker image must be tagged as `agent-environment:latest` for `make run-docker` to work. After pulling `ghcr.io/scaleapi/mcp-atlas:1.2.5`, run `docker tag ghcr.io/scaleapi/mcp-atlas:1.2.5 agent-environment:latest`.
- The cloud VM runs Docker-in-Docker and requires `fuse-overlayfs` storage driver and `iptables-legacy`. These are configured via `/etc/docker/daemon.json` and `update-alternatives`.
- The `.env` file is created from `env.template` at the repo root. Without API keys, 20 of 36 MCP servers work out of the box.
- `mcp_completion` loads `.env` from the repo root via `python-dotenv`. The service validates `LLM_API_KEY` on startup and will not start without it.
- Agent-environment container initialization downloads/installs packages inside the container on first start; this takes ~40 seconds.
