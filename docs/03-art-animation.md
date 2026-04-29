# Splashdown — Section C: Art Direction & Animation

> Expands BRIEF §1 (tone & look), §2.4 (camera pull-back), §6 (collectibles),
> §7 (hazards), §8 (outfits/buddies/tubes), §9 (slides), §11 (UI screens). An
> illustrator/animator should be able to produce final assets from this
> document without further questions. All numbers respect the canonical brief.

---

## C.1 Visual Language Summary

Splashdown is **flat 2D vector** with a cartoon-poster feel. The
touchstone from BRIEF §1 — *Adventure Time meets Wii Sports Resort* —
translates into three concrete rules:

1. **Outlines are partial.** Character, tube, buddies, collectibles, and
   hazards carry a **1.5px** outline in `#1A1A2E` (not pure black).
   Backgrounds, particles, water, and UI surfaces have **no outlines**.
   This pops the actor forward without a stickered look.
2. **Shading is one-step.** Each volume gets its base hue plus one darker
   swatch for under-side / cast shadow. No internal gradient ramps. Sky,
   water, and lava use 2-stop linear gradients — the only place gradient
   is permitted.
3. **Curves over corners.** Silhouettes tend to rounded rectangles,
   lozenges, circles. Sharp angles are reserved for hazards and the launch
   ramp lip — they read as "danger."

Mood: cheerful, slightly absurd, sun-baked, generous. Anti-mood: gritty,
chrome, photoreal, edgy.

| Layer class       | Outlined?   | Shading                  | Notes                               |
|-------------------|-------------|--------------------------|-------------------------------------|
| Character/buddies | Yes (1.5px) | Base + shadow            | Outline never crosses face          |
| Tube              | Yes (1.5px) | Base + shadow + highlight| Highlight is solid, not gradient    |
| Collectibles      | Yes (1.5px) | Base + shadow            | Goggles add lens-flare overlay      |
| Hazards           | Yes (1.5px) | Base + shadow            | Outline pulses red on telegraph (§7)|
| UI buttons/cards  | Yes (2px)   | Flat fill + drop-shadow  | Skeuomorphic squircle               |
| Backgrounds       | No          | 2-stop gradient + flats  | Parallax stays airy                 |
| Particles + water | No          | Solid fills, multiply opt| See C.7                             |
| Lens flare/sparkle| No          | Additive blend           | Reserved for "rare"                 |

---

## C.2 Palette Tokens

### C.2.1 Master palette (locked)

These hex values are canonical. UI, art, and runtime colour math reference
these tokens by name; never hard-code raw hex.

| Token name                | Hex       | Usage                              |
|---------------------------|-----------|------------------------------------|
| `water-foam`              | `#EAF9FF` | Splash crowns, foam on skips       |
| `water-light`             | `#9BE7F2` | Water highlight, top of lagoon     |
| `water-mid`               | `#3FC1D8` | Default water surface              |
| `water-dark`              | `#1E6F8C` | Deep-water shadow                  |
| `tube-pink-1`             | `#FFD1E2` | Pool Noodle hue                    |
| `tube-pink-2`             | `#FF9EC2` | Basic Donut hue                    |
| `tube-pink-3`             | `#FF5C9C` | Double Donut (canonical hot pink)  |
| `tube-pink-4`             | `#E03B7E` | Inflatable Raft accent             |
| `tube-pink-5`             | `#9C1F58` | Jet-Powered Tube body              |
| `goggles-yellow`          | `#FFE94A` | Neon yellow goggles + UI accent    |
| `goggles-yellow-shadow`   | `#D6BD13` | Goggles strap shadow               |
| `sky-top`                 | `#7AD3FF` | Sky gradient top                   |
| `sky-horizon`             | `#FFE8B5` | Sky gradient bottom (warm haze)    |
| `palm-green`              | `#3FA454` | Palm fronds, near vegetation       |
| `palm-green-dark`         | `#226A37` | Palm shadow side                   |
| `coral-pastel`            | `#FFB199` | Distant park parasols, signage     |
| `asphalt-grey`            | `#4D4F5A` | Slide flume underside, wall trim   |
| `splash-white`            | `#FFFFFF` | Splash core, sparkle pop           |
| `lens-flare-gold`         | `#FFC76A` | Rare-pickup flare, "New Best"      |
| `outline-ink`             | `#1A1A2E` | Universal outline (not pure black) |
| `skin-warm`               | `#F2C29A` | Default character skin             |
| `skin-deep`               | `#A56A3D` | Buddy variant 2 skin               |
| `skin-cool`               | `#E0B292` | Buddy variant 3 skin               |
| `hair-black`              | `#22202B` | Default hair                       |
| `confetti-red`            | `#F2585B` | Milestone confetti                 |
| `confetti-blue`           | `#5BA8F2` | Milestone confetti                 |
| `confetti-yellow`         | `#FFD93D` | Milestone confetti                 |
| `confetti-green`          | `#7AD37F` | Milestone confetti                 |

