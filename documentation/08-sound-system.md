# 08 - Sound System

## Overview

Quantum's audio is produced by two **Atari POKEY** chips (part number **C012294**), each providing 4 independent audio channels for a total of **8 audio channels**. The POKEY (POt KEYboard Integrated Circuit) is a custom Atari chip originally designed for the Atari 400/800 home computers, widely reused across Atari's arcade product line including Centipede, Missile Command, Asteroids Deluxe, Tempest, and many others.

In addition to audio generation, the POKEY chips serve double duty as input devices, reading DIP switch settings through their potentiometer (pot) input lines.

The audio output from both POKEYs is mixed through a discrete op-amp filtering and amplification circuit before being sent to the cabinet's mono speaker.

---

## POKEY Chip Overview

### Specifications

| Parameter           | Value                                              |
|--------------------|----------------------------------------------------|
| Part Number        | C012294                                            |
| Package            | 40-pin DIP                                         |
| Clock (in Quantum) | 600 kHz                                            |
| Clock (Atari 800)  | 1.789773 MHz (NTSC) / 1.773447 MHz (PAL)          |
| Audio Channels     | 4 per chip                                         |
| Frequency Range    | ~1.17 Hz to 300 kHz (at 600 kHz clock)             |
| Volume Levels      | 16 per channel (4-bit volume)                      |
| Distortion Modes   | 8 selectable noise/tone modes                      |
| Pot Inputs         | 8 per chip (used for DIP switches in Quantum)      |
| Random Number Gen  | 17-bit or 9-bit polynomial counter                 |
| Serial I/O         | Bidirectional serial port (unused in Quantum)       |

### Dual POKEY Configuration

| Chip    | Address         | Function                                    |
|---------|----------------|---------------------------------------------|
| POKEY 1 | $840000 base   | Audio channels 1-4 + DIP bank 1 reading     |
| POKEY 2 | $954000 base   | Audio channels 5-8 + DIP bank 2 reading     |

Both POKEYs are clocked at **600 kHz**, which is significantly lower than the standard 1.79 MHz used in Atari home computers. This lower clock directly affects the frequency range and output characteristics of the audio.

---

## POKEY Register Map

Each POKEY has 16 addressable registers. Some addresses serve different functions depending on whether they are read or written. The registers below use offsets from the chip's base address.

**Note on addressing**: The 68000 uses word (16-bit) addressing, so POKEY register offsets are typically doubled compared to the 8-bit POKEY register numbers. On Quantum, POKEY 1 registers appear at $840000 + offset*2, and POKEY 2 at $954000 + offset*2.

### Write Registers

| Offset | Register | Name             | Description                              |
|--------|----------|------------------|------------------------------------------|
| $00    | AUDF1    | Audio Frequency 1 | Frequency divider for channel 1 (8-bit) |
| $01    | AUDC1    | Audio Control 1   | Volume + distortion for channel 1        |
| $02    | AUDF2    | Audio Frequency 2 | Frequency divider for channel 2 (8-bit) |
| $03    | AUDC2    | Audio Control 2   | Volume + distortion for channel 2        |
| $04    | AUDF3    | Audio Frequency 3 | Frequency divider for channel 3 (8-bit) |
| $05    | AUDC3    | Audio Control 3   | Volume + distortion for channel 3        |
| $06    | AUDF4    | Audio Frequency 4 | Frequency divider for channel 4 (8-bit) |
| $07    | AUDC4    | Audio Control 4   | Volume + distortion for channel 4        |
| $08    | AUDCTL   | Audio Control      | Master audio control register            |
| $09    | STIMER   | Start Timers       | Resets and starts audio timers           |
| $0A    | SKREST   | Serial Reset       | Resets serial port status bits           |
| $0B    | POTGO    | Start Pot Scan     | Initiates potentiometer input scanning   |
| $0C    | --       | (unused)           | --                                       |
| $0D    | SEROUT   | Serial Output      | Serial output data (unused in Quantum)   |
| $0E    | IRQEN    | IRQ Enable         | Interrupt request enable mask            |
| $0F    | SKCTL    | Serial Control     | Serial port configuration                |

### Read Registers

