# 10 - ROM Analysis

This document provides a thorough analysis of the Quantum ROM data files contained in the repository at `original_source/`. It covers the UPLOAD V1.0 hex dump format, ROM pairing for the 68000's 16-bit data bus, a complete inventory of all ROM files, version comparisons, address mapping, and verification files.

---

## UPLOAD V1.0 Hex Dump Format

The ROM files in this repository are **not raw binary images**. They are ASCII text files created by Atari's "UPLOAD V1.0" tool, a utility used to transfer EPROM contents into a text-based hex dump format suitable for storage on floppy disk. This format was standard at Atari's Coin-Op division during the early 1980s for archiving and distributing ROM images.

### File Structure

Each `.ROM` file follows this structure:

1. **Header comment line**: A semicolon-prefixed comment containing the tool name, version, and a timestamp indicating when the upload was performed.
2. **Blank line**: A CR/LF blank line separator.
3. **ROM name comment**: A semicolon-prefixed comment containing the ROM filename, indented with two spaces after the semicolon.
4. **Blank line**: Another CR/LF blank line separator.
5. **Data lines**: Sequential hex data lines from address 0000 through 1FF0.

### Header Format

The first line of every Version 0 ROM file follows this exact format:

```
; ROM/PROM data file created by UPLOAD V1.0   DD-MMM-YYYY HH:MM:SS
```

The timestamp uses the DEC VAX/VMS date format with a two-digit day, three-letter month abbreviation, four-digit year, and 24-hour time. Multiple spaces separate the version string from the date.

The second comment line contains the ROM filename:

```
;  FILENAME.ROM
```

### Data Line Format

Each data line encodes 16 bytes of ROM data:

```
ADDR=HH,HH,HH,HH,HH,HH,HH,HH,HH,HH,HH,HH,HH,HH,HH,HH
```

Where:
- **ADDR** is a 4-digit uppercase hexadecimal address (0000 through 1FF0, incrementing by 0x10)
- **=** is the literal equals sign delimiter
- **HH** values are 2-digit uppercase hexadecimal byte values (00 through FF)
- Values are separated by commas with no spaces
- Lines are terminated with CR/LF (0x0D 0x0A) in Version 0 files

Since each 2764 EPROM holds 8,192 bytes (8 KB) and each data line encodes 16 bytes, there are exactly **512 data lines** per ROM file (addresses 0000 through 1FF0).

### Real Example from QT2EB.ROM

The following is the actual header and first several data lines extracted from `original_source/QT2EB.ROM`:

```
; ROM/PROM data file created by UPLOAD V1.0   7-DEC-1982 09:39:08

;  QT2EB.ROM

0000=00,B3,00,00,00,00,00,00,00,00,00,00,00,00,00,00
0010=00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00
0020=00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00
0030=00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00
0040=46,27,4A,00,80,4E,00,01,4E,4E,00,AA,4E,00,00,46
0050=20,4E,46,27,4E,48,FF,4E,00,A7,4E,00,9B,4C,3F,4E
0060=46,27,4E,00,00,4E,4E,4E,00,00,B0,00,CF,00,00,00
0070=1F,5A,5A,A5,5A,A5,5A,A5,A5,5A,00,00,00,00,00,00
```

Note: The first data byte at address 0000 is `00`, and the second byte at address 0001 is `B3`. This ROM (QT2EB at position 2E) provides one byte of each 16-bit word in the 68000's program space.

### Version 2 Format Variation

The Version 2 ROM files (in `original_source/set-3/`) were created on 28-FEB-1983 and exhibit a significant format difference: **they lack CR/LF line terminators between the header, ROM name comment, and data lines**. The header, ROM name, and data lines run together without blank-line separators. This causes the `file` command to identify them as generic "data" rather than "ASCII text."

For example, QT2EC.ROM begins as (rendered as raw bytes):

