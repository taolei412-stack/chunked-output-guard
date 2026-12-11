# chunked-output-guard

An Antigravity Skill that enforces chunked, modular execution and runtime stability guards across **all one-shot long-running tasks and large outputs** — preventing `stream reading error: unexpected EOF`, ghost writes (`ERR_FILE_NOT_FOUND`), OOM crashes, context overflow, missing-package errors, and retry loops.

## What It Guards Against
- **Stream Interruptions & Ghost Writes**: Hard cap of ≤ 150–200 lines (or ≤ 8 KB) per `write_file`/`edit_file` call, modular splitting with per-unit re-run support, incremental appending, no inline blobs, EOF chunk-halving (≤ 120 lines), and mandatory file-existence checks before running scripts.
- **Universal Long-Task Segmentation**: Applies to *every* one-shot long-running job — video rendering, slide/PDF/image batch generation, large code refactors, bulk data/ETL pipelines, and long reports. Enforces smoke-test-first validation and resumable per-chunk checkpoints.
- **Adaptive Hardware-Aware Anti-OOM**: Detects the current machine's RAM & CPU cores (`≤ 8 GB`, `16 GB`, `32 GB+`) to dynamically adjust segment lengths, Headless Chrome restart intervals, JS heap caps, temp directory cleanup, and `ffmpeg` thread limits (plus deterministic integer-frame alignment to prevent A/V drift).
- **Runtime & Context Hygiene**: Indexed on-demand retrieval for large multi-file libraries (preventing context overflow), native OS tools (`sips`, `ffprobe`, stdlib) before uninstalled packages like `PIL`, and honest reporting on auth/anti-bot walls instead of retry loops.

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
