# Quantum - Recreation Guide for Modern Engines

This document provides practical, implementation-level guidance for recreating Atari's Quantum (1982) in a modern game engine. The primary target is Godot Engine (4.x), but the approaches described are applicable to Unity, Unreal, and other engines. This guide synthesizes information from all other documentation files into actionable engineering tasks.

For the original hardware specifications, see [Game Overview](01-game-overview.md). For mechanics, see [Gameplay Mechanics](02-gameplay-mechanics.md). For the state machine, see [Game State Machine](14-game-state-machine.md). For level progression, see [Level Design](13-level-design.md).

---

## Table of Contents

1. [Coordinate System Mapping](#coordinate-system-mapping)
2. [Trail Rendering](#trail-rendering)
3. [Loop Detection and Closure](#loop-detection-and-closure)
4. [Point-in-Polygon Capture Logic](#point-in-polygon-capture-logic)
5. [Entity System Architecture](#entity-system-architecture)
6. [Entity AI Reference](#entity-ai-reference)
7. [Vector Graphics Emulation](#vector-graphics-emulation)
8. [Input Abstraction](#input-abstraction)
9. [Sound Approximation](#sound-approximation)
10. [Physics and Collision](#physics-and-collision)
11. [Frame Rate and Timing](#frame-rate-and-timing)
12. [Game State Management](#game-state-management)
13. [High Score Signature System](#high-score-signature-system)
14. [Suggested Implementation Order](#suggested-implementation-order)

---

## Coordinate System Mapping

### Original Hardware Coordinates

The original Quantum uses the AVG (Atari Vector Generator) with the following coordinate space:

| Parameter | Original Value |
|---|---|
| Logical resolution | 640 x 300 |
| Visible area | 900 x 600 |
| Monitor orientation | Vertical (270-degree rotation) |
| Coordinate range | Approximately 12-bit signed (-2048 to +2047) |
| Origin | Center of screen (typical for AVG) |

The vertical monitor orientation means the physical screen is portrait (taller than wide). The AVG coordinate space is rotated 270 degrees before display, so the X-axis in game logic maps to the short dimension of the physical screen, and the Y-axis maps to the tall dimension.

### Modern Mapping

For a modern recreation, use a **portrait viewport** that approximates the original aspect ratio:

| Approach | Resolution | Aspect Ratio | Notes |
|---|---|---|---|
| Recommended | 768 x 1024 | 3:4 | Clean integer scaling, close to original proportions |
| Alternative | 600 x 800 | 3:4 | Lower resolution, suitable for pixel art style |
| Alternative | 720 x 960 | 3:4 | Balanced resolution |
| High-res | 1080 x 1440 | 3:4 | For high-DPI displays |

**Godot implementation:**
```gdscript
# In Project Settings -> Display -> Window:
# Viewport Width: 768
# Viewport Height: 1024
# Stretch Mode: canvas_items
# Stretch Aspect: keep
# Orientation: portrait (if targeting mobile)
```

**Coordinate mapping strategy:**
- Define the game world in a normalized coordinate space (e.g., 0.0 to 1.0 on each axis, or use the pixel resolution directly).
- Map the original AVG coordinate range to the chosen resolution. If using 768x1024: `game_x = (avg_x + 2048) * (768 / 4096)` and similarly for Y.
- The playfield should occupy most of the screen, with a HUD area at the bottom for score, lives, and wave display (this is the safe zone area).

### Playfield Layout

```
+---------------------------+
|                           |
|                           |
|                           |
|       PLAYFIELD           |
|     (active game area)    |
|                           |
|                           |
|                           |
|                           |
|                           |
+---------------------------+
| SCORE | LIVES | WAVE      |  <-- Safe zone / HUD area
+---------------------------+
```

The safe zone is the bottom strip where the HUD information is displayed. The probe can enter this area, and it serves as the respawn point. Most particles do not enter the safe zone, with the notable exception of Photons (see [Entities and Behaviors](03-entities-and-behaviors.md)).

---

## Trail Rendering

The probe trail is the most visually prominent and mechanically important element in the game. Getting it right is critical for both visual authenticity and gameplay correctness.

### Data Structure

Store the trail as an ordered array (deque/ring buffer) of `Vector2` positions:

```gdscript
# Godot GDScript example
var trail_points: PackedVector2Array = PackedVector2Array()
var max_trail_length: float = 2000.0  # Total path distance in pixels
var current_trail_length: float = 0.0
```

Each frame:
1. Compute the distance from the probe's previous position to its current position.
2. If the distance exceeds a minimum threshold (to avoid adding redundant points for very small movements), append the new position to the front of the array.
3. Increment `current_trail_length` by the distance traveled.
4. While `current_trail_length > max_trail_length`, remove the oldest point from the back and decrement `current_trail_length` by the distance between the two oldest points.

### Rendering Approaches

#### Approach 1: Line2D (Godot) / LineRenderer (Unity) -- Recommended for Simplicity

The simplest approach. Use the engine's built-in line renderer with the trail points array.

**Godot:**
```gdscript
# Trail node is a Line2D child of the game scene
$Trail.clear_points()
for point in trail_points:
    $Trail.add_point(point)

# Line2D properties:
# Width: 2-4 pixels
# Default Color: Yellow (#FFFF00) or bright amber
# Antialiased: true
# Begin Cap Mode: Round
# End Cap Mode: Round
```

**Unity:**
```csharp
lineRenderer.positionCount = trailPoints.Count;
lineRenderer.SetPositions(trailPoints.ToArray());
lineRenderer.startWidth = 0.03f;
lineRenderer.endWidth = 0.03f;
lineRenderer.material = glowMaterial; // Additive blend material
```

Advantages: Simple, efficient, built-in anti-aliasing.
Disadvantages: Limited visual control (no per-segment glow variation, no thickness tapering).

#### Approach 2: Mesh Strip Generation -- Recommended for Visual Quality

Build a quad strip mesh from the trail points for fine-grained control over width, color, and glow per segment.

1. For each pair of adjacent trail points, compute the perpendicular direction.
2. Generate two vertices offset from the trail point along the perpendicular (positive and negative).
3. Connect vertices to form a triangle strip.
4. Apply a custom shader with distance-field glow.

This approach allows:
- Trail width variation (thicker near the probe, thinner at the tail).
- Alpha fade at the tail end (oldest segments become transparent).
- Per-vertex color for glow intensity variation.

#### Approach 3: Trail Texture with Decay

Render the trail to an offscreen texture/viewport. Apply a decay shader that gradually fades older pixels. The probe draws bright pixels at its current position each frame.

This approach closely matches the phosphor persistence of the original vector monitor but is more computationally expensive.

### Trail Decay Visualization

For visual authenticity, the trail's tail end should fade rather than abruptly disappearing. Apply an alpha gradient to the last 10-15% of the trail:

```gdscript
# When rendering trail segments near the tail:
var fade_start = 0.85  # Start fading at 85% of trail length
var segment_progress = float(segment_index) / float(total_segments)
var alpha = 1.0
if segment_progress < (1.0 - fade_start):
    alpha = segment_progress / (1.0 - fade_start)
```

---

## Loop Detection and Closure

### Line Segment Intersection Algorithm

Every frame, check whether the newest trail segment intersects any existing trail segment. Use the standard line segment intersection test.

```gdscript
# Test if segment (p1, p2) intersects segment (p3, p4)
func segments_intersect(p1: Vector2, p2: Vector2, p3: Vector2, p4: Vector2) -> Variant:
    var d1 = p2 - p1
    var d2 = p4 - p3
    var cross = d1.x * d2.y - d1.y * d2.x

    if abs(cross) < 0.0001:
        return null  # Parallel or coincident

    var d3 = p3 - p1
    var t = (d3.x * d2.y - d3.y * d2.x) / cross
    var u = (d3.x * d1.y - d3.y * d1.x) / cross

    if t >= 0.0 and t <= 1.0 and u >= 0.0 and u <= 1.0:
        return p1 + d1 * t  # Intersection point
    return null
```

### Loop Identification

When an intersection is found:

1. Note the intersection point and which trail segment was intersected (segment index `i`).
2. The loop polygon is defined by:
   - The intersection point.
   - Trail points from index `i+1` to the current end of the trail (newest point).
   - The probe's current position.
3. Collect these points into a polygon array for the point-in-polygon test.

```gdscript
func identify_loop(intersection_point: Vector2, intersected_segment_index: int) -> PackedVector2Array:
    var loop_polygon = PackedVector2Array()
    loop_polygon.append(intersection_point)

    # Add trail points from the intersected segment to the probe
    for j in range(intersected_segment_index + 1, trail_points.size()):
        loop_polygon.append(trail_points[j])

    # The probe's current position closes the loop
    loop_polygon.append(probe_position)
    return loop_polygon
```

### Skip Recent Segments

When testing for intersections, skip the most recent 2-3 trail segments to avoid false positives from the probe's immediate turning radius. The newest segment should not be tested against the segment immediately before it (they share an endpoint and will always "intersect" at that shared point).

```gdscript
var newest_segment_start = trail_points[trail_points.size() - 2]
var newest_segment_end = trail_points[trail_points.size() - 1]

# Test against all segments EXCEPT the last 2-3
for i in range(0, trail_points.size() - 3):
    var result = segments_intersect(
        newest_segment_start, newest_segment_end,
        trail_points[i], trail_points[i + 1]
    )
    if result != null:
        # Loop detected at segment i
        evaluate_loop(result, i)
        break
```

---

## Point-in-Polygon Capture Logic

### Ray Casting Algorithm

Use the ray casting (Jordan curve theorem) method to determine whether each entity's center position is inside the loop polygon.

```gdscript
func point_in_polygon(point: Vector2, polygon: PackedVector2Array) -> bool:
    var n = polygon.size()
    var inside = false

    var j = n - 1
    for i in range(n):
        var pi = polygon[i]
        var pj = polygon[j]

        if ((pi.y > point.y) != (pj.y > point.y)) and \
           (point.x < (pj.x - pi.x) * (point.y - pi.y) / (pj.y - pi.y) + pi.x):
            inside = not inside
        j = i

    return inside
```

### Capture Evaluation Flow

When a loop is closed:

```gdscript
func evaluate_capture(loop_polygon: PackedVector2Array):
    var captured_entities = []

    for entity in all_active_entities:
        if point_in_polygon(entity.position, loop_polygon):
            if entity.is_capturable:
                captured_entities.append(entity)

    # Apply scoring
    var base_score = 0
    for entity in captured_entities:
        base_score += entity.point_value

    # Multi-capture doubling
    var multiplier = 1
    if captured_entities.size() >= 2:
        multiplier = 2

    var total_score = base_score * multiplier
    add_score(total_score)

    # Process captures
    for entity in captured_entities:
        entity.on_captured()  # Trigger destruction animation, Electron->Positron conversion, etc.

    # Clear the trail and start fresh
    clear_trail()
```

### Edge Cases

- **Entities exactly on the loop boundary:** Treat as inside (captured). The ray casting algorithm handles boundary cases automatically.
- **Splitters inside a loop:** Splitters should be captured before they split. If the capture loop closes around a Splitter, the Splitter is destroyed and does not split.
- **Bonds:** Bonds connecting two Nuclei are not separate capturable entities. They are destroyed when both connected Nuclei are destroyed (or when either connected Nucleus is captured, the bond disappears with it).

---

## Entity System Architecture

### Class Hierarchy

```mermaid
classDiagram
    class Entity {
        +Vector2 position
        +Vector2 velocity
        +Color color
        +EntityType type
        +bool is_lethal
        +bool is_capturable
        +int point_value
        +float collision_radius
        +update(delta: float)
        +draw()
        +on_captured()
        +on_destroyed()
    }

    class Nucleus {
        +Array~Electron~ orbiting_electrons
        +Array~Bond~ bonds
        +on_captured()
    }

    class Electron {
        +Nucleus parent_nucleus
        +float orbit_radius
        +float orbit_speed
        +float orbit_angle
        +update(delta: float)
        +convert_to_positron()
    }

    class Positron {
        +float lifetime
        +Vector2 escape_direction
        +update(delta: float)
    }

    class Photon {
        +float rotation_speed
        +float color_cycle_timer
        +Vector2 movement_direction
        +update(delta: float)
    }

    class Pulsar {
        +float arm_extension
        +float arm_cycle_timer
        +float tracking_speed
        +Vector2 target_position
        +update(delta: float)
    }

    class Splitter {
        +int split_level
        +float split_timer
        +split() Array~Splitter~
        +update(delta: float)
    }

    class Triphon {
        +float spawn_timer
        +float spawn_interval
        +spawn_tryd() Tryd
        +update(delta: float)
    }

    class Tryd {
        +float lifetime
        +update(delta: float)
    }

    class Bond {
        +Nucleus nucleus_a
        +Nucleus nucleus_b
        +BondState state
        +float state_timer
        +bool is_lethal
        +update(delta: float)
    }

    Entity <|-- Nucleus
    Entity <|-- Electron
    Entity <|-- Positron
    Entity <|-- Photon
    Entity <|-- Pulsar
    Entity <|-- Splitter
    Entity <|-- Triphon
    Entity <|-- Tryd
    Entity <|-- Bond
```

### Entity Properties Table

| Entity | Lethal | Capturable | Points | Collision Radius | Shape |
|---|---|---|---|---|---|
| Nucleus | Yes | Yes | 300 | Large (20-25px) | Filled circle, colorful |
| Electron | **No** | Yes | 20 | Small (4-6px) | Tiny dot/twinkle |
| Positron | Yes | Yes | 200 | Small (6-8px) | Small dot, fast-moving |
| Photon | Yes | Yes | 200 | Medium (8-10px) | Spinning triangle, color-cycling |
| Pulsar | Yes | Yes | 400 | Variable (10-40px with arms) | Box with extending arms |
| Splitter | Yes | Yes | 100 | Small-Medium (8-12px) | Star/asterisk shape, purple |
| Triphon | Yes | Yes | 100 | Medium (10-14px) | Diamond shape |
| Tryd | Yes | Yes | 300 | Small (4-6px) | Small, fast particle |
| Bond | Red: Yes, Yellow: No | No | N/A | Line collision | Line connecting two Nuclei |

---

## Entity AI Reference

### Photon AI

Photons move in **fixed linear paths**. They enter from a screen edge, traverse the playfield in a straight line, and exit at the opposite edge. They can enter the safe zone.

```gdscript
func _ready():
    # Photons spawn at a random edge and move in a straight line
    # White photons move vertically; colored photons move diagonally
    if color == Color.WHITE:
        velocity = Vector2(0, base_speed * speed_multiplier)  # Pure vertical
    else:
        var angle = randf_range(PI/6, PI/3)  # Diagonal angle
        velocity = Vector2(cos(angle), sin(angle)) * base_speed * speed_multiplier

func update(delta: float):
    position += velocity * delta
    rotation += rotation_speed * delta  # Spinning triangle
    color_cycle_timer += delta  # Rapidly change display color

    if is_off_screen():
        respawn_at_random_edge()
```

### Electron AI

Electrons **orbit their parent Nucleus**. Their position is determined by the Nucleus position plus an orbital offset.

```gdscript
func update(delta: float):
    orbit_angle += orbit_speed * delta
    position = parent_nucleus.position + Vector2(
        cos(orbit_angle) * orbit_radius,
        sin(orbit_angle) * orbit_radius
    )
```

When their parent Nucleus is captured:
```gdscript
func convert_to_positron():
    var positron = Positron.new()
    positron.position = self.position
    # Fly outward from the destroyed Nucleus position
    positron.escape_direction = (self.position - parent_nucleus.position).normalized()
    positron.velocity = positron.escape_direction * POSITRON_ESCAPE_SPEED
    positron.lifetime = POSITRON_LIFETIME  # Limited time before leaving screen
    spawn_entity(positron)
    queue_free()  # Remove this Electron
```

### Pulsar AI

Pulsars use a **pursuit/tracking algorithm** to home in on the player's probe position.

```gdscript
func update(delta: float):
    # Track toward player
    var direction_to_player = (probe_position - position).normalized()
    velocity = direction_to_player * tracking_speed * speed_multiplier

    # Apply velocity
    position += velocity * delta

    # Arm extension cycle
    arm_cycle_timer += delta
    arm_extension = (sin(arm_cycle_timer * arm_frequency) + 1.0) / 2.0 * max_arm_length

    # The collision area changes with arm extension
    collision_radius = base_radius + arm_extension
```

The `tracking_speed` parameter increases with wave number to make Pulsars more aggressive (see [Level Design](13-level-design.md)).

For more advanced tracking, consider predictive pursuit:
```gdscript
# Predictive pursuit: aim where the player will be
var prediction_time = 0.5 * pulsar_aggression  # More aggressive = further prediction
var predicted_position = probe_position + probe_velocity * prediction_time
var direction = (predicted_position - position).normalized()
velocity = direction * tracking_speed
```

### Splitter AI

Splitters move through the playfield and **divide into 3 copies** when not captured promptly.

```gdscript
var split_level: int = 0  # 0 = full size, 1 = first split, 2 = second split
var max_split_level: int = 2  # Maximum 3 splits deep

func update(delta: float):
    position += velocity * delta
    bounce_off_boundaries()

    split_timer -= delta
    if split_timer <= 0 and split_level < max_split_level:
        split()

func split():
    for i in range(3):
        var child = Splitter.new()
        child.position = position + Vector2(randf_range(-10, 10), randf_range(-10, 10))
        child.split_level = split_level + 1
        child.collision_radius = collision_radius * 0.7  # Smaller each generation
        child.velocity = Vector2(randf_range(-1, 1), randf_range(-1, 1)).normalized() * base_speed
        child.split_timer = SPLIT_INTERVAL
        spawn_entity(child)
    queue_free()  # Remove the parent Splitter
```

### Triphon AI

Triphons move slowly across the playfield and **periodically spawn Tryds**.

```gdscript
func update(delta: float):
    position += velocity * delta
    bounce_off_boundaries()

    spawn_timer -= delta
    if spawn_timer <= 0:
        spawn_tryd()
        spawn_timer = spawn_interval  # Reset timer

func spawn_tryd():
    var tryd = Tryd.new()
    tryd.position = position
    tryd.velocity = Vector2(randf_range(-1, 1), randf_range(-1, 1)).normalized() * TRYD_SPEED
    tryd.lifetime = TRYD_LIFETIME
    spawn_entity(tryd)
```

### Tryd AI

Tryds are **fast, short-lived particles** spawned by Triphons. They move quickly in a fixed direction and despawn after a short time.

```gdscript
func update(delta: float):
    position += velocity * delta
    lifetime -= delta
    if lifetime <= 0 or is_off_screen():
        queue_free()
```

### Bond State Machine

Bonds cycle between yellow (safe) and red (lethal) states:

```gdscript
enum BondState { YELLOW, RED }

var state: BondState = BondState.YELLOW
var state_timer: float = 0.0
var yellow_duration: float = 3.0  # Seconds in safe state (decreases per wave)
var red_duration: float = 2.0     # Seconds in lethal state (increases per wave)

func update(delta: float):
    state_timer -= delta
    if state_timer <= 0:
        match state:
            BondState.YELLOW:
                state = BondState.RED
                state_timer = red_duration
                is_lethal = true
            BondState.RED:
                state = BondState.YELLOW
                state_timer = yellow_duration
                is_lethal = false

    # Update visual position between connected Nuclei
    # The bond is a line from nucleus_a.position to nucleus_b.position
```

---

## Vector Graphics Emulation

The original Quantum draws bright glowing lines on a pure black background using a color vector (XY) monitor. Reproducing this aesthetic is essential to capturing the game's visual identity.

### Color Palette

The original hardware supports a palette of 32,768 colors through a color RAM at `$950000-$95001F`. The AVG color lookup uses a 256-byte PROM (136002-125). For recreation purposes, the observable in-game colors are:

| Entity | Primary Color | Notes |
|---|---|---|
| Probe | Bright white/yellow | The "sizzling spark" |
| Trail | Yellow (#FFFF00) to amber | Fades toward tail end |
| Nucleus | Various bright colors | Multiple colors per Nucleus (red, blue, green, etc.) |
| Electron | White/light blue | Small twinkling dots |
| Positron | Bright yellow-white | Fast-moving after Nucleus destruction |
| Photon | Color-cycling (rapid) | Shifts through multiple colors quickly |
| Pulsar | White (body) + bright arms | Arms extend and retract |
| Splitter | Purple/magenta | Star-shaped |
| Triphon | Diamond shape, colored | Medium brightness |
| Tryd | Small, bright | Fast-moving |
| Bond (Yellow) | Yellow/white | Safe to cross |
| Bond (Red) | Bright red | Lethal |
| Background | Pure black (#000000) | Always black |
| HUD Text | White or colored | Score, lives, wave info |

### Approach 1: Bloom/Glow Post-Processing (Recommended)

The most effective approach for recreating the vector look. Draw all game elements as bright, thin lines on a black background, then apply a bloom post-processing effect.

**Godot 4.x Implementation:**

1. Set the background to pure black.
2. Draw all entities using bright colors (values above 1.0 in HDR for bloom to work).
3. Enable the WorldEnvironment's Glow settings:

```gdscript
# In your WorldEnvironment node:
# Environment -> Background -> Mode: Custom Color -> Color: Black
# Environment -> Glow -> Enabled: true
# Environment -> Glow -> Intensity: 0.8-1.2
# Environment -> Glow -> Bloom: 0.3-0.5
# Environment -> Glow -> Blend Mode: Additive
# Environment -> Glow -> HDR Threshold: 0.8
# Environment -> Glow -> HDR Luminance Cap: 12.0
# Environment -> Glow -> Levels -> Level 1: Enabled
# Environment -> Glow -> Levels -> Level 2: Enabled
```

4. Draw entities using colors brighter than 1.0:
```gdscript
# Example: bright yellow trail
var trail_color = Color(2.0, 2.0, 0.0, 1.0)  # HDR yellow, > 1.0 triggers bloom
```

**Unity Implementation:**
- Use the Post Processing Stack v2 or URP/HDRP bloom.
- Draw lines with HDR colors (intensity > 1.0).
- Configure bloom threshold, intensity, and scatter.

**Unreal Implementation:**
- Use post-process volume with bloom settings.
- Draw with emissive materials that exceed the bloom threshold.

### Approach 2: Additive Blending

Draw all elements with additive blend mode. Overlapping lines appear brighter, naturally creating a glow effect at intersections and dense areas.

**Godot:**
```gdscript
# On a CanvasItem (Sprite2D, Line2D, etc.):
# Material -> CanvasItemMaterial -> Blend Mode: Add
```

This is simpler than bloom but produces a different look -- the glow is localized to overlapping geometry rather than spreading around all bright elements.

### Approach 3: Custom Distance-Field Shader

For the most authentic vector monitor look, use a custom shader that creates a smooth glow falloff around line geometry.

```glsl
// Fragment shader for trail rendering
shader_type canvas_item;

uniform vec4 line_color : source_color = vec4(1.0, 1.0, 0.0, 1.0);
uniform float glow_width : hint_range(0.0, 20.0) = 8.0;
uniform float core_width : hint_range(0.0, 5.0) = 1.5;

void fragment() {
    // UV.y represents distance from the line center (0.0 = center, 1.0 = edge)
    float dist = abs(UV.y - 0.5) * 2.0;

    // Core: bright solid center
    float core = smoothstep(core_width / glow_width, 0.0, dist);

    // Glow: soft falloff around core
    float glow = exp(-dist * dist * 4.0);

    float intensity = core + glow * 0.6;
    COLOR = line_color * intensity;
    COLOR.a = intensity;
}
```

### Line Anti-Aliasing

Smooth, anti-aliased lines are critical for the vector look. Jagged lines immediately break the illusion.

- **Godot:** Line2D has built-in antialiasing (`antialiased = true`). For custom drawing, use `draw_line()` with antialiasing enabled.
- **Unity:** LineRenderer with appropriate width and material. Consider MSAA or FXAA.
- **General:** If rendering lines as quads/meshes, apply alpha falloff at the edges in the fragment shader.

### Phosphor Persistence Simulation (Optional)

Vector monitors exhibit phosphor persistence -- previously drawn lines fade slowly rather than disappearing instantly. To simulate this:

1. Render the current frame to a texture.
2. Blend the previous frame's texture (slightly dimmed) with the current frame.
3. This creates subtle afterimage trails, especially visible during fast movement.

```gdscript
# Use a SubViewport with a TextureRect feedback loop:
# Each frame: render game to SubViewport, composite with previous frame at 90% opacity
```

This effect is subtle and optional but adds authenticity.

---

## Input Abstraction

### Original Control: Trackball

The original Quantum uses an optical trackball that provides **relative movement** (delta X and delta Y). The trackball has no absolute position -- it reports only how much it has moved since the last read.

Key trackball characteristics:
- Continuous analog input (not discrete steps)
- Two axes (X and Y), independent
- No dead zone
- No maximum speed (limited only by the physical ball's spin rate)
- High resolution (the sensor reads optical encoder pulses)
- No momentum in the input itself (though the physical ball can spin freely)

### Mouse Input (Primary Modern Mapping)

A mouse is the closest modern analog to the trackball. Both provide relative (delta) movement.

**Godot implementation:**
```gdscript
# Capture mouse input in relative mode
func _ready():
    Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)

func _input(event):
    if event is InputEventMouseMotion:
        var delta = event.relative
        probe_velocity = delta * sensitivity
        # Or directly update position:
        probe_position += delta * sensitivity
        probe_position = probe_position.clamp(playfield_min, playfield_max)
```

**Sensitivity tuning:**
- The sensitivity multiplier should be configurable by the player.
- Default sensitivity should map moderate mouse movement to moderate probe speed.
- Suggested starting value: `sensitivity = 1.0` where 1 pixel of mouse movement = 1 pixel of probe movement. Adjust based on play testing.

**Important:** The probe has no inertia or momentum. It stops moving immediately when the trackball/mouse stops. Do not add smoothing or acceleration curves -- the control should be direct and instantaneous.

### Gamepad Analog Stick (Secondary Mapping)

Map the analog stick's deflection to probe **velocity** (not position):

```gdscript
func _process(delta):
    var stick_input = Vector2(
        Input.get_axis("move_left", "move_right"),
        Input.get_axis("move_up", "move_down")
    )

    # Apply dead zone
    if stick_input.length() < 0.15:
        stick_input = Vector2.ZERO

    # Map stick to velocity
    probe_velocity = stick_input * max_probe_speed
    probe_position += probe_velocity * delta
    probe_position = probe_position.clamp(playfield_min, playfield_max)
```

The stick-to-velocity mapping means holding the stick in a direction causes continuous movement, while releasing centers the probe's velocity to zero. This is less precise than mouse/trackball but playable.

### Touch Screen (Mobile Mapping)

Two approaches:

**Direct touch (finger position = probe position):**
```gdscript
func _input(event):
    if event is InputEventScreenTouch or event is InputEventScreenDrag:
        probe_position = event.position
```
Simple but the player's finger obscures the probe.

**Relative touch (finger delta = probe movement):**
```gdscript
var touch_start: Vector2

func _input(event):
    if event is InputEventScreenTouch:
        touch_start = event.position
    elif event is InputEventScreenDrag:
        var delta = event.position - touch_start
        probe_position += delta * sensitivity
        touch_start = event.position
```
More authentic to the trackball feel, and the finger does not need to be on the probe.

### Input Configuration

Provide a settings menu with:
- Input method selection (mouse, gamepad, touch)
- Sensitivity slider (0.25x to 4.0x)
- Dead zone slider (for gamepad)
- Invert Y axis toggle

---

## Sound Approximation

### Original Audio Hardware

Quantum uses **two POKEY chips** (Atari custom C012294), each running at 600 kHz. Each POKEY provides 4 channels of audio, giving the game 8 total sound channels. The two chips are mixed through an analog op-amp circuit with band-pass filtering.

### POKEY Sound Characteristics

POKEY generates audio using **polynomial counters and frequency dividers**:

- Base waveforms: square waves, polynomial noise
- Frequency formula: `freq = clock / (2 * (divider_value + 1))`
  - With 600 kHz clock: `freq = 600000 / (2 * (N + 1))` where N is the 8-bit divider value (0-255)
  - Frequency range: ~1.17 kHz (N=255) to 300 kHz (N=0), though practical game audio uses frequencies in the audible range via additional clock division
- Distortion modes: Clean square wave, 4-bit polynomial, 5-bit polynomial, 17-bit polynomial (noise)
- Volume: 4-bit per channel (16 levels)

### Sound Recreation Approaches

#### Approach A: Synthesize POKEY-Like Sounds (Recommended)

Use modern audio synthesis to create sounds that match the POKEY's character:

```gdscript
# Godot AudioStreamGenerator example (simplified)
# Create square wave tones at POKEY-appropriate frequencies

func generate_square_wave(frequency: float, duration: float, volume: float) -> AudioStreamWAV:
    var sample_rate = 44100
    var samples = int(sample_rate * duration)
    var data = PackedByteArray()
    data.resize(samples * 2)  # 16-bit audio

    var period = sample_rate / frequency
    for i in range(samples):
        var value = 1.0 if fmod(float(i), period) < period / 2.0 else -1.0
        value *= volume
        var sample_int = int(value * 32767)
        data[i * 2] = sample_int & 0xFF
        data[i * 2 + 1] = (sample_int >> 8) & 0xFF

    var stream = AudioStreamWAV.new()
    stream.data = data
    stream.format = AudioStreamWAV.FORMAT_16_BITS
    stream.mix_rate = sample_rate
    return stream
```

Key sounds to synthesize:
- **Probe movement hum:** Low-frequency continuous tone, pitch varies slightly with speed
- **Loop closure:** Rising pitch sweep (frequency increases rapidly)
- **Capture/destroy:** Short explosion burst (noise + decaying tone)
- **Positron escape:** High-pitched descending tone
- **Pulsar pulse:** Rhythmic pulsing tone synchronized with arm extension
- **Death:** Descending noise burst, longer than capture effect
- **Wave complete:** Ascending arpeggio or fanfare
- **Bond activation:** Click or snap sound when bond turns red

Apply a **subtle low-pass filter** (cutoff ~8-12 kHz) to the synthesized sounds to emulate the analog audio path's limited bandwidth. The original op-amp filtering with 0.022 uF and 0.1 uF capacitors creates a band-pass characteristic that rolls off high frequencies.

#### Approach B: POKEY Emulation Library

Integrate a POKEY emulator library for maximum authenticity:

- Several open-source POKEY emulators exist (used in Atari 8-bit computer emulators).
- Write POKEY register values programmatically to generate sounds.
- This provides exact reproduction of the original sound character.
- More complex to integrate but produces the most authentic results.

#### Approach C: Sample-Based (Quickest)

Record sound effects from a MAME emulation of Quantum and use the recordings as audio samples:

1. Run Quantum in MAME with audio output capture enabled.
2. Record each distinct sound effect in isolation.
3. Trim and normalize the samples.
4. Load as audio files in the game engine and trigger them at appropriate events.

This is the fastest approach but provides the least flexibility for variation.

---

## Physics and Collision

### Collision Model

Quantum uses simple 2D collision detection with no physics simulation. All movement is **purely kinematic** -- entities move at defined velocities with no gravity, friction, or physical forces.

### Collision Types

#### Probe vs. Entity: Circle-Circle or Point-Circle

```gdscript
func check_probe_entity_collision(probe_pos: Vector2, entity: Entity) -> bool:
    var distance = probe_pos.distance_to(entity.position)
    return distance < (PROBE_RADIUS + entity.collision_radius)
```

For a simplified model, treat the probe as a point:
```gdscript
func check_probe_entity_collision(probe_pos: Vector2, entity: Entity) -> bool:
    return probe_pos.distance_to(entity.position) < entity.collision_radius
```

#### Probe vs. Bond: Point-Line Segment

```gdscript
func check_probe_bond_collision(probe_pos: Vector2, bond: Bond) -> bool:
    if not bond.is_lethal:
        return false  # Yellow bonds are safe

    var dist = point_to_segment_distance(
        probe_pos,
        bond.nucleus_a.position,
        bond.nucleus_b.position
    )
    return dist < BOND_COLLISION_THRESHOLD

func point_to_segment_distance(point: Vector2, seg_a: Vector2, seg_b: Vector2) -> float:
    var ab = seg_b - seg_a
    var ap = point - seg_a
    var t = clamp(ap.dot(ab) / ab.dot(ab), 0.0, 1.0)
    var closest = seg_a + ab * t
    return point.distance_to(closest)
```

#### Trail vs. Bond: Line Segment-Line Segment

When a red bond exists, check each trail segment against the bond line:
```gdscript
func check_trail_bond_collision(bond: Bond) -> bool:
    if not bond.is_lethal:
        return false

    for i in range(trail_points.size() - 1):
        if segments_intersect(
            trail_points[i], trail_points[i + 1],
            bond.nucleus_a.position, bond.nucleus_b.position
        ) != null:
            return true
    return false
```

### Collision Check Order

Each frame, check collisions in this order:
1. Probe vs. all lethal entities (immediate death if any contact)
2. Trail vs. all active (red) bonds (death if trail crosses a red bond)
3. Loop detection (probe vs. own trail -- this is a capture event, not a collision)

### Boundary Collision

Entities that bounce off playfield boundaries:
```gdscript
func bounce_off_boundaries():
    if position.x < playfield_left or position.x > playfield_right:
        velocity.x = -velocity.x
    if position.y < playfield_top or position.y > playfield_bottom:
        velocity.y = -velocity.y
    position = position.clamp(
        Vector2(playfield_left, playfield_top),
        Vector2(playfield_right, playfield_bottom)
    )
```

---

## Frame Rate and Timing

### Original Timing

| Parameter | Value |
|---|---|
| Master clock | 12.096 MHz |
| CPU clock | 6.048 MHz (master / 2) |
| Frame rate | 60 Hz |
| Frame duration | 16.67 ms |
| CPU interrupt rate | ~250 Hz (3 kHz / 12) |
| CPU cycles per frame | ~100,800 |

### Modern Timing Implementation

Use a **fixed timestep** for game logic and optionally decouple rendering:

**Godot:**
```gdscript
# In Project Settings -> Physics -> Common:
# Physics Ticks Per Second: 60
# (This gives a fixed 60 Hz update rate for _physics_process)

func _physics_process(delta: float):
    # All game logic runs here at 60 Hz
    update_probe(delta)
    update_trail()
    check_loop_closure()
    update_entities(delta)
    check_collisions()
    update_score_display()

func _process(delta: float):
    # Rendering-only updates (visual interpolation, particles)
    # Runs at the monitor's refresh rate
    pass
```

**Unity:**
```csharp
// Set Time.fixedDeltaTime = 1.0f / 60.0f in project settings
void FixedUpdate() {
    // All game logic at 60 Hz
}

void Update() {
    // Visual interpolation at monitor refresh rate
}
```

### Delta Time Usage

Always multiply time-dependent values by `delta` (the frame duration):
```gdscript
position += velocity * delta
timer -= delta
angle += rotation_speed * delta
```

This ensures consistent behavior regardless of minor frame timing variations.

---

## Game State Management

### Implementation Pattern

Reference the complete state diagram in [Game State Machine](14-game-state-machine.md).

**Godot -- Enum-Based State Machine:**

```gdscript
enum GameState {
    SELF_TEST,
    ATTRACT_MODE,
    COIN_CREDIT,
    LEVEL_SELECT,
    ACTIVE_PLAY,
    WAVE_COMPLETE,
    DEATH,
    CONTINUE_PROMPT,
    GAME_OVER,
    HIGH_SCORE_ENTRY
}

var current_state: GameState = GameState.SELF_TEST
var state_timer: float = 0.0

func _physics_process(delta: float):
    match current_state:
        GameState.SELF_TEST:
            process_self_test(delta)
        GameState.ATTRACT_MODE:
            process_attract_mode(delta)
        GameState.COIN_CREDIT:
            process_coin_credit(delta)
        GameState.LEVEL_SELECT:
            process_level_select(delta)
        GameState.ACTIVE_PLAY:
            process_gameplay(delta)
        GameState.WAVE_COMPLETE:
            process_wave_complete(delta)
        GameState.DEATH:
            process_death(delta)
        GameState.CONTINUE_PROMPT:
            process_continue(delta)
        GameState.GAME_OVER:
            process_game_over(delta)
        GameState.HIGH_SCORE_ENTRY:
            process_high_score_entry(delta)

func transition_to(new_state: GameState):
    exit_state(current_state)
    current_state = new_state
    enter_state(new_state)
    state_timer = 0.0
```

**Godot -- Scene-Based States (Alternative):**

Each major state is a separate scene:
- `attract_mode.tscn`
- `level_select.tscn`
- `gameplay.tscn`
- `game_over.tscn`
- `high_score_entry.tscn`

Scene transitions handle state changes. Game data (score, lives, wave) is stored in an autoload singleton.

```gdscript
# Autoload: GameData.gd
var score: int = 0
var lives: int = 3
var current_wave: int = 1
var credits: int = 0
var high_scores: Array = []
```

---

## High Score Signature System

### Freehand Drawing Implementation

The freehand signature system is one of Quantum's most distinctive features and should be preserved faithfully.

**Data structure:**
```gdscript
var signature_points: PackedVector2Array = PackedVector2Array()
var is_drawing: bool = false
var signature_timer: float = SIGNATURE_TIME_LIMIT  # ~15-20 seconds

func _input(event):
    if event is InputEventMouseMotion and is_drawing:
        var new_point = event.position  # Or relative movement applied to cursor
        signature_points.append(new_point)

func _process(delta):
    signature_timer -= delta
    if signature_timer <= 0:
        finalize_signature()
```

**Rendering:**
The signature is rendered using the same line drawing as gameplay -- a series of connected line segments.

```gdscript
func _draw():
    if signature_points.size() >= 2:
        for i in range(signature_points.size() - 1):
            draw_line(
                signature_points[i],
                signature_points[i + 1],
                Color.WHITE,
                2.0,
                true  # antialiased
            )
```

**Storage:**
Store signatures as compact polyline data (array of Vector2 coordinates). In the original hardware, this was stored in the 256-byte X2212 NVRAM, which severely limits signature complexity. For a modern recreation, use a larger storage budget but consider applying point simplification (Ramer-Douglas-Peucker algorithm) to keep signatures compact.

```gdscript
# Save to file (equivalent of NVRAM)
func save_high_scores():
    var file = FileAccess.open("user://high_scores.dat", FileAccess.WRITE)
    for entry in high_scores:
        file.store_var(entry.score)
        file.store_var(entry.initials)
        file.store_var(entry.signature_points)  # PackedVector2Array
    file.close()
```

### Initial Entry (Encircling Letters)

For the standard initial entry:
1. Display the alphabet as vector-drawn letters on the playfield.
2. The probe is active and controllable.
3. The player encircles a letter to select it (same mechanic as gameplay).
4. Selected letters are appended to the initials string (typically 3 characters).
5. A "Done" option or automatic completion after 3 characters finalizes the entry.

---

## Suggested Implementation Order

The following order builds the game incrementally, with each step producing a testable result.

### Phase 1: Core Mechanics

1. **Basic probe movement and trail rendering**
   - Create a portrait viewport with black background.
   - Implement probe as a point responding to mouse input.
   - Render trail as Line2D following probe path.
   - Implement trail length limit and decay.
   - **Test:** Move the probe around, verify trail appears and decays correctly.

2. **Trail loop detection and closure**
   - Implement line-segment intersection test.
   - Detect when probe path crosses its own trail.
   - Identify the loop polygon from trail points.
   - Visual feedback when loop closes (flash the loop, then clear trail).
   - **Test:** Draw loops of various sizes, verify consistent detection.

3. **Point-in-polygon capture logic**
   - Implement ray casting point-in-polygon test.
   - Place test objects on the playfield.
   - When a loop closes, check which objects are inside and log/display results.
   - **Test:** Encircle objects, verify correct ones are identified as captured.

### Phase 2: Basic Gameplay

4. **Basic enemy types (Nucleus, Electron)**
   - Implement Nucleus as a colored circle at a fixed or slowly drifting position.
   - Implement Electron orbiting its parent Nucleus.
   - Nucleus is capturable; Electrons are safe to touch.
   - Implement Electron-to-Positron conversion on Nucleus capture.
   - **Test:** Capture Nuclei, observe Electron-to-Positron conversion.

5. **Scoring system**
   - Implement point values for all entity types.
   - Implement multi-capture doubling.
   - Display score on HUD.
   - **Test:** Capture single and multiple particles, verify correct scoring.

6. **Death and safe zone mechanics**
   - Implement collision detection (probe vs. lethal entities).
   - Implement death animation and life loss.
   - Implement safe zone area at bottom of screen.
   - Implement probe respawn in safe zone.
   - **Test:** Touch a Nucleus, verify death animation and respawn.

7. **Wave/level progression**
   - Implement wave definition data structure.
   - Implement wave completion detection (all Nuclei captured).
   - Implement transition to next wave with parameter changes.
   - Implement trail length reduction and speed increase per wave.
   - **Test:** Complete a wave, verify next wave loads with harder parameters.

### Phase 3: Full Enemy Roster

8. **Photon**
   - Implement linear movement across playfield.
   - Implement color cycling and spinning triangle shape.
   - Implement safe zone penetration.
   - **Test:** Verify Photons move correctly, enter safe zone, and are capturable.

9. **Pulsar**
   - Implement tracking AI (pursue probe position).
   - Implement arm extension/retraction cycle.
   - Implement variable collision radius based on arm state.
   - **Test:** Verify Pulsars track the probe and arms are lethal.

10. **Splitter**
    - Implement split mechanic (divide into 3 on timer).
    - Implement multi-level splitting (up to 2-3 generations).
    - Implement capture-before-split opportunity.
    - **Test:** Let a Splitter split, verify multiplication. Capture before split, verify prevention.

11. **Triphon and Tryd**
    - Implement Triphon slow movement and Tryd spawning.
    - Implement Tryd fast movement and short lifetime.
    - **Test:** Verify Triphons spawn Tryds periodically.

12. **Bonds between Nuclei**
    - Implement bond rendering as lines between Nucleus pairs.
    - Implement red/yellow state cycling.
    - Implement bond collision (probe and trail vs. red bond).
    - **Test:** Verify bonds cycle states, red bonds kill probe/trail.

### Phase 4: Game Flow

13. **Sound effects**
    - Implement synthesized sounds for: capture, death, loop closure, wave complete, Pulsar pulse, ambient hum.
    - Apply low-pass filtering for POKEY character.
    - **Test:** Verify appropriate sounds play for each game event.

14. **Attract mode and menus**
    - Implement the attract mode cycle: title, interactive demo, automated demo, high scores.
    - Implement coin/credit system.
    - Implement Start button handling.
    - **Test:** Let the machine idle, verify attract mode cycles.

15. **Level select by encircling numbers**
    - Display numbers 1, 3, 5, 7, 9 on the level select screen.
    - Use the same encirclement mechanic to select a level.
    - Implement timeout auto-selection.
    - **Test:** Encircle a number, verify correct starting wave.

16. **High score signature system**
    - Implement freehand drawing mode for top score.
    - Implement letter encirclement for initials.
    - Implement persistent storage (file-based NVRAM equivalent).
    - **Test:** Achieve a high score, verify signature and initial entry work.

### Phase 5: Polish

17. **Visual polish**
    - Implement bloom/glow post-processing.
    - Tune entity colors to match original palette.
    - Add entity-specific visual effects (Photon color cycling, Pulsar arm animation, Splitter division effect, capture explosion).
    - Add phosphor persistence effect (optional).
    - **Test:** Compare visual output with footage of the original game.

18. **Difficulty tuning**
    - Play through waves 1-18, comparing difficulty feel to original.
    - Tune trail length curve, speed curve, and enemy counts.
    - Verify a skilled player survives approximately 10-20 minutes per credit.
    - Verify the level select options provide appropriate difficulty jumps.

---

## Common Implementation Pitfalls

### Trail Issues
- **Problem:** Trail flickers or has gaps when probe moves fast.
  **Solution:** Interpolate additional points along the path when the distance between consecutive frames is large. Add intermediate points to maintain a maximum segment length.

- **Problem:** Loop detection fires spuriously at sharp turns.
  **Solution:** Skip intersection tests against the 2-3 most recent trail segments. Apply a minimum loop area threshold.

- **Problem:** Trail decay causes visual popping.
  **Solution:** Fade the tail end of the trail over the last 10-15% of its length using alpha gradients.

### Collision Issues
- **Problem:** Fast-moving entities pass through the probe without detection.
  **Solution:** Use swept collision (test the line segment from previous to current position, not just the current position). Alternatively, subdivide the movement into smaller steps.

- **Problem:** Pulsar arms miss collision.
  **Solution:** Model the Pulsar's arms as line segments from the center to the arm tip. Check collision against these segments, not just the center point.

### Performance Issues
- **Problem:** Loop detection is slow with a long trail.
  **Solution:** Only test the newest segment against all other segments. Use spatial hashing or a bounding box pre-test to skip distant segments. The original game managed this on a 6 MHz 68000, so modern hardware will have no performance issues with a straightforward implementation.

- **Problem:** Point-in-polygon test is slow with many entities.
  **Solution:** Pre-filter entities using the loop polygon's bounding box. Only test entities whose positions fall within the bounding box against the full polygon.

### Visual Issues
- **Problem:** Bloom looks too bright or washed out.
  **Solution:** Adjust the HDR threshold so only the brightest elements bloom. Use a modest bloom intensity (0.5-1.0). The goal is subtle glow, not overwhelming brightness.

- **Problem:** Lines look too thick or too thin on different screen resolutions.
  **Solution:** Scale line width proportionally with viewport size. At 768x1024, a 2-pixel line is appropriate. At 1080x1440, use 3 pixels.

---

## Cross-References

- [Game Overview](01-game-overview.md) -- Hardware specifications, memory map, development history
- [Gameplay Mechanics](02-gameplay-mechanics.md) -- Core mechanics (trail, loop, capture, death, safe zone)
- [Entities and Behaviors](03-entities-and-behaviors.md) -- Per-entity type behaviors, shapes, and AI patterns
- [Scoring and Progression](04-scoring-and-progression.md) -- Point values, multipliers, bonus life thresholds
- [Level Design](13-level-design.md) -- Wave definitions, difficulty curves, enemy introduction schedule
- [Game State Machine](14-game-state-machine.md) -- Complete state diagram, transitions, and frame loop
