---
type: project
planet: "[[01 Planet - Projects]]"
status: active
stack:
  - python-3.10-3.14
  - pyside6-qt6
  - windows-win32-ctypes
  - adb-fastboot
tags:
  - project
  - orbit
  - flashdock
  - android-tooling
updated: 2026-12-04
---

# Project — FlashDock

**Planet:** [[01 Planet - Projects]]  
**Core Sun:** [[00 Start Here]]

## Mission & Location
- **Goal:** Unified Windows desktop Android service workstation (`klein-sys/own-flasher`) for automated rooting, bootloader unlocking, multi-format ROM flashing, partition backup/rescue, and low-level EDL/BROM/Unisoc emergency recovery.
- **Repository:** `https://github.com/klein-sys/own-flasher`
- **Current Baseline:** `v1.6.0` (657/657 tests passing across 55 modules); `v1.7.0` planned around `win32_native.py`, `crc_lut.py`, and `driver_doctor.py`.

## Non-Negotiable Project Invariants
- **Zero-Brick Pre-Flight Gates:** Enforce battery $\ge 30\%$, active slot confirmation (`_a`/`_b`), anti-rollback (`ARB`) / Knox guards, and verified rescue backups (`efs`, `nvram`, `nvdata`, `persist`, `sec_efs`) with SHA-256 validation.
- **Pure-Python Standard Library Core:** Zero external C-extension dependencies for parsers and low-level protocol engines (`struct`, `ctypes`, `hashlib`, `mmap`, `zipfile`, `tarfile`).
- **Non-Blocking Qt6 + High-DPI Vector UI:** Zero synchronous subprocess/disk I/O on the GUI thread; 100% vector SVG icons and DPI-safe layout tokens.

## Shared Brain Dependencies
- **Engineering Defaults:** [[02 Planet - Engineering]], [[Stack - Python Desktop and Hardware Safety Defaults]], [[Rule - Keep Changes Modular and Verified]], [[Checklist - Pre-Ship Verification]]
- **Design & Visuals:** [[03 Planet - Design & Galleries]], [[Gallery - Reference Pack Workflow]], [[Gallery - Visual Breakdown Guide]]
- **Product & UX:** [[04 Planet - Product & UX]], [[Rule - First Five Minutes Clarity]], [[Playbook - High-Craft UI and Feedback Polish]]
- **AI Workflows:** [[05 Planet - AI & Automation]], [[Rule - Just-In-Time Brain Retrieval]]

## Recent Project Lessons
- [[2026-12-04 - APK Signature v3 Staging Integrity]]
- [[2026-12-04 - Applying Vault Density and Stack Defaults]]

<!-- codex-vault-audit -->
## Current checkpoint

The earlier baseline above documents v1.6.0. The public README now describes the v1.8.0 desktop development snapshot. Resume with [FlashDock learned notes](FlashDock/FlashDocklearned.md) and the [current workflow](FlashDock/workflow.md).