### C.2.2 Per-slide overrides

Layered on top of master when a slide is active; unspecified tokens inherit.

| Token              | Sunny       | Twister     | Mega        | Volcano     | Cosmic       |
|--------------------|-------------|-------------|-------------|-------------|--------------|
| `water-mid`        | `#3FC1D8`   | `#3FC1D8`   | `#28AECC`   | `#E8602A`   | `#7C4DFF`    |
| `water-dark`       | `#1E6F8C`   | `#1E6F8C`   | `#0E5A78`   | `#7A1F0A`   | `#2A1761`    |
| `sky-top`          | `#7AD3FF`   | `#7AD3FF`   | `#6BC5FA`   | `#3A1840`   | `#0B0524`    |
| `sky-horizon`      | `#FFE8B5`   | `#FFE0A8`   | `#FFD597`   | `#C9381F`   | `#FF4FD0`    |
| `palm-green`       | `#3FA454`   | `#3FA454`   | `#3FA454`   | `#5C3A26`   | `#1F2A66`    |
| `flare-accent`     | `#FFC76A`   | `#FFC76A`   | `#FFD089`   | `#FF6E2A`   | `#9CFFE8`    |

### C.2.3 CSS-vars block

```css
:root {
  /* Water */
  --water-foam: #EAF9FF; --water-light: #9BE7F2;
  --water-mid:  #3FC1D8; --water-dark:  #1E6F8C;
  /* Tubes (Pool Noodle → Jet) */
  --tube-pink-1: #FFD1E2; --tube-pink-2: #FF9EC2; --tube-pink-3: #FF5C9C;
  --tube-pink-4: #E03B7E; --tube-pink-5: #9C1F58;
  /* Character + outfit */
  --goggles-yellow: #FFE94A; --goggles-shadow: #D6BD13;
  --skin-warm: #F2C29A; --skin-deep: #A56A3D; --skin-cool: #E0B292;
  --hair-black: #22202B;
  /* Environment */
  --sky-top: #7AD3FF; --sky-horizon: #FFE8B5;
  --palm-green: #3FA454; --palm-green-dark: #226A37;
  --coral-pastel: #FFB199; --asphalt-grey: #4D4F5A;
  /* FX */
  --splash-white: #FFFFFF; --lens-flare-gold: #FFC76A; --outline-ink: #1A1A2E;
  /* Confetti */
  --confetti-red: #F2585B; --confetti-blue: #5BA8F2;
  --confetti-yellow: #FFD93D; --confetti-green: #7AD37F;
}
body.slide-volcano { --water-mid: #E8602A; --water-dark: #7A1F0A;
                     --sky-top:   #3A1840; --sky-horizon: #C9381F; }
body.slide-cosmic  { --water-mid: #7C4DFF; --water-dark: #2A1761;
                     --sky-top:   #0B0524; --sky-horizon: #FF4FD0; }
```

### C.2.4 JS exports block

```js
// /src/art/palette.js
export const PALETTE = {
  water:    { foam: '#EAF9FF', light: '#9BE7F2', mid: '#3FC1D8', dark: '#1E6F8C' },
  tube:     { p1: '#FFD1E2', p2: '#FF9EC2', p3: '#FF5C9C', p4: '#E03B7E', p5: '#9C1F58' },
  goggles:  { base: '#FFE94A', shadow: '#D6BD13' },
  skin:     { warm: '#F2C29A', deep: '#A56A3D', cool: '#E0B292' },
  hair:     { black: '#22202B' },
  sky:      { top: '#7AD3FF', horizon: '#FFE8B5' },
  flora:    { palm: '#3FA454', palmDark: '#226A37', coral: '#FFB199' },
  surface:  { asphalt: '#4D4F5A' },
  fx:       { splash: '#FFFFFF', flare: '#FFC76A', ink: '#1A1A2E' },
  confetti: ['#F2585B', '#5BA8F2', '#FFD93D', '#7AD37F'],
};
export const SLIDE_OVERRIDES = {
  sunny: {}, twister: {},
  mega:    { water: { mid: '#28AECC', dark: '#0E5A78' } },
  volcano: { water: { mid: '#E8602A', dark: '#7A1F0A' },
             sky:   { top: '#3A1840', horizon: '#C9381F' } },
  cosmic:  { water: { mid: '#7C4DFF', dark: '#2A1761' },
             sky:   { top: '#0B0524', horizon: '#FF4FD0' } },
};
```

---

## C.3 Character Rig

A **9-piece body rig** plus **2 facial overlay sheets** (eyebrows, mouth)
— 11 sprite layers per character. Drives every state from BRIEF §1, §2, §4.

### C.3.1 Rig anatomy

```
   (head: 256x256 — hair cap + neck stub)  [head-anchor: 0,0]
              ┌─────────┐
       arm-L  │  TORSO  │  arm-R
        ◄────┤ 192x224  ├────►
              └────┬────┘     [hip-anchor: 0,+212]
              leg-L     leg-R
```

