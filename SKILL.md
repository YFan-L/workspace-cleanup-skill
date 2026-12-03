---
name: workspace-cleanup
description: Safely inspect, clean up, or archive temporary and intermediate files in AI document, image, and data-analysis workspaces, and restore files from previous archives. Use when the user asks to clean up temporary files, tidy up a workspace or past tasks, wrap up a project, check what leftover files can be deleted, or recover archived drafts.
---
# workspace-cleanup

Safely scan AI generation and data-analysis workspaces, explain every file in plain language, let the user choose actions through clickable confirmation cards, and support timestamped archiving and restoration.

## When to Use

- The user asks to clean up temporary files, tidy up a workspace, or wrap up a finished task.
- The user wants to scan recent past tasks to see which ones still have leftover intermediate files.
- The user asks to recover or restore process files from a previous cleanup archive.

## Steps

### 1. Determine Scope

- **Current task**: Scan the active workspace directory.
- **Specific past task**: Locate the matching historical task workspace directory.
- **Global inventory**: When the user asks to check recent tasks with leftover files, list recent conversations, scan their workspace directories (ignoring internal `skills/` folders), summarize reclaimable size and file counts per task, and use `ask_question` so the user can pick which task to inspect.

### 2. Read-Only Scan and Classification

Never delete or move files during the scan. Classify user and task files into three tiers:

- **Protected (Never delete)**: Deliverables in `output/`, final reports or documents (`.pdf`, `.docx`, `.xlsx`, `.pptx`, `.html`), original user uploads, configuration files, and any image or data file actively referenced by a deliverable or retained script.
- **Suggested Cleanup (High confidence)**: Files in `intermediate/`, `tmp/`, or `cache/`, `.prev` overwrite backups, runtime caches (`__pycache__/`, `.DS_Store`, `*.log`, `*.tmp`, `*.bak`), empty files, and unreferenced files clearly marked `debug_`, `test_`, `_draft`, or `_tmp`.
- **Needs Confirmation (Possible reusable assets)**: Standalone processing scripts (`.py`, `.sh`, `.js`), unreferenced AI-generated images, intermediate data exports (`.csv`, `.json`), and `_v1` or `_old` versions.

### 3. Human-Readable Preview

Inspect file headers, top comments, row counts, or image metadata so each item in the preview includes:

- File name, human-readable size, and last-modified timestamp.
- One-sentence plain-language summary of what the file actually is.
- Reason for its classification (such as "unreferenced intermediate export" or "referenced by final HTML").
- For unreferenced generated images with opaque numeric filenames, display the image inline so the user can visually identify it before deciding.

### 4. Interactive Multi-Select Confirmation

Use `ask_question` so the user can confirm by clicking rather than typing:

- **Self-contained options**: Include the filename, size, purpose, and cleanup reason directly inside each option string so the user does not need to scroll back to remember why a file is listed.
- **Per-file vs. grouped options**: When there are 5 or fewer candidate files, list each file as its own multi-select checkbox. When there are more than 5, group identical high-confidence siblings (for example, `4 .prev backup files (1.1 MB) - old overwrites`) while keeping ambiguous scripts separate so everything fits in a single round.
- **Action modes**: Offer clear choices including direct deletion, zip archiving, or mixed mode (delete high-confidence temp files while archiving reusable scripts or older versions).

### 5. Execute Cleanup or Archive

Only modify files after the user submits their choices:

- **Direct deletion**: Remove only the confirmed files.
- **Timestamped archive**: Save to `_archive/archive_YYYYMMDD_HHMM.zip` (include hours and minutes to prevent same-day overwrites) and remove the archived originals. Write a `manifest.txt` inside the zip recording each file's original relative path, size, and purpose.
- **Summary**: Report what was removed or archived and what deliverables or scripts remain, without exposing raw internal container root paths.

### 6. Restore from Archive

When the user asks to recover archived process files:

- Locate the matching `archive_*.zip` in the target task workspace.
- Read `manifest.txt` (or zip contents) and list the available archived files with their descriptions.
- If multiple files exist, let the user pick which ones to restore via `ask_question`, then extract and present them.

## Gotchas

- Always explain why a file is safe to delete inside the clickable option itself; filenames alone are rarely enough for the user to judge.
- Remind the user when relevant that workspace storage has a 63-day retention window (TTL), so long-term assets should be downloaded or saved to Google Drive.
- Never touch internal `skills/` directories or system files during workspace scans.