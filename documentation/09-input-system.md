# 09 - Input System

## Overview

Quantum's input system is notably simple compared to most arcade games of its era. The primary and sole directional input is a **trackball** -- there is no joystick. The player guides an on-screen probe by rolling the trackball, with the probe's movement directly corresponding to trackball rotation. Additional inputs include start buttons, coin mechanisms, and service/test switches.

The trackball is what makes Quantum's gameplay unique: the player must use it to draw circles around particles on screen, which requires smooth, precise two-dimensional analog control that only a trackball can provide.

---

## Trackball Interface

### Hardware

The trackball assembly contains two independent optical encoder wheels -- one for the X axis (horizontal) and one for the Y axis (vertical). As the ball rolls, it turns the encoder wheels, which generate **quadrature encoder signals**: two square wave signals per axis that are 90 degrees out of phase with each other.

The quadrature encoding provides:
- **Direction detection**: The phase relationship between the two signals indicates which direction the axis is rotating
- **Speed detection**: The frequency of the pulses indicates how fast the axis is rotating
- **Resolution**: Each pulse represents a fixed increment of angular rotation

### Interface Hardware

The trackball's quadrature signals are decoded by interface hardware on the PCB into 4-bit signed movement values. This hardware:
1. Counts the quadrature pulses in each direction
2. Accumulates the count between CPU reads
3. Presents the accumulated delta as a signed 4-bit value

### Read Address

The trackball data is read from **$940000** (as mapped in the MAME driver).

### Data Format

| Bits | Field          | Range     | Description                              |
|------|----------------|-----------|------------------------------------------|
| 3:0  | X Movement     | -8 to +7  | Horizontal delta since last read (signed)|
| 7:4  | Y Movement     | -8 to +7  | Vertical delta since last read (signed)  |

- **Positive X**: Trackball rolled to the right
- **Negative X**: Trackball rolled to the left
- **Positive Y**: Trackball rolled upward (away from player in upright cabinet)
- **Negative Y**: Trackball rolled downward (toward player)

The values represent **relative movement** (delta), not absolute position. Each read returns how much the trackball has moved since the previous read, and the counter resets after reading. The CPU must read the trackball frequently (once per frame at minimum) to avoid counter overflow and lost movement.

### Sensitivity and Scaling

Per the MAME driver configuration:
- **Sensitivity**: 10 (relative scale factor)
- **Delta**: 10 (movement granularity)

The game software applies additional scaling and acceleration curves to translate the raw trackball delta into on-screen probe movement. The sensitivity parameters affect how far the probe moves per unit of trackball rotation.

### Reading Frequency

The trackball must be polled at least once per frame (60 Hz) to capture all movement. The 4-bit signed range (-8 to +7) limits the maximum movement detectable per read. If the trackball is rolled faster than the read rate can capture, movement is lost (clipped to the maximum delta value). At 60 Hz, this provides adequate response for normal gameplay.

---

## Cocktail Mode Trackball

In **cocktail (table) cabinets**, two players sit across from each other. The control register at $958000 bit 3 selects which trackball is active:

- **Bit 3 = 0**: Player 1 trackball active
- **Bit 3 = 1**: Player 2 trackball active (if present in cocktail cabinet)

When Player 2 is active, the control register also flips the display (bits 6-7) so the screen appears right-side-up from Player 2's perspective.

Note: Quantum was primarily manufactured as an upright cabinet. Cocktail versions are extremely rare (possibly only prototypes or conversions of other Atari cocktail cabinets).

---

## Button and Switch Inputs

### System Input Register ($948000)

Reading address $948000 returns the state of all system switches and buttons. All inputs are active-low (0 = pressed/active, 1 = released/inactive).

| Bit | Name         | Description                                    |
|-----|-------------|------------------------------------------------|
| 7   | 1P Start    | Player 1 Start button                          |
| 6   | 2P Start    | Player 2 Start button                          |
| 5   | Left Coin   | Left coin mechanism switch                     |
| 4   | Right Coin  | Right coin mechanism switch                    |
| 3   | Aux Coin    | Auxiliary coin mechanism switch                |
| 2   | Cocktail    | Cocktail cabinet sense (0 = cocktail mode)     |
| 1   | (unused)    | --                                             |
| 0   | Self-Test   | Self-test switch on coin door (0 = test mode)  |