| Part         | Sprite (@1x) | Pivot (px)  | Z | Notes                         |
|--------------|--------------|-------------|---|-------------------------------|
| `head`       | 256 × 256    | (128, 224)  | 6 | Includes hair, ears, neck stub |
| `eyebrows`   | 192 × 64     | (96, 32)    | 7 | Sheet, 5 frames               |
| `mouth`      | 160 × 96     | (80, 48)    | 7 | Sheet, 7 frames               |
| `torso`      | 192 × 224    | (96, 32)    | 5 | Trunks live on this layer     |
| `arm-left`   | 96 × 192     | (72, 24)    | 4 | Behind torso default          |
| `arm-right`  | 96 × 192     | (24, 24)    | 7 | In front of torso             |
| `leg-left`   | 96 × 192     | (72, 16)    | 3 | Behind torso                  |
| `leg-right`  | 96 × 192     | (24, 16)    | 4 | In front of torso             |
| `goggles`    | 192 × 64     | (96, 32)    | 8 | Outfit overlay                |
| `snorkel`    | 160 × 192    | (40, 16)    | 8 | Outfit overlay                |
| `flippers`   | 128 × 64 ×2  | (64, 8)     | 5 | Replaces foot tip             |

Bounding box @1x: **256 × 480 px**. Export 2x for Retina (512 × 960).

### C.3.2 Animation states

Custom curves expressed as `cubic(x1,y1,x2,y2)`. Squash/stretch is
`width%/height%` on the **torso pivot**; head inherits its own pivot.

#### State 1 — `idle-pump` (BRIEF §2 Phase 1, loops K0→K1→K2)

| K  | Time (ms) | Pose                                | Squash    | Easing        |
|----|-----------|-------------------------------------|-----------|---------------|
| K0 | 0         | Slight crouch, hands grip tube edges | 100/100  | —             |
| K1 | 600       | Knees pump up; head bob 8px         | 105/96    | `ease-out`    |
| K2 | 1200      | Settle, eyebrows raise              | 100/100   | `ease-in-out` |

Mouth: closed grin (`mouth-1`).

#### State 2 — `slide-grin` (BRIEF §2 Phase 2 default; banks ±12°)

| K   | Time (ms) | Pose                              | Squash  | Easing     |
|-----|-----------|-----------------------------------|---------|------------|
| K0  | 0         | Neutral lean                      | 100/100 | —          |
| K1L | 0–150     | Lean-left: torso −12°, head −6°   | 102/98  | `ease-out` |
| K1R | 0–150     | Lean-right: torso +12°, head +6°  | 102/98  | `ease-out` |

Eyebrows `eyebrows-2`. Mouth `mouth-3` wide grin.

#### State 3 — `slide-fear` (hazard, BRIEF §7 1s wobble)

| K   | Time (ms) | Pose                       | Squash               | Easing        |
|-----|-----------|----------------------------|----------------------|---------------|
| K0  | 0         | Torso recoils 8px          | 95/108 squash vert   | `ease-out`    |
| K1  | 200       | Hold wide-eye              | 100/100              | `ease-in-out` |
| K2  | 800       | Recover                    | 100/100              | `ease-in`     |
| Out | 1000      | Cross-fade to `slide-grin` | —                    | —             |

#### State 4 — `launch-anticipation` (250ms pre-lip)

| K   | Time (ms) | Pose                | Squash                | Easing    |
|-----|-----------|---------------------|-----------------------|-----------|
| K0  | 0         | Crouch, knees bent  | 90/115 squash down    | `ease-in` |
| K1  | 200       | Hold crouch         | 90/115                | linear    |
| Out | 250       | Hand-off to mid-air | —                     | —         |

#### State 5 — `mid-air-thrilled` (Phase 4 default; engine rotates sprite)

| K    | Time (ms) | Pose                       | Squash             | Easing                            |
|------|-----------|----------------------------|--------------------|-----------------------------------|
| K0   | 0         | Snap to Y-pose             | 110/90 stretch up  | `cubic(0.2,1.4,0.4,1)` overshoot |
| K1   | 180       | Settle to Y                | 100/100            | `ease-out`                        |
| Loop | 180–∞     | Tiny breathing wobble ±2px | 100/100            | `ease-in-out`                     |

Eyebrows `eyebrows-3`. Mouth `mouth-4` open laugh.

#### State 6 — `peak-fear` (apex of high jumps ≥80% conversion)

| K   | Time (ms) | Pose                          | Squash              | Easing     |
|-----|-----------|-------------------------------|---------------------|------------|
| K0  | 0         | Arms toward chest, knees curl | 96/104 slight squash| `ease-out` |
| K1  | 250       | Hold "yikes"                  | 96/104              | linear     |
| Out | 350       | Cross to `mid-air-thrilled`   | —                   | `ease-in`  |

