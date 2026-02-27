# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a **1C MCP Server** project: a Python MCP proxy server that bridges AI clients (Claude Desktop, Cursor, etc.) to 1C:Enterprise via the Model Context Protocol. The only component developable/testable in this VM is the **Python proxy** (`src/py_server/`). The 1C:Enterprise backend is a proprietary commercial ERP that cannot be installed here.

### Running the Python proxy

- Activate venv: `source /workspace/venv/bin/activate`
- **HTTP mode**: `python -m src.py_server http --port 8000`
- **Stdio mode**: `python -m src.py_server` (default)
- CLI help: `python -m src.py_server --help`
- A `.env` file in `/workspace` provides `MCP_ONEC_URL`, `MCP_ONEC_USERNAME`, `MCP_ONEC_PASSWORD` (required). See `src/py_server/env.example` for all options.

### Key endpoints (HTTP mode)

| Endpoint | Description |
|---|---|
| `GET /` | Root - lists available endpoints |
| `GET /info` | Server info |
| `GET /health` | Health check (reports 1C connectivity) |
| `POST /mcp/` | Streamable HTTP MCP transport |
| `GET /sse` | SSE MCP transport |

### Testing caveats

- **No automated test suite exists** in this codebase. Validation is done via import checks, `py_compile`, and manual endpoint testing with `curl`.
- The `/health` endpoint will show `"unhealthy"` or `"starting"` without a real 1C:Enterprise backend; this is expected behavior in the cloud VM.
- The MCP protocol endpoints (`/mcp/`, `/sse`) issue session IDs and accept connections, but MCP tool calls require a live 1C backend to proxy to.

### Linting

No dedicated linter config (pylint/flake8/ruff) is present. Use `python -m py_compile <file>` or `python -m compileall -q src/py_server/` for syntax validation.

### Architecture references

- `src/py_server/agents.md` — full architecture doc for the Python proxy (modules, flows, OAuth2, extension points).
- `src/1c_ext/agents.md` — architecture doc for the 1C extension side.
- `src/py_server/README.md` — user-facing setup and usage guide.
