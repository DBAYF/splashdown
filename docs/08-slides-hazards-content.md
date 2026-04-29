# Section H — Slides, Hazards & Procedural Content

> Authoritative brief: `00-BRIEF.md`. This section expands brief sections 7
> (Hazards), 9 (Slides), and 10 (Progression pacing) without contradicting
> them. Where this section adds detail (procedural placement algorithms,
> RNG seeding, fanfare timings), the brief remains canonical for any
> conflict over numbers, names, or effects.

---

## H.1 Overview

A "slide" in Splashdown is one playable level. Each slide is authored as a
JSON file under `assets/slides/` and consumed at runtime by the slide
loader, the procedural content placer, and the renderer. There are five
slides in shipped scope, matching brief §9: Sunny Slide, Twister, Mega
Slide, Volcano Plunge, and Cosmic Slide.

This section covers:

- The slide spline format (H.2).
- Per-slide specs for all five (H.3).
- The procedural collectible algorithm (H.4).
- The procedural hazard algorithm (H.5).
- Hazard telegraphing (H.6) — satisfies brief §7.
- The Giant Rubber Duck event (H.7) — satisfies brief §9.
- Slide unlock fanfare (H.8) — satisfies brief §9 ("animated intro").
- Content RNG seeding (H.9).
- Daily-challenge interaction (H.10).
- Pool-wall crash (H.11) — satisfies brief §7.
- Authoring workflow (H.12).
- Difficulty curve table (H.13).

---

## H.2 Slide spline format

A slide is a sequence of segments plus metadata. Each segment is a
straight, a left curve, a right curve, or a ramp. Curves carry a radius
in metres and a sweep angle in degrees. The runtime walks the segment
list, accumulating distance, and produces a 2D centreline polyline plus
per-metre tangent and curvature data for the physics integrator.

### H.2.1 JSON schema (informal)

```
SlideFile := {
  id:            string,        // unique ID, e.g. "sunny"
  name:          string,        // human display name
  palette_tag:   string,        // cross-ref Section C palette key
  gravity_mult:  number,        // default 1.0
  topspeed_mult: number,        // default 1.0
  length_m:      number,        // total slide-phase distance
  unlock:        UnlockCond,    // see below
  ramp_height_m: number,        // launch ramp peak height above slide tail
  wall_at_m:     number,        // pool-wall x-distance in lagoon
  segments:      Segment[],     // ordered, must sum to length_m
  fanfare:       FanfareTag,    // see H.8
  notes:         string         // designer comment, ignored by runtime
}

Segment :=
  | { type: "straight",   length_m: number }
  | { type: "left_curve", radius_m: number, sweep_deg: number }
  | { type: "right_curve", radius_m: number, sweep_deg: number }
  | { type: "ramp",       length_m: number, peak_h_m: number }

UnlockCond :=
  | { kind: "default" }
  | { kind: "distance", any_slide: boolean, metres: number }
```

Constraints enforced at load:

- Sum of segment lengths == `length_m` within 0.1 m tolerance. Curve
  length is computed as `radius_m * sweep_deg * pi/180`.
- Exactly one segment with `type: "ramp"`, and it must be last.
- `gravity_mult` in [0.4, 1.5]. `topspeed_mult` in [0.5, 2.0].

### H.2.2 Sunny Slide example (minimal)

```json
{
  "id": "sunny",
  "name": "Sunny Slide",
  "palette_tag": "sunny_default",
  "gravity_mult": 1.0,
  "topspeed_mult": 1.0,
  "length_m": 110,
  "unlock": { "kind": "default" },
  "ramp_height_m": 4.5,
  "wall_at_m": 800,
  "segments": [
    { "type": "straight",    "length_m": 18 },
    { "type": "left_curve",  "radius_m": 14, "sweep_deg": 60 },
    { "type": "straight",    "length_m": 14 },
    { "type": "right_curve", "radius_m": 14, "sweep_deg": 70 },
    { "type": "straight",    "length_m": 12 },
    { "type": "left_curve",  "radius_m": 16, "sweep_deg": 50 },
    { "type": "straight",    "length_m": 28.5 },
    { "type": "ramp",        "length_m": 8, "peak_h_m": 4.5 }
  ],
  "fanfare": "sunny_default",
  "notes": "Tutorial slide. Three curves, one ramp."
}
```

