# References

All sources used in compiling this documentation set for the Atari Quantum arcade game.

---

## MAME Source Code

The primary technical reference for hardware behavior, memory maps, and register layouts.

- **quantum.cpp** - Main Quantum driver source
  - MAME GitHub: `src/mame/atari/quantum.cpp`
  - Authors: Hedley Rainnie, Aaron Giles, Couriersud, Paul Forgey
  - Contains: Memory map, I/O register definitions, DIP switch tables, IRQ handling, NVRAM control

- **avg.cpp / avg.h** - Analog Vector Generator implementation
  - MAME GitHub: `src/mame/atari/avg.cpp` and `src/mame/atari/avg.h`
  - Contains: AVG instruction set decoding, state machine, coordinate handling, color processing
  - The AVG_QUANTUM variant is defined here with its specific differences (12-bit coordinates, 4-bit Z)

- **pokey.cpp / pokey.h** - POKEY chip emulation
  - MAME GitHub: `src/devices/sound/pokey.cpp`
  - Contains: Complete POKEY register emulation, frequency generation, polynomial counters, pot input scanning

- **MAME Quantum ROM definitions** - ROM names, sizes, checksums, and load addresses
  - Defines the ROM pairing scheme (ROM_LOAD16_BYTE) confirming cross-bank pairing

---

## Arcade Databases & Game Information

- **Arcade Museum / KLOV (Killer List of Videogames)**
  - Game entry for Quantum with production details, cabinet photos, and technical specs
  - URL: https://www.arcade-museum.com/game_detail.php?game_id=9286

- **Arcade History (arcade-history.com)**
  - Game entry with credits, release date, and historical context
  - URL: https://www.arcade-history.com/?n=quantum&page=detail&id=2125

- **StrategyWiki - Quantum**
  - Gameplay guide with entity descriptions, scoring, and strategy tips
  - URL: https://strategywiki.org/wiki/Quantum

- **The Game Hoard - Quantum Review**
  - Detailed gameplay review with entity behavior observations

---

## Developer History & Interviews

- **Atari Women - Betty Ryan DeCrescenzo Profile**
  - Biography and career history of Quantum's lead designer/programmer
  - URL: https://www.atariwomen.org/stories/betty-ryan-decrescenzo
  - Key details: First female developer at GCC, designed Quantum in C on 68000

- **General Computer Corporation (GCC) History**
  - Background on GCC's founding by MIT students, the unauthorized enhancement kit business (Super Missile Attack), Atari lawsuit and settlement leading to GCC developing games for Atari
  - GCC went on to develop: Quantum, Ms. Pac-Man, Food Fight, and later the Atari 7800 console

- **Scott Fuller** - Atari Project Leader (credited in ROM documentation files)

- **John Ray** - Atari Team Leader (credited in game)

---

## Hardware Documentation

- **Motorola 68000 Programmer's Reference Manual**
  - Complete 68000 instruction set, addressing modes, exception vector table
  - The 68000 in Quantum runs at 6.048 MHz with a 16-bit data bus and 24-bit address bus

- **Atari POKEY (C012294) Technical Reference**
  - Register map, audio generation, polynomial counters, pot input scanning
  - Two POKEY chips in Quantum, each clocked at 600 kHz

- **2764 EPROM Datasheet**
  - 8K x 8-bit UV-erasable PROM, used for all 10 program ROMs
  - 28-pin DIP package, 250ns access time typical

- **Xicor X2212 NVRAM Datasheet**
  - 256 x 4-bit non-volatile static RAM
  - Dual-layer architecture: volatile SRAM + non-volatile E2PROM
  - STORE and RECALL operations for data persistence

- **Atari Vector Generator (AVG) Documentation**
  - Custom gate array (Atari part 137179-001, 40-pin DIP)
  - AVG family used in: Asteroids, Tempest, Gravitar, Black Widow, Major Havoc, Star Wars, Space Duel, Quantum
  - AVG_QUANTUM variant: 12-bit coordinates, 4-bit Z intensity, no SVEC support

- **Atari Color PROM (136002-125)**
  - Color palette translation for the AVG color output

---

## Original ROM Documentation (In Repository)

Files in `/original_source/`:

- **382XX.DOC** - Version 0 ROM manifest (Dec 6, 1982)
  - Project leader: Scott Fuller
  - 10 ROMs listed with part numbers 136016-101 through 136016-110
  - Checksums, PCB locations, EPROM types

- **383X2.DOC** - Version 2 ROM manifest (Mar 3, 1983)
  - 4 updated ROMs: 136016-201, 136016-203, 136016-206, 136016-208
  - Positions 2E, 2H/J, 3E, 3H/J only

- **016X0.DAT** - Version 0 verification control file
- **016X2.DAT** - Version 2 verification control file

- **ROM files** - ASCII hex dumps created by UPLOAD V1.0 tool (Dec 7, 1982)
  - Format: `ADDR=HH,HH,HH,...,HH` (16 bytes per line)

---

## Video & Gameplay References

- **Quantum arcade gameplay footage** - Various YouTube recordings of original cabinet gameplay
  - Useful for verifying entity behaviors, visual effects, sound effects, and difficulty progression

- **MAME emulation** - Quantum can be run in MAME for direct observation
  - ROM set: `quantum` (version 0) or `quantum1` / `quantump` (other versions)
  - Requires the `quantum.zip` ROM set

---

## Technical Articles

- **Atari Vector Game Hardware** - General reference for the Atari vector game platform
  - Common architecture shared across Asteroids, Tempest, Gravitar, and Quantum
  - XY monitor technology, DAC-based beam positioning, phosphor characteristics

- **RPM (Rusty's POKEY Music) Sound Driver**
  - Sound driver software potentially used in Quantum for POKEY audio sequencing
  - Common across several Atari arcade titles of the era

---

## Community Resources

- **MAME Source Code Repository**
  - URL: https://github.com/mamedev/mame
  - The definitive reference for arcade hardware emulation accuracy

- **Atari Mania**
  - Comprehensive Atari game database and community resource

- **Vector Gaming Wiki / Vector Hardware Documentation**
  - Community-maintained documentation on XY monitor technology and vector game hardware