```
; ROM/PROM data file created by UPLOAD V1.0  28-FEB-1983 08:59:01;  QT2EC.ROM0000=00,B3,00,00,...
```

All four Version 2 ROMs share this compressed format. The data content is still in the same `ADDR=HH,...,HH` encoding; only the line separator convention differs.

### Upload Timestamps

The upload timestamps reveal two sessions for the Version 0 ROM set:

| Session | Date | Time Range | ROMs Uploaded |
|---------|------|-----------|---------------|
| Session 1 | 6-DEC-1982 | 11:06-11:14 | QT2FA, QT2KA, QT3FA, QT3KA |
| Session 2 | 7-DEC-1982 | 09:39-09:44 | QT2EB, QT2HB, QT2LB, QT3EB, QT3HB |

The Version 2 uploads occurred in a single session:

| Session | Date | Time Range | ROMs Uploaded |
|---------|------|-----------|---------------|
| Session 1 | 28-FEB-1983 | 08:53-08:59 | QT3HC, QT3EC, QT2HC, QT2EC |

The Version 0 ROMs were uploaded the day after the DOC file date (Dec 6, 1982), with the earliest batch on December 6th itself. The Version 2 ROMs were uploaded three days before the DOC file date of March 3, 1983.

### File Size

All Version 0 ROM files are exactly **28,160 bytes** in size. This accounts for the header (approximately 64 bytes including the tool stamp, timestamp, and ROM name), plus 512 data lines each containing 52 data characters plus the address field and delimiters, plus CR/LF line terminators.

All Version 2 ROM files are exactly **27,136 bytes** in size, which is smaller due to the missing CR/LF line separators.

### Decoding Procedure

To convert a `.ROM` file into a raw 8,192-byte binary image:

1. Skip all lines beginning with `;` (comment lines).
2. Skip all blank lines.
3. For each data line, parse the address field (before `=`) as a hexadecimal offset.
4. Parse the 16 comma-separated hex byte values after the `=`.
5. Write each byte to the corresponding offset in the output binary.
6. The resulting binary should be exactly 8,192 bytes (0x2000).

---

## ROM Pairing for the 16-bit Data Bus

### The 68000's Data Bus Architecture

The Motorola 68000 has a 16-bit external data bus but uses byte-addressable memory. It accesses memory in 16-bit words, with separate control signals for the upper and lower bytes:

- **UDS (Upper Data Strobe)**: Selects data lines D8-D15 (the high byte, at even addresses)
- **LDS (Lower Data Strobe)**: Selects data lines D0-D7 (the low byte, at odd addresses)

Since each 2764 EPROM provides only 8 bits of data, two EPROMs must be paired to provide a full 16-bit word. One EPROM is connected to the upper data lines (D8-D15) and responds to even byte addresses; the other is connected to the lower data lines (D0-D7) and responds to odd byte addresses.

### ROM Pair Organization

The MAME driver for Quantum (`quantum.cpp`) uses `ROM_LOAD16_BYTE` macros that definitively reveal the pairing and byte assignment. Each pair occupies a contiguous 16-bit address range, with the two ROMs interleaved at alternating byte offsets:

| Pair | Even Bytes (Offset +0) | Odd Bytes (Offset +1) | 68000 Address Range | Size (16-bit) |
|------|----------------------|---------------------|-------------------|---------------|
| 1 | 2E (QT2EB) | 3E (QT3EB) | $000000-$003FFF | 8 KB words |
| 2 | 2F (QT2FA) | 3F (QT3FA) | $004000-$007FFF | 8 KB words |
| 3 | 2H/J (QT2HB) | 3H/J (QT3HB) | $008000-$00BFFF | 8 KB words |
| 4 | 2K (QT2KA) | 3K (QT3KA) | $00C000-$00FFFF | 8 KB words |
| 5 | 2L (QT2LB) | 3L (QT3LB) | $010000-$013FFF | 8 KB words |