| Offset | Register | Name             | Description                              |
|--------|----------|------------------|------------------------------------------|
| $00    | POT0     | Pot Input 0       | Potentiometer / DIP switch input 0       |
| $01    | POT1     | Pot Input 1       | Potentiometer / DIP switch input 1       |
| $02    | POT2     | Pot Input 2       | Potentiometer / DIP switch input 2       |
| $03    | POT3     | Pot Input 3       | Potentiometer / DIP switch input 3       |
| $04    | POT4     | Pot Input 4       | Potentiometer / DIP switch input 4       |
| $05    | POT5     | Pot Input 5       | Potentiometer / DIP switch input 5       |
| $06    | POT6     | Pot Input 6       | Potentiometer / DIP switch input 6       |
| $07    | POT7     | Pot Input 7       | Potentiometer / DIP switch input 7       |
| $08    | ALLPOT   | All Pot Status     | Bitfield: 1 = pot scan not yet complete  |
| $09    | KBCODE   | Keyboard Code      | Keyboard scan code (unused in Quantum)   |
| $0A    | RANDOM   | Random Number      | Reads 8 bits from polynomial counter     |
| $0B    | --       | (unused)           | --                                       |
| $0C    | --       | (unused)           | --                                       |
| $0D    | SERIN    | Serial Input       | Serial input data (unused in Quantum)    |
| $0E    | IRQST    | IRQ Status         | Interrupt request status                 |
| $0F    | SKSTAT   | Serial Status      | Serial port status                       |

---

## Audio Generation

### Frequency Control (AUDF1-AUDF4)

Each channel has an 8-bit frequency divider register. The POKEY divides its input clock by the value in the frequency register to produce the output tone. The input clock depends on the AUDCTL settings.

#### Frequency Formula (Standard 8-bit mode)

For a standard 8-bit channel clocked by the base clock:

```
Output Frequency = Clock / (2 x (AUDF + 1))
```

With Quantum's 600 kHz POKEY clock:

```
Frequency = 600,000 / (2 x (AUDF + 1))
```

| AUDF Value | Frequency (Hz) | Note                    |
|------------|----------------|-------------------------|
| 0          | 300,000        | Maximum (above audible) |
| 1          | 150,000        | Above audible           |
| 10         | 27,273         | High-pitched            |
| 50         | 5,882          | Mid-range               |
| 100        | 2,970          | Mid-range               |
| 150        | 1,987          | Lower mid               |
| 200        | 1,493          | Low                     |
| 255        | 1,172          | Minimum with 8-bit      |

#### Frequency with AUDCTL Base Clock Override

When AUDCTL bit 6 is set, channel 1 receives the master clock directly (600 kHz in Quantum, or 1.79 MHz in standard systems). When AUDCTL bit 5 is set, channel 3 receives the master clock. The frequency formula becomes:

```
Frequency = MasterClock / (2 x (AUDF + 1))
```

At 600 kHz this is the same formula, but in a standard POKEY system at 1.79 MHz, using the direct clock instead of the divided clock gives much higher frequency resolution.

#### 16-bit Channel Linking

When AUDCTL bit 4 is set, channels 1 and 2 are linked into a single 16-bit channel. Channel 1's AUDF provides the high byte and channel 2's AUDF provides the low byte of a 16-bit divider:

```
Combined AUDF = (AUDF1 x 256) + AUDF2
Frequency = Clock / (2 x (Combined_AUDF + 1))
```

Similarly, AUDCTL bit 3 links channels 3 and 4 into a 16-bit pair.

This gives vastly improved frequency resolution:

| Mode     | Frequency Range (at 600 kHz clock) | Steps  |
|----------|------------------------------------|--------|
| 8-bit    | ~1,172 Hz to 300,000 Hz           | 256    |
| 16-bit   | ~4.58 Hz to 300,000 Hz            | 65,536 |

16-bit mode is essential for music playback, where precise pitch control across the audible range is needed.

### Volume Control (AUDC1-AUDC4)

Each Audio Control register (AUDCx) contains both volume and distortion settings:

```
Bit:  7   6   5   4   3   2   1   0
      D2  D1  D0  VM  V3  V2  V1  V0
```