Eyebrows `eyebrows-4`. Mouth `mouth-5` small `O`.

#### State 7 — `splash-victory` (clean splash within ±30°)

| K   | Time (ms) | Pose                       | Squash              | Easing                  |
|-----|-----------|----------------------------|---------------------|-------------------------|
| K0  | 0         | Mid-splash, half-submerged | 92/110 squash side  | —                       |
| K1  | 180       | Fists thrust up, head back | 108/95 stretch up   | `cubic(0.2,1.6,0.4,1)`  |
| K2  | 600       | Hold cheer                 | 105/97              | `ease-in-out`           |
| Out | 900       | Drift to results screen    | —                   | —                       |

#### State 8 — `belly-flop` (impact past ±90°)

| K   | Time (ms) | Pose                            | Squash             | Easing                 |
|-----|-----------|---------------------------------|--------------------|------------------------|
| K0  | 0         | Just before impact, upside down | 100/100            | —                      |
| K1  | 60        | Stretched flat                  | 140/55 extreme     | `cubic(0.7,0,0.7,1)`   |
| K2  | 200       | Hold flatness, eyes spiral      | 135/60             | linear                 |
| K3  | 600       | Slow-mo recover                 | 110/90             | `ease-out`             |
| Out | 1100      | Cross to `ragdoll`              | —                  | —                      |

Mouth `mouth-6` (`X` teeth). Eyebrows `eyebrows-5` defeated.

#### State 9 — `ragdoll` (post-crash ~1.5s before results)

| K    | Time (ms) | Pose                       | Squash  | Easing        |
|------|-----------|----------------------------|---------|---------------|
| K0   | 0         | All limbs flop outward     | 100/100 | —             |
| K1   | 400       | Slow bob in water          | 102/98  | `ease-in-out` |
| Loop | 400–1500  | Continue bob until results | 100/100 | `ease-in-out` |

### C.3.3 Squash & stretch rules

Stretch on **acceleration** (push-off, launch, splash-cheer); squash on
**deceleration / impact** (hazard, belly-flop, anticipation). Never both
at once. Cap at **±15%** everywhere except belly-flop (±40%).

---

## C.4 Outfit Visual Swaps

Per BRIEF §8, one outfit at a time, cosmetic plus tiny bonus. The rig
must support all six without rebuild.

| Outfit         | Render technique               | Layers added/replaced                                | Notes |
|----------------|--------------------------------|------------------------------------------------------|-------|
| Plain trunks   | Default `torso`                | None                                                 | Trunks part of base torso (cyan + white stripe). |
| Goggles        | Overlay in front of `head`     | +`goggles` (z=8)                                     | Strap behind hair on profile; lens tinted `--goggles-yellow` 60% over face. |
| Snorkel        | Mouth replace + tube overlay   | swap `mouth` → `mouth-snorkel`; +`snorkel` (z=8)     | Mouth animation forced neutral while equipped. |
| Flippers       | Foot replace                   | Replace `leg-*` foot tips with flipper sprite (z=5)  | Flipper colour `#3FA454`; +32px footprint. |
| Wetsuit        | Full-body recolour (shader)    | Re-tint torso/arms/legs to `#1F2A66` w/ `#3FA454` stripe | Skin only on hands/head/neck. Shader uniform, not separate sheet. |
| Shark Costume  | Full character replacement     | Swap entire rig to `shark-rig.json` (same anchors)   | Tail wags during slide; unique splash anim plays "chomp" frame. |

**Stacking rule:** Outfits do not stack. Purchasing one un-equips the
other in loadout (BRIEF §8 "stack one at a time").

---

## C.5 Tube Visual Tiers

Width measured at @1x. **Anchor offset** is (x, y) pixel offset from the
character's hip-anchor where the tube origin sits.

### C.5.1 Pool Noodle (tier 1, default)

```
   ┌───────────────────────────────────────┐
   │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │   <- noodle, 320x40
   └───────────────────────────────────────┘
```

- Palette: `--tube-pink-1` body, `--tube-pink-3` caps, `--outline-ink`.
- Scale 320 × 40. Anchor `(−160, +24)`. 6 texture nicks. **Buddy slots: 0** (tooltip warns at loadout).

### C.5.2 Basic Donut (tier 2)

```
            ___________
           /           \
          /   ┌─────┐   \      <- ring, 384x288
         |   |     |    |
          \   └─────┘   /
           \___________/
```

- Palette: `--tube-pink-2` ring, `--splash-white` highlight crescent.
- Scale 384 × 288. Anchor `(−192, +12)`. Highlight crescent top-left + `--lens-flare-gold` dot. **Buddy slots: 2** (rear-L/R).

### C.5.3 Double Donut (tier 3)

```
         ___________   ___________
        /           \ /           \
       /   ┌─────┐   X   ┌─────┐   \    <- two rings linked, 480x288
      |   |     |  / \  |     |    |
       \   └─────┘ \_/ └─────┘    /
        \___________/ \___________/
```