**Key insight**: The pairing is **not** within a single bank (e.g., 2E+2F). Instead, each bank-2 ROM is paired with the corresponding bank-3 ROM at the same letter position. Position 2E pairs with 3E, position 2F pairs with 3F, and so on.

### Byte Assignment

From the MAME ROM loading code:

```
ROM_LOAD16_BYTE( "136016-201.2e",   0x000000, 0x002000, ... )  // Even bytes
ROM_LOAD16_BYTE( "136016-206.3e",   0x000001, 0x002000, ... )  // Odd bytes
ROM_LOAD16_BYTE( "136016-102.2f",   0x004000, 0x002000, ... )  // Even bytes
ROM_LOAD16_BYTE( "136016-107.3f",   0x004001, 0x002000, ... )  // Odd bytes
```

- **Bank 2 positions (2E, 2F, 2H, 2K, 2L)** provide the **even bytes** (loaded at offset +0). These connect to data lines D8-D15 on the 68000, providing the **upper byte** of each 16-bit word.
- **Bank 3 positions (3E, 3F, 3H, 3K, 3L)** provide the **odd bytes** (loaded at offset +1). These connect to data lines D0-D7 on the 68000, providing the **lower byte** of each 16-bit word.

### Reconstructing 16-bit Program Data

To reconstruct the 16-bit program data from a ROM pair:

1. Decode both the bank-2 ROM and the bank-3 ROM into raw 8,192-byte binary images.
2. For each byte index `i` (0 through 8191):
   - The **upper byte** (bits 15-8) comes from `bank2_rom[i]`
   - The **lower byte** (bits 7-0) comes from `bank3_rom[i]`
   - The 16-bit word is: `(bank2_rom[i] << 8) | bank3_rom[i]`
3. Write this 16-bit word to address `base_address + (i * 2)` in the 68000 address space.

For example, reconstructing the first words from the 2E+3E pair:

| ROM Address | QT2EB (2E) Byte | QT3EB (3E) Byte | 68000 Address | 16-bit Word |
|-------------|----------------|----------------|--------------|-------------|
| 0000 | 0x00 | (from QT3EB) | $000000 | 0x00xx |
| 0001 | 0xB3 | (from QT3EB) | $000002 | 0xB3xx |
| ... | ... | ... | ... | ... |

The 68000 exception vector table at the base of memory (addresses $000000-$0003FF) spans the first 512 bytes of each ROM in the 2E+3E pair. The initial stack pointer is at $000000-$000003 (first two words) and the initial program counter is at $000004-$000007 (next two words).

---

## Complete ROM Inventory

### Version 0 -- December 6, 1982 (Project 382XX)

| Part # | PCB Loc. | Filename | EPROM Type | Size | Bits Used | Checksum | Upload Date | Upload Time | In Repo |
|--------|----------|----------|-----------|------|-----------|----------|------------|------------|---------|
| 136016-101 | 2E | QT2EB.ROM | 2764 | 8Kx8 | 0-7 | 2058 | 7-DEC-1982 | 09:39:08 | Yes |
| 136016-102 | 2F | QT2FA.ROM | 2764 | 8Kx8 | 0-7 | 5866 | 6-DEC-1982 | 11:12:0x | Yes |
| 136016-103 | 2H/J | QT2HB.ROM | 2764 | 8Kx8 | 0-7 | 2132 | 7-DEC-1982 | 09:42:3x | Yes |
| 136016-104 | 2K | QT2KA.ROM | 2764 | 8Kx8 | 0-7 | E3E8 | 6-DEC-1982 | 11:14:1x | Yes |
| 136016-105 | 2L | QT2LB.ROM | 2764 | 8Kx8 | 0-7 | 15CE | 7-DEC-1982 | 09:44:49 | Yes |
| 136016-106 | 3E | QT3EB.ROM | 2764 | 8Kx8 | 0-7 | FA1E | 7-DEC-1982 | 09:40:1x | Yes |
| 136016-107 | 3F | QT3FA.ROM | 2764 | 8Kx8 | 0-7 | 556B | 6-DEC-1982 | 11:06:57 | Yes |
| 136016-108 | 3H/J | QT3HB.ROM | 2764 | 8Kx8 | 0-7 | 30AB | 7-DEC-1982 | 09:41:3x | Yes |
| 136016-109 | 3K | QT3KA.ROM | 2764 | 8Kx8 | 0-7 | 957B | 6-DEC-1982 | 11:10:13 | set-2/ only |
| 136016-110 | 3L | QT3LB.ROM | 2764 | 8Kx8 | 0-7 | 2504 | -- | -- | **MISSING** |

