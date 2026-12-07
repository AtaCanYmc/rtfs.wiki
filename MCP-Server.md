# FastMCP Server (`rtfs mcp`)

`rtfs mcp` exposes progressive-disclosure screenplay tools, resources, and Jinja2-backed prompts so AI agents navigate scripts without flooding context windows.

![rtfs Progressive-Disclosure MCP Sequence](https://raw.githubusercontent.com/AtaCanYmc/rtfs/main/docs/diagrams/mcp-sequence.svg)

## Transports & Sandboxing

```bash
# Default stdio transport
rtfs mcp --transport stdio

# SSE or streamable-http with directory sandboxing
rtfs mcp --transport streamable-http --host 127.0.0.1 --port 8000 --allowed-root ./scripts
```

- **Directory Sandboxing**: Set `--allowed-root` (repeatable) or `RTFS_MCP_ALLOWED_ROOTS` to restrict local file parsing.
- **LRU AST Cache**: `MCPService` caches up to 32 parsed `ScriptDocument` ASTs in memory.
- **Progress Notifications**: `parse_local_script` runs off the event loop (`asyncio.to_thread`) and reports progress for long OCR/PDF parses.

## Tools (13)

| Category | Tools |
| :--- | :--- |
| Discovery & Reading | `search_scripts`, `get_script_overview`, `get_scenes` (max 10 scenes), `search_dialogue`, `search_action`, `search_scenes_semantic` |
| Analysis & Local | `get_character_profile`, `get_script_stats`, `get_production_breakdown`, `parse_local_script`, `diff_scripts`, `list_providers`, `get_cache_info` |

## Resources (6) & Prompts (5)

- **Resources**: `rtfs://script/{source}/{slug}/fountain`, `overview`, `scenes/{offset}/{limit}`, `stats`, `breakdown`, and `rtfs://schema/script-document`.
- **Jinja2 Prompts**: `script_coverage`, `table_read`, `shot_list`, `draft_comparison`, `character_study`.

## Claude Desktop / Cursor Config

```json
{
  "mcpServers": {
    "rtfs": {
      "command": "rtfs",
      "args": ["mcp", "--transport", "stdio"],
      "env": {
        "RTFS_CACHE_URL": "disk://~/.cache/rtfs"
      }
    }
  }
}
```