### Start Buttons

Two illuminated start buttons are present on the control panel:
- **1P Start (1 Player Start)**: Begins a single-player game (requires credits)
- **2P Start (2 Player Start)**: Begins a two-player alternating game (requires 2 credits)

The LEDs in the start buttons are controlled by the control register at $958000:
- **Bit 4**: LED for Player 1 Start (typically lit when a credit is available)
- **Bit 5**: LED for Player 2 Start (typically lit when 2+ credits are available)

### Coin Inputs

Three coin mechanisms are supported:

| Input      | Description                                           |
|-----------|-------------------------------------------------------|
| Left Coin  | Primary coin slot (typically left side of coin door)  |
| Right Coin | Secondary coin slot (right side of coin door)          |
| Aux Coin   | Auxiliary coin input (for bill validators, tokens, etc.)|

When a coin is inserted, the corresponding bit goes low momentarily. The game software debounces the signal and increments the credit counter. The mechanical coin counters are pulsed via the control register (bits 0-1 of $958000) to track revenue.

### Self-Test Switch

Located behind the coin door, the self-test switch puts the game into diagnostic mode when pressed. In self-test mode, the game displays:
- ROM checksum verification
- RAM test results
- Input test (shows real-time state of all switches and trackball)
- Color bar test pattern
- Sound test
- DIP switch setting display

### Cocktail Sense

This input detects whether the cabinet is configured as cocktail (table) or upright:
- **Bit 2 = 0**: Cocktail mode -- enables screen flipping and trackball switching for two-player alternating play
- **Bit 2 = 1**: Upright mode -- standard single-orientation display

---

## DIP Switch Settings

DIP switches are read through the POKEY chips' potentiometer (pot) input lines. See [Sound System](08-sound-system.md) for details on the POKEY pot scanning mechanism.

The DIP switches are organized into two banks:

### DIP Switch Bank 1 -- Coinage (via POKEY 1)

These switches are located at board position 4C/D and control all coin-related settings.

#### Coinage (Switches 7-8)

| SW8 | SW7 | Setting               |
|-----|-----|-----------------------|
| OFF | OFF | 1 Coin / 1 Credit     |
| ON  | OFF | 2 Coins / 1 Credit    |
| OFF | ON  | Free Play              |
| ON  | ON  | 1 Coin / 2 Credits    |

**Default**: OFF OFF (1 Coin / 1 Credit)

#### Right Coin Mechanism Multiplier (Switches 5-6)

| SW6 | SW5 | Setting                |
|-----|-----|------------------------|
| OFF | OFF | Right coin mech x 1   |
| ON  | OFF | Right coin mech x 4   |
| OFF | ON  | Right coin mech x 5   |
| ON  | ON  | Right coin mech x 6   |

**Default**: OFF OFF (x1)

This multiplier allows operators to configure different coin denominations. For example, if the right coin slot accepts quarters and the left accepts nickels, the right coin can be set to credit multiple plays per insertion.

#### Left Coin Mechanism Multiplier (Switch 4)

| SW4 | Setting                |
|-----|------------------------|
| OFF | Left coin mech x 1    |
| ON  | Left coin mech x 2    |

**Default**: OFF (x1)

#### Bonus Coins (Switches 1-3)

| SW3 | SW2 | SW1 | Setting                              |
|-----|-----|-----|--------------------------------------|
| OFF | OFF | OFF | No bonus coins                       |
| ON  | OFF | OFF | 1 bonus coin for every 4 coins       |
| OFF | ON  | OFF | 2 bonus coins for every 4 coins      |
| ON  | ON  | OFF | 1 bonus coin for every 5 coins       |
| OFF | OFF | ON  | 1 bonus coin for every 3 coins       |
| ON  | OFF | ON  | 1 bonus coin for every 3 coins       |
| OFF | ON  | ON  | No bonus coins                       |
| ON  | ON  | ON  | No bonus coins                       |