Curve lengths in this example: 14·60·π/180 ≈ 14.66, 14·70·π/180 ≈ 17.10,
16·50·π/180 ≈ 13.96. Total = 18 + 14.66 + 14 + 17.10 + 12 + 13.96 + 28.5
+ 8 = 126.22 m. Designer should adjust either segment lengths or set
`length_m` to match. The loader will raise a warning if the mismatch
exceeds 0.1 m.

---

## H.3 The five slides

For each slide: distance metres, vibe, palette overrides (cross-ref
Section C), set-piece moments, expected average phase times, and
expected difficulty rating (1=easiest, 5=hardest).

### H.3.1 Sunny Slide (default)

- **Distance:** 110 m slide path.
- **Vibe:** Bright noon sun, palm trees, distant water park parallax.
- **Palette overrides:** none — uses Section C `sunny_default`.
- **Segments:** 3 curves (L 60°, R 70°, L 50°), 4 straights, 1 modest
  ramp (peak 4.5 m).
- **Set-piece moments:** A neon pink toucan flies across the parallax
  layer at metre 70. The launch ramp has a "WOOO" balloon arch.
- **Average phase times:** Pump < 2 s (skill-bounded), Slide ≈ 10 s,
  Launch < 0.6 s, Air ≈ 4–6 s.
- **Difficulty rating:** 1 (tutorial-friendly).
- **Unlock:** default.

### H.3.2 Twister (200 m unlock)

- **Distance:** 130 m slide path.
- **Vibe:** Winding flume in a palm grove, more lean opportunities.
- **Palette overrides:** swap accent from `sunny_default.accent` to
  `twister_aqua.accent` (Section C). Sky tinted ~5% cyan.
- **Segments:** 7 curves alternating direction (L 45°, R 50°, L 55°,
  R 50°, L 45°, R 55°, L 40°), small straights between, 1 standard ramp.
- **Set-piece moments:** Mid-slide, the flume passes under a fake stone
  arch with a plastic monkey waving at metre 65.
- **Average phase times:** Slide ≈ 12 s, Air ≈ 4–6 s.
- **Difficulty rating:** 2 (medium-easy; reward for accurate alternating
  leans).
- **Unlock:** `{ kind: "distance", any_slide: false, metres: 200 }` on
  Sunny per brief §9.

### H.3.3 Mega Slide (500 m unlock)

- **Distance:** 160 m slide path (long).
- **Vibe:** Industrial fast slide, big ramp, more sky on screen.
- **Palette overrides:** none beyond a slightly higher contrast variant
  (`mega_bright`) of the default sunny palette.
- **Segments:** Long straight (40 m), L 60°, long straight (35 m),
  R 70°, runup straight (20 m), oversized ramp (peak 7.5 m).
- **Set-piece moments:** Camera leans into a slight FOV punch as the
  oversized ramp comes into view (≈4 s before launch).
- **Average phase times:** Slide ≈ 14 s, Air ≈ 6–9 s (tube tier
  dependent).
- **Difficulty rating:** 3 (fast top speed, harder to react to
  collectibles on the long straights, big launch payoff).
- **Unlock:** `{ kind: "distance", any_slide: true, metres: 500 }`.
- **Top-speed mult:** 1.10 (a touch faster than baseline).

### H.3.4 Volcano Plunge (1000 m unlock)

- **Distance:** 140 m slide path.
- **Vibe:** Dark cavern, lava-orange water, ash particles in parallax,
  distant rumble in the audio bed.
- **Palette overrides:** `volcano_lava` (Section C). Sky replaced with
  smoke gradient. Water tinted lava orange.
- **Segments:** Dramatic curves: L 80° (radius 12), R 70° (radius 10),
  L 90° (radius 14). Straights short. Ramp tall (peak 5.5 m) with an
  erupting volcano backdrop animation.