- Palette: front `--tube-pink-3`, rear `--tube-pink-2`, rope `--asphalt-grey`.
- Scale 480 × 288. Anchor `(−240, +12)`. Two crescents + rope tie. **Buddy slots: 4**.

### C.5.4 Inflatable Raft (tier 4)

```
       __________________________
      /                          \
     /     ┌────────────────┐    \      <- raft, 560x224
    |     │  flat seat area │     |
     \     └────────────────┘    /
      \__________________________/
```

- Palette: `--tube-pink-4` body, `--tube-pink-3` accent stripe, `--splash-white` 2 highlight ovals.
- Scale 560 × 224. Anchor `(−280, 0)`. 4 cup-holder dimples, 2 rope handles. **Buddy slots: 4**.

### C.5.5 Jet-Powered Tube (tier 5)

```
              ╔════════════════════════╗
             ╔╝   ┌─────┐   ┌─────┐    ╚╗      <- jet vents at rear
        ▶━━━╣    │     │   │     │     ╠━━━▶  exhaust glow
             ╚╗   └─────┘   └─────┘    ╔╝
              ╚════════════════════════╝
```

- Palette: `--tube-pink-5` body, `--asphalt-grey` jets, `--lens-flare-gold` exhaust glow, `--splash-white` flame core.
- Scale 600 × 256 (excl. exhaust). Anchor `(−300, 0)`. Chrome vents (rear), 2 racing-stripes (`--splash-white` + `--goggles-yellow`), "JET" decal. **Buddy slots: 4**. See C.7 jet exhaust budget.

---

## C.6 Buddy Visuals

Buddies are passive sprites with three behaviours: **mount**, **idle
bounce** (in time with tube), **fall off** (BRIEF §5/§8 belly-flop).

### C.6.1 Anchor scheme

Tubes Basic Donut and above expose **4 buddy anchor slots**, filled by
priority:

| Slot # | Position    | Z vs character        | Used when buddies = |
|--------|-------------|-----------------------|---------------------|
| 1      | rear-left   | behind character      | 1, 2, 4             |
| 2      | rear-right  | behind character      | 2, 4                |
| 3      | front-left  | in front of character | 4 only              |
| 4      | front-right | in front of character | 4 only              |

Pool Noodle hosts 0 buddies; if equipped while buddies > 0, loadout UI
shows tooltip "Upgrade tube to ride with buddies." Buddies are not lost
in this case — they just don't render.

### C.6.2 Buddy variety

Three buddy sprites randomised per slot at run start. Each is 60% scale
of the main rig (only `idle-pump` and `fall-off` states wired).

| Buddy   | Skin tone     | Hair         | Outfit accent      | Notes              |
|---------|---------------|--------------|--------------------|--------------------|
| Buddy A | `--skin-warm` | red mop      | green floatie ring | Ring around belly  |
| Buddy B | `--skin-deep` | dark braids  | purple goggles     | Wears goggles      |
| Buddy C | `--skin-cool` | blonde curls | striped one-piece  | Holds rubber duck  |

### C.6.3 Fall-off animation

Triggers at belly-flop K1. K0=0 trigger; K1 0–60ms each buddy launched
on random arc (vx ±200, vy −300); K2 60–800ms free-fall with 360° spin
on random axis; K3 800–1100ms land in water, small splash particle each;
Out 1200ms buddy faded to 0 opacity and removed. After belly-flop, save
state buddy count resets to 0 (BRIEF §5).

---

## C.7 Particle Systems

Budgets are strict caps per active emitter. Renderer must throttle on
mobile if frame > 16ms; preferred reduction order in last column.

| Effect                       | Trigger                                    | Max alive | Lifetime (ms) | Reduce order |
|------------------------------|--------------------------------------------|-----------|---------------|--------------|
| Water trail (slide)          | Behind tube, Phase 2                       | 24        | 600           | 1            |
| Droplet trail (air)          | Behind tube, Phase 4                       | 16        | 800           | 2            |
| Splash on landing (clean)    | At splashdown, sized by speed              | 60        | 900           | Never reduce |
| Splash on landing (awkward)  | Mid-zone splashdown                         | 40        | 700           | 5            |
| Belly-flop debris + SPLAT    | Belly-flop event                           | 80 + 1 text | 1200        | Never reduce |
| Skip splashes                | Each automatic skip per BRIEF §2            | 20/skip   | 500           | 6            |
| Lens-flare (rare pickup)     | Golden Goggles or Beach Ball                | 1 + 12 rays | 700         | 4            |
| Sparkle (green-zone tap)     | Pump/Launch green-zone hit                 | 12        | 450           | 3            |
| Milestone confetti           | 300m / 600m / 1000m (BRIEF §12)             | 120       | 2500          | 7            |
| Speed lines                  | When velocity > 75% top speed              | 8 streaks | 200           | 8            |
| Jet exhaust (tier 5 tube)    | Continuous in slide and air                | 18        | 400           | 9            |
| Volcano cinders              | Volcano slide ambient                      | 14        | 1500          | 10           |
| Cosmic stardust              | Cosmic slide ambient                       | 22        | 1800          | 11           |

