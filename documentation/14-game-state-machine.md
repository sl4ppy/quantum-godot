# Quantum - Game State Machine

This document defines the complete state machine for Atari's Quantum (1982), covering every operational state from power-on through gameplay and back to attract mode. It is intended for use in recreating the game's full operational flow in a modern engine. For gameplay mechanics within the Active Play state, see [Gameplay Mechanics](02-gameplay-mechanics.md). For level progression, see [Level Design](13-level-design.md).

---

## State Machine Overview

Quantum's operational flow can be modeled as a finite state machine with 11 primary states and well-defined transitions between them. The machine is driven by hardware events (coin insertion, button presses, timers), game logic events (wave completion, death, score thresholds), and player input (trackball movement, loop closure).

```mermaid
stateDiagram-v2
    [*] --> PowerOn

    PowerOn --> SelfTest: Always on boot
    SelfTest --> AttractMode: All tests pass
    SelfTest --> ErrorDisplay: Test failure detected

    ErrorDisplay --> SelfTest: Operator resets

    AttractMode --> CoinCredit: Coin inserted
    AttractMode --> SelfTest: Test switch activated

    CoinCredit --> LevelSelect: Start button pressed
    CoinCredit --> AttractMode: Timeout (no start pressed)

    LevelSelect --> ActivePlay: Level selected (loop closed around number)
    LevelSelect --> ActivePlay: Selection timeout (auto-select)

    ActivePlay --> WaveComplete: All Nuclei captured
    ActivePlay --> Death: Probe destroyed

    WaveComplete --> ActivePlay: Next wave loaded

    Death --> ActivePlay: Lives remain (respawn)
    Death --> GameOver: No lives, no credits
    Death --> ContinuePrompt: No lives, credits available

    ContinuePrompt --> ActivePlay: Credit used + Start pressed
    ContinuePrompt --> GameOver: Countdown expires

    GameOver --> HighScoreEntry: Score qualifies for table
    GameOver --> AttractMode: Score does not qualify

    HighScoreEntry --> AttractMode: Entry complete or timeout
```

---

## State Definitions

### 1. Power-On

**Description:** The initial state when the machine receives power. The CPU begins executing from the reset vector in ROM.

**Behavior:**
- The Motorola 68000 CPU begins execution at the address stored in the reset vector (address `$000000` contains the initial stack pointer, `$000004` contains the initial program counter).
- Basic hardware registers are initialized.
- The watchdog timer (`$978000`) begins running and must be periodically serviced.
- This state is transient -- it immediately transitions to Self-Test.

**Transitions:**
| Trigger | Target State |
|---|---|
| CPU begins execution | Self-Test |

**Duration:** Milliseconds (hardware initialization only).

---

### 2. Self-Test / Diagnostics

**Description:** The system performs a comprehensive diagnostic sequence to verify hardware integrity. This runs automatically at power-on and can also be triggered manually by the operator via the test switch.

**Behavior:**

The diagnostic sequence includes the following checks in order:

1. **RAM Test:** The 20 KB of system RAM (`$018000-$01CFFF`) is tested by writing and reading back known patterns. Each byte is verified for all bit combinations.

2. **ROM Checksum Verification:** Each of the 5 program ROM banks (`$000000-$013FFF`) is checksummed and compared against expected values. The checksums from the ROM manifests (documented in [Game Overview](01-game-overview.md)) are used for verification. A mismatched checksum indicates a corrupted or incorrect ROM.

3. **Vector Generator Test:** The AVG (Atari Vector Generator) at `$800000-$801FFF` is tested by writing a simple display list to vector RAM and verifying the vector generator responds correctly. The VGRST (vector reset, `$968000`) and VGGO (vector go, `$970000`) signals are exercised.

4. **POKEY Sound Chip Test:** Both POKEY chips (`$840000-$84003F`) are initialized and tested. A brief audio test tone may be generated to verify the audio path.

