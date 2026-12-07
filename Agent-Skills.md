# Agent Skills Suite

Install the `rtfs` skill suite for Claude Code, Cursor, and Antigravity:

```bash
npx skills add AtaCanYmc/rtfs
```

## Included Skills

| Skill | Purpose |
| :--- | :--- |
| `rtfs` | Core CLI, Python SDK, and FastMCP reference |
| `script-doctor` | Studio coverage, pacing audit, and dialogue polish |
| `table-read` | Interactive line-by-line table reads, audition sides, and alt-takes |
| `shot-list` | Location stripboards, shot lists, and cast Day-Out-of-Days (DOOD) |
| `draft-diff` | Forensic comparison of two screenplay drafts |
| `script-corpus` | Multi-script JSONL dataset building and writer Style DNA |

CI enforces YAML frontmatter validity, CLI command coverage, and MCP Jinja2 prompt parity via `tests/test_skills_parity.py` and `tests/fixtures/skills_eval.json`.
