# Quantum - Game Overview

## Basic Information

| Field | Detail |
|---|---|
| **Title** | Quantum |
| **Year** | 1982-1983 |
| **Manufacturer** | Atari, Inc. |
| **Developer** | General Computer Corporation (GCC), under license to Atari |
| **Genre** | Action / Strategy Hybrid |
| **Display** | Color Vector (Amplifone XY monitor, vertical orientation) |
| **Input** | Trackball (optical) |
| **Players** | 1-2 (alternating turns) |
| **Cabinet** | Dedicated upright only |
| **Production** | Approximately 500 units manufactured |
| **MSRP** | $2,095 |
| **Release** | November/December 1982 |

## Game Concept

Quantum is a color vector arcade game set in a subatomic world inspired by quantum physics and particle physics. The player controls a probe (sometimes called a "sparkler") across a dark playfield representing the interior of an atom. The probe leaves a glowing trail behind it as it moves, and the player must use the trackball to draw closed loops around atomic particles to capture and destroy them. The objective on each wave is to destroy all the Nuclei on the playfield.

The game occupies a unique niche as an action/strategy hybrid. It demands both quick reflexes to avoid lethal particles and spatial planning to efficiently encircle targets. The trackball control gives the game a distinctly physical, tactile quality unlike joystick-based games of the era.

Quantum was also notable for being the first Atari arcade game to allow a player to interact with the game during attract mode without inserting a coin. The attract screen displayed the messages "TRY CAPTURING THIS ATOM" and "MOVE THE TRACKBALL," allowing passersby to experiment with the encircling mechanic before committing a quarter.

## Development History

### General Computer Corporation and the Atari Lawsuit

The story of Quantum begins with a lawsuit. In 1981, MIT students Doug Macrae and Kevin Curran founded General Computer Corporation (GCC) in Cambridge, Massachusetts. GCC's initial business was creating unauthorized arcade game enhancement kits -- modification boards that altered existing arcade games to provide new or more challenging gameplay. Their first product was "Super Missile Attack," an enhancement kit for Atari's Missile Command that increased difficulty and added new features.

Atari sued GCC in August 1981 over Super Missile Attack, asserting that the unauthorized modification of their copyrighted game constituted infringement. Rather than going to trial, the two parties reached a settlement with significant consequences for the arcade industry:

1. GCC agreed to stop producing unauthorized enhancement kits for any arcade games.
2. GCC was contracted to develop original games exclusively for Atari.

This settlement proved remarkably productive. GCC went on to develop several notable titles for Atari and other companies, including:

- **Quantum** (1982) -- for Atari
- **Food Fight** (1983) -- for Atari
- **Ms. Pac-Man** (originally "Crazy Otto," a Pac-Man enhancement kit that was presented to Midway rather than sold as an unauthorized mod due to the Atari settlement terms)

### Betty Ryan DeCrescenzo -- Lead Designer and Programmer

Quantum was designed and programmed primarily by Betty Ryan (nee Tylko, later DeCrescenzo). She joined GCC in January 1982 as the company's ninth employee and its first female game developer. In the early 1980s arcade industry, women game designers were exceedingly rare, making her role historically significant.

Betty was assigned Quantum as her first project. The game was notable for a technical reason beyond its gameplay: it was built on the Motorola 68000 16-bit processor, a significant step up from the 8-bit processors used in most arcade games of the era. The 68000's more sophisticated instruction set and address space opened the possibility of writing game code in a higher-level language rather than pure assembly, which was the standard practice for arcade development at the time.

Betty initially selected Pascal as her development language, writing code on paper while waiting for the compiler to arrive. When she received it, she found the Pascal compiler's array reference translation to be inefficient for the demands of game programming. She then switched to C, again writing code on paper until the C compiler became available. This made Quantum one of the very few arcade games of its era programmed in C rather than assembly language.

The development process was complicated by the fact that the software was being written in parallel with new, untested hardware. Distinguishing between software bugs and hardware bugs was a persistent challenge. One recurring problem was that running Betty's code would blow hardware fuses -- a problem frequent enough that she was given the "Blown Fuse Award" at a GCC company dinner.

An interesting unresolved bug in Quantum allowed a player to encircle the entire screen by spinning the trackball very rapidly, causing the probe to jump levels. Betty theorized this was caused by sign-bit aliasing with 8-bit position variables -- a signed overflow issue where the trackball's speed exceeded the variable's representable range.

Betty worked on Quantum for approximately one year.

### Development Team Credits

The full development team, as documented in the game's high score table credits, was:

**GCC Design and Programming:**
- Betty Tylko (BET) -- Lead designer and programmer
- Dan Cafferty (DEC)
- Art Ng (ART)
- Kevin Osborne (KEV)
- Doug MacRae (DBM)
- Mike Horowitz (MAH)

