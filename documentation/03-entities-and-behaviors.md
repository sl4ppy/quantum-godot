# Quantum - Entities and Behaviors

This document describes every entity type in Atari's Quantum (1982), including appearance, movement patterns, AI behavior, lethality, scoring, spawning rules, and inter-entity interactions. For core mechanics, see [Gameplay Mechanics](02-gameplay-mechanics.md). For scoring tables and progression, see [Scoring and Progression](04-scoring-and-progression.md).

## Entity Summary Table

| Entity | Points | Lethal? | Shape | Color | First Appears | Capturable? |
|---|---|---|---|---|---|---|
| Probe (Player) | -- | -- | Point/spark | Bright yellow | Wave 1 | -- |
| Electron | 20 | No | Small dot/mote | Twinkling white | Wave 1 | Yes |
| Positron | 200 | Yes | Small dot (fast) | Various | Wave 1 (converted) | Yes |
| Nucleus | 300 | Yes | Circle with rings | Multi-colored | Wave 1 | Yes (primary target) |
| Photon | 200 | Yes | Small triangle | Rapidly color-changing | ~Wave 5 | No (cannot be captured) |
| Splitter | 100 | Yes | Star shape | Purple | ~Wave 5 | Yes |
| Triphon | 100 | Yes | Diamond shape | Various | ~Wave 5 | Yes |
| Tryd | 300 | Yes | Small shape | Various | When spawned by Triphon | Yes |
| Pulsar | 400 | Yes | Box with pulsing arms | White | Later waves | Yes |
| Bond | -- | When Red | Line between Nuclei | Red (lethal) / Yellow (safe) | Later waves | No |

---

## 1. Probe (Player)

### Appearance
The probe is the player's avatar. It appears as a small, bright point of light -- a "sizzling spark" or glowing cursor. As it moves, it draws a visible yellow trail behind it.

```
Visual representation (approximate):

    *        <-- Probe (bright point)
    |
    |        <-- Trail (yellow line showing recent path)
    \
     \
```

### Color
- Probe: Bright white/yellow point
- Trail: Yellow line

### Movement
- Controlled directly by the trackball with 1:1 correspondence
- No momentum, no inertia -- stops immediately when trackball stops
- Speed is proportional to trackball rotation speed
- Can move in any direction continuously
- 4-bit X and Y trackball resolution with sensitivity of 10

### Lethality
The probe is the victim, not a threat. It does not damage particles. Only a closed loop formed by the probe's trail can capture particles.

### Death Conditions
- Contact with any lethal entity destroys the probe
- Contact of the probe's trail with active (red) Bonds also destroys the probe
- See the lethality column in the summary table above

### Spawning
- Appears at game start and respawns in the safe zone after each death
- Lives are finite, determined by DIP switch settings

---

## 2. Electron

### Appearance
Electrons are small, twinkling particles resembling "twinkling stars or dust motes." They are the smallest entities on the playfield and appear in clusters, typically orbiting near Nuclei.

```
Visual representation (approximate):

    .  *  .
      *
    .    .       <-- Small twinkling dots scattered near Nuclei
```

### Color
- White or lightly colored, with a twinkling/flickering visual effect

### Movement Pattern
- Electrons orbit around or near Nuclei in the early part of a wave
- When their associated Nucleus is destroyed, they may drift or scatter
- White-colored particles move vertically; other colors move diagonally (per StrategyWiki)
- Movement is relatively slow and non-threatening
- They do not actively track or pursue the player

### AI Behavior
- Passive -- Electrons do not seek the player
- Their primary role is as ambient particles that orbit Nuclei
- They serve as a scoring opportunity (low value) and as "conversion fuel" for the Positron mechanic

### Lethality
**NOT LETHAL.** Electrons are the only particle type that is safe to touch. The probe can pass through Electrons without being destroyed. This is a critical distinction that skilled players exploit.

### Scoring
- **20 points** when captured by encirclement
- **40 points** when part of a multi-capture (doubled)

### Spawning
- Present from Wave 1
- Spawned as part of the initial wave configuration
- Typically appear in groups orbiting Nuclei
- When their parent Nucleus is captured, they convert into Positrons

