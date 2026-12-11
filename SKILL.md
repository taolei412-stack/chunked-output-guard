---
name: chunked-output-guard
description: >-
  Enforce chunked, modular execution and runtime stability guards across ALL
  one-shot long-running tasks and large outputs to prevent Antigravity errors:
  stream interruptions (`stream reading error: unexpected EOF`), ghost writes
  (`ERR_FILE_NOT_FOUND`), OOM crashes (adaptive to host RAM/CPU), context
  overflow, missing packages, audio/video drift, and auth retry loops.
  Activate whenever generating long files (>150 lines), running multi-step
  batch/pipeline jobs (video rendering, PPTX/PDF/doc generation, bulk data
  processing, large refactors, multi-page apps, long reports), querying large
  asset libraries, or resuming after any stream/network error.
---

# Chunked Output & Stability Guard

## Purpose
Prevent `stream reading error: unexpected EOF`, ghost/missing files after stream interrupts, host OOM crashes, context overflow, missing-dependency crashes, and infinite retry loops across **all one-shot long-running tasks** — not limited to video rendering or slide decks, but covering any large code generation, batch processing, media/document pipeline, migration, or multi-stage workflow.

---

## 1. Chunked & Modular Writing (Prevent Stream EOF & Ghost Writes)

1. **Size Ceiling per Tool Call**
   - Keep every `write_file` or `edit_file` payload to **≤ 150–200 lines** (or **≤ 8 KB**).
   - Never emit a 300+ line monolithic script, template, or document in one tool call.
2. **Modular Splitting & Targeted Re-Run**
   - Split any multi-part generator, app, refactor, or pipeline into focused modules:
     - Shared engine / styles / utilities (`engine.py`, `styles.css`)
     - Content or task chunks (`part1.py`, `part2.py`, ~10–15 items per file)
     - Thin entry runner (`run.py`) that **accepts slice/page/segment arguments** so a single failed or edited unit can be re-run without re-executing the whole job.
3. **Incremental Appending (Single Long Documents)**
   - When a file must remain unified (long Markdown report, spec, config), create the outline with `write_file`, then append sections incrementally with `write_file` (`Append: true`) or targeted `edit_file`.
4. **No Inline Blobs**
   - Never embed large raw JSON dumps, base64 assets, or giant static tables inside scripts; load them from disk at runtime.
5. **EOF Recovery & Ghost-Write Verification (`ERR_FILE_NOT_FOUND` Guard)**
   - If a turn fails with `stream reading error: unexpected EOF` or a network disconnect, **do NOT retry the same oversized write** — immediately halve the chunk size (≤ 120 lines/call).
   - **Before executing any build, render, or batch script**, verify that every newly written target file actually exists on disk and is non-empty.

---

## 2. Universal Segmentation for All Long-Running Tasks

Apply these rules to **every** one-shot long-running job (batch rendering, PPTX/PDF/image generation, bulk ETL/scraping, multi-file migrations, long audio/video pipelines, etc.):

1. **Smoke-Test First, Full Run Second**
   - Always run a fast sample check first (e.g., 1st item, 1st page, or a ~5-second keyframe/cover preview) and verify output quality before launching the full batch.
2. **Checkpoint & Resumable Chunks**
   - Break long jobs into independent, idempotent chunks that write intermediate outputs to disk, so a failure mid-run resumes from the failed chunk instead of restarting from zero.
3. **Adaptive Hardware-Aware Segmentation & Anti-OOM**
   - Before launching heavy compute, browser-based rendering, or batch jobs, inspect the current machine's RAM and CPU cores (e.g., `sysctl -n hw.memsize hw.ncpu` on macOS, `nproc` / `/proc/meminfo` on Linux) and scale segment length, memory ceilings, and concurrency accordingly:
     - **≤ 8 GB RAM**: short segments (e.g., ≤ 60–90 video frames or small batch size), strict heap cap (`--js-flags=--max-old-space-size=384`), low concurrency (`-threads 2`).
     - **16 GB RAM**: medium segments (e.g., ≤ 150 frames / ~5s @ 30fps), `--js-flags=--max-old-space-size=512`, moderate concurrency (`-threads 4`).
     - **32 GB+ RAM**: larger segments (e.g., ≤ 300–450 frames / 10–15s @ 30fps), `--js-flags=--max-old-space-size=1024`, concurrency scaled to `min(8, cpu_cores / 2)`.
   - Periodically recycle heavy worker processes (e.g., restart Headless Chrome at every segment boundary) and clean temporary directories (`/tmp/chrome_*` or OS temp folders) immediately after each chunk.
   - For Headless Chrome rendering, prefer `--disable-gpu --disable-gpu-compositing` by default; isolate hardware GPU/WebGL2 flags only to short clips that require them, then concatenate losslessly.
   - External media/video skills must **never override** the host-adapted thread cap or segmented process-restart policy.
4. **Deterministic Timing for Media & Animations (Prevent A/V Drift)**
   - Quantize timeline cuts and animation boundaries to integer frames (e.g., `30fps`).
   - For frame-by-frame HTML/CSS/JS rendering, strip `hover`, click, `setInterval`, and `requestAnimationFrame`, driving state deterministically from frame index (`t = frameIndex / fps`).

---

## 3. Runtime & Context Hygiene

1. **Anti-Context-Overflow (Indexed On-Demand Retrieval)**
   - Never bulk-read large multi-file asset, template, or component libraries into context. Query via a lightweight index or CLI script first, then read only the 1–2 needed files.
2. **Native Lightweight Tooling (Prevent `ModuleNotFoundError`)**
   - Prefer built-in OS tools and standard library utilities (e.g., `sips` on macOS, `ffprobe`, `file`, Python stdlib) before assuming uninstalled third-party packages like `PIL/Pillow`.
3. **Respect Access & Auth Boundaries (Prevent Retry Loops)**
   - When encountering login-gated documents or anti-bot/collapsed platform content, skip honestly and report the block to the user — never loop or attempt to bypass authentication or anti-scraping controls.

---

## Quick Pre-Flight Checklist
- Writing > 150–200 lines? → **Split into modules or append in chunks.**
- Just recovered from EOF? → **Drop chunk size to ≤ 120 lines and verify files exist on disk.**
- Running any long-running/batch job? → **Check host RAM/CPU → smoke-test 1 sample → run in resumable, hardware-adapted chunks with periodic worker restart & temp cleanup.**
- Querying large libraries or media metadata? → **Use index scripts / native OS tools (`sips`, `ffprobe`), never bulk-read or assume uninstalled packages.**