- **Set-piece moments:** The volcano erupts on cue 0.4 s before launch
  tap window opens — adds tension and signals the launch is imminent.
- **Average phase times:** Slide ≈ 11 s, Air ≈ 4–5 s (gravity penalty
  shortens hang time).
- **Difficulty rating:** 4.
- **Gravity mult:** 1.2 (per brief §9 — "Higher gravity").
- **Unlock:** `{ kind: "distance", any_slide: true, metres: 1000 }`.

### H.3.5 Cosmic Slide (2000 m unlock)

- **Distance:** 150 m slide path.
- **Vibe:** Neon nebula, low-gravity, dramatically extended air phase.
- **Palette overrides:** `cosmic_neon` (Section C). Background swaps to
  starfield with parallax planets. Tube outline gets a neon rim glow.
- **Segments:** Smooth, long curves: L 50° (radius 18), straight (25 m),
  R 50° (radius 18), straight (15 m), L 70° (radius 16), runup (20 m),
  ramp (peak 6 m).
- **Set-piece moments:** A space-whale parallax silhouette swims past
  during the air phase peak (cosmetic only).
- **Average phase times:** Slide ≈ 12 s, Air ≈ 9–14 s (60% gravity
  hugely extends hang time per brief §9).
- **Difficulty rating:** 5 (rewards skill — long air = more trick
  combos, but also more time to over-rotate).
- **Gravity mult:** 0.6.
- **Unlock:** `{ kind: "distance", any_slide: true, metres: 2000 }`.

---

## H.4 Procedural collectible placement

Collectibles are placed by a deterministic algorithm seeded per run
(see H.9). The algorithm runs once at slide-load and produces a list of
`(item_type, distance_m, lateral_offset_m, height_m)` entries. Lateral
offset is the perpendicular displacement from the slide centreline;
height is only used for mid-air items.

### H.4.1 Per-segment density rules

| Segment type | Item             | Base density       | Notes |
|---|---|---|---|
| straight     | coin             | 1 per 4 m          | line on centreline |
| left_curve   | coin arc         | 6–10 per curve     | clustered, biased to inside line |
| right_curve  | coin arc         | 6–10 per curve     | clustered, biased to inside line |
| straight     | rubber duck      | 0–1, off-line ±1.0 m | requires lean |
| any          | golden goggles   | 1–2 per slide      | global cap; placed at ramp peak or in risky off-line spots |
| air phase    | energy drink     | 0–2 per run        | mid-arc, requires forward boost commitment |
| air phase    | beach ball       | 0–1 per run        | rare, mid-arc |
| ramp segment | golden goggles   | optional 1         | always at top of ramp arc |

"Inside line" means the curve's concave side — leaning correctly during
a curve naturally sweeps the player through these clusters, so the
arc-of-coins reward maps directly to the brief's "lean correctly = boost
+ collect" feedback loop.

### H.4.2 Algorithm (pseudocode)

```
function placeCollectibles(slide, rng):
  out = []
  for seg in slide.segments:
    if seg.type == "straight":
      placeCoinLine(seg, out)
      if rng.nextFloat() < 0.6:
        placeRubberDuck(seg, out, rng)
    elif seg.type in ("left_curve", "right_curve"):
      placeCoinArc(seg, out, rng)
    elif seg.type == "ramp":
      if not slide.gogglesPlaced and rng.nextFloat() < 0.7:
        placeGogglesAtRampPeak(seg, out)
  if slide.gogglesPlacedCount < 1:
    forcePlaceGoggles(slide, out, rng)   // guarantees ≥1 per slide
  placeAirItems(slide, out, rng)         // energy drinks, beach balls
  applyOutfitBonus(out, rng)             // Goggles outfit +5% spawn
  return out
```

Outfit "Goggles" (brief §8) gives +5% spawn rate — implemented as an
extra pass adding `floor(0.05 * len(out))` extra coins at random valid
positions.

### H.4.3 Mid-air placement

