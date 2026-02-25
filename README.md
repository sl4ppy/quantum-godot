# Quantum - Atari Arcade Game Recreation

A reverse-engineering and recreation project for **Atari Quantum** (1982-1983), the rare vector arcade game designed by Betty Ryan DeCrescenzo at General Computer Corporation (GCC). The goal is to recreate the game faithfully using the **Godot game engine**.

Quantum featured unique trackball-based gameplay where players draw loops to capture subatomic particles on a color vector display. Only approximately 500 units were manufactured, making it one of the rarest Atari arcade titles. It was notable for being programmed in C on the Motorola 68000 — unusual for arcade games of the era — and for introducing the first freehand high score signature entry in an arcade game.

## Project Status

**Early stage** — comprehensive documentation is complete; Godot implementation has not yet begun.

## Repository Structure

```
quantum-godot/
├── documentation/           # Exhaustive game documentation (17 files, ~345 KB)
│   ├── index.md             # Master table of contents
│   ├── 01-game-overview.md  # History, development, credits
│   ├── 02-gameplay-mechanics.md
│   ├── 03-entities-and-behaviors.md
│   ├── 04-scoring-and-progression.md
│   ├── 05-hardware-architecture.md
│   ├── 06-memory-map.md
│   ├── 07-vector-graphics-system.md
│   ├── 08-sound-system.md
│   ├── 09-input-system.md
│   ├── 10-rom-analysis.md
│   ├── 11-visual-design-guide.md
│   ├── 12-screen-layout-and-ui.md
│   ├── 13-level-design.md
│   ├── 14-game-state-machine.md
│   ├── 15-recreation-guide.md
│   └── references.md
├── original_source/         # Original Atari ROM data files
│   ├── *.ROM / *.DOC / *.DAT  # Version 0 (Dec 1982)
│   ├── set-2/               # Supplemental ROMs
│   └── set-3/               # Version 2 (Mar 1983)
├── docs/                    # Project documentation (placeholder)
└── images/                  # Reference images (placeholder)
```

## Documentation

The `documentation/` directory contains exhaustive technical documentation covering every aspect of the original game — sufficient to recreate it identically in a modern engine. Start with the [index](documentation/index.md).

Highlights:
- Complete hardware architecture (68000 CPU, AVG vector graphics, dual POKEY audio)
- Full 68000 memory map with register-level bit field documentation
- AVG instruction set with bit-level encodings
- All 10 entity types with AI behaviors, spawning rules, and interactions
- 18-wave level structure with difficulty curves
- Complete game state machine with frame loop
- Practical recreation guide with algorithms and implementation order
- 18 embedded Mermaid diagrams

## Original Hardware

| Component | Specification |
|-----------|--------------|
| CPU | Motorola 68000 @ 6.048 MHz |
| Display | Color XY vector monitor (vertical) |
| Sound | 2x Atari POKEY @ 600 kHz (8 channels) |
| Input | Trackball (quadrature encoder) |
| ROM | 10x 2764 EPROM (80 KB) |
| RAM | 28 KB total (work + vector) |
| Colors | 16 from 4096 (12-bit RGB) |

## ROM Data Format

The `.ROM` files are ASCII hex dumps (not raw binary) created by Atari's "UPLOAD V1.0" tool:

```
; ROM/PROM data file created by UPLOAD V1.0   7-DEC-1982 09:39:08
;  QT2EB.ROM
0000=00,B3,00,00,00,00,00,00,00,00,00,00,00,00,00,00
```

See [ROM Analysis](documentation/10-rom-analysis.md) for the complete format specification and version history.

## License

This project contains original Atari ROM data for research and preservation purposes. The ROM data is copyright Atari, Inc. Game recreation code (when implemented) will be under a separate open source license.