### Version 2 -- March 3, 1983 (Project 383)

| Part # | PCB Loc. | Filename | EPROM Type | Size | Bits Used | Checksum | Upload Date | Upload Time | In Repo |
|--------|----------|----------|-----------|------|-----------|----------|------------|------------|---------|
| 136016-201 | 2E | QT2EC.ROM | 2764 | 8KX8 | 0-7 | 2106 | 28-FEB-1983 | 08:59:01 | set-3/ |
| 136016-203 | 2H/J | QT2HC.ROM | 2764 | 8KX8 | 0-7 | 2105 | 28-FEB-1983 | 08:57:3x | set-3/ |
| 136016-206 | 3E | QT3EC.ROM | 2764 | 8KX8 | 0-7 | F951 | 28-FEB-1983 | 08:56:0x | set-3/ |
| 136016-208 | 3H/J | QT3HC.ROM | 2764 | 8KX8 | 0-7 | 3075 | 28-FEB-1983 | 08:53:5x | set-3/ |

### AVG Color PROM (Not in Repository)

| Part # | PCB Loc. | Filename | Type | Size |
|--------|----------|----------|------|------|
| 136002-125 | 6H | 136002-125.6h | Bipolar PROM | 256 bytes |

This PROM is shared across multiple Atari color vector games (Tempest, Gravitar, Space Duel, etc.) and contains the microcode for the AVG state machine.

### Programmable Logic Device (Not in Repository)

| Part # | PCB Loc. | Type |
|--------|----------|------|
| CF2038N | 1B | 82S153 PLD |

This PLD handles address decoding logic for the memory-mapped hardware.

---

## Version 0 vs. Version 2 Comparison

### Updated ROMs

Only **4 of the 10 program ROMs** were updated from Version 0 to Version 2. The updated positions are:

| Position | v0 Part # | v0 File | v2 Part # | v2 File | Pair Role |
|----------|-----------|---------|-----------|---------|-----------|
| 2E | 136016-101 | QT2EB | 136016-201 | QT2EC | Even bytes, pair 1 |
| 2H/J | 136016-103 | QT2HB | 136016-203 | QT2HC | Even bytes, pair 3 |
| 3E | 136016-106 | QT3EB | 136016-206 | QT3EC | Odd bytes, pair 1 |
| 3H/J | 136016-108 | QT3HB | 136016-208 | QT3HC | Odd bytes, pair 3 |

### Unchanged ROMs

The remaining 6 ROMs were not re-released for Version 2:

| Position | Part # | Filename | Pair |
|----------|--------|----------|------|
| 2F | 136016-102 | QT2FA.ROM | Pair 2 (even) |
| 2K | 136016-104 | QT2KA.ROM | Pair 4 (even) |
| 2L | 136016-105 | QT2LB.ROM | Pair 5 (even) |
| 3F | 136016-107 | QT3FA.ROM | Pair 2 (odd) |
| 3K | 136016-109 | QT3KA.ROM | Pair 4 (odd) |
| 3L | 136016-110 | QT3LB.ROM | Pair 5 (odd) |

### Pattern of Changes

The updated ROMs form two complete 16-bit word pairs:

