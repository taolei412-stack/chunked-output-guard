---
name: chunked-output-guard
description: >-
  Enforce chunked, modular file generation to prevent oversized single-turn
  outputs and stream interruptions (e.g., `stream reading error: unexpected EOF`).
  Activate whenever generating long scripts (>150 lines), multi-slide deck
  builders, large HTML/CSS/JS bundles, long reports, or resuming after any
  stream/network interruption.
---

# Chunked Output Guard (Prevent Stream EOF & Oversized Turns)

## Purpose
Prevent `stream reading error: unexpected EOF`, TLS/network timeouts, and retry loops caused by attempting to emit overly large file contents in a single model turn.

## Mandatory Rules

1. **Size Ceiling per Tool Call**
   - Keep every `write_file` or `edit_file` payload to **≤ 150–200 lines** (or **≤ 8 KB**).
   - Never emit a 300+ line monolithic script, template, or document in one tool call.

2. **Modular Splitting (Preferred for Code & Generators)**
   - For multi-part tasks (such as PPTX/PDF builders, multi-page apps, or complex pipelines), split into focused modules before writing:
     - Shared engine / helpers (`engine.py`)
     - Content chunks (`part1.py`, `part2.py`, `part3.py`, ~10–15 items per file)
     - Thin entry runner (`run.py`)
   - Write one module per turn (or two tiny modules if combined size stays under ~150 lines).

3. **Incremental Appending (For Single Long Documents)**
   - When a single file must remain unified (e.g., a long Markdown report, spec, or config):
     1. Create the header/outline with `write_file`.
     2. Append sections one by one using `write_file` with `Append: true` (or targeted `edit_file`).

4. **No Inline Blobs**
   - Never embed large raw JSON dumps, base64 images, or long static tables directly inside a script. Load them from disk at runtime instead.

5. **Error Recovery Protocol**
   - If a previous turn failed with `stream reading error: unexpected EOF` or a network disconnect:
     - **Do NOT** retry the same large `write_file` call.
     - Immediately halve the target chunk size (≤ 120 lines per call) and continue modularly.

## Quick Self-Check Before Calling `write_file`
- Is the content > 200 lines? → **Stop and split into modules or append in chunks.**
- Did the last attempt hit EOF? → **Drop chunk size to ≤ 120 lines immediately.**