5. **NVRAM Test:** The X2212 NVRAM (`$900000-$9001FF`) is tested for read/write capability. The recall signal (`$960000`) is used to load stored data.

6. **Input Test:** The trackball input (`$940000`) and system switches (`$948000`) are polled to verify they are responding.

**Visual Display:**
- During self-test, the vector display shows diagnostic information: test names, pass/fail status, and any error codes.
- If accessed through the operator test switch, a service menu may be displayed allowing DIP switch review and input testing.

**Transitions:**
| Trigger | Target State |
|---|---|
| All tests pass | Attract Mode |
| Any test fails | Error Display |

**Duration:** 2-5 seconds under normal operation.

---

### 3. Error Display

**Description:** If any diagnostic test fails, the system halts on an error screen displaying the failure details.

**Behavior:**
- The vector display shows the name of the failed test and relevant error details (e.g., the ROM position and expected vs. actual checksum, or the RAM address that failed).
- The system does not proceed to normal operation.
- The watchdog timer continues to be serviced to prevent automatic reset (or the system may deliberately allow a watchdog timeout to trigger repeated retry).
- The operator must diagnose and repair the hardware failure.

**Transitions:**
| Trigger | Target State |
|---|---|
| Operator resets system | Self-Test (full re-test) |

**Duration:** Indefinite (until operator intervention).

---

### 4. Attract Mode

**Description:** The idle state when no game is in progress and no credits are available. The machine cycles through a demonstration sequence designed to attract players.

**Behavior:**

The attract mode cycles through multiple sub-phases in sequence:

#### Sub-Phase A: Title Screen
- The Quantum title and game logo are displayed.
- "INSERT COIN" text is shown.
- Brief display of the game's theme and visual identity.

#### Sub-Phase B: Interactive Demo
- The messages "TRY CAPTURING THIS ATOM" and "MOVE THE TRACKBALL" are displayed.
- A single Nucleus with orbiting Electrons is placed on the playfield.
- The player can move the probe using the trackball without inserting a coin.
- The player can attempt to encircle the Nucleus, experiencing the core mechanic for free.
- This was a landmark feature -- the first Atari arcade game to allow interaction during attract mode.
- If the player successfully captures the atom, a congratulatory display occurs.

#### Sub-Phase C: Automated Demo
- The game plays a pre-recorded or AI-controlled demonstration of gameplay.
- The demo shows the probe moving, drawing loops, and capturing particles.
- This demonstrates the game's visual appeal and gameplay to passersby.

#### Sub-Phase D: High Score Table
- The current high score table is displayed, showing scores and player signatures/initials.
- Freehand signatures from top scorers are rendered using the vector display.

These sub-phases cycle continuously: Title -> Interactive Demo -> Automated Demo -> High Scores -> Title -> ...

**Audio:**
- Attract mode audio may be enabled or disabled via DIP switch configuration. In many arcade locations, operators disabled attract mode sounds to reduce noise.

**Transitions:**
| Trigger | Target State |
|---|---|
| Coin inserted | Coin/Credit |
| Test switch activated | Self-Test |

**Duration:** Each sub-phase displays for several seconds. The full cycle takes approximately 30-60 seconds and repeats indefinitely.

---

### 5. Coin/Credit

**Description:** A credit has been added to the machine. The game is ready for a player to start.

**Behavior:**
- The credit counter is incremented based on the coinage DIP switch settings.
- "PRESS START" or "PRESS 1 OR 2 PLAYER START" is displayed.
- Coin counter hardware (`$958000`, bits 0-1) increments the mechanical coin counter for revenue tracking.
- The credit total is displayed on screen.
- If the player does not press Start within a timeout period, the machine returns to attract mode (credits remain stored).

**DIP Switch Coinage Configuration:**
The coinage is configurable via DIP switches (as defined in the MAME driver):

