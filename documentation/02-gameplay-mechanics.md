# Quantum - Gameplay Mechanics

This document describes every gameplay mechanic in Atari's Quantum (1982) in sufficient detail to recreate the game identically in a modern engine. For entity-specific behaviors, see [Entities and Behaviors](03-entities-and-behaviors.md). For scoring and progression details, see [Scoring and Progression](04-scoring-and-progression.md).

## Core Gameplay Loop

Quantum's gameplay is built around a single core mechanic: **encirclement**. The player controls a probe that leaves a visible trail on the screen. By moving the probe so that its current position crosses its own trail, the player creates a closed loop. Any capturable particles fully enclosed within that loop are destroyed and scored.

The high-level loop for each wave is:

1. A new wave begins with a playfield populated by Nuclei and various other particles.
2. The player moves the probe using the trackball, leaving a trail.
3. The player draws closed loops around particles to capture them.
4. The wave is complete when **all Nuclei** on the playfield have been destroyed.
5. The next wave begins with increased difficulty.

```mermaid
flowchart TD
    A[Wave Starts] --> B[Particles populate playfield]
    B --> C[Player moves probe with trackball]
    C --> D{Trail crosses itself?}
    D -- No --> C
    D -- Yes --> E[Loop formed - evaluate enclosed area]
    E --> F{Particles inside loop?}
    F -- Yes --> G[Capture and destroy particles]
    F -- No --> H[Loop dissolves - no effect]
    G --> I{All Nuclei destroyed?}
    H --> C
    I -- No --> C
    I -- Yes --> J[Wave Complete]
    J --> K[Next wave begins with increased difficulty]
    K --> B
```

## The Probe

The probe is the player's avatar. It appears as a small, bright point of light (described as a "sizzling spark") that draws a yellow trail behind it as it moves. The probe is controlled exclusively through the trackball -- there are no buttons used during gameplay.

### Probe Movement

- The probe moves in direct correspondence with trackball input. Moving the trackball left moves the probe left, and so on.
- Movement is analog and continuous -- the probe's speed is proportional to the speed of trackball rotation.
- The probe can move in any direction on the 2D playfield.
- There is no momentum or inertia -- the probe stops immediately when the trackball stops.
- The probe can move freely across the entire playfield area, including the border/safe zone region.

### Probe Death

The probe is destroyed upon direct contact with any lethal entity. Most particles are lethal to touch, with Electrons being the notable exception (Electrons are safe to touch). See [Entities and Behaviors](03-entities-and-behaviors.md) for the lethality of each entity type.

When the probe is destroyed:
1. A death animation plays.
2. One life is deducted.
3. The probe respawns in the safe zone area at the bottom of the screen.
4. The current wave state is preserved -- any Nuclei already captured remain destroyed, but other particles remain on the playfield.
5. If no lives remain, the game ends (unless the player inserts another credit to continue).

## The Trail

### Trail Generation

As the probe moves, it leaves a visible trail behind it. The trail is rendered as a continuous yellow line connecting the probe's path. This trail is the fundamental tool for encirclement.

### Trail Length and Decay

The trail has a **maximum length**. This maximum is not measured in time but in distance (path length). As the probe continues to move and the trail reaches its maximum length, the oldest portion of the trail decays and disappears from the tail end. The trail acts as a sliding window of the probe's recent movement path.

This creates a core tension in the gameplay: the player must close a loop before the trail decays past the point where closure is possible. Drawing too large a loop risks the tail end decaying before the player can bring the probe back to intersect the trail.

### Trail Length Reduction

The maximum trail length **decreases with each successive wave**. In early waves, the trail is long enough to draw generous loops around multiple targets. In later waves, the trail becomes very short, requiring the player to draw tight, precise loops and capture targets one at a time or in small clusters.

This is one of the primary difficulty escalation mechanisms. The shorter trail forces:
- Smaller loops (fewer multi-captures)
- Greater precision in trackball control
- Faster loop completion
- More exposure time near lethal particles