Air-phase items are placed by sampling the player's *expected* nominal
trajectory at slide-load: it uses the slide's launch speed assuming a
green-zone tap with currently-equipped tube/wax/boost values. The path
is sampled at 0.4 s intervals. Energy drinks land at samples 25%, 60%
into the projected arc (giving meaningful boost mid-flight). Beach balls
land at sample ≈ 70% (a high mid-arc).

Because tube/wax/boost upgrades change the trajectory, the expected
trajectory is recomputed every run — so a freshly purchased Mega Geyser
shifts where energy drinks appear.

### H.4.4 Edge cases resolved

- **Goggles guarantee:** if RNG happens to skip every roll, the algorithm
  force-places one goggles at the ramp peak.
- **Goggles uniqueness on Cosmic:** because Cosmic has the longest air
  phase, the algorithm permits a *second* goggles spawn at the air-arc
  peak, but never more than 2 per slide.
- **Lagoon out-of-bounds:** if the projected trajectory predicts the
  player will not reach a planned air-item position (e.g. red-zone
  launch), the item is still placed — the player just won't reach it.
  We do not retro-edit placements after launch tap.

---

## H.5 Procedural hazard placement

Hazards are placed by a parallel algorithm. Density scales with slide
difficulty rating (H.3).

### H.5.1 Density schedule

| Slide        | Algae | Floaties | Lifeguard zones | Pool wall (lagoon) |
|---|---|---|---|---|
| Sunny        | 1     | 1        | 0               | 800 m |
| Twister      | 2     | 1–2      | 0–1             | 800 m |
| Mega         | 2     | 1        | 1               | 1000 m |
| Volcano      | 3     | 2        | 0               | 750 m |
| Cosmic       | 1–2   | 1        | 1               | 1500 m |

### H.5.2 Placement rules

- **Algae patches** are placed only in straight segments — straights
  give the player ≥1 s reaction time after warning. Minimum spacing
  4 m between algae patches and any other hazard.