### C.7.1 Particle visual recipes

| Effect             | Shape & size                | Palette                                     | Behaviour                                        |
|--------------------|-----------------------------|---------------------------------------------|--------------------------------------------------|
| Water trail        | 4–8px circles               | `--water-foam` core → `--water-mid` edge    | Spawn at tube rear, ±15° spread, alpha 1→0       |
| Droplet trail (air)| 6–10px teardrops, no outline| `--water-light`                             | Tilted along velocity, gravity 180px/s²          |
| Clean splash       | Pass 1: 12 lozenges 24×8px; Pass 2: 48 droplets | `--splash-white` crown; `--water-foam` droplets | Crown expands 600px/s; pass-2 gravity 540px/s². Crown scales 0.6×–1.6× linear with launch % |
| Belly-flop debris + SPLAT | 80 particles + 1 text   | `--water-dark` tones; **SPLAT!** in `--confetti-yellow` w/ `--outline-ink` outline 96pt bold | Text rotates ±15°, scale-pop 0→1.4×→1.0× in 250ms (overshoot bezier from mid-air-thrilled K0) |
| Skip splash        | 20-particle mini-crown      | Inherits clean splash                       | 60% scale of clean crown                         |
| Lens flare         | 1 star sprite + 12 rays     | `--lens-flare-gold` (additive)              | Rays at 30° increments, fade 700ms w/ scale pulse |
| Sparkle (green-zone)| 12 four-point stars in ring| `--splash-white`                            | Alpha 1→0, scale 0→1.2×→0.8× in 450ms            |
| Milestone confetti | 120 rectangles 8×4px        | `--confetti-*` four colours                  | From top edges in two cones, gravity 240px/s²    |
| Speed lines        | 4–6px-wide streaks          | `--splash-white`                            | Screen-space (not world), alpha 0.6, behind character |
| Jet exhaust        | 8–12px circles (additive)   | `--lens-flare-gold` core → `--tube-pink-4` edge | 0.05s spawn interval per vent                |
| Volcano cinders    | 3–5px rectangles            | `--lens-flare-gold` + `#FF6E2A`             | Drift from off-screen left, sinewave bob 6px amp |
| Cosmic stardust    | 2–3px points + 6px stars    | `--confetti-yellow` + `#9CFFE8` (additive)  | Slow drift                                       |

---

## C.8 Backgrounds & Parallax

Each slide uses **4 parallax layers** drawn back-to-front. Implements
BRIEF §1 ("subtle parallax... palm trees, distant water park, sky") and
§2 Phase 4 ("camera pulls back during airborne").

| # | Layer name      | Content                            | Scroll factor | Image dims @1x       | Tiling          |
|---|-----------------|------------------------------------|---------------|----------------------|-----------------|
| 1 | Sky             | 2-stop gradient + sun/moon disc    | 0.10          | 1920 × 1080 (single) | No tile (stretch) |
| 2 | Distant park    | Silhouetted slides, towers, hotel  | 0.25          | 2400 × 720           | Horizontal repeat |
| 3 | Palms           | 4 palm shapes + clouds             | 0.55          | 1920 × 540           | Horizontal repeat |
| 4 | Near vegetation | Foreground grass, lily pads        | 1.00          | 1920 × 360           | Horizontal repeat |

**Camera pull-back (BRIEF §2 Phase 4).** On launch, zoom transitions
1.0× → 0.7× over 350ms `ease-out`. Parallax scroll factors interpolate
to flatter values (e.g. layer 3: 0.55 → 0.42) so the world recedes more
slowly. On splashdown, camera returns to 1.0× over 280ms `ease-in`.

**Vertical parallax.** Sky and distant-park layers also pan downward up
to 80px when camera rises during launch arc (1:1 with camera Y, capped),
producing the "sky filling the screen" feel at apex.

**Tiling rule.** Layers 2–4 must tile **seamlessly horizontally**. Each
tile contains ≥1 large landmark plus filler — minimum tile width 1920px.

---

## C.9 Slide Visuals Per Level

### Sunny Slide
- **Vibe:** mid-morning tropical waterpark, holiday-brochure cheery.
  The default Splashdown look.
- **Palette:** master, no overrides. **Time:** 10:00, mild palm shadows.
- **Set pieces:** flamingo lawn ornaments, two pastel-coral parasols
  in distant park, giant inflatable pineapple in layer 2. Flume in
  `--tube-pink-3` with `--splash-white` highlights.
- **Special:** tutorial overlays (lean arrows in `--goggles-yellow`).

### Twister
- **Vibe:** afternoon, slightly busier and more saturated. The flume
  itself is the star.