| Bits | Name    | Description                                    |
|------|---------|------------------------------------------------|
| 7:5  | D[2:0]  | Distortion mode select (see Distortion Modes)  |
| 4    | VM      | Volume-only mode (1 = force output to volume)  |
| 3:0  | V[3:0]  | Volume level (0 = silent, 15 = maximum)        |

#### Volume-Only Mode (Bit 4)

When bit 4 is set to 1, the channel outputs a constant DC level proportional to the volume value (V[3:0]). The frequency divider, noise generators, and high-pass filters are all bypassed. This mode is used for:
- Direct waveform generation via rapid CPU updates (PCM-like playback)
- Producing clicks and pops for percussion effects
- Envelope shaping by updating the volume value over time

### Distortion Modes

The three distortion bits (D2, D1, D0 = bits 7, 6, 5) select which polynomial counters gate the channel's square wave output. The polynomial counters generate pseudo-random bit sequences that modify the audio output, creating various noise and distortion textures.

| D2 | D1 | D0 | Value | Output Characteristics                         |
|----|----|----|-------|------------------------------------------------|
| 0  | 0  | 0  | $00   | 5-bit poly clocked by 17-bit poly (harsh noise)|
| 0  | 0  | 1  | $20   | 5-bit poly only (metallic noise)               |
| 0  | 1  | 0  | $40   | 5-bit poly clocked by 4-bit poly (buzzy noise) |
| 0  | 1  | 1  | $60   | 5-bit poly only (identical to $20)             |
| 1  | 0  | 0  | $80   | 17-bit poly only (white noise / hiss)          |
| 1  | 0  | 1  | $A0   | No poly (pure square wave tone)                |
| 1  | 1  | 0  | $C0   | 4-bit poly only (bass buzz / rumble)           |
| 1  | 1  | 1  | $E0   | No poly (pure square wave tone)                |

The polynomial counters used:
- **4-bit poly**: A 15-cycle (2^4 - 1) LFSR producing a repeating pattern of 15 bits. Creates a distinctive buzzy/metallic timbre.
- **5-bit poly**: A 31-cycle (2^5 - 1) LFSR. Used to gate other counters or as a standalone noise source.
- **17-bit poly**: A 131,071-cycle (2^17 - 1) LFSR producing white-noise-like pseudo-random sequences. Can be reduced to 9-bit (511-cycle) via AUDCTL bit 7.

**Pure tone modes** ($A0 and $E0) produce clean square waves at the frequency set by AUDFx. These are the most musical-sounding modes and are commonly used for melodies.

**Noise modes** ($00, $80) produce various textures of noise, useful for explosions, engine sounds, wind effects, and similar.

### Master Audio Control (AUDCTL)

The AUDCTL register provides global control over all four channels:

```
Bit:  7     6      5      4      3     2     1     0
      POLY  CLK1   CLK3   JOIN12 JOIN34 HPF2 HPF1  CLKF
```

| Bit | Name    | Description                                                |
|-----|---------|------------------------------------------------------------|
| 7   | POLY    | 0 = 17-bit polynomial counter; 1 = 9-bit polynomial       |
| 6   | CLK1    | 0 = Channel 1 clocked by base freq; 1 = by master clock   |
| 5   | CLK3    | 0 = Channel 3 clocked by base freq; 1 = by master clock   |
| 4   | JOIN12  | 0 = Channels 1,2 independent; 1 = Linked as 16-bit pair   |
| 3   | JOIN34  | 0 = Channels 3,4 independent; 1 = Linked as 16-bit pair   |
| 2   | HPF2    | 0 = Normal; 1 = High-pass filter on ch 2 (clocked by ch 4)|
| 1   | HPF1    | 0 = Normal; 1 = High-pass filter on ch 1 (clocked by ch 3)|
| 0   | CLKF    | 0 = Base frequency 64 kHz; 1 = Base frequency 15 kHz      |

#### Base Frequency Selection (Bit 0)

The base clock divider for all four channels (unless overridden by bits 5-6):
- **CLKF = 0**: 64 kHz base (600,000 / ~9.4)
- **CLKF = 1**: 15 kHz base (600,000 / ~40)

At 15 kHz base, channels can produce lower frequencies but with less resolution.

Note: These base frequency values are derived from the standard 1.79 MHz POKEY clock divider ratios applied to Quantum's 600 kHz clock. The exact divisors match the POKEY's internal architecture.