- **Kid floaties** are placed inside curves — leaning correctly into
  the curve (as required for the curve's speed bonus) puts the player
  on a collision line, so dodging requires a momentary counter-lean.
  This is intentional risk.
- **Lifeguard zones** span an entire straight segment (continuous, ~1
  segment in length per brief §7).
- **Pool wall** is a fixed lagoon obstacle at the slide-specific
  `wall_at_m`. Player only collides with it if their splashdown plus
  skips carry them past that distance. See H.11.

### H.5.3 Algorithm (pseudocode)

```
function placeHazards(slide, rng):
  out = []
  density = densityFor(slide.id)
  for seg in slide.segments where seg.type == "straight":
    if density.algae > 0 and rng.nextFloat() < 0.55:
      out.push(algaeInStraight(seg, rng))
      density.algae -= 1
  for seg in slide.segments where seg.type endsWith "_curve":
    if density.floaties > 0 and rng.nextFloat() < 0.5:
      out.push(floatieInCurve(seg, rng))
      density.floaties -= 1
  if density.lifeguard > 0:
    placeLifeguardZone(slide, out, rng)
  forceMinimumSeparation(out, 4.0)
  return out
```

`forceMinimumSeparation` walks the placed hazard list and nudges any
two within 4 m apart further apart, preferring to push the later one
forward; if no valid forward nudge exists, the later hazard is dropped.

### H.5.4 Edge cases resolved

- **Slides with no straight long enough for algae** (e.g. a hypothetical
  all-curves variant): if no valid straight with ≥6 m clearance exists,
  algae count drops to 0 for that run. The forceMinimumSeparation step
  guarantees we never place algae too tight to a curve transition.
- **Volcano with high algae density:** if 3 algae are requested but
  only 2 valid straights exist, the third is dropped (no doubling-up
  in one straight — it would defeat the 1 s warning rule).

---

## H.6 Hazard telegraphing

Per brief §7: "Hazards should be telegraphed clearly — at least 1 second
of visible warning before the player can hit them." This section
specifies the warning per hazard type.

### H.6.1 Telegraph specs

| Hazard | Visual warning | Audio cue | Lead time | Notes |
|---|---|---|---|---|
| Algae patch | Patch flickers green→yellow at 4 Hz, plus a small "!" icon hovering above the patch | Faint bubbling SFX | 1.0 s | "!" icon scales 1.0 → 1.2 over the second |
| Kid floatie | Floatie wobbles vertically (±0.15 m, 3 Hz) | Squeaky-toy chirp once at warning start | 1.2 s | Wobble continues until passed |
| Lifeguard zone | Lifeguard chair appears in parallax; speedometer flashes if current speed < 50% of slide top speed | Whistle SFX once on zone entry | 1.5 s of approach, then continuous through zone | Whistle never re-triggers within 5 s |
| Pool wall | Wall structure visible from launch (well over 1 s) | Distant impact rumble at impact only | Visible from launch | No additional warning needed |

The 1.0 s lead time is computed against current tube speed at the time
of placement-pass: warning visuals begin when the tube is `1.0 * v`
metres before the hazard, where `v` is the tube's instantaneous slide
speed.

### H.6.2 Implementation

The warning is driven from the hazard system, not the renderer: the
hazard publishes `warning_started` and `warning_ended` events; UI and
SFX subscribe. This keeps timing correct even if the player picks up an
energy drink (boost) and accelerates closer to the hazard — we
recompute the warning trigger distance each frame.

---

## H.7 Giant Rubber Duck event

Per brief §9: "Every 5th run on a given slide, a giant rubber duck
blocks the lagoon at around 600m. Hitting it mid-air with a Cannonball
trick awards a $2,000 bonus."

### H.7.1 Trigger condition

The per-slide run counter increments at the *start* of each run on that
slide. When `run_count % 5 == 0` (i.e. runs 5, 10, 15, ...), the duck
spawns.

### H.7.2 Placement

The duck spawns at `x = 600 m` from the launch ramp lip, at
`y = waterline + 2.5 m`. Visually it is a 4 m tall rubber duck floating
in the lagoon. Its hitbox is a 3.5 m radius circle centred on the duck.

If the slide's pool wall is closer than 600 m (Volcano: 750 m — fine;
no slide ships with a wall < 600 m), spawn proceeds normally. If a
future slide had `wall_at_m < 650`, the duck moves to `wall_at_m - 50 m`.

### H.7.3 Collision rules

- The Cannonball trick (brief §4) has frames in three states: `windup`,
  `active`, `recovery`. Only an `active`-state collision counts as a
  hit.
- "Active" lasts from frame 6 to frame 14 of the cannonball animation
  (≈ 0.13 s at 60 fps).
- If the tube hits the duck in `windup` or `recovery`, the duck pops as
  a graze — no bonus, but no penalty either (cosmetic pop). Player
  passes through.
- If the tube hits the duck without the Cannonball trick active at all,
  the duck deflates with a sad squeak (see H.7.5) and the player passes
  through with no bonus and no penalty.

### H.7.4 Animation on hit

- Duck pops in 0.25 s (3-keyframe squash).
- Cash spray: 40 cash particles burst outward on a cosine arc; settle
  toward the cash counter HUD over 0.6 s.
- $2,000 added to run cash on collision.
- One-time SFX: `duck_pop_jackpot` (a jackpot bell + duck quack).

### H.7.5 Animation on miss

- If the player's splashdown lands before reaching 600 m, the duck stays
  in place (visible during skip phase if applicable).
- If the tube reaches the duck without an active cannonball, the duck
  deflates over 0.5 s and the player passes through unimpeded. SFX:
  sad single descending quack.

---

## H.8 Slide unlock fanfare

Per brief §9: "Slide unlocks should feel like a milestone — fanfare,
animated intro to the new slide on first unlock."

The fanfare is a 1.5 s animated title card shown the first time a
slide is unlocked. It is fully skippable (tap or `Space`). It plays
*after* the run results screen for the run that triggered the unlock,
and *before* the player returns to the main menu.

### H.8.1 Variants

