# Quantum - Scoring and Progression

This document covers point values, multiplier mechanics, difficulty progression, DIP switch configurations, the high score system, and wave structure for Atari's Quantum (1982). For entity-specific details, see [Entities and Behaviors](03-entities-and-behaviors.md). For core mechanics, see [Gameplay Mechanics](02-gameplay-mechanics.md).

## Point Value Table

### Base Point Values (Single Capture)

| Entity | Base Points | Notes |
|---|---|---|
| [Electron](03-entities-and-behaviors.md#2-electron) | 20 | Lowest value; safe to touch; converts to Positron when parent Nucleus captured |
| [Splitter](03-entities-and-behaviors.md#7-splitter) | 100 | Divides into 3 fragments if capture is botched |
| [Triphon](03-entities-and-behaviors.md#8-triphon) | 100 | Diamond-shaped; spawns Tryds |
| [Photon](03-entities-and-behaviors.md#3-photon) | 200 | **Cannot be captured** -- immune to encirclement; exists as hazard only |
| [Positron](03-entities-and-behaviors.md#4-positron) | 200 | Temporary; created from Electrons when Nucleus is captured; flies off-screen quickly |
| [Nucleus](03-entities-and-behaviors.md#5-nucleus) | 300 | Primary wave target -- all must be captured to complete wave |
| [Tryd](03-entities-and-behaviors.md#9-tryd) | 300 | Spawned by Triphons; stationary blocker |
| [Pulsar](03-entities-and-behaviors.md#6-pulsar) | 400 | Highest base value; homes in on player; pulsing arms expand lethal hitbox |

### Entities That Cannot Be Captured

| Entity | Reason |
|---|---|
| [Photon](03-entities-and-behaviors.md#3-photon) | Immune to encirclement -- loops have no effect on Photons |
| [Bond](03-entities-and-behaviors.md#10-bond) | Not a standalone entity -- destroyed when connected Nuclei are captured |

## Multi-Capture Doubling Mechanic

### The Doubling Rule

When two or more capturable particles are enclosed within a single loop, the point values of **all captured particles are doubled**. This is the fundamental risk-reward mechanic of Quantum's scoring system.

| Capture Type | Multiplier |
|---|---|
| Single particle in loop | x1 (base points) |
| Two or more particles in loop | x2 (all values doubled) |

### Doubling Examples

| Scenario | Calculation | Total Points |
|---|---|---|
| 1 Nucleus captured alone | 300 x 1 | **300** |
| 2 Nuclei captured in one loop | (300 + 300) x 2 | **1,200** |
| 3 Nuclei captured in one loop | (300 + 300 + 300) x 2 | **1,800** |
| 1 Nucleus + 2 Electrons in one loop | (300 + 20 + 20) x 2 | **680** |
| 1 Nucleus + 1 Pulsar in one loop | (300 + 400) x 2 | **1,400** |
| 1 Splitter + 1 Triphon in one loop | (100 + 100) x 2 | **400** |
| 2 Positrons captured in one loop | (200 + 200) x 2 | **800** |
| 1 Nucleus + 3 Electrons + 1 Tryd | (300 + 20 + 20 + 20 + 300) x 2 | **1,320** |

### Strategic Implications of Doubling

The doubling mechanic creates a strong incentive to draw large loops capturing multiple targets. However, this is balanced against several risk factors:

1. **Trail decay:** Larger loops require more trail length. In later waves when the trail is shorter, large loops become impractical or impossible.
2. **Exposure time:** Drawing a large loop takes longer, giving lethal particles more opportunity to collide with the probe.
3. **Hazard density:** Larger loops in crowded playfields risk enclosing the probe's path near lethal particles.
4. **Splitter risk:** Attempting to loop a Splitter in a large encirclement may trigger it to split into fragments before the loop closes.

The optimal strategy at the start of a wave is often to draw one large, fast loop to capture as many targets as possible (especially multiple Nuclei), then clean up remaining particles with smaller, safer loops.

## Positron Bonus Chain

The most lucrative scoring opportunity in the game comes from the Nucleus-to-Positron conversion chain:

```mermaid
flowchart LR
    A[Capture Nucleus\n+300 pts] --> B[Nearby Electrons\nconvert to Positrons]
    B --> C[Quickly encircle\nPositrons before\nthey fly off-screen]
    C --> D[+200 pts each\nor +400 each if\nmulti-captured]
```

The sequence for maximum scoring:
1. Encircle a Nucleus (300 points, or 600+ if multi-captured)
2. Nearby Electrons convert to Positrons (worth 200 each, versus the 20 they were worth as Electrons)
3. Immediately draw a second loop to capture the fleeing Positrons
4. If multiple Positrons are captured in one loop, their values double (400 each)

This chain is high-risk because:
- Positrons are **lethal** (unlike their parent Electrons)
- Positrons move fast and have a limited window before flying off-screen
- The player must rapidly close a second loop in an area just cleared of a Nucleus

## Extra Lives

### Earning Extra Lives

Extra lives are awarded when the player's score reaches configurable point thresholds. The exact thresholds are set by DIP switch configuration (see below).

### Default Configuration

The game defaults are not explicitly documented in the DIP switch definitions found in the MAME source, which defines only coinage-related DIP switches for the hardware DSW0 port. The extra life thresholds are likely managed by the game software itself, with common Atari-era conventions being:

| Threshold Style | Example Values |
|---|---|
| Single threshold | Extra life at 10,000 points |
| Repeating threshold | Extra life every 10,000 points |
| Progressive | First at 10,000, then every 20,000 |

### Starting Lives

The player begins with a set number of lives (commonly 3 in Atari games of this era). This may be configurable via software or DIP settings.

## DIP Switch Configurations

Quantum's DIP switches are read through the two POKEY sound chips' potentiometer input ports. The hardware defines a single 8-bit DIP switch bank (DSW0) focused entirely on coinage settings:

### DSW0 -- Coinage Configuration

#### Bits 7-6: Main Coinage

| Bit 7 | Bit 6 | Setting | Description |
|---|---|---|---|
| 0 | 0 | 2 Coins / 1 Credit | Two coins required per play |
| 0 | 1 | 1 Coin / 1 Credit | **DEFAULT** -- Standard pricing |
| 1 | 0 | 1 Coin / 2 Credits | Half-price -- one coin gives two plays |
| 1 | 1 | Free Play | No coins required |

#### Bits 5-4: Right Coin Multiplier

| Bit 5 | Bit 4 | Multiplier |
|---|---|---|
| 0 | 0 | x1 (standard) |
| 0 | 1 | x4 |
| 1 | 0 | x5 |
| 1 | 1 | x6 |

#### Bit 3: Left Coin Multiplier

| Bit 3 | Multiplier |
|---|---|
| 0 | x1 (standard) |
| 1 | x2 |

#### Bits 2-0: Bonus Coins

| Bit 2 | Bit 1 | Bit 0 | Setting |
|---|---|---|---|
| 0 | 0 | 0 | No bonus coins **(DEFAULT)** |
| 0 | 0 | 1 | 1 bonus coin for every 5 coins inserted |
| 0 | 1 | 0 | 1 bonus coin for every 4 coins inserted |
| 0 | 1 | 1 | 1 bonus coin for every 3 coins inserted |
| 1 | 0 | 0 | 2 bonus coins for every 4 coins inserted |
| 1 | 0 | 1 | (Unused / No bonus) |
| 1 | 1 | 0 | (Unused / No bonus) |
| 1 | 1 | 1 | (Unused / No bonus) |

### System Input Port ($948000)

| Bit | Function | Active State |
|---|---|---|
| 0 | Vector display HALT signal (YHALT) | Active high |
| 1 | Coin 3 | Active low |
| 2 | Start 1 | Active low |
| 3 | Start 2 | Active low |
| 4 | Coin 2 | Active low |
| 5 | Coin 1 | Active low |
| 6 | (Unused) | -- |
| 7 | Service switch | Active low |

### Notes on DIP Switch Coverage

The MAME source code for Quantum defines DIP switches only for coinage-related settings. Difficulty parameters (number of lives, extra life thresholds, game speed adjustments) appear to be handled internally by the game software rather than being externally configurable via DIP switches. This is consistent with the game being programmed in C on the 68000 -- software-defined parameters rather than hardware switches for gameplay tuning.

## Wave/Level Structure

### Wave Numbering

Waves are numbered sequentially starting from Wave 1. The wave number is displayed on-screen during gameplay near the bottom of the playfield.

### Level Selection at Game Start

At the beginning of each game, the player can choose a starting wave by encircling the desired wave number on the selection screen. The available starting waves are **odd numbers from 1 to 9**:

| Selectable Wave | Approximate Difficulty |
|---|---|
| Wave 1 | Easiest -- tutorial-level difficulty |
| Wave 3 | Easy -- slightly more Nuclei and particles |
| Wave 5 | Medium -- new entity types introduced (Photons, Splitters, Triphons) |
| Wave 7 | Hard -- Pulsars, dense Bond networks |
| Wave 9 | Very Hard -- maximum initial difficulty, shortest trail |

Selecting a higher starting wave grants access to higher-scoring configurations from the outset but also subjects the player to the corresponding difficulty parameters.

### Wave Completion Condition

A wave is completed when **all Nuclei on the playfield have been captured** (destroyed by encirclement). Other entities (Electrons, Pulsars, Splitters, etc.) do NOT need to be captured to advance -- only Nuclei are mandatory targets.

## Difficulty Curve

The difficulty in Quantum escalates across several simultaneous axes. The following diagram illustrates the major difficulty parameters and their progression:

```mermaid
graph LR
    subgraph "Difficulty Parameters"
        A[Enemy Count] --> |Increases| W[Wave N+1]
        B[Enemy Speed] --> |Increases| W
        C[Trail Length] --> |Decreases| W
        D[New Entity Types] --> |Introduced| W
        E[Bond Complexity] --> |Increases| W
        F[Pulsar Aggression] --> |Increases| W
    end
```

### Parameter Progression by Wave

#### Enemy Count

| Wave Range | Description |
|---|---|
| 1-2 | Few Nuclei (2-3), scattered Electrons |
| 3-4 | More Nuclei (3-5), more Electrons |
| 5-6 | Increased Nuclei count, plus Photons, Splitters, Triphons added |
| 7-8 | Dense particle population including Pulsars |
| 9+ | Maximum density -- playfield is crowded with diverse threats |

#### Enemy Speed

All particle types accelerate as waves progress. The speed increase is gradual but cumulative:

- **Waves 1-4:** Slow, manageable movement speeds
- **Waves 5-6:** Moderate speeds; Photons begin traveling noticeably faster
- **Waves 7-8:** Fast movement across the board; Pulsars track aggressively
- **Waves 9+:** Very fast; Photons become especially dangerous at high speed; reaction time is minimal

#### Probe Trail Length

The maximum trail length the probe can maintain decreases with each wave:

- **Early waves (1-3):** Long trail -- large, generous loops are possible, enabling multi-captures
- **Mid waves (4-6):** Medium trail -- multi-captures still possible but require tighter loops
- **Late waves (7-9):** Short trail -- loops must be small and closed quickly
- **Advanced waves (10+):** Very short trail -- single-target captures become the norm; multi-captures require exceptional precision and speed

This is arguably the most impactful difficulty escalation parameter, as it fundamentally changes the player's strategy from large multi-capture sweeps to precise single-target operations.

#### New Entity Type Introduction

| Approximate Wave | Entity Introduced | Impact |
|---|---|---|
| Wave 1 | [Nucleus](03-entities-and-behaviors.md#5-nucleus), [Electron](03-entities-and-behaviors.md#2-electron) | Core entities -- learn encirclement basics |
| ~Wave 5 | [Photon](03-entities-and-behaviors.md#3-photon) | Uncapturable fast-moving hazard; penetrates safe zone |
| ~Wave 5 | [Splitter](03-entities-and-behaviors.md#7-splitter) | Self-dividing enemy; punishes sloppy capture attempts |
| ~Wave 5 | [Triphon](03-entities-and-behaviors.md#8-triphon) | Spawns Tryds, cluttering playfield |
| ~Wave 5 | [Bond](03-entities-and-behaviors.md#10-bond) | Cycling lethal barriers between Nuclei; timing puzzle |
| ~Wave 7 | [Pulsar](03-entities-and-behaviors.md#6-pulsar) | Active pursuit enemy; variable hitbox from pulsing arms |

The "Wave 5" cluster is the game's major difficulty inflection point. Before Wave 5, the game is relatively calm with only Nuclei and Electrons. From Wave 5 onward, the full roster of threats is in play.

#### Bond Network Complexity

| Wave Range | Bond Behavior |
|---|---|
| 1-4 | No Bonds -- Nuclei are independent |
| 5-6 | Some Nuclei connected by Bonds -- simple pairs |
| 7-8 | Multiple Bond connections forming networks |
| 9+ | Dense Bond networks -- Nuclei form complex interconnected webs that partition the playfield |

Bond networks create the game's primary spatial puzzle in later waves. The player must:
1. Observe which Nuclei are connected
2. Time movements through Bond gaps when they are yellow (safe)
3. Plan capture order to systematically dismantle the network (capturing one Nucleus removes its Bonds, potentially freeing access to others)

#### Pulsar Tracking Aggression

In their initial waves, Pulsars track the player at moderate speed. As waves progress:
- Tracking speed increases
- Pulsars close distance more quickly
- Multiple Pulsars may appear simultaneously, creating converging threats
- The combination of faster Pulsars and shorter trail makes evasive encirclement extremely challenging

### Difficulty Curve Summary

```mermaid
xychart-beta
    title "Approximate Difficulty Curve"
    x-axis "Wave" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
    y-axis "Relative Difficulty" 0 --> 100
    line "Overall" [5, 10, 15, 20, 40, 50, 60, 70, 80, 85, 90, 95]
    line "Trail Length (inverted)" [10, 15, 20, 25, 35, 45, 55, 65, 75, 80, 85, 90]
    line "Enemy Count" [10, 15, 20, 25, 40, 50, 55, 60, 70, 75, 80, 85]
```

Note the sharp difficulty jump around Wave 5 when new entity types are introduced. The game transitions from a relatively gentle learning experience (Waves 1-4) to a demanding gauntlet (Waves 5+) with little intermediate ground.

## Scoring Strategies

### Opening Gambit

The most effective scoring strategy at the start of each wave is to draw a large, fast loop immediately when the wave begins, before particles have spread out. This "opening gambit" can capture multiple Nuclei and other particles in a single loop, earning doubled points across all captures.

### Positron Farming

After capturing a Nucleus, immediately target the Positrons created from Electron conversion. A skilled player can chain: Nucleus capture (300) -> Positron multi-capture (200+ each, doubled) for a scoring burst of 1,000+ points from a single Nucleus and its converted particles.

### Strategic Death

In situations where Splitters have proliferated beyond control, it may be strategically advantageous to intentionally sacrifice a life. This clears the Splitter fragments from the playfield (while preserving already-captured Nuclei progress), giving the player a cleaner playfield to work with on the next attempt. This only makes sense when the player has spare lives and the Splitter population is truly unmanageable.

### Tryd Farming

Tryds are worth 300 points but are stationary, making them relatively safe to encircle. If Triphons are spawning Tryds near the player, the Tryds can be farmed for points with minimal risk, especially if the player can catch multiple Tryds in a single multi-capture loop.

### Pulsar Avoidance vs. Capture

Pulsars are worth 400 points (the highest base value) but are the most dangerous entity. The risk-reward calculation depends on the wave state:
- **If few threats remain:** Attempting a Pulsar capture may be worthwhile.
- **If the playfield is crowded:** Avoid Pulsars and focus on completing wave objectives (Nuclei).
- The pulsing arms make Pulsars' effective hitbox unpredictable, adding extra risk to encirclement attempts.

## High Score System

### Score Display

The player's current score is displayed on-screen during gameplay. The game supports two-player alternating play, with separate scores tracked for each player.

### High Score Table

The game maintains a persistent high score table stored in NVRAM (X2212 battery-backed memory). The table survives power cycles.

### Standard High Score Entry

When a player's score qualifies for the high score table, a name entry screen appears. The player uses the trackball to **encircle letters** on the screen, selecting initials using the same encirclement mechanic as gameplay. This is a unique and thematic approach to name entry that reinforces the core mechanic even outside of active gameplay.

### Freehand Signature (Top Score Only)

For the player who achieves the **single highest score** on the table (first place), an additional screen appears **before** the standard initial entry screen. On this screen, the player uses the trackball to **draw freehand** -- creating a signature, illustration, or any design they wish. This drawing is stored and displayed alongside the top score on the high score table.

This was the first arcade game to offer freehand drawing for high score entry. The vector display's ability to render arbitrary line art makes this feature possible -- each stroke drawn by the player is stored as a series of vector coordinates and replayed when the high score table is shown.

```mermaid
flowchart TD
    A[Game Over] --> B{Score qualifies\nfor high score table?}
    B -- No --> C[Return to attract mode]
    B -- Yes --> D{Is it the\nhighest score?}
    D -- No --> E[Initial entry screen\nEncircle letters with trackball]
    D -- Yes --> F[Freehand signature screen\nDraw name with trackball]
    F --> E
    E --> G[Score saved to NVRAM]
    G --> C
```

## Two-Player Mode

Quantum supports two-player alternating gameplay:

1. Player 1 plays until losing all lives (or completing a set of waves).
2. Player 2 then takes a turn.
3. Players alternate until both have exhausted their lives.

Each player has:
- Their own score, tracked independently
- Their own life count
- Their own wave progression

The two-player mode uses the same single trackball. Player 2's turn begins when Player 1's turn ends. In a cocktail cabinet configuration (if one existed), the screen would flip for Player 2 and the second trackball would be selected (per the control register bit 3 cocktail mode trackball select).

## NVRAM and Persistent Data

The game stores persistent data in a 256-byte X2212 NVRAM chip (battery-backed):

- High score table (scores and names/initials)
- Freehand signature data for top score
- Game configuration data

The NVRAM is accessed through:
- **Read:** Address `$900000-$9001FF`
- **Recall:** Address `$960000` (triggers NVRAM recall to load stored data)
- **Store:** Controlled via bit 2 of the LED/control register at `$958000`

## Technical Scoring Implementation Notes

For implementation in a modern engine, the scoring system requires:

1. **Point-in-polygon test:** When a loop is closed, determine which entities are inside the loop polygon. Standard algorithms (ray casting, winding number) apply.
2. **Entity count in loop:** Count the number of capturable entities inside the loop.
3. **Multiplier application:** If count >= 2, apply x2 multiplier to all captured entity point values.
4. **Positron conversion:** After a Nucleus is captured, identify all Electrons within a radius of the Nucleus and convert them to Positrons.
5. **Score accumulation:** Add the (possibly doubled) point values to the player's running total.
6. **Extra life check:** After each score update, check if any extra life thresholds have been crossed.

```mermaid
flowchart TD
    A[Loop Closed] --> B[Identify all entities\ninside loop polygon]
    B --> C[Filter to capturable\nentities only]
    C --> D{Count >= 2?}
    D -- Yes --> E[Multiplier = 2]
    D -- No --> F[Multiplier = 1]
    E --> G[Calculate total:\nsum of base points x multiplier]
    F --> G
    G --> H[Add to player score]
    H --> I{Any captured\nentity is Nucleus?}
    I -- Yes --> J[Convert nearby\nElectrons to Positrons]
    I -- No --> K[Play capture\nanimations]
    J --> K
    K --> L{Score crossed\nextra life threshold?}
    L -- Yes --> M[Award extra life]
    L -- No --> N[Continue play]
    M --> N
```
