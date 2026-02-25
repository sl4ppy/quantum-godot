# 12 - Screen Layout and UI

This document describes the screen layout, coordinate space, HUD elements, and all UI screens in Atari's Quantum (1982) in sufficient detail to recreate the game's visual presentation identically. It covers the playfield geometry, safe zone border, score and status displays, attract mode, level select, high score entry, and game over screens.

---

## Screen Orientation and Coordinate Space

### Vertical (Portrait) Orientation

The Quantum monitor is mounted in **vertical (portrait) orientation**, meaning the screen is taller than it is wide as viewed by the player. This is expressed in the MAME driver as `ROT270` (the logical frame is rotated 270 degrees clockwise to produce the portrait display).

### Coordinate System

The AVG (Analog Vector Generator) operates in a coordinate space centered at the screen origin. The MAME driver defines the visible area and rendering resolution as follows:

| Parameter | Value | Notes |
|-----------|-------|-------|
| Rendering resolution | 400 x 300 | Internal pixel buffer |
| Visible area | 0-900 x 0-600 | Scaled coordinate range |
| Screen type | SCREEN_TYPE_VECTOR | No fixed pixel grid |
| Refresh rate | 60 Hz | Standard NTSC-compatible rate |
| Rotation | ROT270 | Portrait orientation |

Due to the portrait orientation and the AVG's internal X/Y swap (`swap_xy = 1`), the coordinate mapping is:

- The **physical vertical axis** (top to bottom as seen by the player) corresponds to the AVG's X coordinate, spanning approximately 0-900 in the visible area.
- The **physical horizontal axis** (left to right as seen by the player) corresponds to the AVG's Y coordinate, spanning approximately 0-600 in the visible area.

### AVG Internal Coordinates

The AVG processes vectors using 12-bit two's complement deltas (range -2048 to +2047), with scaling applied via the SCAL instruction. The effective usable drawing area is determined by the DAC output range and the monitor's deflection amplifier limits, but from the software perspective, the coordinate space is defined by the CNTR (center) instruction and the cumulative VCTR deltas from that center point.

The display list typically begins with a CNTR instruction to position the beam at screen center, followed by VCTR instructions that move relative to the current beam position.

---

## Screen Regions

The Quantum playfield is divided into several distinct regions. The following ASCII art diagram shows the approximate layout as seen by the player (portrait orientation, with the top of the screen at the top of the diagram):

```
+============================================================+
|                        SCORE DISPLAY                        |
|                     "12450"  WAVE: 3                        |
|                                                             |
|    +----------------------------------------------------+   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                 PLAYFIELD AREA                      |   |
|    |            (active game entities)                   |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    |                                                    |   |
|    +----------------------------------------------------+   |
|                                                             |
|                LIVES:  * * *       CREDITS: 2               |
+============================================================+
```

### Screen Edge

The outermost boundary of the visible display area. Nothing is drawn beyond this boundary. On a vector monitor, this is determined by the deflection amplifier limits rather than a physical pixel boundary.

### Safe Zone Border

A **rectangular border** drawn inside the screen edges. This border delineates the active playfield from the safe zone.

- **Shape**: Rectangle, drawn as four line segments
- **Color**: Typically blue or dim white, at a lower intensity than gameplay entities
- **Position**: Inset from the screen edges by approximately 5-10% of the screen dimensions on each side
- **Thickness**: Single vector line width

The area **between the safe zone border and the screen edges** constitutes the safe zone. When the probe is in this region:

- The probe is safe from contact with particles (particles do not enter the safe zone)
- The probe can still leave a trail in the safe zone
- The player can use the safe zone to reposition without risk

The area **inside the safe zone border** is the active playfield where particles move and the primary gameplay occurs.

### Playfield Area

The interior of the safe zone border is the active playfield:

- **Dimensions**: Approximately 80-90% of the total screen width and height
- **Contents**: All game entities (nuclei, electrons, photons, pulsars, etc.) move within this area
- **Boundaries**: Entities may bounce off or be constrained by the safe zone border boundaries. The probe can move freely between the playfield and the safe zone.

### HUD Areas

HUD (heads-up display) elements are drawn in the margins between the safe zone border and the screen edges:

- **Top margin**: Score display and wave number
- **Bottom margin**: Lives remaining, credit count
- **Side margins**: Generally empty during gameplay

---

## HUD Elements

### Score Display

The score is displayed near the **top of the screen** (remembering that the screen is in portrait orientation, so "top" is the physically uppermost area as seen by the player).