#### High-Pass Filters (Bits 1-2)

The high-pass filter operates by XOR-ing the output of one channel with another:
- **HPF1** (bit 1): Channel 1 is high-pass filtered by channel 3. The output of channel 1 is XOR'd with channel 3, and channel 3's audio output is suppressed (only used as a filter clock).
- **HPF2** (bit 2): Channel 2 is high-pass filtered by channel 4, with channel 4's output suppressed.

This creates a crude digital high-pass filter where the cutoff frequency is determined by the filter clock channel's frequency setting. It can produce interesting resonant and filter-sweep effects.

#### Polynomial Counter Size (Bit 7)

Switches the 17-bit LFSR to a 9-bit LFSR (511 cycles instead of 131,071). The 9-bit poly produces a more obviously repeating, grittier noise pattern compared to the 17-bit version. This affects all channels using the 17-bit poly distortion modes.

---

## Audio Signal Path

```mermaid
graph LR
    subgraph "POKEY 1 ($840000)"
        CH1["Channel 1\nAUDF1/AUDC1"]
        CH2["Channel 2\nAUDF2/AUDC2"]
        CH3["Channel 3\nAUDF3/AUDC3"]
        CH4["Channel 4\nAUDF4/AUDC4"]
        MIX1["Internal\nMixer"]
        CH1 --> MIX1
        CH2 --> MIX1
        CH3 --> MIX1
        CH4 --> MIX1
    end

    subgraph "POKEY 2 ($954000)"
        CH5["Channel 5\nAUDF1/AUDC1"]
        CH6["Channel 6\nAUDF2/AUDC2"]
        CH7["Channel 7\nAUDF3/AUDC3"]
        CH8["Channel 8\nAUDF4/AUDC4"]
        MIX2["Internal\nMixer"]
        CH5 --> MIX2
        CH6 --> MIX2
        CH7 --> MIX2
        CH8 --> MIX2
    end

    subgraph "Discrete Analog Section"
        OPAMP1["Op-Amp\nFilter 1"]
        OPAMP2["Op-Amp\nFilter 2"]
        MIXFINAL["Summing\nMixer"]
        AMPFINAL["Power\nAmplifier"]
    end

    SPK["Cabinet\nSpeaker\n(Mono)"]

    MIX1 -->|"Analog\nAudio"| OPAMP1
    MIX2 -->|"Analog\nAudio"| OPAMP2
    OPAMP1 --> MIXFINAL
    OPAMP2 --> MIXFINAL
    MIXFINAL --> AMPFINAL
    AMPFINAL --> SPK
```

### Discrete Component Filtering

Each POKEY's analog audio output passes through a discrete component filter stage before mixing:

1. **POKEY analog output**: The POKEY has a built-in 4-bit DAC that sums all four channels internally and produces an analog voltage
2. **Op-amp low-pass filter**: Removes high-frequency artifacts above the audible range. The filter characteristics are set by resistor/capacitor networks on the PCB.
3. **Summing mixer**: The filtered outputs from both POKEYs are combined
4. **Power amplifier**: Drives the cabinet speaker at approximately 50% volume (per MAME configuration)

The output is **mono** (single speaker). Both POKEYs contribute equally to the final mix.

---

## POKEY as DIP Switch Reader

In Quantum, the POKEY's potentiometer (pot) inputs are repurposed to read DIP switch settings. Instead of connecting analog potentiometers, digital DIP switches are wired to the POT0-POT7 lines.

### How Pot Reading Works

1. The CPU writes any value to **POTGO** ($0B) to begin a pot scan cycle
2. The POKEY discharges internal capacitors and begins charging them through the pot input lines
3. An internal counter increments; when the voltage on each pot line crosses a threshold, the counter value is captured in the corresponding POT register
4. The **ALLPOT** register ($08, read) provides a bitfield where each bit indicates whether that pot's scan is complete (0 = complete, 1 = still scanning)
5. The CPU reads the POT0-POT7 registers to get the captured values

### DIP Switch Encoding

Since DIP switches are digital (open/closed) rather than analog (variable resistance):
- **Switch closed (ON)**: Provides a low resistance path, causing the pot counter to register a very low value (near 0)
- **Switch open (OFF)**: Provides high or infinite resistance, causing the pot counter to register a high value (near 228 or maximum)

