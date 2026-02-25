# 11 - Visual Design Guide

This document describes the visual presentation of Atari's Quantum (1982) in exhaustive detail, sufficient to recreate the game's appearance identically in a modern engine. It covers the vector graphics aesthetic, entity shapes, the color palette, animation behaviors, screen orientation, and phosphor characteristics.

---

## Vector Graphics Aesthetic

Quantum is a color vector game. This means the display is fundamentally different from raster graphics games of the era (and from modern pixel-based rendering). Understanding the vector aesthetic is critical for accurate visual recreation.

### How Vector Displays Work

A vector (XY) monitor positions its electron beam directly to arbitrary X,Y coordinates on the CRT faceplate, then draws lines between points by sweeping the beam at controlled rates. There is no scanning raster, no horizontal blanking interval, and no fixed pixel grid. The beam traces geometric shapes as continuous analog lines.

This produces several distinctive visual characteristics:

1. **Perfectly sharp lines**: Vector lines have no aliasing, no stairstepping, and no pixel boundaries. A line at any angle is equally crisp.
2. **Absolute black background**: Undrawn areas of the screen receive zero phosphor excitation and are truly black, limited only by ambient light reflection off the glass.
3. **Phosphor glow**: Each drawn line has a bright core surrounded by a softer bloom or glow. This is caused by the Gaussian intensity profile of the electron beam spot -- the center of the beam deposits more energy than the edges, creating a naturally anti-aliased appearance.
4. **Intensity variation**: Lines drawn more slowly appear brighter (more energy deposited per unit length). Fast-moving beams produce dimmer lines. The AVG controls this explicitly through intensity (Z) values.
5. **Flicker**: If the total number of vectors in a frame exceeds what the AVG can draw within one refresh period (1/60th of a second), some vectors may be skipped or the refresh rate drops, causing visible flicker. Complex scenes with many entities and the player's trail can approach this limit.

### Beam Defocus and Fill

A technique pioneered on Atari's Star Wars (and available on the same hardware family used in Quantum) is **beam defocus**. By overdriving the CRT's color inputs beyond normal levels, the beam spot size increases dramatically, producing large, soft, glowing shapes rather than thin lines. This technique may be used in Quantum for:

- Explosion and death effects
- Pulsation effects on the Pulsar entity
- The probe "sparkler" effect

In the AVG hardware, overdriving a color channel causes the CRT to draw more current, which defocuses the beam. Jed Margolin (Atari engineer) described this as: "Overdriving the inputs causes the CRT to draw more current...which defocuses the beam."

### Visual Reproduction Guidelines

When recreating the Quantum visual style in a modern raster engine:

- All entities should be drawn as **line segments** (not filled polygons) against a pure black background.
- Each line should have a **glow or bloom effect** simulating phosphor persistence. The glow should be additive (brightening overlapping regions).
- Line thickness should be approximately 1-2 pixels at the core, with a soft bloom extending 4-8 pixels (variable based on intensity).
- Higher intensity lines should appear both brighter and have a wider bloom.
- Colors should be vivid and saturated, as the phosphors of a color vector CRT produced highly saturated primary and secondary colors.
- There should be no anti-aliasing artifacts -- vector lines are inherently smooth. If rendering on a raster display, use a bloom/glow shader rather than geometric anti-aliasing.

---

## Entity Shape Descriptions

All entities in Quantum are drawn as vector line shapes. The following descriptions are based on observations of the game running in MAME and reference footage. Each entity is described with its approximate shape, typical color, and ASCII art representation.

### Probe (Player Cursor)

The probe is the player's avatar, sometimes called a "sparkler." It appears as a small, bright, sparkling point of light. In gameplay, it resembles a tiny diamond or four-pointed star shape that emits visible energy.

```
    *
   /|\
  * * *
   \|/
    *
```

- **Color**: Bright white or yellow-white
- **Size**: Very small -- approximately 6-10 units across in the vector coordinate space
- **Appearance**: The probe has a flickering, sparkling quality. It may cycle through slight size or brightness variations frame-to-frame to create a "sizzling" effect.
- **Notable feature**: The probe is always the brightest object on screen, ensuring the player can locate it instantly among the visual clutter of particles.

