# CLI Reference (`rtfs`)

## Command Matrix

| Command | Purpose | Mode |
| :--- | :--- | :--- |
| `rtfs search` | Search providers and rank screenplay candidates (`--json`) | Online |
| `rtfs get` | Fetch, parse, filter, and export a screenplay | Online |
| `rtfs parse` | Parse a local `.pdf`, `.fdx`, `.fountain`, `.xml`, `.html`, or `.txt` file | Offline |
| `rtfs batch` | Batch fetch, parse, and export queries from a file | Online |
| `rtfs stats` | Compute scene, INT/EXT, and character dialogue analytics (`--json`) | Online / Offline |
| `rtfs diff` | Compare two local scripts at scene and dialogue level | Offline |
| `rtfs breakdown` | Export production breakdown (locations, continuity, `~1pg/min`, `--json`) | Offline |
| `rtfs schema` | Print canonical `ScriptDocument` JSON Schema | Offline |
| `rtfs view` | Open interactive Textual screenplay viewer (`pyrtfs[tui]`) | Offline |
| `rtfs serve` | Start FastAPI HTTP server (`pyrtfs[api]`) | Online / Offline |
| `rtfs mcp` | Start FastMCP server (`pyrtfs[mcp]`) | Online / Offline |
| `rtfs doctor` | Check Python, cache backend, optional extras, and `tesseract` (`--json`) | Offline |
| `rtfs cache` | Inspect (`info`) or clear (`clear`) the script cache | Offline |

## Common Workflows

```bash
# Search and emit machine-readable JSON
rtfs search "Interstellar" --json

# Fetch, filter by character and scene range, and export to Final Draft
rtfs get "Succession" --character "KENDALL" --scene-range "1-10" --format fdx --output kendall.fdx

# Parse local PDF (with optional Tesseract OCR for scanned PDFs)
rtfs parse ./script.pdf --format jsonl --output ./corpus.jsonl
rtfs parse ./scanned.pdf --ocr --format fountain --output ./scanned.fountain

# Multilingual (English INT./EXT. and Turkish İÇ./DIŞ.) breakdown
rtfs breakdown ./yerli.fountain --json
```

Shell completion is supported for `zsh`, `bash`, and `fish` (`rtfs --install-completion` / `rtfs --show-completion`).
