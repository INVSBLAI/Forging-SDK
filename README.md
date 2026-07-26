# Forging-SDK

The open capability layer of the [Forging](https://forging.dev) platform —
what generated apps consume, what plugin authors extend, and a set of
agent-infrastructure primitives you can use in **any** LLM agent, no Forging
account required.

MIT licensed.

## Use it standalone (no Forging required)

**`forging_sdk.toolgroups`** — declarative, lazily-loaded tool groups for LLM
agents. A JSON-Schema tool registry where capabilities are TOML-manifest
bundles the model loads on demand (via a synthesized `load_tools` meta-tool or
by calling a deferred tool directly), with single-level group inheritance, a
whitelist resolver for untrusted classifier output, and typed scoped-subagent
definitions. Zero runtime dependencies. → [docs/toolgroups.md](docs/toolgroups.md)

```python
from forging_sdk.toolgroups import ToolRegistry, register_groups

registry = ToolRegistry()
register_groups(registry, groups_root)          # discovers */toolgroup.toml
schemas = registry.list_schemas()               # small surface + load_tools
results = await registry.execute_batch(calls)   # read-concurrent / write-serial
```

**MCP server** — any tool-group directory is directly attachable to Claude
Code, Claude Desktop, or Cursor:

```bash
pip install "forging-sdk[mcp]"
forging mcp --groups-root examples/toolgroups   # bundled demo group
```

→ [docs/mcp.md](docs/mcp.md)

## Use it with Forging

| Path | What |
|------|------|
| `rooms/` | `@forging/rooms` — React hooks + Zod schemas + wire-format types for realtime multiplayer rooms. Apps `import { useRoomState, useRoomPresence } from '@forging/rooms'`. |
| `python/` | `forging-sdk` — Python SDK for plugin authors: register content types, intent handlers, lifecycle hooks, and builder tools. Includes `forging_sdk.toolgroups` above. |
| `templates/` | App scaffolds Forging generates from (`vite-react-shadcn`, `vite-react-ai-chat`) — working starters hardened for LLM extension. |
| `examples/apps/` | Reference apps. `trivia/` shows a multiplayer app built on `@forging/rooms`. |
| `examples/plugins/` | Reference plugins. `haiku-poem/` registers a new content type via the Python SDK. |
| `examples/toolgroups/` | Runnable demo tool group for the MCP server. |
| `docs/` | Usage docs. |

Forging is a platform where users describe what they want and an agent
(Hephaestus) generates a real, deployable app. Every generated app needs a
stable, well-typed surface to import from — that surface is this repo. If you
fork an app generated on Forging, this is the only dependency you need to
understand to keep building on it.

## What's **not** in here

- Server implementations (FastAPI backend, rooms infrastructure) — private.
- The orchestrator + builder agent runtime — private.
- Production secrets, account IDs, deployment scripts — never.

This SDK defines *what apps and agents can do*. The private repos define
*how Forging runs that at scale*.

## Development

```bash
cd python
uv sync --all-extras
uv run pytest        # includes toolgroups + MCP adapter tests
uv run ruff check .
```

Rooms (TypeScript):

```bash
cd rooms
bun install && bun run test
```

## Distribution

- `@forging/rooms`: `bun add github:INVSBLAI/Forging-SDK#<sha>` (npm publish
  once the API stabilizes).
- `forging-sdk` (Python): installable from source today; PyPI publish planned.

## Contributing

See `CONTRIBUTING.md`. The SDK is intentionally narrow: every export should
be something a generated app, a plugin author, or an agent builder would
import directly. For new capabilities, open an issue describing the use case
first.

## License

MIT (see `LICENSE`).
