---
type: lesson
date: 2026-12-04
agent: antigravity
planet: "[[06 Planet - Lessons]]"
project: "[[Project - FlashDock]]"
tags:
  - lesson
  - android
  - apk
  - python
  - flashdock
---

# 2026-12-04 — APK Signature v3 Staging Integrity

**Planet:** [[06 Planet - Lessons]]  
**Project:** [[Project - FlashDock]]

## Root Cause / What Happened
Sideloading a staged temp APK failed on Android 14 with `INSTALL_PARSE_FAILED_NO_CERTIFICATES: ... using APK Signature Scheme v3: SHA-256 digest of contents did not verify`. Because APK Signature Scheme v2/v3 signs exact raw byte ranges across the ZIP file entries, Central Directory, and EOCD (anchored by `APK Sig Block 42`), opening a `.apk` in `zipfile.ZipFile(..., mode="a" | "w")` or handing `adb.exe` an unflushed temp file corrupts the digest by changing even 1 byte.

## Transferable Rule
Treat signed release binaries (`.apk`, signed installers, firmware payloads) as immutable byte streams: copy with atomic `shutil.copy2` (flush, `os.fsync()`, close before invoking external tools), verify SHA-256 parity and ZIP / `APK Sig Block 42` pre-flight headers, and never open signed archives in write/append mode unless explicitly re-signing afterward.

## Linked
- [[Project - FlashDock]]
- [[Stack - Python Desktop and Hardware Safety Defaults]]
- [[02 Planet - Engineering]]