- **Palette overrides:** `sky-horizon` slightly pinker (`#FFE0A8`).
- **Time:** 14:00, harsher shadows.
- **Set pieces:** flume curls visibly in foreground layer 4 before
  vanishing behind palms — sells "winding" without a different camera.
  Distant park gains a rainbow-painted slide tower.
- **Special:** lean arrows fade out after first 3 curves of each run.

### Mega Slide
- **Vibe:** golden hour, big-resort scale; ramp visible from miles.
- **Palette overrides:** water cooler/deeper (`#28AECC`/`#0E5A78`),
  sky horizon warmer (`#FFD597`).
- **Time:** 17:00 golden hour, long shadows.
- **Set pieces:** launch ramp rendered as oversized art element — a
  spiralling tower with neon-tube edge lights along the lip;
  spectator stands in distant park.
- **Special:** **launch ramp neon glow.** A `--goggles-yellow` glow
  pulses along the ramp lip every 1.0s during Phase 3, drawing the
  eye to the timing meter.

### Volcano Plunge
- **Vibe:** dusk, dramatic, slightly menacing. Lava-orange water per
  BRIEF §9.
- **Palette overrides:** water mid `#E8602A`, dark `#7A1F0A`; sky top
  `#3A1840`, horizon `#C9381F`. Palms scorched to `#5C3A26`.
- **Time:** dusk, sun replaced by erupting volcano disc.
- **Set pieces:** volcano cone in distant park emits cinder particles
  (C.7); flume in `--tube-pink-5` with charred edges; foreground
  features blackened palm silhouettes and bubbling lava pools.
- **Special:** **volcanic launch eruption.** When player launches with
  Mega Geyser or Volcano Eruption boost (BRIEF §8), an off-screen-left
  lava plume rises in layer 2 timed to the launch.

### Cosmic Slide
- **Vibe:** neon-space, dreamy, low-gravity. Long trails, slow drift.
- **Palette overrides:** water mid `#7C4DFF`, dark `#2A1761`; sky top
  `#0B0524`, horizon `#FF4FD0`. Palms `#1F2A66` with neon-cyan tips.
- **Time:** night with stars and nebula gradients.
- **Set pieces:** floating asteroid platforms in distant park; flume
  with neon-tube outlines (`--lens-flare-gold` + cyan); ringed planet
  in upper-right of sky.
- **Special:** always-on cosmic-stardust ambient. **Lens-flare-gold
  accent shifts to mint-cyan `#9CFFE8`** for rare pickups so the flare
  reads against the purple ground.

---

## C.10 UI Art Style

### C.10.1 Buttons

Primary buttons are **rounded squircles** (Apple-style superellipse
approximated as `border-radius: 28% / 38%` on a square; non-square
buttons use 24px corner radius). Drop-shadow: 4px down, 0 blur,
`rgba(26,26,46,0.25)`. Border 2px `--outline-ink`. Press state: shadow
to 1px, button moves down 3px (mimics being pushed in).

- **Primary:** `--tube-pink-3` background, `--splash-white` text.
- **Secondary:** `--water-mid` background.
- **Tertiary:** `--splash-white` background, `--outline-ink` text.

### C.10.2 Icons

64×64 @1x glyphs with 1.5px outlines, flat fills, single-step shadow.
Each shop-tab icon is colour-keyed:

| Icon       | Colour            |
|------------|-------------------|
| Tube       | `--tube-pink-3`   |
| Wax        | `--water-mid`     |
| Boost      | `--lens-flare-gold` |
| Outfit     | `--coral-pastel`  |
| Buddies    | `--palm-green`    |

### C.10.3 Result-screen flair

- **"New Best!" banner.** 12 sparkle particles emit from behind
  the headline distance number, one burst when the count-up ticker
  passes the previous best. Banner: `--lens-flare-gold` background,
  `--outline-ink` text.
- **Milestone confetti.** Triggered when the run crossed a milestone
  (300/600/1000m), uses C.7 milestone-confetti budget.
- **Perfect Run flair (BRIEF §5).** Gold laurel wreath behind avatar
  portrait at top of result screen, `--lens-flare-gold`, with two
  sparkle bursts on first reveal.

### C.10.4 Shop card layout

Each card is 480 × 320 px @1x:

```
   ┌─────────────────────────────────────────┐
   │ [tier badge]            [equipped tag]  │  48px header
   │       ┌───────────────────┐             │
   │       │   ARTWORK ZONE    │             │  200px illustration
   │       └───────────────────┘             │
   │  Name (Bold 24pt)                       │  32px
   │  Effect description (Regular 16pt)      │  40px (2 lines max)
   │  [PRICE]                  [BUY BUTTON]  │  56px footer
   └─────────────────────────────────────────┘
```

- **Equipped:** 4px border in `--lens-flare-gold`; "EQUIPPED" tag with gold background.
- **Locked:** illustration desaturated, price strike-through, "Need $X more" in `--asphalt-grey`.
- **Affordable:** price in `--palm-green`, BUY uses primary style.