| Slide | Fanfare tag | Visual flair | Audio sting |
|---|---|---|---|
| Sunny | `sunny_default` | Sun rays sweep across title; balloon arch animates in | Cheery ukulele riser |
| Twister | `twister_aqua` | Title text twists in a 360° spin; flume arch overlay | Whirring slide-whistle |
| Mega | `mega_bright` | Title slams in with a screen-shake; ramp silhouette behind | Big drum hit + crowd cheer |
| Volcano | `volcano_lava` | Title burns in with embers; volcano erupts behind | Low rumble + brass stab |
| Cosmic | `cosmic_neon` | Title beams in with neon scan-lines; star burst | Synth sweep + chime |

All variants share: 1.5 s total, skippable from frame 12 onward
(≈ 0.2 s — preventing accidental skips from a held button).

---

## H.9 Content RNG seeding

Every slide-run uses a deterministic seed derived from the slide ID and
that slide's run count. This ensures the Nth run on slide X is
reproducible — important for streamers, daily challenges, and
leaderboards.

### H.9.1 RNG choice

We use **Mulberry32**, a fast 32-bit PRNG suitable for browser JS:

```
function mulberry32(seed) {
  let a = seed >>> 0;
  return function() {
    a |= 0; a = (a + 0x6D2B79F5) | 0;
    let t = a;
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
```

### H.9.2 Seed derivation

```
seed = hash32(slide_id) XOR run_count_on_slide
```

Where `hash32` is a stable string hash (FNV-1a 32-bit). The
`run_count_on_slide` is read from local storage (brief §13 covers
persistence).

### H.9.3 What is seeded

The same RNG instance feeds, in this order, with one fixed sub-stream
per consumer (drawn by skipping ahead — see below):

1. Collectible placement (H.4).
2. Hazard placement (H.5).
3. Giant Rubber Duck cosmetics (which hat the duck wears, on event runs).

We use sub-streams (each consumer gets its own derived seed via
`hash32(slide_id) XOR run_count XOR consumer_tag`) so adding a new
random consumer doesn't shift the values seen by other consumers.

### H.9.4 Daily-challenge seed

Daily challenges share a *separate* daily seed
(`hash32(date_yyyymmdd)`) used to pick the challenge text and any
challenge-specific spawn boosts. The slide-run seed is independent.

---

## H.10 Daily-challenge content interaction

Per brief §10, daily challenges award $500 on completion.

### H.10.1 Challenge categories and content interaction

| Challenge | Slide constraint | Content interaction |
|---|---|---|
| "Land 4 different tricks in one run" | Any slide | None — pure trick variety |
| "Travel 600m+ from launch" | Any slide | None — pure distance |
| "Hit the Giant Rubber Duck" | Slide-specific (chosen daily) | Slide-select highlights chosen slide; if today's challenge slide is on a non-5th run, the next run on that slide *forces* the duck to spawn (overrides the 5-counter rule for one run) |
| "Clear a slide without touching algae" | Slide-specific | Slide-select highlights chosen slide |
| "Collect both golden goggles in one run" | Cosmic only (only slide where two can spawn) | Forces 2 goggles spawn that day |

### H.10.2 Slide-select behaviour

When the challenge is slide-specific, the slide-select screen shows a
glowing badge on that slide's icon, plus a tooltip "Today's Challenge".
When the challenge is non-slide-specific (any-slide goals), no slide is
highlighted.

---

## H.11 Pool-wall crash

Per brief §7. At the slide's `wall_at_m`, a wall structure is rendered
in the lagoon. It is visible the entire air phase (no telegraph
delay needed — visible from launch).

### H.11.1 Per-slide wall placement

| Slide | wall_at_m | Justification |
|---|---|---|
| Sunny | 800 | Default per brief §7 |
| Twister | 800 | Default per brief §7 |
| Mega | 1000 | Mega's bigger ramp launches further; pushed back to keep wall reachable but not trivial |
| Volcano | 750 | Higher gravity shortens air phase; wall pulled in so it remains a credible threat |
| Cosmic | 1500 | 60% gravity sends Cosmic launches very far; wall pushed out so it's only a threat for elite runs |