- **Position**: Top-center area, above the safe zone border
- **Font**: Vector-drawn digits using the same angular, geometric letterform style as other Atari vector games (similar to the character generator used in Asteroids, Tempest, etc.)
- **Color**: White or bright yellow, high intensity
- **Format**: Numeric score with no leading zeros (e.g., "12450")
- **Size**: Large enough to be easily readable during gameplay, approximately 30-40 units tall per digit

The score increments are displayed both in the main score counter and as floating point values at the capture location (see "Capture Score Pop-up" below).

### Wave/Level Number

The current wave number is displayed near the score:

- **Position**: Near the top of the screen, adjacent to or below the score
- **Format**: "WAVE" followed by the wave number, or simply the wave number
- **Color**: Same as score (white or yellow)

### Lives Remaining

Lives are displayed near the **bottom of the screen**:

- **Position**: Bottom area, below the safe zone border
- **Format**: Small probe icons (miniature representations of the probe shape) lined up horizontally, one per remaining life. Alternatively, a numeric count may be used.
- **Color**: Same color as the probe (white or bright)
- **Size**: Small icons, approximately 10-15 units each

### Credit Display

The credit count is shown in the lower area of the screen:

- **Position**: Bottom-right area, below the safe zone border
- **Format**: "CREDITS" or "CREDIT" followed by a number (e.g., "CREDITS: 2")
- **Color**: White or dim
- **Visibility**: Always visible during gameplay and attract mode

### Capture Score Pop-up

When a particle is captured, its point value briefly appears at the capture location:

- **Position**: At or near the destroyed entity's former position
- **Format**: Numeric value (e.g., "300" for a nucleus)
- **Duration**: Approximately 1-2 seconds before fading
- **Color**: Same as the captured entity or white
- **Behavior**: May float upward slightly as it fades

---

## Attract Mode

Quantum's attract mode is one of its most distinctive features. It was the **first Atari arcade game to allow a player to interact with the game during attract mode** without inserting a coin.

### Attract Mode Sequence

When no game is being played, the machine cycles through the following screens:

#### 1. Title/Logo Display

- The "QUANTUM" title is displayed prominently in large vector-drawn letters
- May include Atari branding or copyright notice
- The title may incorporate animated elements (pulsating letters, moving particles around the title)

#### 2. Interactive Demo

This is the unique "free play" attract feature:

- A single nucleus (or simple particle arrangement) is displayed on the playfield
- The messages **"TRY CAPTURING THIS ATOM"** and **"MOVE THE TRACKBALL"** are displayed as vector text
- The probe responds to trackball input, allowing passersby to experiment with the encircling mechanic
- The player can draw the probe trail and attempt to encircle the demo particle
- If the player successfully captures the demo particle, a congratulatory message or effect may appear
- This mode does not cost credits and does not transition into a full game
- After a timeout period without trackball input, the attract mode advances to the next screen

#### 3. Gameplay Instructions

Vector text screens explaining the basic gameplay:

- How to move the probe (trackball control)
- How to capture particles (encircle them by crossing your trail)
- Point values of different particle types
- Warning about lethal particles

#### 4. Demo Gameplay

An AI-controlled demonstration of gameplay:

- The game plays itself, with the probe moving automatically to encircle particles
- Real game entities are present and behave normally
- The demo showcases different particle types and the encirclement mechanic
- "GAME OVER" does not appear -- the demo cycles back to the title screen

#### 5. High Score Table

- The top scores are displayed in a ranked list
- Each entry shows the rank, score, and the player's initials (3 characters)
- The top scorer's entry also displays their **freehand signature** (see High Score Entry below)
- The table is drawn in vector text, centered on the screen

The attract mode cycles continuously through these screens until a player inserts a coin.

### "INSERT COIN" Text

- **Position**: Bottom-center of the screen
- **Text**: "INSERT COIN" (or "INSERT COINS" depending on the coinage DIP switch settings)
- **Color**: Bright, attention-grabbing color (white or yellow)
- **Behavior**: May blink or pulse in intensity to attract attention
- **Visibility**: Displayed during all attract mode screens, overlaid on the current attract display

---

## Level Select Screen

After the player inserts credits and presses the start button, the game presents a **level select screen** before the first wave begins.

### Mechanics

The level select screen displays a series of **numbers on the playfield**, each representing a starting wave. The player uses the probe and trail to **encircle a number** to select their starting wave, using the same encirclement mechanic as the main game.

### Layout

