# 06 - Memory Map

## Overview

The Motorola 68000 in Quantum has a 24-bit address bus, providing a 16 MB address space ($000000-$FFFFFF). The actual hardware decodes only a small fraction of this space. All peripherals, RAM, ROM, and I/O are memory-mapped -- the 68000 has no separate I/O address space.

All addresses are accessed via the 16-bit data bus. The 68000 uses UDS (Upper Data Strobe) and LDS (Lower Data Strobe) signals to select whether the upper byte (D8-D15), lower byte (D0-D7), or full word is being accessed. Byte accesses to odd addresses use LDS; byte accesses to even addresses use UDS.

This memory map is derived from the MAME `quantum.cpp` driver source code (authored by Hedley Rainnie, Aaron Giles, Couriersud, and Paul Forgey) and cross-referenced with hardware documentation.

---

## Complete Address Map

```mermaid
graph LR
    subgraph "68000 Address Space"
        direction TB
        A["$000000-$003FFF\nProgram ROM 0\n16 KB"]
        B["$004000-$007FFF\nProgram ROM 1\n16 KB"]
        C["$008000-$00BFFF\nProgram ROM 2\n16 KB"]
        D["$00C000-$00FFFF\nProgram ROM 3\n16 KB"]
        E["$010000-$013FFF\nProgram ROM 4\n16 KB"]
        GAP1["$014000-$017FFF\nUnused"]
        F["$018000-$01BFFF\nVector RAM\n16 KB"]
        G["$01C000-$01CFFF\nRAM 1\n4 KB"]
        GAP2["$01D000-$7FFFFF\nUnused / Unmapped"]
        H["$800000-$801FFF\nWork RAM\n8 KB"]
        GAP3["$802000-$83FFFF\nUnused"]
        I["$840000\nPOKEY 1"]
        J["$900000\nNVRAM Write"]
        K["$940000\nTrackball"]
        L["$948000\nSystem Switches"]
        M["$950000-$95001F\nColor RAM"]
        N["$954000-$95401F\nPOKEY 2"]
        O["$958000\nControl Register"]
        P["$960000-$97FFFF\nNVRAM Read"]
        Q["$968000\nVector Reset"]
        R["$970000\nVector Go"]
        S["$978000\nWatchdog"]
    end
```

### Full Address Table

| Address Range       | Size     | R/W   | Description                        |
|---------------------|----------|-------|-------------------------------------|
| $000000-$003FFF     | 16 KB    | R     | Program ROM 0 (pair: 2E + 3E)      |
| $004000-$007FFF     | 16 KB    | R     | Program ROM 1 (pair: 2F + 3F)      |
| $008000-$00BFFF     | 16 KB    | R     | Program ROM 2 (pair: 2H + 3H)      |
| $00C000-$00FFFF     | 16 KB    | R     | Program ROM 3 (pair: 2K + 3K)      |
| $010000-$013FFF     | 16 KB    | R     | Program ROM 4 (pair: 2L + 3L)      |
| $014000-$017FFF     | --       | --    | Unmapped                            |
| $018000-$01BFFF     | 16 KB    | R/W   | Vector RAM (display lists)          |
| $01C000-$01CFFF     | 4 KB     | R/W   | RAM 1 (additional work RAM)         |
| $01D000-$7FFFFF     | --       | --    | Unmapped                            |
| $800000-$801FFF     | 8 KB     | R/W   | Work RAM (main game variables)      |
| $802000-$83FFFF     | --       | --    | Unmapped                            |
| $840000-$84001F     | 32 bytes | R/W   | POKEY chip 1 (sound + DIP/coin I/O) |
| $900000             | Word     | W     | NVRAM write                         |
| $940000             | Word     | R     | Trackball input (X and Y)           |
| $948000             | Word     | R     | System input register (switches)    |
| $950000-$95001F     | 32 bytes | R/W   | Color RAM (16 color entries)        |
| $954000-$95401F     | 32 bytes | R/W   | POKEY chip 2                        |
| $958000             | Word     | W     | Control register (LED/coin/VG)      |
| $960000-$97FFFF     | --       | R     | NVRAM recall / read                 |
| $968000             | Word     | W     | VGRST (Vector Generator Reset)      |
| $970000             | Word     | W     | VGGO (Vector Generator Start)       |
| $978000             | Word     | W     | Watchdog reset (WDCLR)              |