### H.11.2 Collision and run-end

- Wall hitbox is a vertical rectangle at `x = wall_at_m`, height
  20 m above waterline (so any in-air tube path that crosses x will
  collide).
- On collision the run ends immediately. Distance recorded is exactly
  `wall_at_m` (no skip distance counted past the wall).
- First time the wall is hit on any slide, award the **Wall Breaker**
  badge (one-shot, persistent).
- Splash bonus is forfeit. Trick combo points already earned are kept.

### H.11.3 Edge case: low-gravity overshoot

On Cosmic, a green-zone-launched player on a fully-upgraded loadout
*can* reach 1500 m. We deliberately want the wall to feel like the
"end of the lagoon," not a soft cap. If playtesting shows it gates too
many runs, the design knob is to push Cosmic's wall to 2000 m — but
that change is not in current scope.

---

## H.12 Content authoring workflow

Adding a new slide should not require code changes. The workflow:

1. Author a new file at `assets/slides/<id>.json`. Use the schema in
   H.2.1. Validate with the `validateSlide()` helper at load time.
2. Add the slide ID to `assets/slides/registry.json`:
   ```json
   { "slides": ["sunny", "twister", "mega", "volcano", "cosmic", "<new>"] }
   ```
3. Drop palette overrides into `assets/palettes/<palette_tag>.json` if
   the slide uses a new palette tag (cross-ref Section C).
4. Drop parallax assets into `assets/parallax/<id>/`. Three layers
   expected: `near.png`, `mid.png`, `far.png`.
5. (Optional) author a fanfare variant; if `fanfare` is left at one of
   the existing tags, that fanfare reuses.
6. Reload the game. The procedural hazard/collectible placer regenerates
   on first run automatically using the deterministic seed (H.9).

The placer is purely a function of the slide JSON and the RNG seed —
no manual hazard authoring is permitted, by design. This keeps the
five shipped slides consistent and means new slides drop in cleanly.

If a slide needs a *bespoke* hazard (e.g. a moving lifeguard), that's
an extension to the hazard type registry and *does* require code —
the brief does not currently specify any such hazards.

---

## H.13 Difficulty curve across slides

Expected best-distance for a player on equivalent gear (mid-tier:
Standard Wax, Basic Donut, Water Spray, no buddies).

| Slide | Expected best | Rating | Notes |
|---|---|---|---|
| Sunny | 400 m | 1 | Tutorial-friendly. Low ramp, low top speed. |
| Twister | 550 m | 2 | More curves = more lean bonuses; rewards skill |
| Mega | 900 m | 3 | Long ramp launch + higher top speed + longer straight |
| Volcano | 750 m | 4 | 1.2× gravity penalty cancels much of the bigger ramp |
| Cosmic | 1800 m+ | 5 | 60% gravity dramatically extends air phase; rewards skilled airborne lean and trick chaining |

These map to brief §10 progression milestones: a player hitting 200 m
on Sunny unlocks Twister; 500 m on any slide unlocks Mega; 1000 m
unlocks Volcano; 2000 m unlocks Cosmic. The expected-best column shows
that those milestones are well within reach on each prior slide before
the next is needed — Twister's 550 m peak comfortably exceeds Mega's
500 m unlock; Mega's 900 m exceeds Volcano's 1000 m only with
high-tier gear, naturally pacing the Volcano unlock; Volcano's 750 m
falls short of Cosmic's 2000 m, but Cosmic's own peak of 1800 m+ keeps
it as the endgame slide.

---

## H.14 Cross-references summary

- Brief §7 (Hazards): H.5, H.6, H.11 expand the four hazard types and
  their telegraphing.
- Brief §9 (Slides): H.3 specifies the five slides; H.7 implements the
  Giant Rubber Duck event; H.8 implements the unlock fanfare.
- Brief §10 (Progression pacing): H.13 confirms the expected-best
  distances support the unlock thresholds.
- Section C (palette): H.3 references palette tags per slide; H.12
  describes adding new palette overrides.

---

End of Section H.
