# rtfs (`pyrtfs`)

`rtfs` is an async Python 3.11+ CLI, SDK, FastMCP server, and optional FastAPI service for fetching, parsing, diffing, and exporting movie and TV screenplays (`.pdf`, `.fdx`, `.fountain`, `.xml`, `.html`, `.txt`) into a strict Pydantic v2 `ScriptDocument` AST.

![rtfs System Architecture](https://raw.githubusercontent.com/AtaCanYmc/rtfs/main/docs/diagrams/architecture.svg)

## Quick Start

```bash
# Install with all optional extras (recommended)
uv tool install "pyrtfs[all]"

# Or via Homebrew
brew install AtaCanYmc/tap/rtfs

# Or run the HTTP API + Redis cache via Docker
docker compose up -d
```

## Navigation by Role

| Role | Start Here |
| :--- | :--- |
| Screenwriters & Filmmakers | [[CLI Reference|CLI-Reference]] |
| AI & Agent Builders | [[MCP Server|MCP-Server]], [[Agent Skills|Agent-Skills]] |
| ML & NLP Engineers | [[Python SDK & AST|Python-SDK-and-AST]] |
| Backend & Security Engineers | [[Security & Deployment|Security-and-Deployment]] |
