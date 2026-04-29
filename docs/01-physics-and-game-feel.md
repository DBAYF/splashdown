# 01 · Physics & Game Feel

The engineering bible for how Splashdown moves and feels. Every number here is a
default tuning constant; final values come out of playtest. Cross-references to
the canonical brief use `§N` (e.g. `§4` = brief section 4).

---

## 1.1 World, units, framerate

| Concept | Value | Notes |
|---|---|---|
| Pixels per metre | `30 px/m` (portrait) | so 800m of distance = ~24,000px world space |
| Render axis | +x = forward (right), +y = down | screen coords; gravity is +y positive |
| Sim axis (math) | +x = forward, +y = up | flipped at render boundary so physics math reads naturally |
| Sim rate (fixed) | `60 Hz` (16.667 ms / step) | deterministic, frame-independent |
| Render rate | `requestAnimationFrame` | typically 60Hz, may dip — interpolated |
| Catch-up cap | `200 ms` accumulator | prevents spiral-of-death after tab-suspend |

### Game loop pattern (semi-fixed timestep, interpolated render)

```js
// engine.js — heart of the game.
const STEP = 1000 / 60;        // 16.667ms
const MAX_ACC = 200;           // ms; cap to avoid death spiral
let accumulator = 0;
let lastT = performance.now();
let prevState = snapshot(world);  // for render interpolation

function frame(now) {
  let dt = now - lastT;
  lastT = now;
  if (dt > MAX_ACC) dt = MAX_ACC;
  accumulator += dt;

  while (accumulator >= STEP) {
    prevState = snapshot(world);
    simStep(world, STEP / 1000); // seconds in
    accumulator -= STEP;
  }

  const alpha = accumulator / STEP;       // 0..1 between sim ticks
  render(world, prevState, alpha);
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

`prevState` is shallow copies of just the things that animate (player pos / angle, camera). Particles are rendered direct from current state — interpolation isn't worth the cost there.

---

## 1.2 Slide phase physics (§2.2)

### Spline representation

Each slide's flume path is a list of **Catmull-Rom waypoints** in world space.
Catmull-Rom because:
- passes through every control point (designer-friendly)
- C¹ continuous → no velocity spike at joints
- cheap evaluation (one cubic per segment)

```js
// splines.js — every slide level exports a list of points.
// SLIDES.sunny.path = [ {x,y, lean: 'left'|'right'|null}, ... ]
function evalCatmullRom(p0, p1, p2, p3, t) {
  const t2 = t*t, t3 = t2*t;
  return {
    x: 0.5*((2*p1.x) + (-p0.x+p2.x)*t + (2*p0.x-5*p1.x+4*p2.x-p3.x)*t2 + (-p0.x+3*p1.x-3*p2.x+p3.x)*t3),
    y: 0.5*((2*p1.y) + (-p0.y+p2.y)*t + (2*p0.y-5*p1.y+4*p2.y-p3.y)*t2 + (-p0.y+3*p1.y-3*p2.y+p3.y)*t3),
  };
}
```

Each waypoint carries `lean: 'left' | 'right' | null` — the "correct" lean at that segment. Multiple consecutive waypoints can share a lean direction (a long sweeping curve = 4–6 same-direction waypoints).

### Tube-on-rails motion

The tube's position on the slide is a single scalar `s` (arc-length progress, in metres). Each tick:

```
speed_target = base_speed * wax_mul * (1 + lean_bonus_accumulated) * (1 - drag_accumulated)
speed       += (speed_target - speed) * 0.18    // smooth toward target, 18% per tick
s           += speed * dt
position     = sample_spline_at_arclength(s)
```

`base_speed` = 14 m/s (Sunny-Slide default). `wax_mul` from §8 = 1.0 / 1.15 / 1.35 / 1.6 / 2.0.

### Lean → speed delta math (§2.2)

Each curve segment evaluates the player's lean direction at the moment the tube enters it:

| Player lean vs. curve direction | Effect | Visual feedback |
|---|---|---|
| Correct | `+0.05` to `lean_bonus_accumulated` (additive, capped at +0.40) | brief speed-line burst |
| Wrong | `−0.08` to `lean_bonus_accumulated` (clamped ≥ −0.30) | tube wobble shake 200ms |
| None / neutral on a curve | `−0.04` (drag) | nothing |
| Anywhere on a straight | no change | nothing |

The accumulator persists across the slide and resets at launch.

### Lean offset (collectible swerves)

Player lean ALSO drives a lateral position offset on the slide for grabbing collectibles:

```
target_offset = lean_intent * MAX_OFFSET   // lean_intent ∈ [-1, 0, +1]
offset       += (target_offset - offset) * 0.22
```

`MAX_OFFSET` = 1.6m (≈48px at 30px/m). A coin placed 1.0m off-line requires ~62% lean.

### Drag from hazards (§7)

| Hazard | Effect on slide |
|---|---|
| Algae patch | `lean_bonus_accumulated -= 0.15` for 1.5s (decay back), no lean disable |
| Kid floatie | `lean_disabled_until = now + 1.0s` (player input ignored), tube wobbles |
| Lifeguard zone | if speed < 0.5 × top_speed during pass: `cash_penalty = 30` queued for results |

All hazard effects are visual-and-mechanical. Algae fades the tube green for the duration.

---

## 1.3 Launch phase math (§2.3)

The most-felt moment in the run. Tuning here is sacred.

### Vertical timing meter

| Property | Value |
|---|---|
| Sweep period | `0.6 s` full cycle (up + down) |
| Sweep waveform | triangle (linear up, linear down) — easier to time than sine |
| Green zone | center 20% of bar |
| Yellow zones | next 20% on each side (40% total) |
| Red zones | remaining 20% on each side (40% total) |

### Tap-position → launch power

```js
function evalLaunchTap(indicatorY /* 0..1, 0.5 = exact center */) {
  const dist = Math.abs(indicatorY - 0.5);   // 0..0.5
  if (dist < 0.10) return { mul: 1.00, zone: 'GREEN', rotPenalty: 0    };
  if (dist < 0.30) return { mul: 0.80, zone: 'YELLOW', rotPenalty: 0   };
                   return { mul: 0.50, zone: 'RED',    rotPenalty: 4.5 }; // rad/s upward spin penalty
}
```

If the tube reaches the ramp lip without a tap: `{ mul: 0.60, zone: 'DEFAULT', rotPenalty: 0 }`. Document this on the brief screen as "no tap = 60% power" — players notice.

### Slide-speed → launch velocity vector

```
ramp_angle = 60° above horizontal (default ramp; varies per slide — see §08)
launch_speed = slide_speed_at_lip * launch_mul * (1 + boost_tier_bonus)
launch_vx    = launch_speed * cos(ramp_angle)
launch_vy    = launch_speed * sin(ramp_angle)        // +y = up in sim space
```

`boost_tier_bonus` from §8 Launch Boost: 0 / 0.10 / 0.25 / 0.50 / 1.00.

The Volcano Eruption tier (1.00) ALSO adds chaotic upward rotation: `tube_angular_velocity += randomBetween(-3, 3) rad/s`. This is the "harder to control" trade-off in the brief.

### Red-zone rotation penalty

A red-zone tap causes the tube to launch with `+4.5 rad/s` of spin (forward somersault direction). This is the brief's "small forward-rotation penalty" — significant enough to feel, but recoverable with active lean.

---

## 1.4 Airborne phase physics (§2.4)

### Forces

```
ax = -drag_x * vx                          // horizontal drag from tube tier
ay =  GRAVITY  -  drag_y * vy              // gravity plus quadratic-ish vertical drag
```

`GRAVITY` (Sunny baseline) = 28 m/s² (exaggerated; cartoon physics, not Earth's 9.81). Per slide:

| Slide | Gravity multiplier |
|---|---|
| Sunny | 1.00 |
| Twister | 1.00 |
| Mega | 1.00 |
| Volcano | 1.20 |
| Cosmic | 0.60 |

### Tube tier → drag

| Tier | drag_x | drag_y | min_forward_velocity |
|---|---|---|---|
| Pool Noodle | 0.40 | 0.30 | 4 m/s |
| Basic Donut | 0.30 | 0.22 | 5 m/s |
| Double Donut | 0.22 | 0.15 | 6 m/s |
| Inflatable Raft | 0.15 | 0.10 | 7 m/s |
| Jet-Powered Tube | 0.08 | 0.05 | 9 m/s |

`min_forward_velocity` is enforced as a floor — even at the apex, vx never drops below this for the equipped tube. This is what gives upgraded tubes their "glide" feel.

### Rotational dynamics

```
torque  = lean_input * LEAN_TORQUE              // lean_input ∈ [-1, 0, +1]
angle  += angular_vel * dt
angular_vel += (torque - DAMPING * angular_vel) * dt
```

| Constant | Value |
|---|---|
| `LEAN_TORQUE` | `9.0 rad/s²` — strong enough to recover a yellow-zone red-spin in ~0.6s |
| `DAMPING` | `1.5` (linear) |
| Max angular velocity | `7.0 rad/s` (clamped) |

Trick anims override `angular_vel` directly while ACTIVE — see §07.

### Beach Ball bounce (§6)

When the tube intersects a beach ball mid-air:
```
vy += BOUNCE_VELOCITY               // -8 m/s (negative = up in sim)
beachball.consumed = true
camera.shake(small)
```

### Energy Drink (§6)

```
vx += BOOST_VELOCITY                // +6 m/s, additive to current
boost_timer = 1.0s                  // visual streaks during this window
```

---

## 1.5 Splashdown evaluation (§2.4 end)

### Angle classification

`angle_normalised = (angle mod 2π) - π`  → `[-π, π]`. Take absolute value.

| `|angle_normalised|` | Outcome |
|---|---|
| `≤ π/6` (≤ 30°) | **Clean splash** — distance × 1.10, big splash, +badge components |
| `π/6 < ... ≤ π/2` (30°–90°) | **Awkward** — no bonus, no penalty |
| `> π/2` (>90°, upside-down-ish) | **Belly flop** — distance × 0.85, all buddies lost, comedic SPLAT |

### Skip mechanic

After first water contact, evaluate skip eligibility:

```js
function maybeSkip(impactAngle, vx, vy) {
  if (Math.abs(impactAngle) > Math.PI / 4) return null;  // too steep, no skip
  if (vx < 8) return null;                                // too slow
  const skipChance = clamp((vx - 8) / 18, 0, 1);          // up to 100% at 26 m/s
  if (Math.random() > skipChance) return null;
  return {
    distanceBonus: 0.05 + Math.random() * 0.10,           // 5–15%
    newVx: vx * 0.7,                                       // each skip costs 30% horizontal
    newVy: -vy * 0.4,                                      // bounce (upward in sim)
  };
}
```

Up to 5 skips per landing. Each plays a small splash particle + light "skip" SFX.

### Rest condition

Tube comes to rest when:
- vx < 0.5 m/s AND vy < 0.5 m/s (effectively stopped), OR
- 4 seconds have elapsed since first water contact (failsafe), OR
- pool wall hit at 800m+ (immediate end, see §08).

Distance is measured from launch ramp lip to final tube X coord, in metres.

---

## 1.6 Camera

### Slide / Pump phases

Camera lerps toward `target = player_pos + lookAhead`:

```
lookAhead.x = vx * 0.6                  // 0.6s of motion ahead
lookAhead.y = -vy * 0.3                 // bias up so player isn't at screen edge
camera.pos += (target - camera.pos) * 0.14    // 14% per render frame, smooth
```

### Air phase

Camera **pulls back** so the player can see the trajectory:

```
zoom_target = clamp(0.55 + max_height_reached / 30, 0.55, 1.0)   // pull back to 55% scale
zoom += (zoom_target - zoom) * 0.04
```

Plus the lookAhead extends to 1.2s to keep the splashdown zone in view.

### Results screen

Camera holds final tube position with subtle 2s zoom-in to the splash impact, then crossfades to the results modal.

---

## 1.7 Game-feel constants (the juice budget)

### Hitstop

| Event | Duration |
|---|---|
| Clean splash | 80 ms |
| Belly flop | 140 ms |
| Pool wall crash | 220 ms |
| Trick complete | 30 ms |
| Beach ball bounce | 40 ms |

During hitstop the sim freezes; particles already alive continue updating; audio plays normally.

### Screen shake

`shake(magnitude, duration)` adds a per-frame random offset to the camera transform. Decay linear over `duration`.

| Event | Magnitude (px) | Duration |
|---|---|---|
| Clean splash | 6 | 200 ms |
| Belly flop | 14 | 350 ms |
| Pool wall | 22 | 500 ms |
| Hazard (algae) | 3 | 100 ms |
| Hazard (floatie) | 5 | 180 ms |
| Distance milestone (300/600/1000) | 4 | 120 ms |

### Squash/stretch (character + tube)

The tube and character render with a 2D scale that responds to motion:

```
horizontal_velocity_norm = clamp(vx / TOP_SPEED, 0, 1)
sx = 1 + horizontal_velocity_norm * 0.10        // stretch horizontally with speed
sy = 1 - horizontal_velocity_norm * 0.06        // squish vertically (opposite axis)
```

On launch (Phase 3 → 4 transition): `sx=0.6, sy=1.4` for 100ms then ease back to 1,1 over 250ms (anticipation pop).

On clean splash impact: `sx=1.4, sy=0.4` for 100ms then ease back over 300ms (squash on impact).

On belly flop impact: `sx=1.7, sy=0.25` for 200ms (extreme squish; comedic).

### Particle budget

Hard cap **200 simultaneous particles** at any time. If exceeded, oldest particles are culled. Per-event spawn budgets:

| Event | Particles |
|---|---|
| Slide water trail (continuous) | up to 60 simultaneously, 6/s spawn rate |
| Splash on landing (clean) | 80 in 200ms burst |
| Splash on landing (big — high-speed) | 140 in 250ms burst |
| Belly-flop SPLAT | 60 + 6 cartoon-letter sprites for 1s |
| Skip splashes | 12 per skip |
| Rare-pickup lens flare | 1 stretched flare sprite + 8 sparkle particles |
| Sparkle on green-zone tap | 16 |
| Distance-milestone confetti | 80 |
| Speed lines (Phase 2) | up to 30, 3/s spawn |

### Camera-shake budget

At most 2 shake events overlap; new shake replaces an active one if its magnitude is greater (small one shouldn't override a big one).

---

## 1.8 Mobile performance considerations

Every constant in this section was checked against a **Pixel 4a class** target:

- Catmull-Rom evaluation: ~6 multiplications per axis per query. Runs at 60Hz with ~50 ahead samples for the renderer (drawing the slide path). Fine.
- Particle pool of 200 with simple {x, y, vx, vy, life} runs cheaply.
- Drawing 200 small filled circles is fine in Canvas2D; if it becomes a bottleneck, pre-rasterise to an offscreen sprite and draw as image (3–5× speedup on low-end Android).
- Avoid per-frame allocations: reuse `Vector2` scratch objects (see [TUNING.md](./TUNING.md) when written).
- `requestAnimationFrame` callbacks should do zero `Math.hypot` (use squared distance for thresholds).

---

## 1.9 Implementation pseudocode — sim step

```js
function simStep(w, dt) {
  switch (w.phase) {
    case 'PUMP':     return stepPump(w, dt);
    case 'SLIDE':    return stepSlide(w, dt);
    case 'LAUNCH':   return stepLaunch(w, dt);
    case 'AIRBORNE': return stepAir(w, dt);
    case 'RESTING':  return stepRest(w, dt);
  }
}