| Setting | Value |
|---|---|
| 2 Coins / 1 Credit | Standard arcade pricing |
| 1 Coin / 1 Credit | Default setting |
| 1 Coin / 2 Credits | Discount pricing |
| Free Play | No coins required |

Additional coinage modifiers:
- **Right coin multiplier:** x1, x4, x5, or x6
- **Left coin multiplier:** x1 or x2
- **Bonus coins:** None, or 1 bonus credit per 3/4/5 paid credits, or 2 bonus credits per 4 paid credits

**Transitions:**
| Trigger | Target State |
|---|---|
| Start 1 button pressed (1 credit available) | Level Select |
| Start 2 button pressed (2 credits available) | Level Select (2-player mode) |
| Timeout with no start pressed | Attract Mode |
| Additional coin inserted | Coin/Credit (credit count increases) |

**Duration:** Indefinite, awaiting player input. May timeout after ~60 seconds.

---

### 6. Level Select

**Description:** The player chooses their starting wave. This uses the game's core encirclement mechanic as a selection method.

**Behavior:**
- The playfield displays the numbers 1, 3, 5, 7, and 9 as vector-drawn digits.
- The probe is active and controllable via the trackball.
- The probe leaves a trail, just as in gameplay.
- The player encircles the desired starting level number to select it.
- When a loop is closed around a number, that wave is selected and gameplay begins.

**Available Options:**
- Levels 1, 3, 5, 7, 9 (odd numbers)
- The available range may be restricted based on the highest wave previously reached.

**Timeout Behavior:**
- If the player does not make a selection within a timeout period (approximately 10-15 seconds), the game automatically selects wave 1 (or the lowest available level) and transitions to Active Play.

**Transitions:**
| Trigger | Target State |
|---|---|
| Player encircles a number | Active Play (at selected wave) |
| Selection timeout | Active Play (at default wave) |

**Duration:** Up to ~15 seconds maximum.

---

### 7. Active Play (Gameplay)

**Description:** The main game loop. This is the primary interactive state where all gameplay occurs.

**Behavior:**
- The playfield is populated with particles according to the current wave's definition (see [Level Design](13-level-design.md)).
- The player controls the probe via the trackball.
- The probe leaves a trail as it moves.
- Enemy AI is active -- particles move, Pulsars track, Triphons spawn Tryds, Bonds cycle between states.
- Collision detection is running continuously.
- Score is updated in real-time as particles are captured.
- The display shows current score, lives remaining, and wave number.

**Sub-Systems Active:**
1. Input processing (trackball polling)
2. Probe position update
3. Trail management (add new segments, decay old segments)
4. Loop detection (probe-trail intersection test)
5. Loop evaluation (point-in-polygon for captured entities)
6. Entity AI update (movement, tracking, spawning)
7. Collision detection (probe vs. entities, trail vs. bonds)
8. Score update and display
9. Vector display list generation
10. Audio processing (sound effects for captures, explosions, ambient)

**Transitions:**
| Trigger | Target State |
|---|---|
| All Nuclei on playfield captured | Wave Complete |
| Probe contacts lethal entity | Death |
| Probe trail contacts active (red) bond | Death |

**Duration:** Variable -- depends on player skill and wave difficulty. Individual waves may last from 15 seconds to several minutes.

---

### 8. Wave Complete

**Description:** Brief transition state between waves. All Nuclei have been captured, and the game prepares the next wave.

**Behavior:**
1. Any remaining non-Nucleus particles may play exit animations or simply be cleared.
2. A brief celebration/transition effect may play.
3. A wave completion bonus may be awarded (bonus points for completing the wave quickly or with remaining trail length).
4. The wave counter increments.
5. The next wave's parameters are loaded from the wave definition table.
6. New particles spawn from screen edges to populate the new wave.

**Transitions:**
| Trigger | Target State |
|---|---|
| Transition animation complete | Active Play (next wave) |