**Note**: In the MAME driver, the address labeled $840000 maps to sound/DIP switch I/O (POKEY 1 read), and $950000 maps to Color RAM. The exact mapping reflects the address decoding logic implemented by the PLD (CF2038N.1B).

---

## Detailed Region Descriptions

### Program ROM ($000000-$013FFF)

80 KB of read-only program memory containing the 68000 executable code, data tables, vector display list templates, and the exception vector table.

The 68000 exception vector table occupies the first 1024 bytes ($000000-$0003FF):

| Vector Address | Purpose                                    |
|---------------|---------------------------------------------|
| $000000-$000003 | Initial SSP (Supervisor Stack Pointer)    |
| $000004-$000007 | Initial PC (Program Counter / reset vector)|
| $000008-$00000B | Bus Error                                 |
| $00000C-$00000F | Address Error                             |
| $000010-$000013 | Illegal Instruction                       |
| $000014-$000017 | Zero Divide                               |
| $000018-$00001B | CHK Instruction                           |
| $00001C-$00001F | TRAPV Instruction                         |
| $000020-$000023 | Privilege Violation                       |
| $000024-$000027 | Trace                                     |
| ...            | ...                                        |
| $000064-$000067 | Level 1 Auto-vector (primary game IRQ)    |
| $000068-$00006B | Level 2 Auto-vector                       |
| $00006C-$00006F | Level 3 Auto-vector                       |
| ...            | ...                                        |

The ROM pairs provide 16-bit words to the data bus:

| ROM Pair   | Address Range       | Positions    |
|-----------|---------------------|--------------|
| Pair 0     | $000000-$003FFF     | 2E (byte) + 3E (byte) |
| Pair 1     | $004000-$007FFF     | 2F (byte) + 3F (byte) |
| Pair 2     | $008000-$00BFFF     | 2H (byte) + 3H (byte) |
| Pair 3     | $00C000-$00FFFF     | 2K (byte) + 3K (byte) |
| Pair 4     | $010000-$013FFF     | 2L (byte) + 3L (byte) |

Each ROM in a pair provides alternating bytes: one provides even-addressed bytes (upper byte of 16-bit word) and the other provides odd-addressed bytes (lower byte).

### Vector RAM ($018000-$01BFFF)

16 KB of read/write RAM used to store the vector display list that the AVG processes each frame. The CPU builds drawing commands here during the game loop, and the AVG reads them when triggered by VGGO.

The display list consists of AVG instructions (VCTR, SVEC, STAT, JSRL, etc.) that describe all the vectors to be drawn on screen. See [Vector Graphics System](07-vector-graphics-system.md) for the instruction format.

The AVG addresses vector RAM using a 13-bit program counter, providing access to 8K words (16 KB). The base address of the display list within this RAM is typically at the start of the region.

### RAM 1 ($01C000-$01CFFF)

4 KB of additional work RAM. This may be used for stack space, temporary variables, or overflow from the main work RAM.

### Work RAM ($800000-$801FFF)

8 KB of primary read/write RAM for game variables, player state, score data, game mode tracking, and general computation. This is the main data storage area for the running game.

---

## I/O Registers

### POKEY Chip 1 ($840000-$84001F) -- Read/Write

The first POKEY chip, providing 4 audio channels and reading the first bank of DIP switches (coinage settings). The register layout is identical to POKEY 2 (see table below). This POKEY also handles coin and service switch input reading through its pot input lines.

When read, the pot input registers (POT0-POT7) return DIP switch states for the coinage configuration bank. When written, the audio registers (AUDF1-4, AUDC1-4, AUDCTL) control audio channels 1-4.

See [Sound System](08-sound-system.md) for the complete POKEY register map.

### Trackball Input ($940000) -- Read

Returns the trackball movement data. The trackball uses quadrature encoders on X and Y axes. Reading this register provides the accumulated movement delta since the last read.

| Bits   | Function                          |
|--------|-----------------------------------|
| 3:0    | X-axis movement (signed 4-bit)    |
| 7:4    | Y-axis movement (signed 4-bit)    |

The values represent relative movement (delta) rather than absolute position. The 4-bit signed range allows movements of -8 to +7 units per read cycle. See [Input System](09-input-system.md) for full details.

### System Input Register ($948000) -- Read

This register provides the state of system switches and buttons:

| Bit | Signal          | Description                                       |
|-----|-----------------|---------------------------------------------------|
| 0   | Self-Test       | Self-test switch (active low: 0 = test mode)      |
| 1   | Unused          | --                                                |
| 2   | Cocktail        | Cocktail mode sense (0 = cocktail cabinet)        |
| 3   | Coin Aux        | Auxiliary coin switch                              |
| 4   | Coin Right      | Right coin mechanism                               |
| 5   | Coin Left       | Left coin mechanism                                |
| 6   | 2P Start        | Player 2 Start button                              |
| 7   | 1P Start        | Player 1 Start button                              |

All switch inputs are active-low: the bit reads 0 when the switch is pressed/active, and 1 when released/inactive.

### Color RAM ($950000-$95001F) -- Read/Write

16 color palette entries, each defining an RGB color value. The AVG's STAT instruction selects a 4-bit color index (0-15), which indexes into this color RAM to determine the actual RGB values driven to the monitor.

Each color entry occupies 2 bytes (one word), with the RGB components packed into the word. The exact bit layout for each color word:

| Bits    | Component | Description                |
|---------|-----------|----------------------------|
| 11:8    | Red       | 4-bit red intensity (0-15) |
| 7:4     | Green     | 4-bit green intensity (0-15)|
| 3:0     | Blue      | 4-bit blue intensity (0-15)|

This provides 4 bits per channel, giving a total palette space of 4096 possible colors (12-bit color), with 16 colors selectable at any time via the AVG color index.

### POKEY Chip 2 ($954000-$95401F) -- Read/Write

The second POKEY chip, providing 4 audio channels and additional DIP switch reading. Register offsets within this range mirror the standard POKEY register layout:

| Offset | Write Register | Read Register | Description              |
|--------|---------------|---------------|--------------------------|
| $00    | AUDF1         | POT0          | Audio freq 1 / Pot 0     |
| $02    | AUDC1         | POT1          | Audio ctrl 1 / Pot 1     |
| $04    | AUDF2         | POT2          | Audio freq 2 / Pot 2     |
| $06    | AUDC2         | POT3          | Audio ctrl 2 / Pot 3     |
| $08    | AUDF3         | POT4          | Audio freq 3 / Pot 4     |
| $0A    | AUDC3         | POT5          | Audio ctrl 3 / Pot 5     |
| $0C    | AUDF4         | POT6          | Audio freq 4 / Pot 6     |
| $0E    | AUDC4         | POT7          | Audio ctrl 4 / Pot 7     |
| $10    | AUDCTL        | ALLPOT        | Audio control / All pots  |
| $12    | STIMER        | KBCODE        | Start timers / KB code    |
| $14    | SKREST        | RANDOM        | Reset serial / Random     |
| $16    | POTGO         | --            | Start pot scan            |
| $18    | --            | --            | Unused                    |
| $1A    | SEROUT        | SERIN         | Serial out / Serial in    |
| $1C    | IRQEN         | IRQST         | IRQ enable / IRQ status   |
| $1E    | SKCTL         | SKSTAT        | Serial control / status   |

**Note**: POKEY registers are at byte offsets 0-15 internally, but because the 68000 uses word addressing, the offsets in the address map are doubled (each register at every other word address). The POKEY 1 at $840000 follows the same layout.

For complete register descriptions, see [Sound System](08-sound-system.md).

### Control Register ($958000) -- Write

This write-only register controls various system functions:

| Bit | Signal           | Description                                          |
|-----|------------------|------------------------------------------------------|
| 0   | Coin Counter 1   | Pulse to increment coin counter #1 (left coin)       |
| 1   | Coin Counter 2   | Pulse to increment coin counter #2 (right coin)      |
| 2   | NVRAM Store      | Assert to store NVRAM SRAM contents to E2PROM        |
| 3   | Trackball Select | Selects trackball for cocktail mode (0=P1, 1=P2)     |
| 4   | LED 1            | Controls cabinet LED 1 (typically Player 1 Start)     |
| 5   | LED 2            | Controls cabinet LED 2 (typically Player 2 Start)     |
| 6   | Flip X           | Flip display X axis (for cocktail mode)               |
| 7   | Flip Y           | Flip display Y axis (for cocktail mode)               |

**Coin Counters**: The game pulses these bits to increment the mechanical coin counters inside the cabinet, used by operators to track revenue.

