# Splashdown — Master Spec

> **Splashdown** is a 2D arcade waterslide game targeting mobile browsers at
> 60fps. Single run lasts 60–90 seconds. Ride down a slide, time the launch,
> trick mid-air, splash as far as possible, earn cash, upgrade, repeat.
>
> This document is the canonical engineering spec. Each section below is its
> own deep-dive file under [`docs/`](./docs/). Sections are independent — a
> domain owner (e.g. illustrator, audio engineer) can read a single section in
> isolation and execute their slice.

---

## Table of contents

| § | Domain | File | Lines |
|---|---|---|---|
| **00** | Original brief (verbatim) | [`docs/00-BRIEF.md`](docs/00-BRIEF.md) | 398 |
| **01** | Physics & game feel | [`docs/01-physics-and-game-feel.md`](docs/01-physics-and-game-feel.md) | 543 |
| **02** | UI/UX & mobile-first controls | [`docs/02-ui-ux-mobile.md`](docs/02-ui-ux-mobile.md) | 649 |
| **03** | Art direction & animation | [`docs/03-art-animation.md`](docs/03-art-animation.md) | 693 |
| **04** | Audio design | [`docs/04-audio.md`](docs/04-audio.md) | 549 |
| **05** | Progression & economy | [`docs/05-progression-economy.md`](docs/05-progression-economy.md) | 650 |
| **06** | Tech architecture | [`docs/06-tech-architecture.md`](docs/06-tech-architecture.md) | 642 |
| **07** | Tricks system | [`docs/07-tricks-system.md`](docs/07-tricks-system.md) | 599 |
| **08** | Slides, hazards, procedural content | [`docs/08-slides-hazards-content.md`](docs/08-slides-hazards-content.md) | 643 |
| | | **Total** | **5,366** |

---

## Executive summary

### One-line pitch

A juicy 2D arcade waterslide game where you tap-time a launch, trick mid-air,
and splash for distance. Mobile-first; 60-second loop; persistent upgrade ladder.

### The four phases of a run

```
PUMP ──tap──► SLIDE ──end-of-flume──► LAUNCH ──ramp──► AIR ──splash──► RESULTS
 1.5s         8–12s                   ≤0.6s            3–8s
```

1. **Pump** — cyclic power meter; tap to push off. Green-zone tap = 100% start speed + sparkle.
2. **Slide** — on-rails motion down a Catmull-Rom spline. Lean correctly into curves for +5%, wrong for -8%. Grab coins / ducks / goggles. Avoid algae / floaties / lifeguard zones.
3. **Launch** — vertical timing meter sweeps every 0.6s. Tap once. Green=100%, Yellow=80%, Red=50%+spin penalty, no-tap=60%. The heartbeat of the game — tune this first.
4. **Air** — gravity + drag + lean torque. Perform up to 8 tricks for points + combo multipliers. Splashdown angle decides clean / awkward / belly-flop. Skip-bounce mechanic adds 5–15% per skip.

### What the spec locks in

