# Serving tool groups over MCP

Any [tool-group directory](toolgroups.md) can be exposed as a
[Model Context Protocol](https://modelcontextprotocol.io) server, so the same
capability bundles your agent uses internally are directly attachable to
Claude Code, Claude Desktop, Cursor, or any MCP client.

## Install

```bash
pip install "forging-sdk[mcp]"
```

## Serve a groups directory

```bash
forging mcp --groups-root ./groups
```

- Deferred groups appear to the client through the standard `load_tools`
  meta-tool; when the model loads one, the server emits a
  `tools/list_changed` notification so the client refreshes.
- Pass `--eager` to load every group at startup instead (all tools visible
  immediately).
- Group modules that live inside the groups root are importable
  automatically — no packaging required.

## Try the bundled demo

From the repo root:

```bash
forging mcp --groups-root examples/toolgroups
```

This serves a two-tool `notes` group (`save_note`, `list_notes`).

## Client configuration

Claude Code:

```bash
claude mcp add my-tools -- forging mcp --groups-root /abs/path/to/groups
```

Claude Desktop / Cursor (`mcpServers` JSON):

```json
{
  "mcpServers": {
    "my-tools": {
      "command": "forging",
      "args": ["mcp", "--groups-root", "/abs/path/to/groups"]
    }
  }
}
```

## Programmatic use

```python
from forging_sdk.toolgroups import ToolRegistry, register_groups
from forging_sdk.toolgroups.mcp import serve_stdio

registry = ToolRegistry()
register_groups(registry, groups_root)
await serve_stdio(registry, name="my-tools")
```

`build_mcp_server(registry)` returns the underlying low-level `mcp` server if
you want to mount it on a different transport.
