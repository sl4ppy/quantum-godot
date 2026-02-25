# Quantum - Level Design and Difficulty Progression

This document describes the wave/level structure, enemy introduction schedule, difficulty scaling, and design philosophy of Atari's Quantum (1982). It is intended to provide enough detail to recreate the game's difficulty curve and level progression in a modern engine. For entity-specific behaviors, see [Entities and Behaviors](03-entities-and-behaviors.md). For scoring details, see [Scoring and Progression](04-scoring-and-progression.md). For the overall game structure, see [Game Overview](01-game-overview.md).

---

## Wave Structure Overview

Quantum uses a **wave-based progression system** in which the player must clear each wave by capturing all Nuclei on the playfield. The game contains **18 distinct wave definitions** with unique enemy compositions and difficulty parameters, along with **12 different target types** (7 of which split when hit). After wave 18, the game loops or plateaus at maximum difficulty, continuing indefinitely until the player runs out of lives.

Waves are numbered starting at 1. Odd-numbered waves (1, 3, 5, 7, 9) serve as selectable starting points at the beginning of each game. Even-numbered waves are only reached through progression.

### Wave Completion Conditions

A wave is complete when **all Nuclei** present on the playfield have been captured and destroyed. Other particle types (Photons, Pulsars, Splitters, Triphons, Tryds, Electrons) do not need to be eliminated to advance, though capturing them awards points and can make the playfield safer.

When a wave is completed:
1. A brief transition period occurs.
2. Any remaining non-Nucleus particles are cleared from the playfield.
3. The next wave's parameters are loaded.
4. The new wave's particles spawn from the screen edges.

---

## Enemy Introduction Schedule

Quantum introduces new enemy types gradually across waves to teach the player mechanics before adding complexity. The following schedule is based on gameplay analysis, contemporary documentation, and MAME emulation observations.

### Wave-by-Wave Introduction

```
Wave  1: Nuclei + Electrons only
Wave  2: Nuclei + Electrons (increased count)
Wave  3: Nuclei + Electrons + Photons
Wave  4: Nuclei + Electrons + Photons + Splitters
Wave  5: Nuclei + Electrons + Photons + Splitters + Pulsars
Wave  6: Nuclei + Electrons + Photons + Splitters + Pulsars (bonds begin)
Wave  7: Nuclei + Electrons + Photons + Splitters + Pulsars + Triphons + bonds
Wave  8: All enemy types present (Triphons spawning Tryds)
Wave  9+: All enemy types, maximum variety, bonds between most Nuclei
```

### Detailed Entity Introduction

| Entity Type | Approximate First Appearance | Notes |
|---|---|---|
| **Nucleus** | Wave 1 | Present on every wave; primary capture target. 2-3 Nuclei on wave 1, increasing to 6+ on later waves. |
| **Electron** | Wave 1 | Always present when Nuclei are present, as they orbit Nuclei. Safe to touch. Convert to Positrons when their parent Nucleus is captured. |
| **Positron** | Wave 1 (emergent) | Not spawned directly; created dynamically when a Nucleus is captured. Electrons orbiting the destroyed Nucleus transform into Positrons that fly outward rapidly. |
| **Photon** | Wave 3 | Small spinning triangles that rapidly change color. Move in fixed paths that accelerate in later waves. Notable for being able to enter the safe zone. |
| **Splitter** | Wave 4 | Purple/magenta star-shaped particles. When a capture loop begins to close around them, they split into 3 smaller copies. Each sub-copy can split again if not captured quickly, leading to exponential multiplication. |
| **Pulsar** | Wave 5 | White box-shaped entities that periodically extend lethal "arms" outward. Arms pulsate in and out. Pulsars track toward the player's probe, making them actively threatening. |
| **Bond** | Wave 6 | Lines connecting pairs of Nuclei. Bonds cycle between inactive (yellow/white, safe to cross) and active (red, lethal to probe and trail). Bonds first appear connecting 2 Nuclei; later waves have more extensive bond networks. |
| **Triphon** | Wave 7 | Diamond-shaped entities that move slowly across the playfield. They periodically spawn Tryds as obstacles. Worth 100 points when captured. |
| **Tryd** | Wave 7-8 (emergent) | Small, fast particles spawned by Triphons. They act as short-lived blockers/hazards. Worth 300 points if captured, but they are difficult to encircle due to speed. |

