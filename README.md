# OpenCode MCP Jobs

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**English** | [Español](#español)

A local [MCP](https://modelcontextprotocol.io/) server that lets an agent launch
**persistent, non-blocking [OpenCode](https://opencode.ai/) jobs**. A call
returns a `job_id` immediately; state is stored in SQLite, so jobs can be polled,
answered or resumed even after the MCP restarts.

## Requirements

- Python 3.10+ (the project is developed on 3.14, see `.python-version`).
- The [OpenCode CLI](https://opencode.ai/docs/cli/) installed, on your `PATH`
  and with at least one provider configured. Check with `opencode models`.
- An MCP client: Claude Desktop, Claude Code, OpenCode, or any stdio MCP client.
- Optional: [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)
  is only needed if you use `orchestration: "ulw"`.

## Installation

```bash
git clone https://github.com/nosolosoft/opencode-mcp.git
cd opencode-mcp
python -m venv .venv
.venv/bin/pip install -r requirements.txt   # or: uv pip install -r requirements.txt
```

### Configure your MCP client

Claude Desktop / Claude Code (`mcpServers`; see also
[`claude_desktop_config.json`](claude_desktop_config.json)):

```json
{
  "mcpServers": {
    "opencode": {
      "command": "/path/to/opencode-mcp/.venv/bin/python",
      "args": ["-m", "src.services.fast_mcp.opencode_server"],
      "cwd": "/path/to/opencode-mcp",
      "env": { "PYTHONPATH": "/path/to/opencode-mcp" }
    }
  }
}
```

OpenCode:

```json
{
  "opencode": {
    "type": "local",
    "command": ["/path/to/opencode-mcp/.venv/bin/python", "-m", "src.services.fast_mcp.opencode_server"],
    "environment": {
      "PYTHONPATH": "/path/to/opencode-mcp",
      "OPENCODE_JOB_DB": "~/.local/state/opencode-mcp/jobs.db",
      "OPENCODE_SERVE_PORT": "4097"
    },
    "enabled": true,
    "timeout": 30000
  }
}
```

The MCP starts its own `opencode serve` on `127.0.0.1:4097` with a configuration
where the `opencode` MCP is disabled, so a delegated session cannot call itself.

## Quick example

1. Discover what is available (optional but recommended):

   ```text
   opencode_list_agents(directory="/abs/path/to/project")
   opencode_list_models(provider="anthropic")
   ```

2. Start a job. It returns right away with its `job_id`:

   ```text
   opencode_job_start(
     message="Add unit tests for the parser module",
     directory="/abs/path/to/project",
     model="provider/model-id"      # exact ID from opencode_list_models; omit for OpenCode's default
   )
   ```

3. Poll and read:

   ```text
   opencode_job_status(job_id="<job_id>")
   opencode_job_result(job_id="<job_id>")
   ```

4. If the status is `waiting_input` (OpenCode asks for a permission or a
   question), answer with `opencode_job_respond(job_id, interaction_id, decision="once")`.

## Tools

| Tool | Purpose |
|------|---------|
| `opencode_job_start` | Start a job. Takes `message`, `directory` (both required), `agent`, `model`, `variant`, `session_id`, `orchestration`, `max_runtime_seconds`, `max_output_tokens`. |
| `opencode_job_status` | Lifecycle, health, activity and pending interaction. |
| `opencode_job_result` | Output, reasoning and tool calls in chunks (`offset`, `limit`). |
| `opencode_job_respond` | Resolve a permission (`once`, `always`, `reject`) or answer a question. |
| `opencode_job_cancel` | Abort the session. |
| `opencode_job_list` | Recent jobs. |
| `opencode_list_agents` | Agents available in a project. |
| `opencode_list_models` | Exact `provider/model` IDs. |
| `opencode_list_sessions` | OpenCode CLI sessions. |
| `opencode_health_check` | SQLite, delegated server, CLI and models. |

Agent and model names are validated; an invalid one returns the list of valid
values. `orchestration` is `direct` by default; `ulw` additionally activates
oh-my-openagent.

## Behaviour

- There is no default execution timeout. `max_runtime_seconds` applies only if
  requested and does not count time spent waiting for an interaction.
- No events for a while marks health as `stale` (default 180 s); it does not
  cancel the job. Abandoned interactions expire after 24 hours.
- State lives in `~/.local/state/opencode-mcp/jobs.db` (override with
  `OPENCODE_JOB_DB`). Full results stay in the OpenCode session; SQLite keeps
  metadata, interactions and an output snapshot.

Settings are read from environment variables with the `OPENCODE_` prefix (see
`src/services/fast_mcp/opencode_server/settings.py`).

## Security

The job database may contain prompts and model output. It is stored locally and
is not meant to be committed; `.gitignore` already excludes `*.db` and `.env*`.
The delegated server only listens on `127.0.0.1`.

## Development

```bash
PYTHONPATH=. .venv/bin/pytest tests -q
PYTHONPATH=. .venv/bin/python -m src.services.fast_mcp.opencode_server
```

## License

[MIT](LICENSE)

---

## Español

Servidor [MCP](https://modelcontextprotocol.io/) local para lanzar **trabajos
persistentes de [OpenCode](https://opencode.ai/) sin bloquear** al agente. Cada
llamada devuelve un `job_id` al instante; el estado se guarda en SQLite y se
puede consultar, responder o reanudar aunque el MCP se reinicie.

### Requisitos

- Python 3.10+ (se desarrolla con 3.14, ver `.python-version`).
- [CLI de OpenCode](https://opencode.ai/docs/cli/) instalado, en el `PATH` y con
  algún proveedor configurado. Compruébalo con `opencode models`.
- Un cliente MCP: Claude Desktop, Claude Code, OpenCode u otro por stdio.
- Opcional: [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent),
  solo si usas `orchestration: "ulw"`.

### Instalación

```bash
git clone https://github.com/nosolosoft/opencode-mcp.git
cd opencode-mcp
python -m venv .venv
.venv/bin/pip install -r requirements.txt   # o: uv pip install -r requirements.txt
```

Después añade el servidor a tu cliente MCP con los bloques JSON de arriba
(sustituyendo `/path/to/opencode-mcp` por tu ruta absoluta).

### Flujo

1. `opencode_job_start` con un directorio absoluto devuelve el `job_id`.
2. Consulta `opencode_job_status` y `opencode_job_result`.
3. Si el estado pasa a `waiting_input`, OpenCode pide un permiso o una
   respuesta: contesta con `opencode_job_respond`.
4. `opencode_job_cancel` aborta la sesión.

Para elegir modelo, llama antes a `opencode_list_models` y pasa el ID exacto
`provider/model`; si lo omites, decide OpenCode según su configuración. No hay
timeout por defecto: `max_runtime_seconds` solo aplica si se pide. La falta de
eventos marca la salud como `stale` sin cancelar, y las interacciones
abandonadas vencen a las 24 h.

### Seguridad

La base de datos de trabajos puede contener prompts y salidas de modelos. Es
local y no debe subirse a git (`.gitignore` ya excluye `*.db` y `.env*`).