**NVRAM Store**: Writing a 1 to bit 2 triggers the X2212 NVRAM to copy its volatile SRAM contents to the non-volatile E2PROM layer. This is done when saving high scores.

**Cocktail Mode**: Bits 3, 6, and 7 work together to support cocktail (table) cabinets where two players sit across from each other. When Player 2 is active, bit 3 switches the trackball input, and bits 6-7 flip the display so Player 2 sees the screen right-side-up from their perspective.

### NVRAM Access

NVRAM is accessed through two address regions:

- **$900000** (Write): Write data to the X2212's SRAM layer
- **$960000-$97FFFF** (Read): Read data from the X2212's SRAM layer (the RECALL function copies E2PROM to SRAM on startup)

The X2212 provides 256 x 4-bit storage. Since it is only 4 bits wide, only the lower nibble of each byte written is stored.

### Vector Generator Control

| Address   | Function | Description                                        |
|-----------|----------|----------------------------------------------------|
| $968000   | VGRST    | Write to reset the vector generator state machine   |
| $970000   | VGGO     | Write to start the AVG processing the display list  |

**VGRST** (Vector Generator Reset): Resets the AVG's program counter, stack pointer, and internal state. Must be done before starting a new frame.

**VGGO** (Vector Generator Go): Triggers the AVG to begin executing the display list from the start of vector RAM. The AVG then autonomously reads and executes vector instructions until it encounters a HALT instruction.

The typical frame sequence is:
1. CPU writes the display list into vector RAM
2. CPU writes to VGRST to reset the AVG
3. CPU writes to VGGO to start AVG execution
4. AVG processes display list independently (draws to monitor)
5. AVG encounters HALT and stops
6. CPU can begin building the next frame's display list

### Watchdog Reset ($978000) -- Write

Writing any value to this address resets the watchdog timer. The CPU must perform this write periodically (typically once per main loop iteration) to prevent the watchdog from triggering a hardware reset. This is a safety mechanism for an unattended arcade machine -- if the software hangs, the system automatically restarts.

---

## DIP Switch Mapping

DIP switches are not directly connected to the 68000's address bus. Instead, they are wired to the POKEY chips' pot (potentiometer) input lines (POT0-POT7). The CPU reads DIP switch states by:

1. Writing to POTGO to initiate a pot scan
2. Reading the POT0-POT7 registers after the scan completes
3. Interpreting the digital values as switch positions

The DIP switches provide a digital signal (on/off) rather than an analog resistance, so the pot values read back as either minimum or maximum, effectively providing binary switch states.

DIP switch assignments are split across the two POKEY chips:

- **POKEY 1** ($840000): First bank of DIP switches (coinage settings)
- **POKEY 2** ($954000): Second bank of DIP switches (game settings)

For the complete DIP switch table, see [Input System](09-input-system.md).

---

## Memory Map Visual Diagram

```mermaid
block-beta
    columns 1
    block:rom["Program ROM Region"]
        columns 5
        r0["ROM 0\n$000000\n16KB"]
        r1["ROM 1\n$004000\n16KB"]
        r2["ROM 2\n$008000\n16KB"]
        r3["ROM 3\n$00C000\n16KB"]
        r4["ROM 4\n$010000\n16KB"]
    end
    block:vram["Vector + Work RAM"]
        columns 3
        vr["Vector RAM\n$018000\n16KB"]
        ra1["RAM 1\n$01C000\n4KB"]
        wr["Work RAM\n$800000\n8KB"]
    end
    block:io["I/O Region ($840000-$978000)"]
        columns 4
        coin["Coin In\n$840000"]
        tb["Trackball\n$940000"]
        sw["Switches\n$948000"]
        cr["Color RAM\n$950000"]
    end
    block:io2["  "]
        columns 4
        pk2["POKEY 2\n$954000"]
        ctrl["Control\n$958000"]
        nv["NVRAM\n$960000"]
        vg["VG Ctrl\n$968-978K"]
    end
```

---

## Cross-References

- [Hardware Architecture](05-hardware-architecture.md) -- System overview and clock tree
- [Vector Graphics System](07-vector-graphics-system.md) -- How vector RAM display lists are structured
- [Sound System](08-sound-system.md) -- POKEY register details at $840000 and $954000
- [Input System](09-input-system.md) -- Trackball encoding, switch mapping, and DIP switch tables