The software interprets these binary threshold values to determine each switch's on/off state.

For the complete DIP switch settings table, see [Input System](09-input-system.md).

---

## Random Number Generation

The POKEY's RANDOM register ($0A, read) provides hardware-generated pseudo-random numbers:

- Reads the upper 8 bits of the 17-bit polynomial (LFSR) counter
- The counter runs continuously at the POKEY clock rate (600 kHz in Quantum)
- Each read returns a different value (the counter cycles through 131,071 states at 600 kHz, completing a full cycle every ~218 ms)
- If AUDCTL bit 7 is set (9-bit mode), the counter cycles through only 511 states

This hardware RNG is commonly used in Atari games for:
- Enemy spawn locations and behavior randomization
- Particle effects and visual randomization
- General-purpose randomness in game logic

---

## Interrupt Control

### IRQEN (Write) / IRQST (Read)

The POKEY can generate interrupt requests for various events:

| Bit | IRQEN (Write)        | IRQST (Read)         | Description            |
|-----|---------------------|----------------------|------------------------|
| 7   | Break IRQ Enable    | Break IRQ Pending    | Serial break detected  |
| 6   | Keyboard IRQ Enable | Keyboard IRQ Pending | Key pressed            |
| 5   | Key Scan IRQ Enable | Key Scan IRQ Pending | Key scan complete      |
| 4   | Serial Out IRQ En   | Serial Out IRQ Pend  | Serial transmit done   |
| 3   | Serial In IRQ En    | Serial In IRQ Pend   | Serial data received   |
| 2   | Timer 4 IRQ Enable  | Timer 4 IRQ Pending  | Channel 4 timer done   |
| 1   | Timer 2 IRQ Enable  | Timer 2 IRQ Pending  | Channel 2 timer done   |
| 0   | Timer 1 IRQ Enable  | Timer 1 IRQ Pending  | Channel 1 timer done   |

In Quantum, most of these interrupt sources are unused. The timer interrupts could theoretically be used for precise audio timing, but the primary game interrupt comes from the external clock divider, not from the POKEY.

---

## RPM Sound Driver

Quantum likely uses Atari's **RPM (Rusty's POKEY Music)** sound driver or a derivative of it. RPM was the standard sound driver used across many Atari arcade games.

### RPM Overview

- **Author**: Russell "Rusty" Dawe, Atari Games
- **Language**: Custom Music Macro Language (Music-V Language)
- **Function**: Interprets music data and programs POKEY registers in real-time
- **Workflow**: Composers wrote music on manuscript paper, entered it via VT100 terminal into a DEC computer, compiled with the RPM assembler, and tested on Whitebox development systems

### RPM in Context

- RPM was originally designed for the POKEY chip and the AY-3-8910
- Music was composed using the MML and compiled into data tables
- The RPM driver runs as part of the game's interrupt service routine, updating POKEY registers each frame
- Sound effects were handled separately from music, using dedicated effects routines

For Quantum specifically, the sound design is relatively minimal compared to later Atari titles, consisting primarily of:
- Particle capture sound effects
- Player movement feedback sounds
- Level completion and game over audio cues
- Ambient background tones

---

## STIMER Register

Writing any value to STIMER ($09) resets and synchronizes all audio timer counters. This is typically done after modifying multiple AUDF registers to ensure all channels start their new frequencies simultaneously, preventing brief pitch glitches during updates.

---

## Serial Port (SKCTL / SKSTAT)

The POKEY includes a serial port interface (SKCTL for control, SKSTAT for status) that is **unused in Quantum**. In Atari home computers, this serial port handles keyboard scanning and SIO device communication. In the arcade context, it serves no function and the registers are typically left at their default values.

SKCTL bit 1:0 = %11 (Initialize mode) should be written during system initialization to properly configure the POKEY.

---

## Cross-References

- [Hardware Architecture](05-hardware-architecture.md) -- POKEY clock derivation and system overview
- [Memory Map](06-memory-map.md) -- POKEY 1 at $840000, POKEY 2 at $954000
- [Input System](09-input-system.md) -- DIP switch settings read via POKEY pot inputs
