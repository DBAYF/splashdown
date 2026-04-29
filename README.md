# Splashdown

A 2D arcade waterslide game for mobile browsers. Tap the launch, trick mid-air,
splash for distance. Earn cash, upgrade, repeat.

> **Status:** design spec only. No code yet. See [`SPEC.md`](./SPEC.md) for the
> master document and [`docs/`](./docs/) for the eight section deep-dives
> (5,366 lines covering physics, UI, art, audio, economy, tech, tricks, and
> content).

---

## What this is

Splashdown is the third game on the [**devdev**](https://devdev-games.web.app)
indie portal, after BLOODVOLT and LabForge TD. The platform contract is:

1. Game ships as a self-contained static site.
2. Game serves `/manifest.json` at its root following the [devdev schema](https://github.com/DBAYF/devdev/blob/main/docs/MANIFEST_SCHEMA.md).
3. Portal absorbs the game with **3 steps and zero portal-code changes**.

Splashdown is the first game on the platform with mobile as the *primary*
target — earlier titles were desktop-first with mobile as a port. The spec
reflects that: every layout decision, control scheme, audio gotcha, and
performance budget assumes a Pixel 4a / iPhone XS class device.

---

## The loop

```
PUMP → SLIDE → LAUNCH → AIR → SPLASH → RESULTS → SHOP → PLAY AGAIN
```

A run is 60–90 seconds. Cash earned funds upgrades that let you go further.

---

## Why this spec is so long

Tower-defence games and arena shooters can be specified in a paragraph. Arcade
"skill curve" games can't — the **feel** is the product, and feel is
instantiated in dozens of tuning constants that all have to align: the launch
meter sweep period, the air drag constant, the splash particle count, the
camera lerp factor, the hitstop duration. Get one wrong and the dopamine
chain breaks.

The 8 sections are written so that each domain owner (illustrator, audio
designer, gameplay engineer) can read a single ~600-line file and execute
their slice without ambiguity.

---

## Repo map

```
splashdown/
├── README.md           ← this file
├── SPEC.md             ← master spec, table of contents, executive summary
└── docs/
    ├── 00-BRIEF.md                       ← original brief, verbatim
    ├── 01-physics-and-game-feel.md       ← tuning constants, sim loop, splash math
    ├── 02-ui-ux-mobile.md                ← screens, touch, tilt, pause fairness
    ├── 03-art-animation.md               ← palette, character rig, particles
    ├── 04-audio.md                       ← Web Audio engine, SFX catalogue
    ├── 05-progression-economy.md         ← cash sim, upgrade audit, daily challenges
    ├── 06-tech-architecture.md           ← Canvas2D + ES modules, manifest, deploy
    ├── 07-tricks-system.md               ← 8 tricks frame-by-frame, combo math
    └── 08-slides-hazards-content.md      ← 5 slides, procedural placement
```

---

## Next milestones

| When | What |
|---|---|
| **Now** | Spec done. Read [`SPEC.md`](./SPEC.md). |
| **Phase 1** | Scaffold per [§06](./docs/06-tech-architecture.md), implement core sim per [§01](./docs/01-physics-and-game-feel.md). |
| **Phase 2** | Tune launch tap until it feels great ([§14 of brief](./docs/00-BRIEF.md)). |
| **Phase 3** | Layer in tricks ([§07](./docs/07-tricks-system.md)) and the upgrade shop ([§05](./docs/05-progression-economy.md)). |
| **Phase 4** | Mobile playtest against MVP acceptance criteria ([§15 of brief](./docs/00-BRIEF.md)). |
| **Launch** | Deploy to `splashdown.web.app`, register on devdev portal. |

---

## License

MIT — game code and design.