### Introduction Design Rationale

The introduction schedule follows a deliberate pedagogical arc:

1. **Waves 1-2 (Tutorial):** Only Nuclei and harmless Electrons. The player learns the basic encirclement mechanic, trail management, and loop-closing in a low-pressure environment. The Electron-to-Positron conversion when capturing Nuclei teaches the bonus scoring mechanic naturally.

2. **Waves 3-4 (Movement Threats):** Photons and Splitters add particles that move through the playfield with their own patterns. The player must now track moving threats while drawing loops. Splitters teach the player that failed or slow captures have consequences (multiplication).

3. **Waves 5-6 (Active Pursuit + Area Denial):** Pulsars actively pursue the player, adding time pressure. Bonds create lethal barriers between Nuclei, forcing the player to time their movements and choose capture order carefully.

4. **Waves 7+ (Full Complexity):** Triphons and their spawned Tryds add continuous hazard generation. With all entity types active, the playfield becomes a dense, dynamic challenge requiring mastery of all mechanics simultaneously.

---

## Difficulty Scaling Parameters

Quantum escalates difficulty through several simultaneous mechanisms. Each wave adjusts multiple parameters relative to the previous wave.

### Trail Length Reduction

The probe's maximum trail length is the single most impactful difficulty variable. It decreases with each successive wave.

| Wave Range | Trail Length (Relative) | Practical Effect |
|---|---|---|
| Waves 1-2 | 100% (maximum) | Trail is long enough to draw sweeping loops around multiple distant targets. Very forgiving. |
| Waves 3-4 | ~85-90% | Slightly tighter loops needed. Multi-captures still practical. |
| Waves 5-6 | ~70-75% | Large loops become risky. Players must be more deliberate. |
| Waves 7-8 | ~55-65% | Medium-sized loops only. Multi-captures require precision. |
| Waves 9-10 | ~45-50% | Small loops. Single-target captures become the norm. |
| Waves 11-14 | ~35-40% | Very tight loops. The player must approach targets closely. |
| Waves 15-18 | ~25-30% (minimum) | Extremely short trail. Captures require precise, small circles directly around individual targets. |

The trail length reduction is the primary mechanism that forces players from an expansive, strategic play style (draw big loops, capture many particles) to a tense, precise play style (approach individual targets, draw tight circles, escape immediately).

**Implementation note:** Trail length is measured in distance (path length), not time. The trail stores a finite number of position samples or segments. As the probe moves, new segments are added to the front of the trail and old segments are removed from the back. The maximum number of segments (or total path length) decreases per wave.

### Enemy Speed Increase

All enemy particles move faster with each wave.

| Wave Range | Speed (Relative) | Notes |
|---|---|---|
| Waves 1-2 | 100% (base speed) | Slow, predictable movement. Easy to avoid. |
| Waves 3-4 | ~110-120% | Slightly faster. Photons and Splitters move at moderate speed. |
| Waves 5-6 | ~130-140% | Pulsars track at noticeable speed. Avoidance requires attention. |
| Waves 7-8 | ~150-170% | Photons cross the screen quickly. Tryds are fast. |
| Waves 9-12 | ~180-220% | Rapid enemy movement. Reaction time critical. |
| Waves 13-18 | ~230-280% (maximum) | Very fast particles. Split-second decisions needed. |

Different entity types may scale at different rates:
- **Photons:** Speed increases are very noticeable; they cross the screen rapidly in later waves.
- **Pulsars:** Tracking speed increases, making them harder to outrun.
- **Tryds:** Already fast on introduction; speed increase makes them nearly impossible to encircle.
- **Nuclei/Electrons:** Speed increase is moderate since they are semi-stationary (Nuclei drift slowly; Electrons orbit).