```
+============================================================+
|                   "SELECT STARTING LEVEL"                   |
|                                                             |
|    +----------------------------------------------------+   |
|    |                                                    |   |
|    |                                                    |   |
|    |           1       2       3       4                |   |
|    |                                                    |   |
|    |                                                    |   |
|    |           5       6       7       8                |   |
|    |                                                    |   |
|    |                                                    |   |
|    +----------------------------------------------------+   |
|                                                             |
+============================================================+
```

### Visual Presentation

- **Numbers**: Drawn as vector-drawn digits, large enough to be easily encircled with the probe trail. Approximately 40-60 units tall.
- **Color**: Bright, distinct colors for each number or a uniform color
- **Arrangement**: Numbers are arranged in a grid pattern (typically 2 rows of 4) centered in the playfield
- **Spacing**: Sufficient space between numbers to allow clean encirclement of individual numbers without accidentally capturing adjacent ones
- **Range**: The available starting levels depend on the highest level the player reached in their previous game. A first-time player may only see a limited range (e.g., levels 1-4); experienced players who have reached higher waves see more options.

### Selection Process

1. The probe appears in the safe zone or center of the screen.
2. The player moves the probe with the trackball and draws a trail around the desired starting level number.
3. When the trail forms a closed loop around a number, that level is selected.
4. The selected number may flash or animate to confirm the selection.
5. The game transitions to the selected wave.
6. If no selection is made within a timeout period, the game defaults to wave 1.

### Instructional Text

- **"SELECT STARTING LEVEL"** or similar prompt appears above the number grid
- The text is drawn in the same vector font as other game text
- Color is typically white or yellow

---

## High Score Entry

Quantum features a unique high score entry system that was groundbreaking for its era.

### Standard Initial Entry

When a player achieves a score that qualifies for the high score table, they are presented with an initial entry screen:

- The player can enter **up to 3 characters** (initials) using the trackball
- This is accomplished through a letter-selection interface (not the freehand drawing)
- The trackball is used to scroll through available characters
- The start button or a specific trackball gesture confirms each character

### Freehand Signature (Top Score)

The most distinctive feature: if a player achieves the **highest score on the machine**, they are given an additional screen where they can **draw their name or a symbol freehand using the trackball**.

This was described at the time as the first game to allow a player to "draw" or "sign" their name with the trackball when achieving the high score.

#### Signature Drawing Mechanics

1. After entering standard initials, the top scorer is presented with a blank drawing area.
2. The trackball controls a cursor/probe that leaves a visible trail on screen.
3. The player draws their name, initials, or any design they wish, freehand.
4. A time limit is enforced -- the player has a fixed amount of time to complete their signature.
5. When time expires or the player indicates completion, the drawing is captured.

#### Signature Storage

The signature is stored in the X2212 NVRAM alongside the high score data. Given the limited NVRAM capacity (256 x 4 bits = 128 bytes), the signature is likely stored as a compressed representation:

- A series of X,Y coordinate pairs defining the pen-down path segments
- Start/stop markers for pen-up/pen-down transitions (the trackball can be lifted to create separate strokes, or the drawing is one continuous line)
- The coordinate precision is limited by the NVRAM capacity

#### Signature Display

The top scorer's freehand signature is displayed on the high score table screen during attract mode:

- Positioned prominently near the top of the high score table
- Drawn in a bright color (typically the same color as the probe trail)
- The signature appears as vector line segments, reproducing the player's trackball movements

This feature was a significant innovation in 1982. Most arcade games of the era used simple 3-letter initial entry; Quantum's freehand drawing system was considerably more personal and expressive. However, achieving visually pleasing results required practice and a steady hand on the trackball.

---

## Game Over Screen

### Layout

When the player's last life is lost:

```
+============================================================+
|                                                             |
|                                                             |
|                                                             |
|                                                             |
|                                                             |
|                      GAME  OVER                             |
|                                                             |
|                                                             |
|                                                             |
|                                                             |
|                                                             |
|                     CREDITS: X                              |
+============================================================+
```

### Elements

- **"GAME OVER"**: Large vector text, centered on screen
  - **Color**: White or bright color, high intensity
  - **Size**: Large -- the most prominent text element on screen
  - **Position**: Centered both horizontally and vertically (or slightly above center)
  - **Duration**: Displayed for several seconds

- **Final Score**: The player's final score may be displayed below or above the "GAME OVER" text

- **Credit Count**: Displayed at the bottom of the screen, indicating remaining credits for continuation

### Continue Prompt