**Duration:** 1-3 seconds.

---

### 9. Death

**Description:** The probe has been destroyed. The game pauses briefly for the death animation and then determines whether play can continue.

**Behavior:**
1. The probe destruction animation plays -- a visual explosion/disintegration effect centered on the probe's last position.
2. The trail dissipates.
3. A death sound effect plays.
4. The lives counter decrements by one.
5. A brief pause occurs (approximately 1-2 seconds) to let the player register what happened.
6. The game evaluates whether play can continue.

**Decision Logic:**
```
if lives_remaining > 0:
    transition to Active Play (respawn in safe zone)
elif credits_available > 0:
    transition to Continue Prompt
else:
    transition to Game Over
```

**On Respawn (lives remain):**
- The probe reappears in the safe zone at the bottom of the screen.
- The current wave state is preserved -- any Nuclei already captured remain destroyed. Non-Nucleus particles remain on the playfield in their current positions and states.
- The player has a brief moment of invulnerability or safe positioning before re-engaging with the playfield.

**Transitions:**
| Trigger | Target State |
|---|---|
| Lives remain | Active Play (probe respawns in safe zone, same wave) |
| No lives, credits available | Continue Prompt |
| No lives, no credits | Game Over |

**Duration:** 2-3 seconds (death animation + pause).

---

### 10. Continue Prompt

**Description:** The player has lost all lives, but the machine has credits available (or the player can insert another coin). A countdown timer gives the player a limited window to continue.

**Behavior:**
- "CONTINUE?" (or similar prompt) is displayed.
- A countdown timer is shown (typically 10-15 seconds).
- The current score and wave number are displayed.
- If the player inserts a coin (if needed) and presses Start before the timer expires, play resumes.
- If the timer expires without action, the game transitions to Game Over.

**On Continue:**
- A life is restored (or the default number of lives is restored).
- Gameplay resumes at the current wave.
- The score may or may not be preserved (following standard early-1980s Atari conventions, the score likely resets or continues depending on operator configuration).

**Transitions:**
| Trigger | Target State |
|---|---|
| Credit inserted + Start pressed | Active Play (current wave, lives restored) |
| Countdown expires | Game Over |

**Duration:** 10-15 seconds maximum.

---

### 11. Game Over

**Description:** The game has ended. The player's final score is evaluated against the high score table.

**Behavior:**
- "GAME OVER" text is displayed prominently.
- The final score is shown.
- The game evaluates whether the player's score qualifies for a position on the high score table.
- A brief display period occurs before transitioning.

**Decision Logic:**
```
if score >= lowest_score_on_high_score_table:
    transition to High Score Entry
else:
    transition to Attract Mode
```

**Transitions:**
| Trigger | Target State |
|---|---|
| Score qualifies for high score table | High Score Entry |
| Score does not qualify | Attract Mode |

**Duration:** 3-5 seconds.

---

### 12. High Score Entry

**Description:** The player has achieved a score that qualifies for the high score table. Quantum features two distinct entry modes: the standard initial entry system and the unique freehand signature system for the top score.

**Behavior:**

#### Freehand Signature (Top Score Only)

If the player has achieved the **highest score** on the table, an additional signature screen appears first:

1. A blank drawing area is presented.
2. The player uses the trackball to draw freehand -- the probe traces a visible line wherever the player moves it.
3. The player draws their name, initials, or any design.
4. The drawing is stored as a series of coordinate points (polyline data) in NVRAM.
5. A timer limits the drawing period (approximately 15-20 seconds).
6. When the timer expires, the drawing is finalized.

This was the first arcade game to offer freehand drawing for high score entry, and it leveraged the vector display's ability to render arbitrary line geometry. The signatures are displayed alongside the top score during the attract mode high score table display.

#### Initial Entry (All Qualifying Scores)

For all players who qualify for the high score table:

1. Letters and symbols are displayed on the playfield.
2. The player uses the trackball to encircle letters to spell out their initials (typically 3 characters).
3. This uses the same encirclement mechanic as gameplay -- draw a loop around the desired letter.
4. A timer limits the entry period.
5. Completed initials and the score are written to NVRAM (`$900000-$9001FF`) via the X2212 NVRAM device.

**NVRAM Persistence:**
- High scores, initials, and signature data persist across power cycles thanks to the battery-backed X2212 NVRAM.
- The NVRAM store signal is triggered via the control register (`$958000`, bit 2).
- The NVRAM recall signal at `$960000` loads stored data during initialization.

**Transitions:**
| Trigger | Target State |
|---|---|
| Entry complete (player finishes entering initials) | Attract Mode |
| Entry timeout (timer expires) | Attract Mode |

**Duration:** 15-30 seconds (longer if both signature and initial entry are performed).

---

## Complete State Transition Table

| Current State | Trigger | Next State |
|---|---|---|
| Power-On | CPU starts | Self-Test |
| Self-Test | All pass | Attract Mode |
| Self-Test | Any fail | Error Display |
| Error Display | Operator reset | Self-Test |
| Attract Mode | Coin | Coin/Credit |
| Attract Mode | Test switch | Self-Test |
| Coin/Credit | Start pressed | Level Select |
| Coin/Credit | Timeout | Attract Mode |
| Level Select | Number encircled | Active Play |
| Level Select | Timeout | Active Play (default) |
| Active Play | All Nuclei captured | Wave Complete |
| Active Play | Probe destroyed | Death |
| Wave Complete | Transition done | Active Play (next wave) |
| Death | Lives > 0 | Active Play (respawn) |
| Death | Lives = 0, credits > 0 | Continue Prompt |
| Death | Lives = 0, credits = 0 | Game Over |
| Continue Prompt | Credit + Start | Active Play |
| Continue Prompt | Timer expires | Game Over |
| Game Over | High score | High Score Entry |
| Game Over | No high score | Attract Mode |
| High Score Entry | Complete/timeout | Attract Mode |

---

## Gameplay Frame Loop