### Probe Trail

The trail is a continuous polyline following the probe's recent movement path. It is the fundamental gameplay tool for encirclement.

```
    ~~~~~~~~~~~~~~~~~~~~*  (probe at head)
   /
  /
 /
~  (oldest portion, fading)
```

- **Color**: Yellow (the trail's characteristic color)
- **Width**: Single-line width, same as other vector lines
- **Behavior**: The trail is drawn as a connected series of line segments from the oldest surviving point to the probe's current position. The oldest portion decays (disappears from the tail end) as the probe continues moving, maintaining a maximum trail length.
- **Closure**: When the probe crosses its own trail, the intersecting segments form a closed loop, and the enclosed area is evaluated for capturable particles.

### Nucleus

The nucleus is the primary target entity. Each wave requires destroying all nuclei to advance. Nuclei are drawn as large, solid-looking circular shapes, typically composed of concentric circles or a thick ring.

```
      ___
    /     \
   |  ___  |
   | /   \ |
   | \___/ |
    \_____/
```

- **Color**: Varies by wave; commonly green, blue, or multicolored
- **Size**: Large -- one of the biggest entities on the playfield, approximately 40-60 units in diameter
- **Shape**: Concentric circles (typically 2-3 rings) giving the appearance of a solid, dense atomic nucleus
- **Value**: 300 points when captured

### Electron

Electrons are small particles that orbit around nuclei. They are one of the few safe entities -- the probe can touch electrons without dying.

```
  o
```

- **Color**: Typically blue or cyan
- **Size**: Very small -- approximately 4-8 units, the smallest entities on screen
- **Shape**: Small circle or dot
- **Behavior**: Orbits the associated nucleus in a roughly circular path. When the parent nucleus is destroyed, electrons transform into positrons.
- **Value**: 20 points when captured
- **Lethality**: **Safe** -- the probe is not destroyed by contact with electrons

### Positron

Positrons are created when a nucleus is destroyed, as its orbiting electrons transform. They are worth bonus points if captured quickly before they fly off the screen.

```
  O
```

- **Color**: Different from electrons -- typically brighter or a contrasting color (often white or bright magenta)
- **Size**: Slightly larger than electrons, approximately 8-12 units
- **Shape**: Circle, similar to electron but visually distinct through color and brightness
- **Behavior**: After transformation from an electron, positrons move rapidly away from where the nucleus was, heading toward the screen edges. They must be encircled quickly for bonus points.
- **Value**: 200 points when captured
- **Lethality**: **Lethal** on contact

### Photon

Photons are triangular particles that move through the playfield. They are lethal to the probe on contact.

```
    /\
   /  \
  /____\
```

- **Color**: White (photons characteristically move vertically; white particles move vertically in the game's color-movement rules)
- **Size**: Medium-small, approximately 15-20 units
- **Shape**: Triangle (equilateral or isosceles), drawn as three line segments forming a closed triangular outline
- **Behavior**: Moves along straight-line paths. White photons move vertically; colored variants (if present on later waves) move diagonally.
- **Value**: 200 points when captured
- **Lethality**: **Lethal** on contact

### Pulsar

The pulsar is one of the most dangerous and visually distinctive entities. It actively seeks the player's probe and pulsates its arms as it moves.

```
     |
   \ | /
  ---*---
   / | \
     |
```

- **Color**: Bright, typically red or multicolored
- **Size**: Large and variable -- the arms extend and retract, making the effective size oscillate between approximately 30 and 60 units
- **Shape**: A central point with 4-8 radiating arms (star-like or asterisk shape). The arms extend outward and retract inward rhythmically, creating the "pulsating" visual effect that gives the entity its name.
- **Behavior**: Actively moves toward the probe's position. The pulsation of the arms means the lethal area expands and contracts periodically, making timing critical when attempting to avoid or encircle a pulsar.
- **Value**: 400 points when captured (highest-value standard entity)
- **Lethality**: **Lethal** on contact with the central body or any arm

### Splitter

Splitters are entities that divide into smaller copies when threatened or on a timer, making them progressively harder to deal with.

```
  [==]
```

- **Color**: Varies; often a distinct color to differentiate from other small particles
- **Size**: Medium-small, approximately 12-18 units; child splitters are smaller
- **Shape**: A compact geometric form, possibly rectangular or pill-shaped, visually suggesting divisibility (a shape that looks like it could split in half)
- **Behavior**: Self-dividing -- a splitter periodically or upon certain triggers splits into two smaller copies, each of which may split again. This creates exponential growth if not dealt with promptly.
- **Value**: 100 points per capture
- **Lethality**: **Lethal** on contact

### Triphon

Triphons are diamond-shaped particles, visually distinctive and moderately dangerous.

```
    /\
   /  \
   \  /
    \/
```

- **Color**: Varies by wave
- **Size**: Medium-small, approximately 15-20 units
- **Shape**: Diamond (rhombus) -- four line segments forming a diamond outline, oriented with vertices at top, bottom, left, and right
- **Behavior**: Moves through the playfield on predictable paths. Colored triphons move diagonally.
- **Value**: 100 points when captured
- **Lethality**: **Lethal** on contact

### Tryd

Tryds are fast-moving, small particles that represent a significant threat due to their speed.

```
  <>
```

- **Color**: Varies
- **Size**: Small, approximately 8-12 units
- **Shape**: A compact, angular form -- possibly a small chevron or angular shape suggesting speed and aggressiveness
- **Behavior**: Fast-moving; harder to avoid and harder to encircle due to rapid position changes
- **Value**: 300 points when captured
- **Lethality**: **Lethal** on contact

### Bond

Bonds are lines connecting nuclei together, forming a lattice-like structure on later waves. They are not independent entities but connections between nuclei.

```
  (nucleus)=============================(nucleus)
```

- **Color**: Alternates between **red** (dangerous) and **yellow** (safe)
  - **Red bonds**: The probe is destroyed on contact. Red is the active/dangerous state.
  - **Yellow bonds**: The probe can safely cross. Yellow is the inactive/safe state.
- **Size**: Variable length, spanning the distance between connected nuclei
- **Shape**: Straight line segment connecting two nuclei
- **Behavior**: Bonds cycle between red and yellow states on a timer. The player must time trail movements to cross bonds only when they are yellow. In later stages, nuclei join together forming increasingly complex bond networks.

### Level Select Numbers

During the level select screen, numbers are displayed as vector-drawn numerals that the player can encircle to select a starting wave.

```
  1   2   3   4   5   6   7   8
```

- **Color**: Bright, typically matching the game's primary UI color
- **Size**: Large enough to encircle with the probe trail
- **Shape**: Each digit is drawn as a series of line segments forming the numeral, in a vector font style consistent with Atari vector games of the era (angular, geometric letterforms)

### Safe Zone Border

The safe zone border is a rectangular outline drawn near the edges of the playfield. The area between the border and the screen edges represents the safe zone where the probe cannot be harmed by particles.

```
+--------------------------------------------------+
|                                                  |
|    +------------------------------------------+  |
|    |                                          |  |
|    |           PLAYFIELD AREA                 |  |
|    |        (particles move here)             |  |
|    |                                          |  |
|    +------------------------------------------+  |
|               SAFE ZONE (between borders)        |
+--------------------------------------------------+
```

- **Color**: Typically a dim or neutral color (blue or white, lower intensity)
- **Shape**: Rectangular outline
- **Function**: The safe zone border delineates the boundary of the active playfield. The probe can retreat to the safe zone (between the border and the screen edges) for temporary safety from particles.

---

## Color Palette

### Hardware Color System

Quantum's color is managed through a 16-entry **Color RAM** mapped at $950000-$95001F in the 68000 address space. The AVG STAT instruction contains a 4-bit color index (values 0-15) that selects one of these 16 Color RAM entries for subsequent drawing operations.

### Color RAM Encoding

Each Color RAM entry is a 4-bit value written to a 16-bit memory-mapped register (only the low byte is used). The 4 bits encode RGB color using the following scheme, as documented in the MAME source code (`quantum_colorram_w`):

```c
int bit3 = (~data >> 3) & 1;   // Inverted bit 3 -> Red high
int bit2 = (~data >> 2) & 1;   // Inverted bit 2 -> Blue high
int bit1 = (~data >> 1) & 1;   // Inverted bit 1 -> Green high
int bit0 = (~data >> 0) & 1;   // Inverted bit 0 -> Green low

int r = bit3 * 0xEE;
int g = bit1 * 0xEE + bit0 * 0x11;
int b = bit2 * 0xEE;
```

Note that the bits are **inverted** (`~data`), so a bit value of 0 in the data register produces a high color component. The green channel has 2 bits of resolution (producing 4 green levels: 0x00, 0x11, 0xEE, 0xFF), while red and blue each have 1 bit (producing 2 levels: 0x00 or 0xEE).

### Color Mapping Translation

The older MAME codebase also reveals a translation table used for Quantum's Color RAM:

```c
int trans[] = { 7, 0, 3, 1, 2, 5, 6, 4,
                7, 0, 3, 1, 2, 5, 6, 4 };
```

This maps the 16 possible input values to 8 palette indices (with the upper 8 mirroring the lower 8), indicating that Quantum effectively uses 8 distinct color values, each accessible from two color indices.

### Possible Color Palette

Based on the 4-bit encoding with inverted logic, the 16 possible data values (0x0-0xF) produce the following RGB colors:

| Data Value | Bit3 (R) | Bit2 (B) | Bit1 (Ghi) | Bit0 (Glo) | R | G | B | Approximate Color |
|-----------|---------|---------|-----------|-----------|-----|-----|-----|-------------------|
| 0x0 | ~0=1 | ~0=1 | ~0=1 | ~0=1 | 0xEE | 0xFF | 0xEE | White |
| 0x1 | ~0=1 | ~0=1 | ~0=1 | ~1=0 | 0xEE | 0xEE | 0xEE | Light gray / off-white |
| 0x2 | ~0=1 | ~0=1 | ~1=0 | ~0=1 | 0xEE | 0x11 | 0xEE | Magenta |
| 0x3 | ~0=1 | ~0=1 | ~1=0 | ~1=0 | 0xEE | 0x00 | 0xEE | Deep magenta |
| 0x4 | ~0=1 | ~1=0 | ~0=1 | ~0=1 | 0xEE | 0xFF | 0x00 | Yellow |
| 0x5 | ~0=1 | ~1=0 | ~0=1 | ~1=0 | 0xEE | 0xEE | 0x00 | Yellow-green |
| 0x6 | ~0=1 | ~1=0 | ~1=0 | ~0=1 | 0xEE | 0x11 | 0x00 | Red-orange |
| 0x7 | ~0=1 | ~1=0 | ~1=0 | ~1=0 | 0xEE | 0x00 | 0x00 | Red |
| 0x8 | ~1=0 | ~0=1 | ~0=1 | ~0=1 | 0x00 | 0xFF | 0xEE | Cyan |
| 0x9 | ~1=0 | ~0=1 | ~0=1 | ~1=0 | 0x00 | 0xEE | 0xEE | Teal |
| 0xA | ~1=0 | ~0=1 | ~1=0 | ~0=1 | 0x00 | 0x11 | 0xEE | Blue |
| 0xB | ~1=0 | ~0=1 | ~1=0 | ~1=0 | 0x00 | 0x00 | 0xEE | Deep blue |
| 0xC | ~1=0 | ~1=0 | ~0=1 | ~0=1 | 0x00 | 0xFF | 0x00 | Green |
| 0xD | ~1=0 | ~1=0 | ~0=1 | ~1=0 | 0x00 | 0xEE | 0x00 | Dark green |
| 0xE | ~1=0 | ~1=0 | ~1=0 | ~0=1 | 0x00 | 0x11 | 0x00 | Very dark green |
| 0xF | ~1=0 | ~1=0 | ~1=0 | ~1=0 | 0x00 | 0x00 | 0x00 | Black |

### Color Intensity Interaction

The AVG STAT instruction also carries a 4-bit intensity (Z) field, separate from the color index. The intensity scales the brightness of the drawn vectors:

- **Z = 0**: Beam off (invisible)
- **Z = 1**: Very dim
- **Z = 15**: Maximum brightness

The effective displayed color is the product of the Color RAM RGB value and the intensity level. A color entry of bright red (0xEE, 0x00, 0x00) at intensity 8 would appear as a medium-brightness red, while the same color at intensity 15 would be at full brightness.

### Entity Color Assignments

Based on observed gameplay and the game's color-movement rules ("white particles move vertically, colored particles move diagonally"):

| Entity | Typical Color(s) | Notes |
|--------|-----------------|-------|
| Probe | White / bright yellow-white | Brightest object on screen |
| Trail | Yellow | Characteristic golden-yellow color |
| Nucleus | Green, blue, or multicolored | Varies by wave |
| Electron | Blue / cyan | Small, orbiting dots |
| Positron | White / bright magenta | Brighter than electrons |
| Photon | White | Triangular; white = vertical movement |
| Pulsar | Red / multicolored | Arms may use different colors |
| Splitter | Various | Distinct color for recognition |
| Triphon | Various | Diamond shape with wave-dependent color |
| Tryd | Various | Fast-moving |
| Bond (active) | Red | Lethal state |
| Bond (inactive) | Yellow | Safe to cross |
| Safe zone border | Blue or dim white | Low intensity |
| HUD text | White or yellow | Score, lives, messages |

### Color-Movement Rules

Quantum establishes a visual language linking entity color to movement pattern:

- **White particles**: Always move **vertically** (up or down only)
- **Colored particles**: Always move **diagonally**

This is a critical gameplay cue. The player can predict an entity's movement direction by observing its color, allowing strategic positioning and trail placement.

---

## Animation

### General Animation Principles

Quantum does not use sprite animation in the traditional sense. All entities are drawn as vector shapes, and "animation" is achieved through:

1. **Position updates**: Moving the entity's coordinates each frame
2. **Rotation**: Rotating the entity's vertex coordinates (via AVG transformation instructions)
3. **Scaling**: Changing the entity's draw size (via AVG SCAL instruction)
4. **Color/intensity changes**: Modifying the STAT instruction parameters
5. **Shape modification**: Altering the vertex list that defines the entity

Since the display list is rebuilt every frame (at 60 Hz), all visual changes are instantaneous transitions between frames -- there is no concept of "frames of animation" in the sprite sense.

### Entity Movement

Entities move fluidly by updating their X,Y position each frame. At 60 Hz refresh, this produces smooth, continuous apparent motion. The movement calculation runs in the game logic ISR (interrupt service routine), which updates all entity positions before building the new vector display list.

Movement characteristics by entity type:

- **Electrons**: Smooth orbital motion around their parent nucleus. The orbit is continuous and circular, with no discrete steps.
- **Photons, Triphons, Tryds, Splitters**: Linear motion along straight paths, bouncing off the playfield boundaries.
- **Pulsars**: Homing motion toward the probe. The pulsar recalculates its heading each frame to track the probe's current position, creating smooth curved pursuit paths.
- **Positrons**: Rapid linear motion away from the destroyed nucleus position, heading toward screen edges.

### Rotation Effects

Some entities rotate as they move. The AVG supports rotation through its vector instructions -- by transforming the coordinate offsets of each vertex, the entire shape can be rotated around its center. This is used for:

- **Photons**: May rotate slowly as they travel
- **Triphons**: Diamond shape may rotate
- **Nucleus rings**: Concentric circles may rotate relative to each other

### Pulsation (Pulsar Arms)

The Pulsar's signature animation is the pulsation of its arms. This is achieved by varying the length of the radial line segments that form the arms:

1. Each arm extends outward from the center over several frames.
2. At maximum extension, the arms pause briefly.
3. The arms retract inward over several frames.
4. At minimum extension, the cycle repeats.

The pulsation cycle typically runs at a rate of 1-2 full cycles per second (30-60 frames per cycle). All arms pulsate in synchronization.

### Capture Animation (Encirclement Success)

When the probe's trail forms a closed loop encircling one or more particles:

1. The loop briefly flashes or intensifies.
2. Enclosed particles collapse inward or shrink rapidly.
3. A burst or explosion effect may appear at the particle's former location (bright lines radiating outward, then fading).
4. The score for each captured particle appears briefly at the capture location as floating vector text.
5. The trail used to form the loop dissolves.

### Nucleus Destruction Sequence

When a nucleus is captured:

1. The nucleus shape fractures or explodes -- the concentric rings break apart and fly outward.
2. Orbiting electrons immediately transform into positrons (color change and behavior change).
3. Positrons begin moving rapidly away from the destruction point.
4. A score value appears at the destruction location.

### Probe Death Animation

When the probe contacts a lethal entity:

1. The probe shape expands rapidly outward in a starburst pattern (short lines radiating from the probe's position in all directions).
2. The starburst lines fade over approximately 0.5-1 second.
3. The trail dissolves from both ends toward the middle (or fades uniformly).
4. The screen briefly pauses or dims.
5. After the death animation completes, the probe respawns in the safe zone.

### Trail Decay

The trail decays from its tail end as the probe continues to move:

- The oldest segments of the trail disappear sequentially, maintaining the maximum trail length.
- Decay is smooth -- segments are removed at a rate proportional to the probe's movement speed.
- When the probe stops moving, the trail remains static (no time-based decay).
- Trail segments may dim slightly before disappearing, providing visual warning that the trail end is approaching.

### Bond Color Cycling

Bonds between nuclei alternate between red (lethal) and yellow (safe) states:

- The transition is not instantaneous but occurs over several frames, with the line color shifting from red through orange to yellow and back.
- The cycling rate may increase on higher waves, reducing the safe crossing window.

---

## Screen Orientation

### Vertical (Portrait) Mounting

The Quantum arcade cabinet mounts its XY color monitor in **vertical (portrait) orientation**. This means the screen is taller than it is wide as viewed by the player, similar to many early Atari arcade games.

In the MAME driver, this is expressed as `ROT270`, meaning the logical coordinate system is rotated 270 degrees from the default landscape orientation to produce the portrait display. The AVG hardware also swaps X and Y coordinates internally (the `swap_xy = 1` flag is set for both Tempest and Quantum).

### Coordinate Space and Rotation

The AVG generates vectors in a coordinate space with the origin at the center of the screen. Due to the portrait orientation and the `swap_xy` behavior:

- The physical horizontal axis (as seen by the player) corresponds to the AVG's Y coordinate
- The physical vertical axis corresponds to the AVG's X coordinate

The MAME display configuration uses a visible area of 0-900 horizontally by 0-600 vertically (in the rotated coordinate space), with a nominal resolution of 400x300 pixels.

---

## Phosphor Characteristics

### Monitor Hardware

Quantum uses one of two color XY monitors:

- **Amplifone color vector monitor**: The primary monitor used in dedicated Quantum cabinets. This is the same monitor family used in Atari's Star Wars cabinets, though the exact tube/yoke combination may differ between the two games.
- **Wells Gardner WG6100**: An electrically compatible alternative. Both monitors accept +/-8V on X-deflection and +/-6V on Y-deflection, and both include a built-in spot killer.

### Phosphor Type

Color vector CRTs of this era use a **shadow mask** (or slot mask) arrangement with three separate phosphor colors (red, green, blue) deposited on the faceplate. The specific phosphor type used in the Amplifone and Wells Gardner monitors is a standard short-persistence phosphor suitable for real-time display.

Unlike monochrome vector monitors (which sometimes used long-persistence phosphors like P7 for persistence effects), color vector monitors use standard phosphor types because:

1. Long-persistence phosphors are typically monochrome (green or blue).
2. The shadow mask arrangement requires conventional RGB phosphors.
3. The 60 Hz refresh rate provides sufficient flicker-free appearance with short-persistence phosphors.

### Phosphor Persistence for Reproduction

For accurate visual reproduction, the phosphor characteristics affect the appearance of the display in the following ways:

- **Afterglow**: Each vector line has a brief afterglow (persistence) after the beam passes, typically on the order of 1-5 milliseconds. This creates a subtle "trail" effect on fast-moving objects that is slightly different from the intentional probe trail.
- **Bloom**: The phosphor spot has a Gaussian intensity profile, producing the characteristic soft glow around vector lines. This is the single most important visual characteristic to reproduce.
- **Color purity**: At normal beam current, the phosphor colors are vivid and well-saturated. At high beam current (overdrive/defocus), colors may shift slightly toward white as all three phosphor colors are excited simultaneously.
- **Brightness uniformity**: The center of the screen may appear slightly brighter than the edges due to beam geometry, but this is a minor effect on XY monitors compared to raster displays.

### Reproduction Parameters

For shader-based reproduction of the vector glow:

| Parameter | Suggested Value | Notes |
|-----------|----------------|-------|
| Core line width | 1.0-1.5 px | The bright center of each line |
| Bloom radius | 4-8 px | Soft glow around the core |
| Bloom falloff | Gaussian | Exponential decay from center |
| Bloom intensity | 30-50% of core | Relative brightness of glow vs core |
| Persistence | 1-3 frames | Subtle afterglow, not heavy trails |
| Background | Pure black (#000000) | No ambient illumination |
| Additive blending | Yes | Overlapping glows should brighten |
| Maximum brightness | Slightly overexposed | Allow bloom to exceed 1.0 for very bright lines |

---

## Vector Drawing Technical Details

### AVG Instruction Set (Quantum Variant)

The AVG in Quantum processes a display list stored in Vector RAM ($800000-$801FFF). The instruction set includes:

| Instruction | Opcode | Function |
|-------------|--------|----------|
| VCTR | 0-3 | Draw vector with 12-bit X,Y deltas and 4-bit intensity |
| HALT | 4 | Stop processing display list |
| SVEC | 5 | Short vector (NOT SUPPORTED in Quantum -- no-op) |
| STAT | 6 | Set color (4-bit) and intensity (4-bit) for subsequent draws |
| SCAL | 7 | Set scaling factor for subsequent vectors |
| CNTR | 8 | Center beam (move to screen center) |
| JSRL | 9 | Jump to subroutine (with return stack) |
| RTSL | A | Return from subroutine |
| JMPL | B | Unconditional jump |

### Quantum-Specific Differences from Standard AVG

Quantum's AVG variant differs from other Atari color vector games:

1. **12-bit coordinates**: Quantum uses 12-bit two's complement values for X and Y deltas in the VCTR instruction. Other AVG games (Tempest, Star Wars, etc.) use 13-bit values.
2. **4-bit intensity (Z)**: The VCTR instruction carries a 4-bit Z field (values 0-15) that is NOT doubled. Other games use a 3-bit Z that is doubled. The special value Z=2 means "use the Z from the last STAT instruction."
3. **No SVEC support**: The Short Vector instruction is not implemented. The AVG immediately returns when it encounters an SVEC opcode.
4. **X/Y swap**: The coordinate axes are swapped in hardware (swap_xy = 1), matching the monitor's portrait orientation.
5. **Byte order**: On little-endian platforms, word byte order is flipped for Quantum (flipword = 1).

### STAT Instruction Format

The STAT instruction word contains:

```
Bits 15-8: Unused / opcode identifier
Bits  7-4: Intensity (Z) value, 4 bits (0-15)
Bits  3-0: Color index, 4 bits (0-15)
```

The color index selects one of 16 Color RAM entries. The intensity value sets the brightness for all subsequent drawing operations until the next STAT instruction.

### VCTR Instruction Format

The VCTR instruction consists of two 16-bit words:

```
First word:
  Bits 15-12: Opcode (0-3)
  Bits 11-0:  Y delta (12-bit two's complement)

Second word:
  Bits 15-12: Z intensity (4-bit, 0-15)
  Bits 11-0:  X delta (12-bit two's complement)
```

When Z=2, the intensity from the most recent STAT instruction is used instead.

---

## Cross-References

- [Hardware Architecture](05-hardware-architecture.md) -- CPU, memory map, and hardware subsystems
- [Screen Layout and UI](12-screen-layout-and-ui.md) -- Screen regions, HUD, and UI elements
- [Gameplay Mechanics](02-gameplay-mechanics.md) -- Entity behaviors and game rules
