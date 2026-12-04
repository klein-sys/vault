---
type: stack-default
planet: "[[02 Planet - Engineering]]"
read_by:
  - architect
  - builder
  - reviewer
status: active
tags:
  - stack
  - python
  - pyside6
  - windows
  - hardware
updated: 2026-12-04
---

# Stack — Python Desktop and Hardware Safety Defaults

**Planet:** [[02 Planet - Engineering]]  
**Read By:** `Architect`, `Builder`, `Reviewer`

> Reusable engineering baseline distilled from Windows desktop / hardware tooling work (such as [[Project - FlashDock]]).

## Default Architecture & Invariants
1. **Pure-Python Standard Library Core:** Prefer Python 3.10–3.14 stdlib (`struct`, `ctypes`, `hashlib`, `mmap`, `zipfile`, `tarfile`, `urllib.request`) for binary parsers and OS transport so builds remain portable without external C-extension compile headaches.
2. **Non-Blocking GUI Thread (`PySide6` / Qt6):**
   - Zero synchronous subprocess calls, heavy disk I/O, or registry loops on the main GUI thread.
   - Run workers in `QThread` subclasses with cooperative cancellation (`requestInterruption()` / `isInterruptionRequested()`), stored safely on a parent reference so Python never GCs a running thread, and cleanly `wait()`ed on window close.
   - Batch high-frequency terminal/log signals (`~30 Hz` timer + `maximumBlockCount` cap) so rapid output never freezes the UI event loop.
3. **Subprocess, Pipe & Handle Safety (Windows):**
   - Drain `stdout` and `stderr` concurrently (daemon reader threads) to avoid 64 KB Win32 anonymous pipe deadlocks.
   - Always terminate entire child subtrees on cancel/timeout (`taskkill /F /T /PID` or Win32 Job Objects with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`), never bare `proc.kill()`.
   - Wrap `winreg.OpenKey`, temp files, and hardware locks in `with` context managers; guard hardware access with a thread-safe reentrant lock (`threading.RLock`) so background polling never collides with active writes.
4. **Binary Parser & Archive Defenses:**
   - Bound every varint bit-shift (`shift < 64`), header/manifest allocation cap, and LZ4/sparse offset check before allocating memory.
   - Guard archive extraction against Zip-Slip/Tar-Slip (`Path.resolve().is_relative_to(dest)`) and use `filter="data"` on `tarfile.extractall()` for Python 3.12–3.14.
   - Use atomic staging (`shutil.copy2` + flush/fsync/close + SHA-256 verification) and never mutate signed binaries (such as APKs) in-place.
5. **High-DPI & Vector UI Tokens:**
   - Render icons via reusable vector SVG helpers and centralized theme/DPI layout tokens rather than hardcoded pixel sizes or raw unicode emoji stickers.
   - Bundle dynamic modules and Qt plugins (`PySide6.QtSvg`, platform DLLs) explicitly in `PyInstaller` specs.

## Why It Exists
Desktop utilities interacting with OS drivers, archives, and hardware ports fail catastrophically on subtle concurrency, pipe-buffer, encoding, or packaging bugs unless these guardrails are applied by default.

## Linked
- [[02 Planet - Engineering]]
- [[Project - FlashDock]]
- [[Checklist - Pre-Ship Verification]]
- [[2026-12-04 - APK Signature v3 Staging Integrity]]
