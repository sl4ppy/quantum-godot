# Atari Quantum - Complete Documentation Index

This documentation set provides an exhaustive reference for the Atari Quantum arcade game (1982-1983), covering every aspect of the game in sufficient detail to recreate it identically in a modern game engine such as Godot, Unity, or Unreal Engine. Quantum was designed by Betty Ryan DeCrescenzo at General Computer Corporation (GCC) for Atari, featuring unique trackball-based gameplay where players draw loops to capture subatomic particles on a color vector display.

---

## Documentation Files

### Game Design

| # | Document | Description |
|---|----------|-------------|
| 01 | [Game Overview](01-game-overview.md) | History, development credits (Betty Ryan/GCC), Atari settlement context, production run (~500 units), ROM revision timeline, cabinet details |
| 02 | [Gameplay Mechanics](02-gameplay-mechanics.md) | Core loop, probe trail mechanics, loop-closing logic, encircling rules, multi-capture doubling, death conditions, safe zone, level selection, continue system |
| 03 | [Entities and Behaviors](03-entities-and-behaviors.md) | All entity types with movement patterns, AI behavior, lethality, spawning rules, interactions, ASCII art shapes, entity relationship diagram |
| 04 | [Scoring and Progression](04-scoring-and-progression.md) | Point values, multiplier rules, extra life thresholds, DIP switch scoring configs, difficulty curve, high score signature system |

### Hardware & Technical

| # | Document | Description |
|---|----------|-------------|
| 05 | [Hardware Architecture](05-hardware-architecture.md) | 68000 CPU, 12.096 MHz XTAL, clock tree, AVG gate array, dual POKEY, X2212 NVRAM, watchdog, component table, PCB layout, block diagram |
| 06 | [Memory Map](06-memory-map.md) | Complete 68000 address space, control register bit layouts ($958000), system input register ($948000), NVRAM architecture, vector RAM |
| 07 | [Vector Graphics System](07-vector-graphics-system.md) | AVG_QUANTUM instruction set with bit encodings (VCTR/HALT/STAT/SCAL/CNTR/JSRL/RTSL/JMPL), color system, coordinate system, display list lifecycle |
| 08 | [Sound System](08-sound-system.md) | Dual POKEY register map, frequency formula, distortion modes, 16-bit channel pairing, audio signal path, DIP switch reading |
| 09 | [Input System](09-input-system.md) | Trackball interface ($940000), 4-bit X/Y encoding, switch inputs, complete DIP switch settings table, cocktail mode |

### ROM & Visual Reference

| # | Document | Description |
|---|----------|-------------|
| 10 | [ROM Analysis](10-rom-analysis.md) | UPLOAD V1.0 hex dump format, ROM pairing for 16-bit bus, version 0 vs version 2 comparison, missing QT3LB.ROM, checksum table, address mapping |
| 11 | [Visual Design Guide](11-visual-design-guide.md) | Entity shapes with ASCII art, 16-color palette table, vector line aesthetic, beam defocus effects, animation descriptions, phosphor characteristics |
| 12 | [Screen Layout and UI](12-screen-layout-and-ui.md) | Vertical orientation, coordinate space, HUD positioning, safe zone dimensions, attract mode, level select screen, freehand high score signature |

### Level Design & Implementation

| # | Document | Description |
|---|----------|-------------|
| 13 | [Level Design](13-level-design.md) | 18-wave structure, enemy introduction schedule, trail length reduction curve, speed increase curve, bond introduction timing, difficulty tuning |
| 14 | [Game State Machine](14-game-state-machine.md) | All states (attract, level select, play, death, game over, high score entry), state diagram, frame loop flowchart, timing budgets |
| 15 | [Recreation Guide](15-recreation-guide.md) | Modern engine mapping, trail rendering approaches, loop detection algorithm, entity AI implementations, vector glow effects, input abstraction, 18-step implementation order |

### Reference

| Document | Description |
|----------|-------------|
| [References](references.md) | All source URLs, MAME source links, Atari documents, developer interviews, arcade databases |

---

## Diagrams Included

The documentation contains **18 Mermaid diagrams** embedded inline across the following files:

- **02** - Gameplay core loop flowchart
- **03** - Entity spawning relationship diagram
- **04** - Positron bonus chain, difficulty curves, scoring pipeline (5 diagrams)
- **05** - Clock tree, hardware block diagram (2 diagrams)
- **06** - Memory map visual layout (2 diagrams)
- **07** - Display list lifecycle sequence diagram
- **08** - Audio signal path diagram
- **09** - Input timing diagram
- **13** - Difficulty scaling progression
- **14** - Game state machine, frame loop flowchart (2 diagrams)
- **15** - Entity class hierarchy

---

## Quick Reference

| Parameter | Value |
|-----------|-------|
| **CPU** | Motorola 68000 @ 6.048 MHz |
| **Master Clock** | 12.096 MHz XTAL |
| **Display** | Color XY vector monitor (vertical/portrait) |
| **Sound** | 2x Atari POKEY @ 600 kHz (8 channels total) |
| **Resolution** | ~900x600 coordinate space |
| **Frame Rate** | 60 Hz |
| **ROM** | 10x 2764 EPROM (80 KB program) |
| **RAM** | 8 KB work + 4 KB aux + 16 KB vector |
| **NVRAM** | X2212 (256x4 bits) for high scores |
| **Input** | Trackball (quadrature encoder) |
| **Colors** | 16 simultaneous from 4096 (12-bit RGB) |
| **Production** | ~500 units manufactured |