- **Pair 1** (2E+3E): Maps to $000000-$003FFF -- the lowest program space including the exception vector table, reset vectors, and initial startup code.
- **Pair 3** (2H+3H): Maps to $008000-$00BFFF -- a mid-range program space section.

The unchanged pairs (2, 4, and 5) map to $004000-$007FFF, $00C000-$00FFFF, and $010000-$013FFF respectively.

### Part Number Scheme

Atari used a systematic part numbering scheme:

- **Version 0**: 136016-1XX, where XX is the position index (01 through 10)
- **Version 2**: 136016-2XX, where XX matches the original position index

Note that only four Version 2 part numbers were issued (201, 203, 206, 208), corresponding to positions 01, 03, 06, and 08. There are no parts 136016-202, 204, 205, 207, 209, or 210 because those ROMs were unchanged.

### Probable Nature of Changes

The Version 0 DOC file is dated December 6, 1982 and the Version 2 DOC file is dated March 3, 1983 -- approximately three months apart. The Version 2 DOC notes "ONLY ROM FILES USED" under General Information, and all source/assembler/linker fields are marked "NONE," suggesting Version 2 was created by patching binary ROM images rather than rebuilding from source code.

Given the limited scope of changes (pair 1 containing startup code and pair 3 containing mid-program code), the Version 2 update likely addressed:

- Bug fixes discovered during the limited production run
- Gameplay tuning adjustments (difficulty curves, scoring, timing)
- Stability improvements

The checksum changes provide a rough indication of the extent of modification:

| Position | v0 Checksum | v2 Checksum | Delta |
|----------|------------|------------|-------|
| 2E | 2058 | 2106 | +0xAE |
| 2H/J | 2132 | 2105 | -0x2D |
| 3E | FA1E | F951 | -0xCD |
| 3H/J | 30AB | 3075 | -0x36 |

The relatively small checksum deltas suggest the changes were localized patches rather than wholesale rewrites.

---

## Missing QT3LB.ROM

ROM file **QT3LB.ROM** (part number 136016-110, PCB position 3L) is **not present** in the repository. This is the odd-byte partner of QT2LB.ROM (136016-105, position 2L), forming pair 5 which maps to $010000-$013FFF.

### Impact

- The 3L position provides the lower byte (D0-D7) for 68000 addresses $010001, $010003, ..., $013FFF.
- Without this ROM, it is impossible to reconstruct the complete program data for the $010000-$013FFF address range.
- QT2LB.ROM (the even-byte partner) is present, so the upper bytes of this range are available.
- The DOC manifest confirms QT3LB.ROM should exist with checksum 2504.

### Repository Note

The `set-2/` directory contains a duplicate copy of QT2LB.ROM but does not contain QT3LB.ROM. The `set-2/` directory's purpose appears to be holding ROMs that were split across different source disks (it also contains QT3KA.ROM, which is absent from the root directory).

The DAT verification file (016X0.DAT) lists QT3LB.ROM as the tenth and final ROM in the verification sequence, confirming it was part of the original distribution set.

---

## Address Block Mapping

### 68000 Memory Map Overview

The 68000's 24-bit address bus provides a 16 MB address space. In Quantum, the memory map is sparsely populated:

| Address Range | Size | Contents |
|--------------|------|----------|
| $000000-$013FFF | 80 KB | Program ROM (10 EPROMs, 5 pairs) |
| $018000-$01CFFF | 20 KB | Work RAM |
| $800000-$801FFF | 8 KB | Vector RAM (AVG display list) |
| $840000-$84001F | 32 bytes | POKEY 1 (sound + I/O) |
| $840020-$84003F | 32 bytes | POKEY 2 (sound + I/O) |
| $900000-$9001FF | 512 bytes | NVRAM (X2212, high scores) |
| $940000-$940001 | 2 bytes | Trackball input (read) |
| $948000-$948001 | 2 bytes | System switches (read) |
| $950000-$95001F | 32 bytes | Color RAM (write) |
| $958000-$958001 | 2 bytes | LED output (write) |
| $960000-$960001 | 2 bytes | NVRAM recall (write) |
| $968000-$968001 | 2 bytes | AVG reset (write) |
| $970000-$970001 | 2 bytes | AVG go / VGGO (write) |
| $978000-$978001 | 2 bytes | Watchdog reset (write) |