function stepPump(w, dt) {
  w.pumpMeter += dt / 1.5; if (w.pumpMeter > 1) w.pumpMeter -= 1;
  // input handled in input.js — sets w.pumpStart on tap, advances phase
}

function stepSlide(w, dt) {
  // Lean intent: -1 left, +1 right, 0 none
  const lean = w.input.lean;
  if (w.leanDisabledUntil < w.time) {
    // accumulate bonus or drag based on current segment's correct lean
    const seg = currentSegment(w);
    if (seg.lean && lean === seg.leanSign) w.leanBonus += 0.05 * dt * 6;     // ramp up over the segment
    else if (seg.lean && lean !== seg.leanSign) w.leanBonus -= 0.08 * dt * 6;
  }
  w.leanBonus = clamp(w.leanBonus, -0.30, 0.40);
  // target speed
  const target = BASE_SPEED * w.waxMul * (1 + w.leanBonus) * (1 - w.dragMul);
  w.speed += (target - w.speed) * 0.18;
  w.s += w.speed * dt;
  // advance position from spline
  Object.assign(w.pos, sampleSplineAtArclength(w.slide.path, w.s));
  // collectible / hazard checks
  checkPickups(w);
  checkHazards(w);
  // end-of-slide
  if (w.s >= w.slide.length) advancePhase(w, 'LAUNCH');
}