If the game is configured for continue play (dependent on DIP switch settings):

- A **"CONTINUE?"** prompt may appear
- A countdown timer shows the remaining time to insert another credit
- If a credit is inserted and the start button is pressed, the game resumes from the wave where the player died (with score reset or preserved, depending on configuration)
- If the timer expires without a credit, the machine returns to attract mode

---

## Text Rendering

### Vector Font

All text in Quantum is drawn using vector line segments, producing the characteristic angular, geometric letterforms common to Atari vector games of the era. The font has the following characteristics:

- **Stroke-based**: Each character is defined as a series of line segments (pen-down moves) and repositioning moves (pen-up moves)
- **Monospaced or nearly monospaced**: Characters occupy approximately uniform widths for clean alignment
- **Angular**: Curved characters (S, O, C, etc.) are approximated with straight-line segments, giving them an angular or polygonal appearance
- **Uppercase only**: The vector font typically contains only uppercase letters, digits 0-9, and basic punctuation
- **Scalable**: The vector font can be rendered at different sizes by adjusting the SCAL instruction before drawing text

### Text Sizes Used

| Context | Approximate Character Height | Notes |
|---------|----------------------------|-------|
| Score display | 30-40 units | Large, highly visible |
| "GAME OVER" | 50-80 units | Largest text in the game |
| HUD labels | 20-30 units | Medium, supporting information |
| In-game messages | 15-25 units | Instructions and prompts |
| Score pop-ups | 15-20 units | Floating point values at capture sites |
| High score table entries | 20-30 units | Readable at distance |

---

## Wave Transition

### Between-Wave Display

When a wave is completed (all nuclei destroyed):

1. Remaining non-nucleus particles may fade out or fly off screen.
2. A brief pause occurs.
3. The wave number may be displayed briefly (e.g., "WAVE 4 COMPLETE" or simply the next wave number).
4. The new wave's entities populate the playfield.
5. The probe remains at its current position or is repositioned to the safe zone.
6. Gameplay resumes immediately.

The transition is designed to be quick, maintaining the game's pace and urgency.

---

## DIP Switch Configurable Display Elements

Certain display elements change based on DIP switch settings configured by the arcade operator:

### Coinage Display

The credit/coin messaging adapts to the configured coin values:

- "1 COIN 1 CREDIT" (standard)
- "2 COINS 1 CREDIT" (premium pricing)
- "1 COIN 2 CREDITS" (discount pricing)
- Various other combinations based on the two DIP switch banks

### Free Play

When configured for free play mode:

- The "INSERT COIN" text may be replaced with "FREE PLAY"
- Credits are unlimited
- The attract mode interactive demo may still be available

### Bonus Life Display

The bonus life threshold (configurable via DIP switches) may be displayed on an instruction screen during attract mode, informing players of the score required for an extra life.

---

## Complete Screen Inventory

The following is a comprehensive list of all distinct screens or screen states in Quantum:

| Screen | When Displayed | Key Elements |
|--------|---------------|-------------|
| Attract: Title | Attract mode, cycling | QUANTUM logo, copyright, animated effects |
| Attract: Interactive Demo | Attract mode, cycling | Probe, demo particle, instruction text, "INSERT COIN" |
| Attract: Instructions | Attract mode, cycling | Gameplay explanation text, point values |
| Attract: AI Demo | Attract mode, cycling | Full gameplay demonstration, AI-controlled probe |
| Attract: High Score Table | Attract mode, cycling | Ranked scores, initials, top scorer signature |
| Level Select | After coin-up/start | Number grid, probe, "SELECT STARTING LEVEL" text |
| Gameplay | During active play | Playfield, entities, probe, trail, border, HUD |
| Wave Transition | Between waves | Brief wave number display, entity transition |
| Probe Death | After lethal contact | Death animation, pause, respawn |
| Game Over | After last life lost | "GAME OVER" text, final score, credit count |
| Continue Prompt | After game over (if configured) | "CONTINUE?" text, countdown timer |
| High Score Initials | After qualifying score | Letter selection interface |
| High Score Signature | After achieving top score | Freehand drawing area, timer |

---

## Cross-References

- [Visual Design Guide](11-visual-design-guide.md) -- Entity shapes, colors, animation, and vector aesthetic
- [Hardware Architecture](05-hardware-architecture.md) -- AVG hardware, Color RAM, coordinate system
- [Gameplay Mechanics](02-gameplay-mechanics.md) -- Probe, trail, encirclement, and entity behaviors