### ROM Address Space Detail

The ROM region occupies $000000 through $013FFF (81,920 bytes = 80 KB of byte-addressable space). This is divided among five ROM pairs:

```
$000000 +-----------------+
        | Pair 1: 2E + 3E |  $000000-$003FFF  (16 KB, 8K words)
$004000 +-----------------+
        | Pair 2: 2F + 3F |  $004000-$007FFF  (16 KB, 8K words)
$008000 +-----------------+
        | Pair 3: 2H + 3H |  $008000-$00BFFF  (16 KB, 8K words)
$00C000 +-----------------+
        | Pair 4: 2K + 3K |  $00C000-$00FFFF  (16 KB, 8K words)
$010000 +-----------------+
        | Pair 5: 2L + 3L |  $010000-$013FFF  (16 KB, 8K words)
$014000 +-----------------+
```

Each pair covers 16 KB of the 68000's address space (8 KB from each ROM, interleaved as even and odd bytes). The total ROM capacity is 5 pairs x 16 KB = 80 KB.

### Address Decoding

Each 2764 EPROM has 13 address pins (A0-A12), addressing 8,192 bytes. The 68000's address lines are connected as follows:

- **ROM address A0-A12**: Connected to 68000 address lines A1-A13 (shifted by one bit because A0 selects between upper and lower byte via UDS/LDS)
- **Pair selection**: Higher address lines (A14-A16) select which pair is active
- **Bank selection**: The 68000's A0 line plus UDS/LDS determines whether the bank-2 ROM (even byte) or bank-3 ROM (odd byte) drives the data bus

This means that address 0x0000 in the ROM corresponds to 68000 address $000000 (for bank-2) or $000001 (for bank-3), and address 0x1FFF in the ROM corresponds to $003FFE (bank-2) or $003FFF (bank-3).

### Exception Vector Table

The 68000's exception vector table resides at the very beginning of memory ($000000-$0003FF). The first two long words are critical:

| Address | Contents | Description |
|---------|----------|-------------|
| $000000-$000003 | Initial SSP | Initial Supervisor Stack Pointer |
| $000004-$000007 | Initial PC | Initial Program Counter (entry point) |

These are constructed from the first 4 bytes of QT2EB.ROM (even bytes) and QT3EB.ROM (odd bytes). From QT2EB.ROM, the first two bytes are 0x00 and 0xB3, which form the upper bytes of the two initial long words.

---

## Verification Files

### DOC Manifest Files

Two `.DOC` files serve as ROM manifests:

**382XX.DOC** (Version 0, December 6, 1982):

```
Project #:  382XX.DOC
Project Programmer:             Project Leader:  SCOTT FULLER
Documentation Disk(s):  51A & 51B
Project Name:  QUANTUM
Date:  DEC. 6, 1982
Version:  0
Verification control filename:  016X0.DAT
```

This file lists all 10 Version 0 ROMs with their part numbers, PCB locations, EPROM types, start addresses, bit ranges, and checksums. It also lists the ROM filenames under "General Information" and notes that the documentation was spread across disks 51A and 51B.

**383X2.DOC** (Version 2, March 3, 1983):

```
Project #:383
Project Leader:SCOTT FULLER
Documentation Disk(s):51C
Project Name:QUANTUM
Date:3-mar-83
Version:2
Verification control filename:016X2.DAT
```

This file lists only the 4 updated Version 2 ROMs. All source/assembler/linker fields are explicitly marked "NONE," indicating these were binary ROM patches only. The DOC includes a sign-off section verifying that part numbers and revision levels are correct.