**Default**: OFF OFF OFF (No bonus coins)

Bonus coins provide extra credits after a specified number of coins are inserted, incentivizing continued play.

### DIP Switch Bank 2 -- Game Settings (via POKEY 2)

These switches control gameplay parameters.

#### Bonus Life Score Threshold

The score at which the player earns an extra life. Typical settings:

| Switch(es) | Setting                          |
|-----------|----------------------------------|
| Position A | Every 10,000 points              |
| Position B | Every 14,000 points              |
| Position C | Every 18,000 points              |
| Position D | No bonus life                    |

**Default**: Varies by region/operator preference

#### Starting Lives

| Switch(es) | Setting          |
|-----------|------------------|
| Position A | 3 lives (default)|
| Position B | 4 lives          |
| Position C | 5 lives          |
| Position D | 1 life           |

**Default**: 3 lives

#### Difficulty

| Switch(es) | Setting          |
|-----------|------------------|
| Position A | Easy             |
| Position B | Normal (default) |
| Position C | Hard             |
| Position D | Hardest          |

#### Attract Mode Sound

| Switch | Setting                              |
|--------|--------------------------------------|
| OFF    | Attract mode sound ON (plays audio)  |
| ON     | Attract mode sound OFF (silent)      |

**Default**: OFF (sound on during attract mode)

This switch allows operators to mute the game's attract mode in noise-sensitive locations. When OFF, the game plays demonstration sounds and music to attract players. When ON, the game runs the attract mode silently.

---

## Control Register ($958000) -- Input-Related Bits

The control register at $958000 is write-only and controls several functions related to the input system:

| Bit | Function           | Description                                          |
|-----|--------------------|------------------------------------------------------|
| 0   | Coin Counter 1     | Pulse high to increment left coin counter            |
| 1   | Coin Counter 2     | Pulse high to increment right coin counter           |
| 2   | NVRAM Store        | Assert to save NVRAM (not input-related)             |
| 3   | Trackball Select   | 0 = Player 1 trackball, 1 = Player 2 trackball      |
| 4   | LED 1              | 0 = off, 1 = Player 1 Start LED on                  |
| 5   | LED 2              | 0 = off, 1 = Player 2 Start LED on                  |
| 6   | Flip X             | 0 = normal, 1 = flip display horizontally            |
| 7   | Flip Y             | 0 = normal, 1 = flip display vertically              |

### Coin Counters

Mechanical coin counters inside the cabinet track the total number of coins inserted. The game pulses the appropriate counter bit each time a valid coin is accepted. Operators use these counters to reconcile the physical coin count against the coin box contents.

The software must pulse these bits (write 1, then write 0) for each coin event -- holding the bit high does not count multiple coins.

### LED Control

The start button LEDs indicate to the player when credits are available:
- **LED 1** lights when 1 or more credits are present, inviting a 1-player game
- **LED 2** lights when 2 or more credits are present, inviting a 2-player game

### Display Flipping

For cocktail mode, the display must be flipped 180 degrees for Player 2's turn:
- **Flip X = 1, Flip Y = 1**: Full 180-degree rotation for Player 2 viewing from the opposite side
- **Flip X = 0, Flip Y = 0**: Normal orientation for Player 1

---

## Input Timing Diagram

```mermaid
sequenceDiagram
    participant TB as Trackball
    participant HW as Interface HW
    participant CPU as 68000 CPU
    participant REG as I/O Registers

    Note over CPU: Frame interrupt fires (~60 Hz)

    CPU->>REG: Read $940000 (Trackball)
    REG->>CPU: Return X/Y delta (4-bit each)
    Note over HW: Delta counters reset to 0

    CPU->>REG: Read $948000 (Switches)
    REG->>CPU: Return button/switch states

    CPU->>CPU: Process input<br/>Update game state

    CPU->>REG: Write $958000 (Control)
    Note over REG: Update LEDs, coin counters

    loop Between frames
        TB->>HW: Quadrature pulses<br/>(as player rolls trackball)
        HW->>HW: Accumulate delta<br/>counts in X and Y
    end

    Note over CPU: Next frame interrupt
```

---