| Layer | Decision |
|---|---|
| Render | **Canvas2D vanilla** (PixiJS staged as fallback if profiling demands batching) |
| Loop | Fixed 60Hz sim + interpolated render, 200ms accumulator cap |
| Modules | Vanilla ES modules + importmap, no bundler — matches BLOODVOLT / LabForge pattern |
| Save | `localStorage` namespace `splashdown:*`, versioned schema, 500ms-throttled writes |
| Audio | Web Audio API, two-track music with pitch-shift on launch+air, scheduled-gain sidechain (DynamicsCompressorNode can't be keyed externally) |
| Mobile | Portrait-locked, `dvh` viewport units, ≥80×80px action button, `DeviceOrientation` tilt with iOS-permission-aware fallback |
| Hosting | Free-tier Firebase Hosting, multi-site under existing `bldvolt` project, site `splashdown` |
| Portal | Manifest at deploy root, listed on devdev portal via 3-step add-game procedure |

### Critical tuning order (from §14 of the brief, expanded by §01)

Do not move on until each feels great:

1. **Launch tap timing** — sweep period 0.6s, green half-width 0.10. Window must feel fair, feedback must be instant, the difference between zones must be felt in the resulting jump.
2. **Air balance / lean** — `LEAN_TORQUE = 9.0 rad/s²`, `DAMPING = 1.5`, max angular vel 7.0. Responsive but not twitchy.
3. **Splash impact feel** — 6–22px shake, 80–220ms hitstop, 80–140 particle splash burst. The dopamine moment.

### MVP scope (from §14)

- One slide (Sunny)
- All 4 phases working end-to-end
- Three tricks (Cannonball, Front Spin, Superhero Pose)
- Three upgrade categories (Tube, Wax, Boost) with three tiers each
- Coins + Rubber Ducks only
- Local high score
- Desktop keyboard + mobile touch

The MVP is done when an unfamiliar player can: start → first run in 60s → understand the launch meter without explanation → earn enough on run 1 to buy first upgrade → notice the upgrade on run 2 → want a third run.

### Day-one tuning constants

The five numbers that matter most before shipping:

```js
launch.sweep_period_s   = 0.6   // heartbeat — playtest hard
air.lean_torque         = 9.0   // controllable splashdowns
juice.shake.clean.mag   = 6     // dopamine pair
juice.hitstop.clean     = 80    // dopamine pair
splash.clean_bonus      = 0.10  // may bump to 0.12–0.15 in playtest
```

Full constants table in [`docs/01-physics-and-game-feel.md`](docs/01-physics-and-game-feel.md) §1.10.

### Day-one palette

```css
:root {
  --col-water-foam:   #EAF9FF;
  --col-water-light:  #9BE7F2;
  --col-water-mid:    #3FC1D8;
  --col-water-dark:   #1E6F8C;
  --col-tube-pink-3:  #FF5C9C;
  --col-goggles:      #FFE94A;
  --col-sky-top:      #7AD3FF;
  --col-sky-horizon:  #FFE8B5;
  --col-palm:         #3FA454;
  --col-asphalt:      #4D4F5A;
  --col-flare-gold:   #FFC76A;
  --col-ink:          #1A1A2E;
  --accent:           #06b6d4;  /* portal accent for devdev manifest */
  --bg-game:          #0a1f2e;
}
```

Full palette + per-slide overrides in [`docs/03-art-animation.md`](docs/03-art-animation.md) §3.2.

---

## Cross-cutting decisions

### Mobile-first, always

Every section was written under the assumption that the primary target is a
**Pixel 4a / iPhone XS class** device. Where a desktop affordance differs from
mobile, the mobile path is the default; desktop is treated as a strict superset
(more keys, bigger viewport, mouse). See:

- [`02 §2.1`](docs/02-ui-ux-mobile.md) — layout philosophy, viewport units, orientation lock decision
- [`02 §2.4`](docs/02-ui-ux-mobile.md) — touch hitboxes, drag-to-lean curve, tilt priority
- [`04 §4.12`](docs/04-audio.md) — Safari AudioContext gotchas, iOS mute switch behaviour
- [`06 §6.8`](docs/06-tech-architecture.md) — performance budgets per device class

### "Juice" budget

| Channel | Budget |
|---|---|
| Particles in flight | 200 max ([§01](docs/01-physics-and-game-feel.md) §1.7) |
| Concurrent SFX | 6 max ([§04](docs/04-audio.md) §4.3 polyphony caps) |
| Camera shake events | 2 overlapping max, larger wins ([§01](docs/01-physics-and-game-feel.md) §1.7) |
| Hitstop frames | 30–220ms per event ([§01](docs/01-physics-and-game-feel.md) §1.7) |
| Per-frame script budget | <10ms ([§06](docs/06-tech-architecture.md) §6.8) |

### Portal integration (devdev)

The game ships as a self-contained static site. Portal integration is a 3-step
checklist that requires zero portal-code changes per the devdev contract. Full
sample `manifest.json` in [`docs/06-tech-architecture.md`](docs/06-tech-architecture.md) §6.6.

```
1. Game serves /manifest.json at https://splashdown.web.app/manifest.json
2. Drop capsules + screenshots under devdev's public/games/splashdown/
3. Add { slug: 'splashdown', manifestUrl: '...' } to games-registry.ts
```

### Build order

The brief's "MVP first" sequence ([§14](docs/00-BRIEF.md)) is binding. Do not
add scope until launch-tap, air-balance, and splash-impact each feel great.
Section [§05 economy simulation](docs/05-progression-economy.md) §5.1 verifies
the §10 pacing schedule reaches its milestones with the prescribed prices.

---

## Open questions / contradictions

The 8 expansion sections each flag any spots where the brief leaves room for
interpretation. Consolidated index:

- **Skip mechanic distance bonus** is `5–15%` random per skip in [`§01`](docs/01-physics-and-game-feel.md) §1.5. Alternative (deterministic count, varying magnitude) noted as feel-test option.
- **Snorkel "+1 trick before combo resets"** interpreted in [`§07`](docs/07-tricks-system.md) §7.5 as a one-trick-window survival across the first skip-bounce, not a permanent ladder rung above ×2.0.
- **Rubber Duck "+0.1 multiplier"** interpreted in [`§07`](docs/07-tricks-system.md) §7.4 as additive per duck this run; ducks do not persist across runs.
- **Belly-Flop Fakeout (Q+W simultaneous)** input window of `80ms` chosen in [`§07`](docs/07-tricks-system.md); brief is silent.
- **Backflip Combo "tap W mid-rotation"** interpreted as `angVel < -2 rad/s` OR `Δangle > π/4` since the hold-left started.
- **Pause-resume fairness on launch meter** [`§02`](docs/02-ui-ux-mobile.md) §11 — random meter offset on resume + 200ms tap-disable to prevent paused-tap exploits.
- **Hazard telegraphing** vs. **slide curve cues** — curves are NOT hazards, treated separately; lean prompt is 600ms not 1s. Brief was unclear; resolved in [`§02`](docs/02-ui-ux-mobile.md) §3.

None of these block implementation.

---

## How to use this spec

- **Building?** Start at [§06 tech architecture](docs/06-tech-architecture.md) for the module layout and stack decisions, then [§01 physics](docs/01-physics-and-game-feel.md) for the day-one tuning constants.
- **Drawing?** [§03 art & animation](docs/03-art-animation.md) is the illustrator's brief. Palette tokens are drop-in CSS-vars.
- **Sound?** [§04 audio](docs/04-audio.md) — full SFX catalogue, vanilla-JS engine skeleton, mobile gotchas.
- **Tuning the economy?** [§05 progression](docs/05-progression-economy.md) — run-by-run earnings simulation, 12 daily-challenge templates, anti-frustration rules.
- **Adding content?** [§08 slides & content](docs/08-slides-hazards-content.md) — slide JSON schema, deterministic hazard / collectible placement, slide-unlock fanfare.
- **Anything else?** [`docs/00-BRIEF.md`](docs/00-BRIEF.md) is the verbatim original. If a later section ever contradicts it, the brief wins until explicitly amended.

---

**Status:** spec complete, no code yet.
**Next step:** scaffold the repo per [§06](docs/06-tech-architecture.md) §6.2, build MVP per [§00](docs/00-BRIEF.md) §14.
**Lives at:** repo `DBAYF/splashdown`; will deploy to `https://splashdown.web.app` (Firebase site under existing `bldvolt` project).