### Enemy Count Progression

The total number of particles on the playfield increases with each wave.

| Wave Range | Approximate Particle Count | Nuclei Count |
|---|---|---|
| Waves 1-2 | 5-10 total | 2-3 Nuclei |
| Waves 3-4 | 10-15 total | 3-4 Nuclei |
| Waves 5-6 | 15-22 total | 4-5 Nuclei |
| Waves 7-8 | 20-30 total | 5-6 Nuclei |
| Waves 9-12 | 25-40 total | 5-7 Nuclei |
| Waves 13-18 | 30-50+ total | 6-8 Nuclei |

Note that these counts can increase during gameplay due to:
- **Splitter multiplication:** One Splitter can become 3, then 9, then 27 if not captured promptly.
- **Tryd spawning:** Triphons periodically spawn Tryds, adding to the on-screen count.
- **Positron creation:** Capturing Nuclei converts Electrons to Positrons, briefly adding fast-moving particles.

### Pulsar AI Aggression

Pulsars use a tracking algorithm that becomes more aggressive in later waves:

| Wave Range | Pulsar Behavior |
|---|---|
| Wave 5 (introduction) | Slow drift toward player. Arms extend infrequently. Easy to avoid. |
| Waves 6-8 | Moderate tracking speed. Arms extend more frequently. Begins predicting player movement. |
| Waves 9-12 | Fast tracking. Arms extend rapidly. May cut off escape routes. |
| Waves 13-18 | Very aggressive tracking. Pulsars converge on the player's position and may anticipate direction changes. Multiple Pulsars can coordinate to trap the player. |