### Interactions
- **Nucleus capture triggers conversion:** When a Nucleus is destroyed by encirclement, nearby Electrons transform into [Positrons](#4-positron). This is a key game mechanic.
- Electrons are the lowest-value particle, but their conversion to Positrons makes them strategically important

---

## 3. Photon

### Appearance
Photons are small spinning triangles that rapidly change color. They are among the more visually distinctive particles due to their constant color cycling and triangular geometry.

```
Visual representation (approximate):

      /\
     /  \        <-- Small triangle, rapidly cycling colors
    /____\
```

### Color
- Rapidly cycling through multiple colors (a distinctive visual signature)
- The color change is continuous and makes Photons visually prominent

### Movement Pattern
- Photons travel in **set, predictable paths** across the playfield
- They move in straight lines and bounce off the edges of the screen
- Their speed **increases as levels progress**, making them progressively more dangerous
- In later levels, Photons become very fast and difficult to avoid

### AI Behavior
- Photons do **NOT** track or pursue the player
- Their movement is ballistic -- straight-line paths with edge bouncing
- They are a hazard to navigate around, not one that chases the player
- Photons can penetrate the safe zone area, making them dangerous even in normally protected regions

### Lethality
**LETHAL on contact.** The probe is destroyed if it touches a Photon.

### Scoring
- **200 points** when captured
- **However, Photons CANNOT be captured by encirclement** -- they are immune to the loop mechanic
- They exist purely as hazards/obstacles

### Spawning
- First appear around Wave 5 (early-mid game)
- Increase in number and speed in later waves
- Part of the initial wave configuration

### Interactions
- Photons are independent -- they do not interact with other particle types
- They are purely environmental hazards
- Their ability to penetrate the safe zone makes them uniquely dangerous

---

## 4. Positron

### Appearance
Positrons look similar to Electrons but move much faster and more erratically. They are transient particles that appear only when a Nucleus is destroyed.

```
Visual representation (approximate):

    * --> -->       <-- Fast-moving dot flying toward screen edge
```

### Color
- Various colors, visually distinguishable from Electrons by their speed and behavior

### Movement Pattern
- When created from Electron conversion, Positrons are **"sent flying off at speed"**
- They move rapidly in a direction away from the destroyed Nucleus
- They will fly off the edge of the screen if not captured quickly
- Their window of opportunity for capture is brief

### AI Behavior
- Positrons do not track the player
- They are purely ballistic -- moving rapidly in a fixed direction
- Their behavior is an "opportunity" mechanic -- the player must react quickly to capitalize on them

### Lethality
**LETHAL on contact.** Unlike their parent Electrons, Positrons will destroy the probe on touch.

### Scoring
- **200 points** when captured by encirclement
- **400 points** in a multi-capture (doubled)
- The high point value combined with their brief availability makes them a risk-reward target

### Spawning
- Positrons are **NOT part of the initial wave configuration**
- They are created dynamically when a Nucleus is captured
- When a Nucleus is destroyed by encirclement, nearby Electrons convert into Positrons
- If no Electrons are near the destroyed Nucleus, no Positrons are created
- Positrons have a limited lifespan -- they fly off-screen within seconds

### Interactions
- Created from [Electrons](#2-electron) when their parent [Nucleus](#5-nucleus) is destroyed
- This is the primary inter-entity interaction chain in the game
- Skilled players capture a Nucleus and then immediately encircle the resulting Positrons for bonus points

---

## 5. Nucleus

### Appearance
Nuclei are the largest and most visually prominent entities on the playfield. They appear as solid circular particles, often with concentric rings or orbital patterns. They are the primary targets that must all be destroyed to complete a wave.

```
Visual representation (approximate):

      ___
    /     \
   |   O   |     <-- Large circle, possibly with inner ring
    \_____/
      . * .       <-- Orbiting Electrons nearby
```

### Color
- Multi-colored, vibrant -- the most visually striking entities on screen
- Colors may vary between instances

### Movement Pattern
- Nuclei move about the screen, but generally at a **slow pace**
- Some sources describe them as moving; they are not strictly stationary
- In later waves, their movement may increase slightly
- Their primary threat comes from the Bonds they form and the Electrons/particles that surround them, not from their own movement

### AI Behavior
- Nuclei do not actively pursue the player
- Their primary function is as the **wave completion target** -- all Nuclei must be captured to advance
- In later waves, Nuclei form Bonds with each other, creating connected networks of lethal barriers

### Lethality
**LETHAL on contact.** The probe is destroyed if it touches a Nucleus directly.

### Scoring
- **300 points** when captured by encirclement
- **600 points** in a multi-capture (doubled)
- The primary source of points in each wave

### Spawning
- Present from Wave 1
- Each wave has a defined number of Nuclei that must all be destroyed
- The number of Nuclei increases in later waves
- Nuclei are part of the initial wave configuration

### Interactions
- **Electron conversion:** When a Nucleus is captured, nearby Electrons transform into [Positrons](#4-positron)
- **Bond formation:** In later waves, Nuclei are connected by [Bonds](#10-bond) -- lines that alternate between red (lethal) and yellow (safe). The player must time their movements to cross Bonds when they are yellow.
- Nuclei serve as anchor points for the Bond network

---

## 6. Pulsar

### Appearance
Pulsars are distinctive entities that appear as small white boxes with periodically extending "arms." The arms extend outward from the central box, forming wing-like or tentacle-like appendages that loop around before connecting back beneath the box. The arms pulse in and out rhythmically.

```
Visual representation (approximate):

  Arms retracted:        Arms extended:

      [#]                 \  [#]  /
                           \  |  /
                            \_|_/

  The arms extend and retract rhythmically, creating a pulsing effect.
```

### Color
- Central box: White
- Arms: White or bright color, highly visible

### Movement Pattern
- Pulsars **actively track and home in on the player's probe**
- They move toward the probe's current position
- They are the most aggressive pursuit entity in the game
- While tracking the player, their arms continue to pulse in and out
- Movement speed may increase in later waves, making them progressively more dangerous

### AI Behavior
- **Active pursuit AI** -- Pulsars home in on the player
- They are the primary "hunter" enemy in the game
- Their pulsing arms are designed to counter encirclement attempts -- the arms expand outward just as a player might try to loop around the Pulsar, creating a larger lethal hitbox at unpredictable moments
- Pulsars require careful timing and wide avoidance margins

### Lethality
**LETHAL on contact.** Contact with any part of a Pulsar -- the central box OR any part of the extended arms -- destroys the probe. The pulsing arms effectively create a variable-size kill zone.

### Scoring
- **400 points** when captured by encirclement (highest base value in the game)
- **800 points** in a multi-capture (doubled)
- The high point value reflects their difficulty and danger

### Spawning
- Appear in later waves (mid to late game)
- Their introduction marks a significant difficulty increase
- They are part of the initial wave configuration for waves where they appear

### Interactions
- Pulsars operate independently -- they do not interact with other particle types
- Their arms do not affect other particles
- They are purely player-targeting pursuit entities

---

## 7. Splitter

### Appearance
Splitters appear as star-shaped particles, typically rendered in purple. They are medium-sized entities that are visually distinct from the smaller dots and triangles of other particle types.

```
Visual representation (approximate):

      *
     /|\
    * | *         <-- Star shape, purple
     \|/
      *
```

### Color
- Purple (primary color)

### Movement Pattern
- Splitters move around the playfield at moderate speeds
- Their movement is not directly pursuit-based but they traverse the play area
- Speed increases in later waves

### AI Behavior
- Splitters have a unique defensive behavior: when the player attempts to capture a Splitter by encirclement, or under certain trigger conditions, the Splitter **divides into multiple smaller entities**
- Each Splitter divides into **three smaller Splitters** upon splitting
- These child Splitters can potentially split again, creating a chain reaction of division
- Each generation of split is smaller than the previous one
- Failed capture attempts (or slow/partial encirclement) can trigger splitting, resulting in the playfield becoming overwhelmed with small, fast Splitter fragments
- This creates a cascading difficulty problem: a single botched capture can multiply the threats on screen

### Lethality
**LETHAL on contact.** All Splitters, regardless of generation/size, destroy the probe on touch.

### Scoring
- **100 points** for capturing a Splitter by encirclement
- **200 points** in a multi-capture (doubled)
- Each split generation may have reduced point values as the fragments become smaller
- The strategic calculus is: capture Splitters quickly and cleanly, or they will multiply and overwhelm the screen

### Spawning
- First appear around Wave 5 (early-mid game)
- Part of the initial wave configuration for waves where they appear
- Additional Splitters are created dynamically through the splitting mechanic
- A strategic death (losing a life intentionally) can reset Splitter proliferation on the current wave, as the split fragments are cleared, giving the player a cleaner playfield to work with

### Interactions
- Splitters divide into smaller versions of themselves
- They do not interact with other particle types
- Their proliferation mechanic is the primary challenge they present

---

## 8. Triphon

### Appearance
Triphons are diamond-shaped entities that move slowly across the playfield. They are larger than Electrons and Photons, with a distinctive four-pointed diamond geometry.

```
Visual representation (approximate):

        /\
       /  \
      /    \      <-- Diamond shape
      \    /
       \  /
        \/
```

### Color
- Various colors (may vary per instance or per wave)

### Movement Pattern
- Triphons move **slowly** across the playfield
- Their movement is not aggressive -- they drift rather than pursue
- They serve more as obstacle/spawner entities than active threats

### AI Behavior
- Triphons are primarily **spawner entities**
- As they move, they periodically **drop Tryds** -- smaller entities that remain stationary or near-stationary as temporary blockers
- Triphons themselves are relatively easy to avoid due to their slow speed
- The danger comes from the Tryds they leave behind, which clutter the playfield

### Lethality
**LETHAL on contact.** Direct contact with a Triphon destroys the probe.

### Scoring
- **100 points** when captured by encirclement
- **200 points** in a multi-capture (doubled)

### Spawning
- First appear around Wave 5 (early-mid game)
- Part of the initial wave configuration for waves where they appear
- Their primary role is as a spawner of Tryds

### Interactions
- **Spawns [Tryds](#9-tryd):** Triphons periodically drop Tryd entities as they move across the playfield
- Triphons do not interact with other entity types directly
- The Triphon-Tryd spawning relationship is one of the key entity interaction chains

---

## 9. Tryd

### Appearance
Tryds are small entities spawned by Triphons. They appear as small shapes that remain roughly in place after being dropped, serving as stationary or near-stationary blockers on the playfield.

```
Visual representation (approximate):

    +         <-- Small shape, stationary blocker
```

### Color
- Various (may inherit parent Triphon coloring or have distinct color)

### Movement Pattern
- Tryds are **stationary or near-stationary** after being dropped by a Triphon
- They serve as fixed obstacles on the playfield
- They may have a limited lifespan, gradually disappearing over time

### AI Behavior
- No active AI -- Tryds are passive blockers
- Their purpose is to clutter the playfield and restrict the player's movement options
- As Triphons continue to drop Tryds, the playfield becomes increasingly congested with stationary hazards

### Lethality
**LETHAL on contact.** Despite being stationary, Tryds destroy the probe on touch. They function as mines or obstacles.

### Scoring
- **300 points** when captured by encirclement
- **600 points** in a multi-capture (doubled)
- Their high point value relative to their stationary nature makes them tempting capture targets

### Spawning
- Tryds are NOT part of the initial wave configuration
- They are **spawned dynamically by [Triphons](#8-triphon)** during gameplay
- Triphons drop Tryds periodically as they move
- Tryds may have a limited lifespan and eventually fade/disappear

### Interactions
- Created by [Triphons](#8-triphon)
- Do not interact with other entity types
- Serve as environmental hazards/obstacles

---

## 10. Bond

### Appearance
Bonds are lines connecting two or more Nuclei. They are not independent entities but rather connections between Nuclei that create barriers across the playfield. Bonds alternate between two visual states: red (active/lethal) and yellow (inactive/safe).

```
Visual representation (approximate):

    (Nucleus A)=======(Nucleus B)
                Bond

    Red state:  ========  (LETHAL)
    Yellow state: - - - - (Safe to cross)
```

### Color
- **Red:** Active/lethal state -- the Bond is dangerous
- **Yellow:** Inactive/safe state -- the Bond can be crossed without harm

### Movement Pattern
- Bonds do not move independently -- they connect Nuclei
- As the connected Nuclei move, the Bonds stretch and shift accordingly
- Bonds **cycle between red and yellow states** on a timer, creating a rhythmic pattern the player must learn and time their movements around

### AI Behavior
- No independent AI -- Bonds are properties of the Nucleus network
- The cycling between lethal and safe states creates a timing puzzle
- The player must observe the cycle timing and cross Bonds during the yellow (safe) phase
- The cycling speed may increase in later waves

### Lethality
- **Red Bonds: LETHAL** -- Contact between a red Bond and the probe OR the probe's trail destroys the probe
- **Yellow Bonds: SAFE** -- The probe and trail can pass through yellow Bonds without harm
- This is a critical distinction: Bonds are the only entity whose lethality changes over time

### Scoring
- Bonds themselves have **no point value** and cannot be captured
- They are destroyed when both connected Nuclei are captured
- Destroying a Nucleus removes all Bonds connected to that Nucleus

### Spawning
- Bonds appear in **later waves** (approximately Wave 5 onward, increasing in later levels)
- They form as connections between Nuclei in the initial wave configuration
- As wave difficulty increases, more Nuclei are connected by Bonds, creating denser and more complex barrier networks
- The number and complexity of Bond networks is a primary difficulty escalation factor

### Interactions
- Connect [Nuclei](#5-nucleus) to each other
- Destroyed when either connected Nucleus is captured
- Create barrier networks that restrict player movement
- The cycling red/yellow state requires timing-based navigation
- In advanced waves, Bond networks can effectively partition the playfield into sectors that the player must navigate through narrow timing windows

---

## Entity Spawning Relationships

The following diagram shows how entities relate to each other through spawning and conversion mechanics:

```mermaid
flowchart TD
    subgraph "Initial Wave Configuration"
        N[Nucleus]
        E[Electron]
        PH[Photon]
        SP[Splitter]
        TR[Triphon]
        PU[Pulsar]
        B[Bond]
    end

    subgraph "Dynamically Created"
        POS[Positron]
        TRY[Tryd]
        SP2[Splitter Fragment Gen 1]
        SP3[Splitter Fragment Gen 2]
    end

    N -- "Capture triggers\nElectron conversion" --> POS
    E -- "Converts to Positron\nwhen parent Nucleus\nis captured" --> POS
    TR -- "Drops periodically" --> TRY
    SP -- "Splits into 3\nwhen triggered" --> SP2
    SP2 -- "Can split again\ninto 3 more" --> SP3
    N -- "Connected by" --> B
    POS -- "Flies off-screen\nif not captured" --> X((Despawns))
    TRY -- "Fades over time" --> Y((Despawns))
```

## Entity Interaction Matrix

This matrix shows what happens when two entities interact:

| | Probe | Trail | Electron | Positron | Photon | Nucleus | Pulsar | Splitter | Triphon | Tryd | Bond (Red) | Bond (Yellow) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Probe** | -- | -- | Safe | DEATH | DEATH | DEATH | DEATH | DEATH | DEATH | DEATH | DEATH | Safe |
| **Trail** | -- | Loop forms | No effect | No effect | No effect | No effect | No effect | No effect | No effect | No effect | DEATH | Safe |
| **Loop** | -- | -- | Capture (20pt) | Capture (200pt) | NO CAPTURE | Capture (300pt) | Capture (400pt) | Capture (100pt) | Capture (100pt) | Capture (300pt) | N/A | N/A |

Notes on the matrix:
- "DEATH" means the probe is destroyed
- "Safe" means no interaction/no damage
- "Capture" means the entity is destroyed and points awarded (doubled if multi-capture)
- Photons are the exception to encirclement -- they cannot be captured by loops
- Bonds cannot be directly captured; they are removed when their connected Nuclei are destroyed

## Entity Visual Style Guide

All entities are rendered using vector graphics on the XY display. Key visual properties:

- **Vector lines** are bright against a black background
- **Color cycling** is achieved through the 32,768-color palette and Color RAM
- **No filled polygons** in the traditional raster sense -- all shapes are drawn as vector outlines and lines
- The AVG (Atari Vector Generator) "Quantum" variant supports solid object drawing capability, allowing some entities to appear filled
- Entity brightness may vary based on entity state (e.g., Bonds cycling between red and yellow)
- The overall aesthetic is clean, geometric vector art with vivid colors against pure black

## Entity Behavior by Wave

The following table provides approximate guidance on when entities first appear and how they change across waves:

| Wave Range | Entities Present | Notable Changes |
|---|---|---|
| 1-2 | Nuclei, Electrons | Simple playfield, no bonds, long trail |
| 3-4 | Nuclei, Electrons | More Nuclei, slightly faster movement |
| 5-6 | Nuclei, Electrons, Photons, Splitters, Triphons | Major difficulty jump with new entity types, Bonds begin appearing between Nuclei |
| 7-8 | All types possible including Pulsars | Pulsars introduced, Bond networks denser, shorter trail |
| 9+ | All types | Maximum entity density, fastest speeds, shortest trail, dense Bond networks, aggressive Pulsars |

For detailed difficulty progression information, see [Scoring and Progression](04-scoring-and-progression.md#difficulty-curve).
