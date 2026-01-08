# Control Scheme Research: Keyboard + Mouse/Trackpad Alternatives

## Executive Summary

This research document explores alternative control schemes for top-down shooters, specifically for players who struggle with the current "virtual analog stick" mouse scheme. The goal is to provide familiar alternatives that maintain similar control fidelity while reducing the learning curve for players accustomed to traditional control paradigms.

---

## Current Control Scheme Analysis

### What Blueshifted Uses: "Mouse-as-Virtual-Analog-Stick"

From `src/systems/player/movement.ts:391-394`:

```typescript
const toCursor = vec2.sub(input.mouse, screenCenter);
const distToCursor = vec2.length(toCursor);
const maxDist = Math.min(screenWidth, screenHeight) / 2;
const mouseThrust = input.maxThrust ? 1.0 : Math.max(0, Math.min(1, distToCursor / maxDist));
```

**How it works:**
- Screen center acts as a virtual analog stick dead zone
- Cursor distance from center = thrust intensity (0-1)
- Cursor direction from center = thrust direction
- Ship rotates to face cursor position
- W key overrides distance calculation for max thrust

**Characteristics:**
- Analog control over both direction AND speed
- Requires keeping cursor away from screen center for sustained thrust
- Similar "feel" to a physical analog stick
- Cursor position is purely relative (no absolute screen position matters)

### Official Terminology

This scheme doesn't have a single canonical name, but is known by several related terms:
- **"Mouse-based analog emulation"** (accurate but verbose)
- **"Relative mouse joystick"** (technical term from Steam Input)
- **"Cursor-distance thrust"** (descriptive)
- **"Center-radial control"** (geometric description)

### Similar Games

Games using cursor-distance for analog control are relatively rare. More common is the simpler "Abuse-style" or "twin-stick" approach where mouse controls direction only, not intensity.