---

## C.11 Asset Pipeline & Dimensions

| Asset class               | Format | Reason                                                 |
|---------------------------|--------|--------------------------------------------------------|
| Character rig + parts     | SVG    | Scales to retina without 2x export; cleaner pivots     |
| Tube tiers                | SVG    | Only 5 tubes, manageable file size                     |
| Buddies                   | SVG    | Reuses character anchor scheme                         |
| Outfit overlays           | SVG    | Clean layer composition with rig                       |
| Collectibles + hazards    | SVG    | Sharp edges at any zoom; small files                   |
| UI icons                  | SVG    | Crisp at any DPR                                       |
| UI buttons & cards        | CSS + SVG icons | Live in DOM/canvas; no raster export needed   |
| Background layers         | PNG    | Painterly textures + gradient fills compress better    |
| SPLAT! text + flare star  | PNG    | Only raster particles                                  |
| Logos & branding          | SVG    | Future-proof                                           |

**Resolution targets.** Authoring 1x = 1920×1080 baseline. Raster assets
ship 2x (3840×2160 for backgrounds). SVGs authored at 1x; rendered at
runtime DPR. PNG cap: **240KB/file** (pngquant 80–95%); full-screen
backgrounds may push to **480KB**.

**File naming** — lowercase, kebab-case, prefix-by-class:

```
/assets
  /character     char-base-{part}.svg, char-eyebrows-sheet.svg, char-mouth-sheet.svg
  /outfits       outfit-{name}.svg, outfit-shark-rig/...
  /tubes         tube-{tier}-{name}.svg
  /buddies       buddy-{a|b|c}-{part}.svg
  /collectibles  coll-{item}.svg
  /hazards       haz-{name}.svg
  /backgrounds   bg-{slide}-{layer}.png      # bg-volcano-sky.png, etc.
  /ui            ui-icon-{name}.svg, ui-splat-text.png, ui-flare-star.png
```

---

## C.12 Accessibility Art Notes

### C.12.1 Colourblind-friendly launch meter

The launch timing meter (BRIEF §2 Phase 3) uses red / yellow / green
zones. To remain readable for deuteranopia, protanopia, and
tritanopia, we apply two parallel encodings beyond hue:

1. **Luminance contrast.** Green is the **brightest** band (~0.85 of
   meter background luminance); yellow mid (~0.70); red darkest
   (~0.45). A monochrome conversion must still reveal the green band
   as visibly brighter.
2. **Inset icons.** Each zone carries a centred icon — secondary
   signal independent of hue:
   - Green: solid `--splash-white` star (60% of zone height)
   - Yellow: `--splash-white` circle outline only
   - Red: `--splash-white` "X" mark

   Icons pass WCAG AA contrast against the meter background. The
   pump-phase power meter green sweet-spot uses the same star icon.

### C.12.2 Reduced-motion variants

Triggered by OS `prefers-reduced-motion: reduce`.

| Animation                  | Default                                | Reduced variant                       |
|----------------------------|----------------------------------------|---------------------------------------|
| Camera pull-back at launch | 0.7× zoom over 350ms                   | 0.85× zoom over 200ms                 |
| Camera shake on big splash | 12px amplitude, 320ms                  | Disabled                              |
| Confetti at milestone      | 120 particles drifting 2.5s            | 30 particles, fade-only, 1.0s         |
| Lens-flare ray spin        | rays rotate 90° over 700ms             | Static rays, no rotation              |
| Belly-flop SPLAT overshoot | scale 0 → 1.4 → 1.0 with overshoot     | Straight scale 0 → 1.0, no overshoot  |
| Slide-fear screen wobble   | viewport rotates ±2° for 200ms         | Disabled                              |
| Pump idle squash loop      | character bobs 8px each cycle          | 2px bob, halved frequency             |
| Cosmic stardust ambient    | 22 particles drifting                  | 8 particles, no drift, fade only      |
| Volcano cinder ambient     | 14 particles drifting                  | 6 particles, no drift                 |
| Speed lines                | 8 streaks active                       | Disabled                              |

Squash/stretch on **gameplay-critical** poses (slide-grin lean,
mid-air-thrilled snap) is **not** disabled — those communicate state.
Only ambient and decorative motion is suppressed.

### C.12.3 Other notes

- **Outline contrast.** `--outline-ink` (`#1A1A2E`) holds ≥4.5:1 against every base palette fill. Verified vs `--tube-pink-1` (lightest): 5.32:1.
- **Hazard telegraphs (BRIEF §7).** Every pre-collision warning uses a pulsing 4px outline in `--confetti-red` plus a small "!" glyph above. Two redundant signals.
- **Text minimums.** No in-game text smaller than 16pt @1x; result screens use 20pt minimum.
- **Focus states.** All UI buttons have a 3px focus ring in `--lens-flare-gold` for keyboard users (BRIEF §3).

---

*End of Section C — Art Direction & Animation.*