**Hardware:**
- Larry Dennison (LRD)
- Steve Golson (SEG)

**Music:**
- Patty Goodson (PRG)

**Atari Team Leader:**
- John Ray

**Atari Project Leader (from ROM documentation):**
- Scott Fuller

## Hardware Specifications

### Processor and Clocking

| Component | Specification |
|---|---|
| **CPU** | Motorola 68000, 16/32-bit |
| **CPU Clock** | 6.048 MHz (derived from 12.096 MHz master crystal / 2) |
| **Master Clock** | 12.096 MHz crystal oscillator |
| **Interrupt Rate** | ~250 Hz (3 KHz clock / 12, where 3 KHz = master / 4096) |

Quantum was noteworthy as Atari's first XY (vector) arcade game to use the Motorola 68000 processor. Previous Atari vector games such as Asteroids, Tempest, and Gravitar used 6502-family processors.

### Memory Map

| Address Range | Function |
|---|---|
| `$000000-$013FFF` | Program ROM (5 banks, 80 KB total) |
| `$018000-$01CFFF` | RAM (20 KB) |
| `$800000-$801FFF` | Vector display list memory (AVG) |
| `$840000-$84003F` | POKEY sound chip registers (2 chips) |
| `$900000-$9001FF` | NVRAM (X2212, 256 bytes, battery-backed) |
| `$940000` | Trackball input |
| `$948000` | System switches (coins, start, service) |
| `$950000-$95001F` | Color RAM (write-only) |
| `$958000` | LED / Coin counter control register |
| `$960000` | NVRAM recall |
| `$968000` | Vector graphics reset (AVG) |
| `$970000` | Vector graphics go (AVG) |
| `$978000` | Watchdog timer reset |

### Display

| Parameter | Value |
|---|---|
| **Type** | Color vector (XY) |
| **Monitor** | Amplifone XY (vertical orientation) |
| **Vector Processor** | AVG (Atari Vector Generator) -- "Quantum" variant |
| **Logical Resolution** | 640 x 300 |
| **Visible Area** | 900 x 600 |
| **Refresh Rate** | 60 Hz |
| **Color Palette** | 32,768 colors |
| **Orientation** | 270-degree rotation (vertical monitor) |
| **PROM** | 136002-125 (256-byte color lookup table) |

The vector display was capable of drawing solid objects, not just wireframes, which was advanced for vector hardware of the era.

### Audio

| Parameter | Value |
|---|---|
| **Sound Chips** | 2x POKEY (Atari custom C012294) |
| **POKEY Clock** | 600 kHz each |
| **Output** | Amplified mono, single speaker |
| **Audio Gain** | 0.50 |
| **Filtering** | Band-pass filter with discrete op-amp circuit (220K resistors, 0.022uF and 0.1uF capacitors) |

Each POKEY chip provides four channels of square-wave audio with configurable distortion modes, giving Quantum eight total sound channels. The two chips are mixed through a dual-input resistor network.

### Input

| Parameter | Value |
|---|---|
| **Control** | Optical trackball |
| **Trackball Resolution** | 4-bit X and Y axes |
| **Sensitivity** | 10 (MAME parameter) |
| **Key Delta** | 10 (MAME parameter) |
| **Buttons** | Start 1, Start 2 |
| **Coin Slots** | 3 (Coin 1, Coin 2, Coin 3) |
| **Service** | Service switch |

### Control Register ($958000)

| Bit | Function |
|---|---|
| 0 | Coin counter 1 |
| 1 | Coin counter 2 |
| 2 | NVRAM store signal |
| 3 | Cocktail mode trackball select |
| 4 | LED 0 |
| 5 | LED 1 |
| 6 | Screen flip X |
| 7 | Screen flip Y |

The presence of cocktail mode trackball select (bit 3) and screen flip bits (6-7) in the control register indicates that a cocktail (table) cabinet was planned or prototyped, even though only upright cabinets are confirmed to have been produced. The MAME driver notes this capability, and the hardware supports alternating two-player gameplay with screen inversion.

### Additional Hardware

- **NVRAM:** X2212 nonvolatile RAM (Atari part 137288-001) for persistent high score and settings storage
- **PLD:** 82S153 programmable logic device (Atari part 137290-001)
- **Watchdog Timer:** Hardware watchdog that resets the system if not periodically serviced by the CPU

## ROM Revision Timeline

### Version 0 (December 6, 1982) -- Project 382XX

The initial release ROM set, consisting of 10 EPROMs across two PCB banks:

| Part Number | PCB Location | ROM File | Checksum |
|---|---|---|---|
| 136016-101 | 2E | QT2EB.ROM | 2058 |
| 136016-102 | 2F | QT2FA.ROM | 5866 |
| 136016-103 | 2H/J | QT2HB.ROM | 2132 |
| 136016-104 | 2K | QT2KA.ROM | E3E8 |
| 136016-105 | 2L | QT2LB.ROM | 15CE |
| 136016-106 | 3E | QT3EB.ROM | FA1E |
| 136016-107 | 3F | QT3FA.ROM | 556B |
| 136016-108 | 3H/J | QT3HB.ROM | 30AB |
| 136016-109 | 3K | QT3KA.ROM | 957B |
| 136016-110 | 3L | QT3LB.ROM | 2504 |

All ROMs are 2764 EPROMs (8K x 8 bits), using bits 0-7, starting at address 0. ROM filenames encode PCB position and revision letter (e.g., `QT2EB` = position 2E, revision B).

The ROM data files use an ASCII hex dump format created by "UPLOAD V1.0" (December 7, 1982):
```
; ROM/PROM data file created by UPLOAD V1.0
ADDR=HH,HH,HH,...,HH
```
Each line has a hex address prefix followed by 16 comma-separated hex byte values.

### Version 2 (March 3, 1983) -- Project 383

An update containing only 4 replacement ROMs (the remaining 6 ROMs from Version 0 were unchanged):

| Part Number | PCB Location | ROM File |
|---|---|---|
| 136016-201 | 2E | QT2EC.ROM |
| 136016-203 | 2H/J | QT2HC.ROM |
| 136016-206 | 3E | QT3EC.ROM |
| 136016-208 | 3H/J | QT3HC.ROM |

Note the part number convention: Version 0 ROMs use 136016-1XX, while Version 2 ROMs use 136016-2XX. The revision letter in the filename also advances (B to C for updated ROMs). The unchanged ROMs (positions 2F, 2K, 2L, 3F, 3K, 3L) retained their Version 0 part numbers and revision letters.

Both versions were documented by Atari project leader Scott Fuller.

### MAME ROM Sets

MAME recognizes three ROM variants:
- **quantum** -- Revision 2 (the standard/final version, using 136016-2XX part numbers for updated ROMs)
- **quantum1** -- Revision 1 (using 136016-1XX part numbers throughout)
- **quantump** -- Prototype (using generic filenames like `quantump.2e`)

All variants share the same AVG PROM: `136002-125.6h` (256 bytes).

## Production and Commercial History

Quantum was produced in very limited quantities. Atari employees have stated that approximately 500 or fewer units were manufactured. The game did not perform well commercially in arcades. Many unsold and returned units were subsequently sold to Atari employees or to the general public at reduced prices.

The limited production run makes Quantum a relatively uncommon machine in the collector market today, though the Arcade Museum census indicates approximately 112 known surviving units (92 in original dedicated cabinets), placing it at a 40/100 rarity ranking.

Despite its commercial failure, Quantum is recognized as a historically significant game for several reasons:

1. **One of the last vector arcade games** -- Vector display technology was being phased out in favor of raster displays by 1983.
2. **First Atari XY game on the 68000** -- Pioneered the use of the Motorola 68000 in Atari's vector game line.
3. **Programmed in C** -- Extremely unusual for arcade games of the era.
4. **Innovative input-to-gameplay mapping** -- The trackball-to-trail-drawing mechanic was unique and has rarely been replicated.
5. **First freehand high-score entry** -- Players could draw their name/signature with the trackball rather than selecting initials from a list.
6. **Interactive attract mode** -- The first Atari game allowing gameplay interaction without inserting a coin.
7. **Female lead developer** -- Betty Ryan was one of the very few women designing and programming arcade games in the early 1980s.

## Cabinet

Only the dedicated upright cabinet version was manufactured. The cabinet features:

- Front-panel artwork surrounding the coin slots
- Silk-screened side art with quantum physics-themed graphics
- Amplifone XY vector monitor mounted vertically
- Single optical trackball as the primary control
- Standard Atari coin mechanism (3 coin slots)
- Two start buttons (Player 1, Player 2)

Although the hardware contains provisions for cocktail (table) mode -- including a second trackball select line and screen flip capability -- no cocktail version is confirmed to have entered production. Occasional reports of cocktail Quantum machines have been attributed to converted Tempest cocktail cabinets rather than purpose-built Quantum cocktails.

## Related Titles

- **Quantum: Recharged** (2023) -- A modern reimagining by Atari, expanding on the original's mechanics with new enemy types, 25 hand-crafted levels, and cooperative multiplayer. Available on PlayStation, Xbox, Nintendo Switch, and PC.