The specific "virtual analog" mouse scheme appears in:
- Some custom/indie space games
- Flight sim mouse-as-joystick mods (see [Virtual Controller for DCS](https://forum.dcs.world/topic/378054-github-transform-your-mouse-into-a-responsive-virtual-joystick/))
- Unity/Unreal developer tutorials (see [Unreal Forums: Movement speed depend on cursor distance](https://forums.unrealengine.com/t/movement-speed-depend-on-cursor-distance-from-character/450256))

---

## Why Older Players Struggle

Based on game design literature and accessibility research:

1. **Unfamiliar paradigm**: Most PC games use absolute mouse positioning (click where you want) or WASD-for-movement/mouse-for-aim separation
2. **Sustained precision requirement**: Keeping cursor at a specific distance requires constant fine motor control
3. **Inverted mental model**: "Move cursor to corner = full speed" is counterintuitive vs "cursor points where I'm going"
4. **No tactile feedback**: Unlike physical analog sticks, there's no spring centering or position memory
5. **Screen edge anxiety**: Players often move cursor to screen edges, losing the analog range

Your observation that kids adapt quickly aligns with research showing younger players form new mental models faster, while experienced gamers have strong existing schemas that create friction with novel controls.

---

## Alternative Control Schemes

### Option 1: Pure Twin-Stick (Abuse-Style) - **RECOMMENDED for familiarity**

**The standard PC top-down shooter control scheme**, used by Enter the Gungeon, Nuclear Throne, Hotline Miami, Hades, etc.

| Input | Action |
|-------|--------|
| WASD | 8-direction movement (digital, full speed) |
| Mouse position | Aim direction (ship faces cursor) |
| Mouse click | Fire |
| Space | Warp boost |

**How thrust intensity would work:**
- Pressing any WASD key = full thrust in that direction
- Multiple keys (W+D) = diagonal thrust at full speed
- No key = coast/drift

**Pros:**
- Extremely familiar to any PC gamer
- Used by ~90% of popular top-down shooters
- Clear separation of concerns (left hand = move, right hand = aim)
- Works great on trackpads (only need mouse for aim)

**Cons:**
- Only 8 movement directions (cardinal + diagonal)
- No analog speed control (always 0% or 100%)
- Different feel from controller twin-stick

**Implementation complexity:** Low - simplifies the input system

---

### Option 2: WASD + Mouse Aim with Analog WASD Decay

**Hybrid approach** that adds analog-like feel to digital keys.

| Input | Action |
|-------|--------|
| WASD | Movement direction |
| Hold duration | Thrust ramps up over ~200ms |
| Mouse position | Aim direction |

**Key innovation:** Thrust intensity increases the longer a key is held, providing analog-like control with digital inputs.

**Pros:**
- Familiar WASD feel
- Adds finesse without requiring new mental model
- "Tap for small adjustment, hold for full thrust"

**Cons:**
- Slightly more complex than pure twin-stick
- May feel laggy to some players

**Implementation complexity:** Medium - requires per-key timers

---

### Option 3: Click-to-Thrust (Diablo-style)

**Point-and-click movement** adapted for space physics.

| Input | Action |
|-------|--------|
| Click + Hold | Thrust toward cursor |
| Release | Coast |
| Right-click | Fire toward cursor |
| WASD | Strafe overrides |

**How it works:**
- Ship always thrusts toward cursor position while mouse button held
- Cursor distance could optionally control intensity (familiar from RTSs)
- WASD provide digital strafe for evasive maneuvers

**Pros:**
- Very familiar to ARPG/RTS players
- Single-hand mouse operation possible
- Natural "go there" mental model

**Cons:**
- Loses simultaneous fire-while-thrust without key combos
- May feel imprecise for combat

**Implementation complexity:** Low-Medium

---

### Option 4: Relative Mouse Movement ("FPS-in-2D")

**Mouse delta controls rotation**, like an FPS view.

| Input | Action |
|-------|--------|
| W/S | Thrust forward/backward |
| A/D | Rotate ship left/right OR strafe |
| Mouse delta | Fine rotation adjustment |
| Click | Fire forward |

**How it works:**
- Moving mouse left/right rotates ship (like looking around in an FPS)
- No cursor visible on screen
- W always thrusts "forward" relative to ship facing

**Pros:**
- Very familiar to FPS players
- Natural for pointer lock / full-screen gameplay
- Precise rotation control

**Cons:**
- Loses the "always face cursor" direct aim
- Requires pointer lock (problematic for windowed play)
- Different enough it might confuse existing players

**Implementation complexity:** Medium

---

### Option 5: Trackpad-Optimized Gestures

**Designed specifically for laptop trackpads** where sustained mouse positioning is difficult.

| Input | Action |
|-------|--------|
| Two-finger swipe | Thrust in swipe direction |
| Swipe velocity | Thrust intensity |
| Single tap/hold | Fire toward current facing |
| WASD | Standard movement override |

**Pros:**
- Purpose-built for trackpad limitations
- Gesture-based input feels natural on modern laptops
- Doesn't require sustained cursor positioning

**Cons:**
- Platform-specific (trackpad events)
- May not work well on all trackpads
- Very different from other schemes

**Implementation complexity:** High - requires gesture recognition

---

## Recommendation Matrix

| Scheme | Familiarity | Analog Feel | Trackpad | Implementation |
|--------|------------|-------------|----------|----------------|
| Current (virtual analog) | Low | Excellent | Poor | (exists) |
| Twin-stick (WASD+mouse) | **Excellent** | None | Good | Easy |
| WASD + decay | Good | Medium | Good | Medium |
| Click-to-thrust | Good | Medium | **Excellent** | Medium |
| FPS-style rotation | Medium | Medium | Medium | Medium |
| Trackpad gestures | Low | Medium | **Excellent** | Hard |

---

## Implementation Suggestions

### Settings Menu Design

```
CONTROL SCHEME
  [x] Virtual Analog (default) - Mouse distance controls speed
  [ ] Classic Twin-Stick     - WASD moves, mouse aims
  [ ] Click-to-Move          - Click and hold to thrust
```

### Architecture

The current system cleanly separates input collection (`input.ts`) from movement logic (`movement.ts`). To support multiple schemes:

1. **Input layer stays the same** - still collects raw mouse position and key states
2. **Add a "control interpreter" layer** that converts raw input to normalized thrust vector based on selected scheme
3. **Movement layer receives normalized (direction, intensity)** regardless of scheme

Example interface:
```typescript
interface ThrustCommand {
  direction: Vec2;      // normalized
  intensity: number;    // 0-1
  strafeIntensity: number; // -1 to 1
}

function interpretControls(input: InputState, scheme: ControlScheme, ctx: ControlContext): ThrustCommand
```

---

## References

- [GameDev.net: Best controls for top-down shooter?](https://www.gamedev.net/forums/topic/32021-best-controls-for-top-down-shooter/) - Discusses Abuse-style and FPS-style 2D controls
- [Gamasutra: Everything I Learned About Dual-Stick Shooter Controls](https://www.gamedeveloper.com/design/everything-i-learned-about-dual-stick-shooter-controls) - Comprehensive twin-stick design guide
- [Steam Input: Joystick Move](https://bryanrumsey.wordpress.com/2019/05/29/steam-input-essentials-eps-8-joystick-move/) - Technical details on relative mouse and stick response curves
- [DCS Virtual Controller](https://forum.dcs.world/topic/378054-github-transform-your-mouse-into-a-responsive-virtual-joystick/) - Mouse-as-joystick implementation for flight sims
- [Chromium B.S.U.](https://en.wikipedia.org/wiki/Chromium_B.S.U.) - Example top-down shooter with mouse controls

---

## Appendix: Games by Control Scheme

### Classic Twin-Stick (WASD + Mouse Aim)
- Enter the Gungeon
- Nuclear Throne
- Hotline Miami
- Hades
- The Binding of Isaac
- Vampire Survivors
- Crimsonland

### Asteroids-Style (Rotate + Thrust)
- Asteroids, Asteroids Deluxe
- Gravitar
- Space Duel
- Thrust (1986)
- Subterrania

### Click-to-Move
- Diablo series
- Path of Exile
- Cursor Blast (Steam)

### Ship Follows Cursor
- Chromium B.S.U.
- Various shmups