### Trail Interaction with Entities

- Certain lethal entities can destroy the probe if they contact the trail. The trail is not merely visual -- it has collision properties.
- [Bonds](03-entities-and-behaviors.md#bond) (when red/active) are lethal to the trail as well as the probe.
- The trail does not damage or affect particles on its own -- only a completed closed loop captures particles.

## Loop-Closing Logic

### How a Loop Forms

A loop is formed when the probe's current position **intersects (crosses) its own trail**. Specifically:

1. The probe is moving and has an active trail behind it.
2. The probe's path crosses over a segment of its own trail.
3. At the moment of intersection, the region between the intersection point and the probe's current position forms a closed polygon.
4. This closed polygon defines the "loop."

The loop closes instantaneously at the moment of crossing. The player does not need to retrace the exact path -- any intersection of the probe with any part of the existing trail creates a valid loop.

### Loop Evaluation

Once a loop is closed:

1. The game evaluates which particles are geometrically enclosed within the loop polygon.
2. All capturable particles fully inside the loop are marked for destruction.
3. Captured particles play destruction animations and award points.
4. The trail used to form the loop dissipates.
5. The probe continues with a fresh trail.

### Encirclement Direction

Research across multiple sources does not indicate that the direction of encirclement (clockwise vs. counterclockwise) has any gameplay effect. The capture mechanic appears to be direction-agnostic -- any closed loop captures enclosed particles regardless of the direction in which it was drawn.

### Minimum Loop Size

A loop must enclose a particle for that particle to be captured. The loop does not need to be any particular minimum size as long as it geometrically contains the target. However, extremely small loops are impractical because they are unlikely to enclose any particle.

### Failed Loops

If the player closes a loop that contains no capturable particles, nothing happens -- no points are awarded, and the trail simply dissipates. This is not penalized but wastes time and trail length.

## Multi-Capture and Scoring Multiplier

### Multi-Capture Mechanic

Multiple particles can be captured in a single loop. If the player draws a loop large enough to enclose two or more particles, all enclosed particles are captured simultaneously.

### Doubling Mechanism

When multiple particles are captured in a single loop, their point values are **doubled**. This is the core risk-reward mechanic: drawing larger loops to capture multiple particles is more rewarding but also more dangerous (larger loops take longer to close, expose the probe to more hazards, and risk trail decay).

The doubling applies to ALL particles in a multi-capture. For example:
- Capturing a single Nucleus: 300 points
- Capturing two Nuclei in one loop: (300 + 300) x 2 = 1,200 points
- Capturing a Nucleus and an Electron in one loop: (300 + 20) x 2 = 640 points

See [Scoring and Progression](04-scoring-and-progression.md) for the complete point value table.

### Electron-to-Positron Conversion

When a Nucleus is captured (snared) and destroyed, nearby Electrons are converted into [Positrons](03-entities-and-behaviors.md#positron). Positrons are worth significantly more points (200 vs. 20) but are temporary -- they fly off the screen quickly after conversion. This creates an opportunity for skilled players: capture a Nucleus, then quickly encircle the resulting Positrons before they escape for bonus scoring.

## Death Conditions

### Contact Death

The probe is destroyed upon direct collision with any lethal entity. The following cause death on contact:

| Entity | Lethal on Contact? |
|---|---|
| Electron | **No** (safe to touch) |
| Positron | Yes |
| Photon | Yes |
| Nucleus | Yes |
| Pulsar | Yes (including extended arms) |
| Splitter | Yes |
| Triphon | Yes |
| Tryd | Yes |
| Bond (Red/Active) | Yes |
| Bond (Yellow/Inactive) | **No** (safe to cross) |

### Trail Collision Death

When the probe's trail contacts a red (active) Bond, the probe is also destroyed. This means that Bonds are doubly dangerous -- they kill on contact with both the probe itself and the probe's trail.

### No Timer Deaths

There is no countdown timer or time limit per wave. The player can take as long as needed, though the continuously moving particles make prolonged play increasingly dangerous.

## Safe Zone

There is a safe zone region at the bottom/edge of the playfield, near the lives counter and level display. This zone provides temporary refuge from most hazards. However, Photons can penetrate this area, so it is not completely safe.

When the probe respawns after a death, it appears in this safe zone, giving the player a moment to assess the playfield before re-engaging.

The exact boundaries of the safe zone correspond to the UI/HUD area of the screen where the score, lives, and level information are displayed.

## Level Selection

At the start of each game (after inserting a credit), the player can select a starting wave. The selection screen presents numbers on the playfield, and the player **encircles the desired number using the trackball** -- the same mechanic used during gameplay.

### Available Starting Levels

The player can choose from odd-numbered levels between 1 and 9:
- **Wave 1** (easiest)
- **Wave 3**
- **Wave 5**
- **Wave 7**
- **Wave 9** (hardest starting option)

The available starting levels may be influenced by the highest level the player previously reached during their session. A new player typically starts with access to all five starting options.

Selecting a higher starting wave means the game begins with the difficulty parameters (enemy count, speed, trail length) corresponding to that wave, but also provides access to higher-scoring particles and configurations from the start.

## Continue System

Quantum supports a credit-based continue system. When the player loses all lives:

1. A "Game Over" state is entered.
2. If the player inserts another credit, they can continue from their current wave.
3. The score may or may not reset upon continuing (this follows standard early-1980s Atari arcade conventions).

The game supports 1-2 players in alternating turn mode. In two-player mode, Player 1 and Player 2 take turns on the same machine, each with their own score and life count.

## Attract Mode

Quantum features an innovative interactive attract mode -- the first in an Atari arcade game. During attract mode:

1. The game displays "TRY CAPTURING THIS ATOM" and "MOVE THE TRACKBALL."
2. The player can move the probe using the trackball without inserting a coin.
3. The player can attempt to encircle a displayed particle, experiencing the core mechanic for free.
4. After the demo interaction, the standard attract-mode demo plays, showing automated gameplay.
5. Inserting a coin transitions to the level selection screen.

## High Score Entry

Quantum uses a unique high score entry system:

### Initial Entry (Standard)
For players who achieve a position on the high score table, the game presents a screen where the player **encircles letters** using the trackball to spell out their initials. This uses the same encirclement mechanic as gameplay -- the player draws a loop around the desired letter.

### Freehand Signature (Top Score)
For the player who achieves the **highest score** on the table, an additional screen appears before the initial entry screen. On this screen, the player can **draw their name freehand using the trackball**, creating a signature or illustration that is displayed alongside their score. This was the first arcade game to offer freehand drawing for high score entry, and it takes advantage of the vector display's ability to render arbitrary line art.

## Game Timing

| Parameter | Value |
|---|---|
| **Frame Rate** | 60 Hz (derived from master clock) |
| **CPU Interrupt Rate** | ~250 Hz (12.096 MHz / 4096 / 12) |
| **Master Clock** | 12.096 MHz |

The game logic runs at 60 frames per second, synchronized with the vector display's refresh rate. The CPU receives periodic interrupts at approximately 250 Hz for input polling and game state updates.

## Controls Summary

| Control | Function |
|---|---|
| **Trackball (in-game)** | Move probe in any direction |
| **Trackball (level select)** | Move probe to encircle level number |
| **Trackball (high score)** | Encircle letters for initials; draw freehand signature |
| **Start 1 Button** | Start 1-player game |
| **Start 2 Button** | Start 2-player game (alternating) |
| **Coin 1/2/3** | Insert credit |

There are no fire buttons, action buttons, or any other inputs used during gameplay. The trackball is the sole gameplay control, which is central to the game's identity.