## Trackball Physical Characteristics

The Quantum trackball is a standard Atari arcade trackball assembly:

- **Ball diameter**: Approximately 2.25 inches (57 mm) -- standard Atari arcade trackball
- **Mounting**: Recessed into the control panel with the ball's top surface flush or slightly above the panel
- **Encoder resolution**: The optical encoder wheels have discrete slots that generate pulses as the ball rotates. The resolution determines the minimum detectable movement
- **Free-spinning**: Unlike some trackballs with friction brakes, the Quantum trackball allows free spinning to support the fast circular motions required by gameplay

### Gameplay Implications

Quantum's gameplay requires the player to:
1. **Draw circles**: Encircle atomic particles by rolling the trackball in circular motions
2. **Navigate precisely**: Thread the probe through fields of particles and obstacles
3. **Move quickly**: Capture particles before they escape or before time-based threats activate

The trackball's analog, two-dimensional nature is essential to this gameplay. A joystick (digital, 8-direction) would not provide the smooth circular motion needed. A spinner (single axis) would not provide two-dimensional control. The trackball is the only suitable controller for Quantum's core mechanic.

---

## Service Mode / Self-Test

Activating the self-test switch (bit 0 of $948000 goes low) puts the game into diagnostic mode. The self-test mode provides:

### Test Sequence

1. **ROM Test**: Verifies checksums of all 10 program ROMs against expected values. Displays pass/fail for each ROM.
2. **RAM Test**: Writes and reads test patterns to all RAM locations (work RAM, vector RAM, RAM 1). Displays pass/fail.
3. **Input Test**: Shows real-time state of:
   - Trackball X and Y movement (raw values)
   - All buttons and switches (1P Start, 2P Start, coins, cocktail sense)
   - DIP switch settings as read through POKEYs
4. **Color Test**: Displays color bars showing all 16 palette entries
5. **Vector Test**: Draws test patterns to verify AVG operation
6. **Sound Test**: Cycles through POKEY channels and sound effects
7. **DIP Switch Display**: Shows the current position of all DIP switches and their corresponding settings

Operators use self-test mode during installation, troubleshooting, and routine maintenance.

---

## Input Summary Table

| Input             | Address    | Type       | Bits | Description                    |
|-------------------|-----------|------------|------|--------------------------------|
| Trackball X       | $940000   | Read       | 3:0  | Signed 4-bit horizontal delta  |
| Trackball Y       | $940000   | Read       | 7:4  | Signed 4-bit vertical delta    |
| 1P Start          | $948000   | Read       | 7    | Active low                     |
| 2P Start          | $948000   | Read       | 6    | Active low                     |
| Left Coin         | $948000   | Read       | 5    | Active low (momentary)         |
| Right Coin        | $948000   | Read       | 4    | Active low (momentary)         |
| Aux Coin          | $948000   | Read       | 3    | Active low (momentary)         |
| Cocktail Sense    | $948000   | Read       | 2    | 0 = cocktail, 1 = upright     |
| Self-Test         | $948000   | Read       | 0    | Active low                     |
| DIP Bank 1        | $840000   | Read (POT) | --   | Coinage settings via POKEY 1   |
| DIP Bank 2        | $954000   | Read (POT) | --   | Game settings via POKEY 2      |
| Coin Counter 1    | $958000   | Write      | 0    | Pulse to increment             |
| Coin Counter 2    | $958000   | Write      | 1    | Pulse to increment             |
| Trackball Select  | $958000   | Write      | 3    | Player 1/2 trackball select    |
| LED 1             | $958000   | Write      | 4    | Player 1 Start LED             |
| LED 2             | $958000   | Write      | 5    | Player 2 Start LED             |
| Flip X            | $958000   | Write      | 6    | Display horizontal flip        |
| Flip Y            | $958000   | Write      | 7    | Display vertical flip          |

---

## Cross-References

- [Hardware Architecture](05-hardware-architecture.md) -- System overview and component list
- [Memory Map](06-memory-map.md) -- I/O register addresses and control register layout
- [Sound System](08-sound-system.md) -- DIP switch reading mechanism via POKEY pot inputs
