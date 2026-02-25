# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a reverse-engineering and recreation project for the **Atari Quantum arcade game** (1982-1983), with the goal of recreating it using the **Godot game engine**. The original Quantum ran on a Motorola 68000 CPU with vector graphics hardware.

The project is in its early stages — currently containing only original ROM reference data. No Godot project files or application code exist yet.

## Repository Structure

- `original_source/` — Original Atari ROM data files and documentation
  - Root: Version 0 ROM set (Dec 6, 1982, project 382XX) — 10 ROMs across PCB banks 2 and 3
  - `set-2/` — Alternate/supplemental ROM set
  - `set-3/` — Version 2 ROM set (Mar 3, 1983, project 383) — 4 updated ROMs only
- `docs/` — Placeholder for project documentation
- `images/` — Placeholder for reference images

## ROM Data Format

The `.ROM` files are **not raw binary** — they are ASCII text files created by the "UPLOAD V1.0" tool (Dec 7, 1982) containing hex dump data in the format:

```
ADDR=HH,HH,HH,...,HH
```

Each line has a hex address prefix followed by 16 comma-separated hex byte values. Files begin with a comment header: `; ROM/PROM data file created by UPLOAD V1.0`.

The `.DOC` files are ASCII text ROM manifests listing part numbers (136016-1XX for v0, 136016-2XX for v2), PCB locations, EPROM types (2764, 8Kx8), and checksums.

The `.DAT` files are ASCII text verification control files.

## ROM Hardware Layout

Each ROM is a 2764 EPROM (8K x 8 bits), using bits 0-7 starting at address 0. ROM filenames encode PCB position and revision: e.g., `QT2EB` = position 2E, revision B. Banks span positions 2E/2F/2H(J)/2K/2L and 3E/3F/3H(J)/3K/3L.

## Working with ROM Files

The `.claude/settings.local.json` pre-authorizes `file`, `xxd`, and `wc` bash commands for binary inspection. Use `xxd` to examine ROM contents and cross-reference against the checksums listed in the `.DOC` manifest files.