function stepAir(w, dt) {
  // gravity + drag
  w.vy += GRAVITY * w.slide.gravityMul * dt - w.drag.y * w.vy * dt;
  w.vx += -w.drag.x * w.vx * dt;
  // floor on min forward velocity
  if (w.vx < w.tube.minVx) w.vx = w.tube.minVx;
  // rotation
  const torque = w.input.lean * LEAN_TORQUE;
  w.angVel += (torque - DAMPING * w.angVel) * dt;
  w.angVel = clamp(w.angVel, -7, 7);
  w.angle  += w.angVel * dt;
  // tricks step (see §07)
  stepTricks(w, dt);
  // motion
  w.pos.x += w.vx * dt;
  w.pos.y += w.vy * dt;
  // pickups
  checkAirPickups(w);
  // water hit?
  if (w.pos.y >= WATER_Y) splashdown(w);
}
```

---

## 1.10 Tuning constants table — the day-one config

Paste-ready for `js/config.js`:

```js
export const CONFIG = {
  world: { px_per_m: 30, sim_hz: 60, max_acc_ms: 200, water_y_m: 0 },

  pump: { cycle_s: 1.5, green_zone: 0.15 /* 15% near peak */ },

  slide: {
    base_speed: 14, lerp: 0.18,
    lean_correct: 0.05, lean_wrong: -0.08, lean_neutral_on_curve: -0.04,
    lean_bonus_max: 0.40, lean_bonus_min: -0.30,
    max_offset_m: 1.6, offset_lerp: 0.22,
  },

  launch: {
    sweep_period_s: 0.6,
    green_half_width: 0.10, yellow_half_width: 0.30,
    mul_green: 1.00, mul_yellow: 0.80, mul_red: 0.50, mul_default: 0.60,
    red_rot_penalty: 4.5, ramp_angle_deg: 60,
  },

  air: {
    gravity_base: 28, lean_torque: 9.0, damping: 1.5, ang_vel_max: 7.0,
    bounce_velocity: -8, energy_boost: 6, energy_boost_dur_s: 1.0,
  },

  splash: {
    clean_threshold_rad: Math.PI / 6,    // 30°
    flop_threshold_rad: Math.PI / 2,     // 90°
    clean_bonus: 0.10, flop_penalty: -0.15,
    skip_max: 5, skip_min_speed: 8, skip_max_speed: 26,
    skip_bonus_min: 0.05, skip_bonus_max: 0.15,
    rest_speed: 0.5, rest_max_s: 4.0,
  },

  camera: {
    slide_lerp: 0.14, look_ahead_x_s: 0.6,
    air_lerp: 0.10, air_zoom_min: 0.55, air_zoom_lerp: 0.04,
  },

  juice: {
    hitstop: { clean: 80, flop: 140, wall: 220, trick: 30, bounce: 40 },
    shake:   {
      clean: { mag: 6, dur: 200 }, flop: { mag: 14, dur: 350 },
      wall: { mag: 22, dur: 500 }, algae: { mag: 3, dur: 100 },
      floatie: { mag: 5, dur: 180 }, milestone: { mag: 4, dur: 120 },
    },
    particles_max: 200,
  },

  tubes: [ // index = tier
    { drag_x: 0.40, drag_y: 0.30, min_vx: 4 },  // Pool Noodle
    { drag_x: 0.30, drag_y: 0.22, min_vx: 5 },  // Basic Donut
    { drag_x: 0.22, drag_y: 0.15, min_vx: 6 },  // Double Donut
    { drag_x: 0.15, drag_y: 0.10, min_vx: 7 },  // Inflatable Raft
    { drag_x: 0.08, drag_y: 0.05, min_vx: 9 },  // Jet-Powered
  ],

  wax_muls: [ 1.00, 1.15, 1.35, 1.60, 2.00 ],
  boost_bonuses: [ 0, 0.10, 0.25, 0.50, 1.00 ],
};
```

---

## 1.11 Five constants that matter most

If you only tune five numbers before shipping the MVP, tune these:

1. `launch.sweep_period_s` — too fast and players feel cheated; too slow and the heartbeat dies. **0.6s is the start point — playtest hard.**
2. `air.lean_torque` — directly drives whether splashdowns feel controllable. Brief warns "responsive but not twitchy". Start at 9.0; if players over-rotate consistently, lower to 7.5.
3. `juice.shake.clean.mag` and `juice.hitstop.clean` — the dopamine pair on every successful run. Don't be subtle.
4. `splash.clean_bonus` — 10% may not feel impactful enough on a 200m run (= +20m). Watch playtests; consider scaling to 12–15%.
5. `slide.lerp` — how snappy slide-speed feels in response to lean. 0.18 is responsive; lower if the speedometer reads jittery.

---

## 1.12 Open questions / contradictions in the brief

None block implementation. Items where the brief leaves room for interpretation:

- **§2.2** "8–12 seconds depending on speed" — at base 14 m/s and waxed-up 28 m/s, with a 200m default Sunny slide path, you get 7–14s. Slide length per level is the dial; values per slide live in §08.
- **§2.4 skip mechanic** "5–15% per skip" — random within the band is the spec choice here; an alternative (skip count is determined, magnitude varies) would feel more consistent.
- **§4 Belly-Flop Fakeout** "Q + W simultaneously" — input timing window (here: 80ms) is implementation choice not in brief.
- **§4 Backflip Combo** "Hold ←, then tap W mid-rotation" — "mid-rotation" interpreted as `angVel < -2 rad/s` OR `angle has changed > π/4` since hold began. See §07 for the formal grammar.

---

End §01. Continue to [§02 — UI/UX & Mobile](02-ui-ux-mobile.md).