Within the Active Play state, the game executes a frame loop at 60 Hz (matching the vector display's refresh rate). The following diagram shows the per-frame processing order.

```mermaid
flowchart TD
    A[Frame Start] --> B[Read Inputs]
    B --> B1[Poll trackball X/Y delta]
    B --> B2[Poll buttons and switches]
    B1 --> C[Update Probe Position]
    B2 --> C
    C --> D[Update Trail]
    D --> D1[Add new trail segment at probe position]
    D --> D2[Remove oldest trail segment if at max length]
    D1 --> E{Probe path intersects own trail?}
    D2 --> E
    E -- Yes --> F[Loop Closed]
    F --> F1[Identify loop polygon from trail segments]
    F1 --> F2[Point-in-polygon test for each entity]
    F2 --> F3{Entities inside loop?}
    F3 -- Yes --> F4[Capture entities: award points, play effects]
    F3 -- No --> F5[Loop dissolves, no effect]
    F4 --> F6[Clear trail, begin fresh trail]
    F5 --> F6
    F6 --> G
    E -- No --> G[Update Entity AI]
    G --> G1[Move Photons along paths]
    G --> G2[Update Electron orbits]
    G --> G3[Update Pulsar tracking + arm extension]
    G --> G4[Check Splitter split timers]
    G --> G5[Update Triphon movement + Tryd spawning]
    G --> G6[Cycle Bond states red/yellow]
    G --> G7[Move Positrons if any exist]
    G1 --> H[Check Collisions]
    G2 --> H
    G3 --> H
    G4 --> H
    G5 --> H
    G6 --> H
    G7 --> H
    H --> H1{Probe touches lethal entity?}
    H1 -- Yes --> H2[Trigger Death state]
    H1 -- No --> H3{Trail touches active red bond?}
    H3 -- Yes --> H2
    H3 -- No --> I[Check Wave Completion]
    I --> I1{All Nuclei destroyed?}
    I1 -- Yes --> I2[Trigger Wave Complete state]
    I1 -- No --> J[Build Display List]
    J --> J1[Write vector commands to Vector RAM]
    J1 --> J2[Render probe, trail, all entities, HUD]
    J2 --> K[Trigger VGGO]
    K --> K1[Write to VGGO register at $970000]
    K1 --> L[Service Watchdog]
    L --> L1[Write to watchdog register at $978000]
    L1 --> M[Wait for VBLANK / Next Frame]
    M --> A

    H2 --> N[Death Animation]
    I2 --> O[Wave Transition]
```

### Frame Loop Timing

| Step | Approximate Budget |
|---|---|
| Input reading | < 0.1 ms |
| Probe + trail update | < 0.2 ms |
| Loop detection | < 0.5 ms (depends on trail length) |
| Loop evaluation (if closed) | < 1.0 ms (point-in-polygon for all entities) |
| Entity AI update | 1-3 ms (depends on entity count) |
| Collision detection | 0.5-1.5 ms |
| Display list generation | 2-5 ms |
| Total available per frame | 16.67 ms (at 60 Hz) |

The 68000 at 6.048 MHz provides approximately 100,000 instructions per frame at 60 Hz, which is sufficient for the relatively simple game logic and entity counts involved.

### Input Processing Detail

The trackball input is read from the hardware register at `$940000`:

1. The trackball provides **relative movement** (delta X and delta Y since last read), not absolute position.
2. Each axis is encoded as a 4-bit signed value.
3. The CPU reads the trackball register at interrupt frequency (~250 Hz) and accumulates deltas.
4. At each frame (60 Hz), the accumulated delta is applied to the probe position.
5. The probe position is clamped to the playfield boundaries.

The high interrupt rate (250 Hz vs. 60 Hz frame rate) ensures that rapid trackball movement is not lost between frames. Multiple interrupt readings are accumulated into a single frame's movement.

### Loop Detection Algorithm

The loop detection check runs every frame and tests whether the **most recent trail segment** (from the probe's previous position to its current position) intersects any earlier trail segment.

1. Define the newest segment as `(probe_previous_position, probe_current_position)`.
2. For each existing trail segment `(trail_point[i], trail_point[i+1])`:
   - Perform a line-segment-to-line-segment intersection test.
   - If an intersection is found, a loop has been closed.
3. The intersection point divides the trail into two parts:
   - The loop: from the intersection point, through the trail segments, to the current probe position.
   - The remainder: trail segments before the intersection point (discarded or kept as residual trail).
4. The loop polygon is defined by the trail points from the intersection point to the probe position.

### Point-in-Polygon Evaluation

When a loop is closed, each entity on the playfield is tested for containment within the loop polygon:

1. For each entity, take its center position.
2. Apply a point-in-polygon test (ray casting method: cast a ray from the entity position in an arbitrary direction; count intersections with the loop polygon edges; odd count = inside, even count = outside).
3. All entities whose centers are inside the polygon are captured.

### Display List Generation

The display list is written to vector RAM (`$800000-$801FFF`) and contains commands for the AVG (Atari Vector Generator):

1. Clear/reset the display list.
2. For each entity: generate vector commands for its shape, color, and position.
3. For the probe: generate a bright point at the probe position.
4. For the trail: generate line-draw commands connecting trail points in sequence.
5. For the HUD: generate text and score display commands.
6. Write an end-of-list command.
7. Trigger VGGO by writing to `$970000` to begin vector rendering.

The AVG processes the display list autonomously, driving the X/Y deflection and Z-axis (intensity/color) signals to the vector monitor.

---

## Two-Player Mode

Quantum supports **alternating two-player** mode:

1. Player 1 plays until losing all lives.
2. Control passes to Player 2.
3. Player 2 plays until losing all lives.
4. Control passes back to Player 1 (if lives/credits remain).
5. Each player maintains their own score, lives, and wave progress independently.

The control register bit 3 (`$958000`) selects which trackball input is active (relevant if a cocktail cabinet with two trackballs exists). Bits 6-7 control screen flipping for cocktail mode.

In the state machine, the two-player transition occurs within the Death state: after one player's Game Over, the state machine checks whether the other player still has lives remaining and transitions accordingly.

---

## DIP Switch Configuration States

The operator can access a service menu by activating the test switch. This enters a diagnostic/configuration mode where DIP switch settings can be reviewed:

### Coinage
| DIP Setting | Options |
|---|---|
| Coinage | 2C/1C, 1C/1C (default), 1C/2C, Free Play |
| Right coin multiplier | x1 (default), x4, x5, x6 |
| Left coin multiplier | x1 (default), x2 |
| Bonus coins | None (default), 1 per 5 credits, 1 per 4 credits, 2 per 4 credits, 1 per 3 credits |

These settings affect the Coin/Credit state's behavior in translating coin insertions to credit counts.

---

## Implementation Recommendations

### State Machine Architecture

For a modern engine recreation, the state machine can be implemented using:

**Godot:**
- Use an `enum` for states and a match/switch statement in `_process()`.
- Alternatively, use a scene-based approach where each major state (Attract, Gameplay, High Score) is a separate scene, and scene transitions handle state changes.
- A dedicated `StateMachine` node can manage transitions and pass context data (score, lives, wave number) between states.

**Unity:**
- Use a `StateMachine` MonoBehaviour with an enum and Update() switch.
- Or use Unity's state machine (Animator Controller) for visual state management.
- Each state can be a ScriptableObject defining entry/exit behavior.

**General:**
- Each state should implement: `enter()`, `update(delta)`, `exit()`, and `handle_input(event)`.
- Transitions should be data-driven where possible (transition tables rather than hard-coded if/else chains).
- The gameplay frame loop runs within the Active Play state's `update()` method.

### State Data Persistence

Data that must persist across state transitions:

| Data | Scope | Storage |
|---|---|---|
| Credit count | Session | RAM (lost on power-off) |
| Current score | Per game | RAM |
| Lives remaining | Per game | RAM |
| Current wave | Per game | RAM |
| Wave state (captured Nuclei) | Per wave | RAM |
| High scores + signatures | Permanent | NVRAM (file/database in recreation) |
| DIP switch settings | Permanent | Hardware (config file in recreation) |

### Timing Constants

| Constant | Value | Usage |
|---|---|---|
| Frame interval | 16.67 ms (60 Hz) | Main game loop tick rate |
| Attract cycle period | ~45-60 seconds | Full attract mode rotation |
| Credit timeout | ~60 seconds | Time before credited machine returns to attract |
| Level select timeout | ~10-15 seconds | Time before auto-selecting default level |
| Death pause duration | ~2 seconds | Pause after probe destruction |
| Continue countdown | ~10-15 seconds | Time to insert coin and press start |
| High score entry timeout | ~15-20 seconds | Time to complete initial/signature entry |
| Wave transition duration | ~1-3 seconds | Pause between waves |

---

## Cross-References

- [Game Overview](01-game-overview.md) -- Hardware specifications, memory map, and general information
- [Gameplay Mechanics](02-gameplay-mechanics.md) -- Core mechanics (trail, loop, capture, death, safe zone)
- [Entities and Behaviors](03-entities-and-behaviors.md) -- Per-entity type AI and behavior
- [Scoring and Progression](04-scoring-and-progression.md) -- Point values and bonus life thresholds
- [Level Design](13-level-design.md) -- Wave definitions and difficulty scaling
- [Recreation Guide](15-recreation-guide.md) -- Practical engine-specific implementation guidance