The Pulsar tracking AI likely uses a simple pursuit algorithm (move toward the player's current position) with parameters for speed and possibly prediction (move toward where the player will be based on current velocity). The aggression increase manifests as higher pursuit speed and possibly longer prediction windows.

### Bond Activation Timing

Bonds between Nuclei become more dangerous in later waves:

| Wave Range | Bond Behavior |
|---|---|
| Wave 6 (introduction) | Bonds are mostly yellow (inactive/safe). Red activation periods are short and infrequent. |
| Waves 7-8 | Red activation becomes more frequent. The player must time crossings. |
| Waves 9-12 | Red periods lengthen. Fewer safe windows to cross. |
| Waves 13-18 | Bonds are red most of the time. Very narrow windows for safe crossing. |

### Spawn Rate

The rate at which new particles enter the playfield during a wave increases:

- **Early waves:** Particles spawn at the beginning of the wave and few additional spawns occur mid-wave.
- **Mid waves:** Particles may spawn from screen edges during gameplay, replenishing destroyed non-Nucleus entities.
- **Late waves:** Continuous spawning keeps the playfield crowded even as the player captures particles.

New particles enter from screen edges, giving the player brief warning before they become active threats.

---

## Difficulty Scaling Summary Diagram

```mermaid
graph LR
    subgraph "Wave 1-2"
        A1[Long Trail]
        A2[Slow Enemies]
        A3[Few Particles]
        A4[Nuclei + Electrons Only]
    end

    subgraph "Wave 3-4"
        B1[Moderate Trail]
        B2[Medium Speed]
        B3[More Particles]
        B4[+ Photons, Splitters]
    end

    subgraph "Wave 5-6"
        C1[Shorter Trail]
        C2[Faster Enemies]
        C3[Many Particles]
        C4[+ Pulsars, Bonds]
    end

    subgraph "Wave 7-8"
        D1[Short Trail]
        D2[Fast Enemies]
        D3[Dense Playfield]
        D4[+ Triphons, Tryds]
    end

    subgraph "Wave 9-18"
        E1[Very Short Trail]
        E2[Very Fast Enemies]
        E3[Maximum Density]
        E4[All Types, Max Aggression]
    end

    A1 --> B1 --> C1 --> D1 --> E1
```

---

## Level Select System

### How Level Select Works

At the start of each game, after inserting a credit and pressing Start, the player is presented with a level select screen. Numbers are displayed on the playfield, and the player uses the trackball to encircle the desired starting wave number -- using the same loop-closing mechanic as gameplay.

### Available Starting Waves

The player can select any **odd-numbered level between 1 and 9**:

| Selection | Starting Wave | Difficulty |
|---|---|---|
| 1 | Wave 1 | Easiest -- tutorial difficulty |
| 3 | Wave 3 | Photons present from the start |
| 5 | Wave 5 | Pulsars present, moderate trail length |
| 7 | Wave 7 | Full enemy roster, bonds, short trail |
| 9 | Wave 9 | Near-maximum difficulty |

### Level Select Mechanics

- The numbers (1, 3, 5, 7, 9) are displayed on-screen as vector-drawn digits.
- The player draws a loop around the desired number to select it, just as they would encircle a particle during gameplay.
- If the player does not make a selection within a timeout period, the game auto-selects the lowest available starting level (wave 1).
- The available starting levels may be influenced by the highest level previously reached during the session. Contemporary sources indicate that the starting level options are based on "the previous level attained."

### Strategic Implications

Choosing a higher starting wave is a risk-reward tradeoff:
- **Higher starting wave:** More points available from higher-value particles present from the start, but the player faces harder enemies immediately with a shorter trail and faster particles.
- **Lower starting wave:** Safer, easier start with longer trail and fewer threats, but lower initial scoring potential. The player builds up to harder waves gradually.

Experienced players who are confident in their skills may start at wave 7 or 9 to maximize scoring potential. Tournament play or competitive settings may standardize the starting level.

---

## Wave Composition Tables

The following tables provide the best-available reconstruction of each wave's composition. Exact values are estimated from gameplay observation and cross-referenced with the 18-wave structure documented in contemporary references.

### Early Waves (1-4): Learning Phase

| Wave | Nuclei | Electrons | Photons | Splitters | Pulsars | Triphons | Bonds | Trail Length |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 4-6 | 0 | 0 | 0 | 0 | 0 | Maximum |
| 2 | 3 | 6-8 | 0 | 0 | 0 | 0 | 0 | ~95% |
| 3 | 3 | 6-8 | 2 | 0 | 0 | 0 | 0 | ~88% |
| 4 | 4 | 8-10 | 2-3 | 1-2 | 0 | 0 | 0 | ~82% |

**Waves 1-2** serve as a tutorial phase. The playfield is sparse, and only Nuclei and their orbiting Electrons are present. The player can freely practice the encirclement mechanic. The Electron-to-Positron conversion provides a natural introduction to the scoring bonus system.

**Wave 3** introduces Photons -- small spinning triangles that traverse the screen in fixed paths. This is the player's first encounter with a moving lethal obstacle. Photons teach the player to monitor the playfield while drawing loops.

**Wave 4** introduces Splitters, teaching the player that hesitation has consequences. If a Splitter is not captured quickly, it divides into 3 sub-particles, each of which can divide again.

### Mid Waves (5-8): Escalation Phase

| Wave | Nuclei | Electrons | Photons | Splitters | Pulsars | Triphons | Bonds | Trail Length |
|---|---|---|---|---|---|---|---|---|
| 5 | 4-5 | 10-12 | 3 | 2 | 1 | 0 | 0 | ~72% |
| 6 | 5 | 12-14 | 3-4 | 2-3 | 1-2 | 0 | 1-2 pairs | ~65% |
| 7 | 5-6 | 12-16 | 4 | 2-3 | 2 | 1 | 2-3 pairs | ~58% |
| 8 | 6 | 14-18 | 4-5 | 3 | 2-3 | 1-2 | 3-4 pairs | ~52% |

**Wave 5** introduces the Pulsar, the most actively threatening enemy. Pulsars track toward the player's probe, making them the first entity that pursues the player. Their extending arms create a variable-size hazard zone.

**Wave 6** introduces Bonds between Nuclei. This fundamentally changes the capture strategy: the player must now consider bond states (red = lethal, yellow = safe) when planning routes to Nuclei. Bonds create corridors and barriers on the playfield.

**Wave 7** introduces Triphons, which periodically spawn Tryds. This adds a continuous hazard generation mechanic -- the playfield becomes more dangerous the longer the player takes.

**Wave 8** is the first wave where all enemy types may be present simultaneously. The full complexity of the game is now apparent.

### Late Waves (9-18): Endurance Phase

| Wave | Nuclei | Enemy Density | Bonds | Trail Length | Speed Multiplier |
|---|---|---|---|---|---|
| 9 | 5-7 | High | 3-4 pairs | ~48% | ~180% |
| 10 | 6-7 | High | 4-5 pairs | ~44% | ~195% |
| 11 | 6-8 | Very High | 4-5 pairs | ~40% | ~210% |
| 12 | 7-8 | Very High | 5-6 pairs | ~37% | ~225% |
| 13 | 7-8 | Extreme | 5-6 pairs | ~34% | ~240% |
| 14 | 7-8 | Extreme | 6-7 pairs | ~32% | ~250% |
| 15 | 8 | Extreme | 6-7 pairs | ~30% | ~260% |
| 16 | 8 | Maximum | 7+ pairs | ~28% | ~270% |
| 17 | 8 | Maximum | 7+ pairs | ~26% | ~275% |
| 18 | 8 | Maximum | 7+ pairs | ~25% | ~280% |

In the late waves, the difficulty plateaus at or near maximum values. All enemy types are present in high numbers. The trail is extremely short, requiring precise small-circle captures. Enemy speeds make avoidance challenging. Bonds create dense networks between Nuclei, and Pulsars aggressively pursue the player.

### Post-Wave 18 Behavior

After wave 18, the game continues using the wave 18 parameters (or loops back through wave definitions with maximum difficulty parameters locked). The game plays indefinitely -- there is no final wave or ending screen. Play continues until the player runs out of lives.

---

## Design Philosophy

### Quarter-Eating Curve

Quantum's difficulty curve follows the classic early-1980s arcade philosophy: teach quickly, escalate steadily, overwhelm eventually. The game must be accessible enough for a new player to understand the mechanic within their first quarter, but difficult enough that even skilled players are challenged into repeated play.

The critical design elements that drive this:

1. **Immediate comprehensibility:** The attract mode's interactive demo ("TRY CAPTURING THIS ATOM") ensures players understand the encirclement mechanic before spending a quarter.

2. **Gentle opening:** Waves 1-2 are nearly impossible to lose on. They exist to let the player develop comfort with the trackball control and loop-closing timing.

3. **Steady escalation:** Each new enemy type is introduced one at a time, giving the player one wave to learn its behavior before the next threat appears.

4. **Compound difficulty:** The genius of Quantum's difficulty design is that multiple parameters increase simultaneously. Trail shortening alone would increase difficulty. Enemy speed increase alone would increase difficulty. Together, they create a compound difficulty curve that escalates much faster than either parameter alone.

5. **No ceiling:** The infinite wave structure ensures that no player can "beat" the game. There is always a harder wave ahead. This is essential for the coin-operated business model.

### Risk-Reward at Every Level

The doubling bonus for multi-capture creates a persistent risk-reward decision at every skill level:

- **Beginners:** Capture one Nucleus at a time. Safe but slow scoring.
- **Intermediate:** Attempt to capture 2 Nuclei per loop. Higher scoring but riskier.
- **Experts:** Draw sweeping loops to capture multiple particles of different types in a single pass. Maximum scoring but extremely dangerous in later waves.

As the trail shortens in later waves, multi-capture becomes increasingly impractical, forcing even expert players toward single-target captures and eliminating the high-scoring strategies that served them in early waves.

### The Splitter Punishment Mechanic

Splitters serve a specific design function: they punish passivity. If the player avoids engaging Splitters, they multiply, eventually crowding the playfield with small, fast lethal particles. This forces the player to actively manage the Splitter population rather than ignoring non-Nucleus particles.

### Pulsar as the Active Threat

Pulsars fill the role of "aggressive enemy" that pursues the player. In a game where most particles move in fixed or semi-random patterns, the Pulsar's tracking AI creates urgency and prevents the player from taking unlimited time to plan captures.

### Bond Networks as Spatial Puzzles

Bonds transform the playfield from an open arena into a constrained maze. The player must plan routes that avoid red bonds while reaching Nuclei. The cycling between red (lethal) and yellow (safe) states adds a timing component, requiring the player to wait for safe windows before crossing bond lines.

---

## Infinite Play and Score Capping

Quantum does not have a kill screen, score rollover limit (within normal play), or definitive ending. The game is designed for infinite play that terminates only through player death. In practice, the difficulty at wave 13+ is severe enough that most players will lose all lives within a few waves of reaching this point.

The theoretical maximum score is bounded only by the player's endurance and skill. High-score competition involves reaching the highest possible wave while maximizing multi-capture bonuses and Positron capture opportunities.

---

## Implementation Notes for Recreation

### Wave Definition Data Structure

Each wave should be defined as a data structure containing:

```
WaveDefinition:
    wave_number: int
    nucleus_count: int
    electron_per_nucleus: int (2-3)
    photon_count: int
    splitter_count: int
    pulsar_count: int
    triphon_count: int
    bond_pairs: int (number of Nucleus pairs connected by bonds)
    trail_length_multiplier: float (1.0 = maximum, decreasing per wave)
    enemy_speed_multiplier: float (1.0 = base, increasing per wave)
    pulsar_aggression: float (0.0-1.0, how aggressively Pulsars track)
    bond_red_duration: float (seconds bond stays red)
    bond_yellow_duration: float (seconds bond stays yellow/safe)
    spawn_rate: float (particles per second entering from edges)
    triphon_spawn_interval: float (seconds between Tryd spawns)
```

### Difficulty Curve Implementation

Rather than hard-coding 18 separate wave definitions, consider a parametric approach:

```
trail_length(wave) = max(MIN_TRAIL, BASE_TRAIL * (DECAY_FACTOR ^ (wave - 1)))
enemy_speed(wave) = min(MAX_SPEED, BASE_SPEED * (SPEED_FACTOR ^ (wave - 1)))
nucleus_count(wave) = min(MAX_NUCLEI, BASE_NUCLEI + floor(wave * NUCLEUS_GROWTH))
```

This allows smooth interpolation and makes it easy to tune the difficulty curve by adjusting a few constants rather than editing 18 tables.

For waves beyond 18, clamp all parameters at their wave-18 values.

### Entity Color and Movement Patterns

As noted in multiple sources, entity behavior correlates with color:
- **White particles** move vertically (up and down).
- **Colored particles** (non-white) move diagonally.

This color-movement correlation should be implemented consistently for accurate recreation. See [Entities and Behaviors](03-entities-and-behaviors.md) for per-entity color and movement details.

### Testing the Difficulty Curve

When tuning the recreation's difficulty:
1. Play-test waves 1-3 to ensure the tutorial feel is correct -- easy, relaxed, instructive.
2. Play-test wave 5-6 to ensure the mid-game challenge feels fair but demanding.
3. Play-test wave 9+ to ensure the late game feels nearly impossible but not unfair.
4. Verify that a skilled player survives approximately 10-20 minutes on a single credit (matching the original's quarter-eating design).
5. Compare multi-capture scoring opportunities across wave ranges to ensure the risk-reward curve matches.

---

## Cross-References

- [Game Overview](01-game-overview.md) -- General game information and hardware specifications
- [Gameplay Mechanics](02-gameplay-mechanics.md) -- Core mechanics including trail, loop-closing, and capture logic
- [Entities and Behaviors](03-entities-and-behaviors.md) -- Per-entity type behaviors, AI patterns, and lethality
- [Scoring and Progression](04-scoring-and-progression.md) -- Point values, multipliers, and bonus life thresholds
- [Game State Machine](14-game-state-machine.md) -- Complete game state diagram including wave transitions
- [Recreation Guide](15-recreation-guide.md) -- Practical implementation guidance for modern engines
