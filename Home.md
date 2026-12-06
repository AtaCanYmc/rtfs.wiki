# Welcome to the rtfs Wiki

**`rtfs`** (*Read The F\*\*\*ing Script*) is an async Python 3.11+ **CLI, SDK, FastMCP server, and optional FastAPI HTTP API** for finding and parsing movie and TV screenplays into a canonical Pydantic v2 AST (`ScriptDocument`).

---

## Key Capabilities

- **Multi-format parsing**: PDF (`.pdf`, including dual-column dialogue and optional OCR for scanned PDFs), Final Draft (`.fdx` / `.xml`), Fountain (`.fountain`), HTML (`.html` / `.htm`), and plain-text transcripts (`.txt`).
- **Canonical AST**: Strongly typed Pydantic v2 models (`ScriptDocument`, `Scene`, `Action`, `Dialogue`, `Transition`) with 1-indexed scenes and character normalization.
- **Built-in providers**: `imsdb`, `scriptslug`, `tvwriting`, and `subslikescript`, plus extensible third-party providers via the `rtfs.providers` entry-point group.
- **Exports**: `json`, `jsonl`, `fountain`, `txt`, and `fdx`.
- **Caching & SSRF protection**: Pluggable cache backends (`disk://`, `redis://` / `rediss://`, `memory://`, `none://`) and DNS-pinned, SSRF-hardened HTTP fetching.
- **Integrations**: Built-in FastMCP server (`rtfs mcp`) and optional FastAPI HTTP server (`rtfs serve`).

---

## Quickstart

### Installation

```bash
pip install pyrtfs
# Optional extras: mcp, api, redis, ocr, semantic, tui, all
pip install "pyrtfs[all]"
```

### CLI

```bash
# Search and fetch a screenplay
rtfs search "Inception"
rtfs get "Inception" --format json

# Parse a local screenplay offline
rtfs parse path/to/script.pdf --format fountain

# Inspect environment & dependencies
rtfs doctor
```

### Python SDK

```python
import asyncio
from rtfs import RTFSClient

async def main() -> None:
    async with RTFSClient() as client:
        doc = await client.get_document("Inception")
        print(f"{doc.metadata.title}: {len(doc.scenes)} scenes")

asyncio.run(main())
```

---

## Documentation & Guides

- **Repository README**: [README.md](https://github.com/AtaCanYmc/rtfs/blob/main/README.md)
- **Contributing & Conventions**: [CONTRIBUTING.md](https://github.com/AtaCanYmc/rtfs/blob/main/CONTRIBUTING.md)
- **Provider Plugin Kit**: [docs/plugin-kit.md](https://github.com/AtaCanYmc/rtfs/blob/main/docs/plugin-kit.md)
- **Agent Skill**: [skills/rtfs/SKILL.md](https://github.com/AtaCanYmc/rtfs/blob/main/skills/rtfs/SKILL.md)

---

## Development & Checks

```bash
make check   # runs ruff check, mypy src/rtfs, and pytest
```