### DAT Verification Control Files

Two `.DAT` files provide automated verification data:

**016X0.DAT** (Version 0):

The file contains a record for each of the 10 ROMs, with each record consisting of:
1. ROM filename (e.g., `QT2EB.ROM`)
2. EPROM type (`2764`)
3. Part number (`136016-101`)
4. Start address (`0`)

Records are separated by blank lines. The file is padded with null bytes after the last record. This file was used by Atari's ROM verification tools to confirm that a set of ROM images matched the expected configuration.

**016X2.DAT** (Version 2, in `set-3/`):

Contains only the 4 updated Version 2 ROMs in the same format:
- 136016-208, QT3HC.ROM
- 136016-206, QT3EC.ROM
- 136016-203, QT2HC.ROM
- 136016-201, QT2EC.ROM

### Checksum Algorithm

The checksum values listed in the DOC files are 16-bit values. The exact algorithm used by UPLOAD V1.0 is not documented in the repository, but it is likely a simple 16-bit sum of all bytes in the ROM, possibly with carry addition (ones' complement sum). The MAME emulator uses CRC32 and SHA1 hashes for ROM verification, which are different from the UPLOAD checksums.

---

## Repository File Layout Summary

```
original_source/
    382XX.DOC              -- Version 0 ROM manifest
    016X0.DAT              -- Version 0 verification control file
    QT2EB.ROM              -- 136016-101, position 2E (v0)
    QT2FA.ROM              -- 136016-102, position 2F (v0)
    QT2HB.ROM              -- 136016-103, position 2H/J (v0)
    QT2KA.ROM              -- 136016-104, position 2K (v0)
    QT2LB.ROM              -- 136016-105, position 2L (v0)
    QT3EB.ROM              -- 136016-106, position 3E (v0)
    QT3FA.ROM              -- 136016-107, position 3F (v0)
    QT3HB.ROM              -- 136016-108, position 3H/J (v0)
    set-2/
        QT2LB.ROM          -- Duplicate of root QT2LB.ROM
        QT3KA.ROM          -- 136016-109, position 3K (v0)
    set-3/
        383X2.DOC           -- Version 2 ROM manifest
        016X2.DAT           -- Version 2 verification control file
        QT2EC.ROM           -- 136016-201, position 2E (v2)
        QT2HC.ROM           -- 136016-203, position 2H/J (v2)
        QT3EC.ROM           -- 136016-206, position 3E (v2)
        QT3HC.ROM           -- 136016-208, position 3H/J (v2)
```

### Missing Files

| File | Part # | Position | Notes |
|------|--------|----------|-------|
| QT3LB.ROM | 136016-110 | 3L | Missing from all directories; completes pair 5 |

### Duplicate Files

| File | Location 1 | Location 2 | Notes |
|------|-----------|-----------|-------|
| QT2LB.ROM | `original_source/` | `original_source/set-2/` | Identical duplicate |

---

## ROM Filename Convention

The ROM filenames follow a consistent naming pattern:

```
QT [position] [revision] .ROM
```

Where:
- **QT** = "Quantum" prefix
- **Position** = PCB socket location (2E, 2F, 2H, 2K, 2L, 3E, 3F, 3H, 3K, 3L)
- **Revision** = Single letter revision code (A, B, or C)

Revision codes observed:
- **A**: First revision (QT2FA, QT2KA, QT3FA, QT3KA)
- **B**: Second revision (QT2EB, QT2HB, QT2LB, QT3EB, QT3HB, QT3LB)
- **C**: Third revision -- Version 2 only (QT2EC, QT2HC, QT3EC, QT3HC)

Interestingly, the revision letters are not uniform within a version. Version 0 contains a mix of "A" and "B" revisions, suggesting that even within the initial release, some ROMs had already been revised at least once during development. The "C" revision is used exclusively for the Version 2 updates.
