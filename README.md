# chunked-output-guard

An Antigravity Skill that enforces chunked, modular file generation to prevent oversized single-turn outputs and stream interruptions (`stream reading error: unexpected EOF`).

## Why
When an AI coding agent tries to emit a 300+ line monolithic script, multi-slide generator, or huge document in a single tool call, network fluctuations or stream limits can trigger `stream reading error: unexpected EOF` and trap the session in retry loops.

This skill enforces:
- **Hard cap per tool call**: ≤ 150–200 lines (or ≤ 8 KB) per `write_file` / `edit_file` call.
- **Modular splitting**: Split large generators/codebases into small modules (`engine.py`, `part1.py`, `part2.py`, `run.py`).
- **Incremental appending**: Use `Append: true` for long single-file documents.
- **No inline blobs**: Load large data from disk instead of embedding raw dumps.
- **Immediate EOF recovery**: Never retry the same oversized call; drop chunk size to ≤ 120 lines immediately.

## Installation (Antigravity)

### Global (all projects)
```bash
mkdir -p ~/.gemini/config/skills/chunked-output-guard
cp SKILL.md ~/.gemini/config/skills/chunked-output-guard/SKILL.md
```

### Workspace (single project)
```bash
mkdir -p .agents/skills/chunked-output-guard
cp SKILL.md .agents/skills/chunked-output-guard/SKILL.md
```
