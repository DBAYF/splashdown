# 06 — Tech Architecture

This section pins down the engineering stack, repo layout, runtime loop, save/load
schema, deploy plumbing, and the contract Splashdown must satisfy to drop into the
devdev portal next to BLOODVOLT and LabForge TD. It is the single source of truth
for "what does the code look like and where does it run."

The brief (`00-BRIEF.md`) gives us hard constraints: 2D vector flat-shaded, 60fps
on mid-range mobile, 60–90s runs, generous particles, mobile-first touch + desktop
keyboard. Section F translates those into module boundaries and budgets.

---

## F.1 Stack decision: render path

### Recommendation: Canvas2D (vanilla, no framework)

The brief calls for "flat 2D vector" art on a side-scrolling camera with parallax,
particles, and a single foreground sprite (the tube + character). The realistic
on-screen object count at peak — slide spline segments + parallax layers + tube +
character + buddies + collectibles + hazards + active particles — is in the low
hundreds, dominated by the 200-particle cap (see F.8). That is well within
Canvas2D's draw-call budget on a Pixel 4a / iPhone XS class device when batched
sensibly (single ctx state, sprite atlasing, no per-particle gradient).

Canvas2D wins for three reasons specific to this portfolio:

1. **Portfolio consistency.** BLOODVOLT and LabForge TD already establish a
   vanilla-ES-modules + importmap + static-deploy pattern. Both reach for
   Three.js because they are 3D. A 2D game has no reason to add a renderer
   dependency. Splashdown's `index.html` should still be readable with no build
   step, the same as the other two.
2. **No bundler, no transpile, no toolchain.** The portal serves raw ES modules.
   PixiJS would mean either pulling its UMD bundle (~430KB minified) or wiring
   an importmap entry to a CDN ESM build, eating most of our 500KB pre-asset
   bundle budget for capabilities we do not need.
3. **Predictable mobile perf.** Canvas2D in Safari and Chrome is GPU-accelerated
   for transforms, fills, and image draws. The hot path for Splashdown — translate,
   rotate, drawImage of a small sprite atlas, fillRect for particles — is exactly
   what the implementation optimises.

### Alternative: PixiJS v8 (ESM build, importmap-loaded)

If profiling on the Pixel 4a shows Canvas2D dropping frames at peak particle count
during the splashdown moment, drop in PixiJS v8 from a CDN via importmap. v8 ships
ESM, supports a no-bundler workflow, and batches sprite draws on WebGL2 / WebGPU
with ParticleContainer for the splash. The migration cost is contained because the
renderer lives behind `engine.js` (see F.2) and only `scene.js` and `particles.js`
touch draw calls.

WebGL hand-rolled is rejected: too much shader plumbing for flat 2D, and the perf
ceiling beyond Canvas2D is delivered by a battle-tested library, not by us writing
our own batcher.

---

## F.2 Module file layout

Match BLOODVOLT and LabForge TD verbatim: `index.html` at root, `js/` for modules,
`css/` for styles, `assets/` for images and audio. No `src/`, no `dist/`, no build
step. Imports in `index.html` use an importmap.

```
splashdown/
  index.html
  manifest.json
  firebase.json
  .firebaserc
  README.md
  CHANGELOG.md
  ARCHITECTURE.md
  TUNING.md
  css/
    base.css
    hud.css
    menus.css
  js/
    main.js
    engine.js
    scene.js
    physics.js
    slides.js
    tricks.js
    controls.js
    audio.js
    hud.js
    shop.js
    progression.js
    storage.js
    particles.js
    parallax.js
    splines.js
    assets.js
    tuning.js
  assets/
    sprites/...
    audio/...
    fonts/...
```

### Module table

Every module is a plain ES module. No default exports — named exports only, so
imports are searchable by name. LoC budgets are soft caps; if a module exceeds
its budget, split it.

| File | Purpose | Key exports | LoC |
|---|---|---|---|
| `main.js` | Boot. Wires modules, kicks loop. | `boot()` | 80 |
| `engine.js` | Canvas2D wrapper, render context, draw helpers, camera. | `Engine`, `Camera`, `clear()`, `present()` | 220 |
| `scene.js` | Per-phase scene composition. Decides what gets drawn. | `Scene`, `setPhase(phase)`, `render(alpha)` | 280 |
| `physics.js` | Tube kinematics, gravity, drag, lean torque, splashdown evaluation. | `step(dt, state)`, `evaluateSplashdown(state)` | 260 |
| `slides.js` | Slide definitions, curve sequences, hazard/collectible spawn tables. | `SLIDES`, `loadSlide(id)` | 200 |
| `tricks.js` | Trick state machines, combo multiplier accounting. | `Trick`, `startTrick(id)`, `tickTrick(dt)` | 220 |
| `controls.js` | Keyboard + touch + tilt input, debounced taps, action button. | `Controls`, `bind()`, `poll()` | 240 |
| `audio.js` | WebAudio sound bus, music ducking, SFX pool. | `Audio`, `play(id)`, `setMusic(id)` | 200 |
| `hud.js` | DOM-overlay HUD. Distance, cash, meters, trick buttons. | `HUD`, `update(state)`, `show(layer)` | 220 |
| `shop.js` | Shop UI + purchase logic + equipped state. | `openShop()`, `buy(id)`, `equipped()` | 240 |
| `progression.js` | Cash, daily login, daily challenge, slide unlocks, badges. | `Progression`, `addCash(n)`, `tryUnlock(slide)` | 200 |
| `storage.js` | localStorage namespace, schema versioning, throttled writes. | `load()`, `save(patch)`, `migrate(state)` | 160 |
| `particles.js` | Particle pools (water droplets, splash, sparkles). 200-cap. | `Particles`, `emit(type, x, y, opts)` | 180 |
| `parallax.js` | Background layers, scroll factors, palm-tree band. | `Parallax`, `render(camera)` | 120 |
| `splines.js` | Slide spline math: position, tangent, curvature lookup. | `Spline`, `sampleAt(t)`, `tangentAt(t)` | 140 |
| `assets.js` | Preloader. Image decode, audio decode, byte-level progress. | `preload(manifest, onProgress)` | 150 |
| `tuning.js` | All tuning constants. No logic. | `T` (frozen object) | 200 |

Total: ~3,310 LoC. Headroom against the 500KB pre-asset bundle budget is wide
because vanilla JS at ~30 chars/LoC stays around 100KB minified-equivalent (we
do not minify; the source IS the deploy artefact).

`tuning.js` deserves a note: every magic number in physics, scoring, particles,
audio mix, and economy lives there. `TUNING.md` documents what each constant
controls. This is the lesson learned from LabForge TD — burying numbers across
modules makes balancing miserable.

---

## F.3 Game loop

Fixed-timestep simulation at 60Hz. Variable-rate render driven by
`requestAnimationFrame`. Render interpolates between the previous and current
sim state using the leftover accumulator fraction so motion is smooth even when
rAF and sim ticks drift.

```js
// engine.js (skeleton)
const SIM_HZ = 60;
const SIM_DT = 1 / SIM_HZ;          // 16.667 ms
const MAX_ACCUM = 0.2;              // 200 ms cap → spiral-of-death guard

let accumulator = 0;
let prevState = clone(state);
let lastTime = performance.now();

export function frame(now) {
  let frameTime = (now - lastTime) / 1000;
  lastTime = now;
  if (frameTime > MAX_ACCUM) frameTime = MAX_ACCUM;
  accumulator += frameTime;

  while (accumulator >= SIM_DT) {
    prevState = clone(state);       // shallow copy of interpolated fields
    physics.step(SIM_DT, state);
    tricks.tickTrick(SIM_DT, state);
    progression.tick(SIM_DT, state);
    accumulator -= SIM_DT;
  }

  const alpha = accumulator / SIM_DT;
  scene.render(state, prevState, alpha);
  hud.update(state);

  requestAnimationFrame(frame);
}
```

`clone(state)` only copies the fields that get interpolated for rendering: tube
position, rotation, camera target, parallax offsets. Everything else (cash,
combo counter, phase enum) is read directly from `state` since one-frame staleness
on those is invisible.

The 200ms accumulator cap prevents the classic spiral when the tab returns from
backgrounding: without the cap we would run dozens of catch-up sim ticks in one
frame, blocking the main thread, blowing past our 10ms script-task budget, and
making the catch-up worse. With the cap we drop simulated time but never miss a
render.

---

## F.4 Asset preloader

The splash screen owns asset loading. First-frame of the actual game must be
clean — no pop-in sprites, no audio decode jank.

`assets.js` exports `preload(manifest, onProgress)`. The manifest is a list of
`{ id, url, type, bytes }` entries (the `bytes` field is the served Content-Length,
captured at build time and committed to the repo). Loading reports progress as
`bytesLoaded / bytesTotal`, fed to a CSS-driven progress bar in the splash DOM.

```js
// assets.js (skeleton)
export async function preload(manifest, onProgress) {
  const total = manifest.reduce((s, a) => s + a.bytes, 0);
  let loaded = 0;
  const out = {};

  await Promise.all(manifest.map(async asset => {
    const res = await fetch(asset.url);
    const blob = await res.blob();
    if (asset.type === 'image') {
      const bmp = await createImageBitmap(blob);
      out[asset.id] = bmp;
    } else if (asset.type === 'audio') {
      const buf = await blob.arrayBuffer();
      out[asset.id] = await audioCtx.decodeAudioData(buf);
    } else {
      out[asset.id] = blob;
    }
    loaded += asset.bytes;
    onProgress(loaded / total);
  }));

  return out;
}
```

`createImageBitmap` decodes off the main thread on every target browser
(Chrome 100+, Safari 16+, Firefox 100+), eliminating the first-paint stutter
that `new Image()` causes. `decodeAudioData` is similarly async.

The splash screen also runs a one-frame `requestAnimationFrame` after preload
finishes, before the loop starts, to force the renderer to warm up its first
draw call. This avoids the "first 100ms is 8fps" effect on cold starts.

---

## F.5 Save / load

### Namespace

All keys are prefixed `splashdown:`. Concretely we use a single key,
`splashdown:save`, holding a JSON blob, plus `splashdown:settings` for audio /
tilt toggles (settings are written separately so a corrupt save does not lose
preferences).

### Schema

```js
// storage.js
const SAVE_VERSION = 1;

const DEFAULT_STATE = {
  version: SAVE_VERSION,
  cash: 0,
  bestDistance: { sunny: 0, twister: 0, mega: 0, volcano: 0, cosmic: 0 },
  upgrades: {
    tube: 0,        // index 0..4
    wax: 0,
    boost: 0,
    outfit: 'plain',
    buddies: 0,     // 0..4
  },
  unlockedSlides: ['sunny'],
  unlockedTricks: ['cannonball', 'frontSpin', 'backSpin'],
  daily: {
    lastLoginAt: 0,             // ms epoch
    challengeId: null,
    challengeProgress: 0,
    challengeCompletedAt: 0,
  },
  badges: { perfectRun: 0, wallBreaker: false, duckHunter: 0 },
};
```

### Migration

`migrate(state)` runs once at load. If `state.version < SAVE_VERSION`, it walks
through registered migration functions in order. Each migration takes the prior
shape and returns the next. No automatic field merging — every shape change is
an explicit migration.

### Atomic-ish writes

`localStorage` does not support transactions. We approximate atomicity by
serialising into a temp key, then renaming:

```js
function save(patch) {
  const next = { ...current, ...patch, version: SAVE_VERSION };
  const json = JSON.stringify(next);
  localStorage.setItem('splashdown:save_tmp', json);
  localStorage.setItem('splashdown:save', json);
  localStorage.removeItem('splashdown:save_tmp');
  current = next;
}
```

On load, if `splashdown:save_tmp` exists and `splashdown:save` is corrupt, prefer
`_tmp`. This is belt-and-suspenders against a tab close mid-write.

### Throttling

Save-on-significant-change: every state mutation that should persist is funnelled
through `progression.markDirty()`, which schedules a `save()` on a 500ms trailing
debounce. End-of-run, purchase, and settings changes also flush synchronously.

---

## F.6 Manifest contract for devdev portal

The portal fetches `https://splashdown.devdev-games.web.app/manifest.json` at
build time and renders catalog pages from it. The schema is shared with BLOODVOLT
and LabForge TD. `classShowcase` is the schema's generic "showcase items" field;
Splashdown uses it to surface the five slides since slides are our analog of TD
"classes."

### Sample `manifest.json`

```json
{
  "schemaVersion": 1,
  "slug": "splashdown",
  "title": "Splashdown",
  "subtitle": "Ride. Launch. Splash.",
  "tagline": "60 seconds of waterslide chaos.",
  "description": "Pump the meter, ride the flume, nail the launch tap, then trick your way across the lagoon. Earn cash, buy a faster tube, fly further. Built for mobile browsers at 60fps.",
  "genre": ["Action", "Casual", "Sports"],
  "tags": ["arcade", "2d", "physics", "tricks", "waterslide", "mobile-first", "score-attack", "single-run"],
  "rating": "PEGI-3",
  "accentColor": "#06b6d4",
  "darkColor": "#0a1f2e",
  "url": "https://splashdown.devdev-games.web.app",
  "capsules": {
    "small": "/capsule-small.png",
    "wide": "/capsule-wide.png",
    "hero": "/capsule-hero.png"
  },
  "screenshots": [
    "/screens/01-pump.png",
    "/screens/02-slide.png",
    "/screens/03-launch.png",
    "/screens/04-air.png",
    "/screens/05-splash.png",
    "/screens/06-shop.png"
  ],
  "stats": {
    "avgRunSeconds": 75,
    "trickCount": 8,
    "slideCount": 5,
    "upgradeTiers": 25
  },
  "features": {
    "mobile": true,
    "desktop": true,
    "freeToPlay": true,
    "offlineCapable": true,
    "savesProgress": true,
    "leaderboard": "local"
  },
  "achievements": [
    { "id": "first-splash", "name": "First Splash", "desc": "Complete your first run." },
    { "id": "perfect-run", "name": "Perfect Run", "desc": "Green push-off, green launch, three tricks, clean splash, no hazards." },
    { "id": "wall-breaker", "name": "Wall Breaker", "desc": "Slam the lagoon wall at 800m." },
    { "id": "duck-hunter", "name": "Duck Hunter", "desc": "Cannonball the giant rubber duck." },
    { "id": "trick-chain-4", "name": "Quad Threat", "desc": "Land four different tricks in one run." },
    { "id": "kilometre-club", "name": "Kilometre Club", "desc": "Travel 1000m in a single run." },
    { "id": "cosmic-rider", "name": "Cosmic Rider", "desc": "Unlock the Cosmic Slide." },
    { "id": "high-roller", "name": "High Roller", "desc": "Bank $50,000 lifetime." }
  ],
  "changelog": [
    {
      "version": "0.1.0",
      "date": "2026-04-28",
      "notes": ["Initial release on devdev portal.", "MVP: Sunny Slide, three tricks, three upgrade categories."]
    }
  ],
  "classShowcase": [
    { "id": "sunny",   "name": "Sunny Slide",     "tagline": "Bright, gentle, the tutorial.",   "unlock": "Default" },
    { "id": "twister", "name": "Twister",         "tagline": "Winding curves, lean rewards.",   "unlock": "200m on Sunny" },
    { "id": "mega",    "name": "Mega Slide",      "tagline": "Long, fast, big launch ramp.",    "unlock": "500m any slide" },
    { "id": "volcano", "name": "Volcano Plunge",  "tagline": "Lava-orange water, big splashes.","unlock": "1000m any slide" },
    { "id": "cosmic",  "name": "Cosmic Slide",    "tagline": "Neon space, 60% gravity.",        "unlock": "2000m any slide" }
  ]
}
```

---

## F.7 Firebase deploy

### Multi-site under existing `bldvolt` project

Splashdown ships as a new site `splashdown` under the existing Firebase project
that already hosts BLOODVOLT (`bldvolt`) and LabForge TD. No new project, no new
billing surface — Spark plan covers all three.

### `.firebaserc`

```json
{
  "projects": { "default": "bldvolt" },
  "targets": {
    "bldvolt": {
      "hosting": {
        "splashdown": ["splashdown"]
      }
    }
  }
}
```

### `firebase.json`

```json
{
  "hosting": [
    {
      "target": "splashdown",
      "public": ".",
      "ignore": [
        "firebase.json", ".firebaserc", "**/.*", "**/node_modules/**",
        "*.md", "scripts/**"
      ],
      "headers": [
        {
          "source": "**/*.@(html|js|css)",
          "headers": [{ "key": "Cache-Control", "value": "no-cache" }]
        },
        {
          "source": "manifest.json",
          "headers": [{ "key": "Cache-Control", "value": "public, max-age=300" }]
        },
        {
          "source": "assets/**/*.@(png|jpg|jpeg|webp|svg|woff2|mp3|ogg|wav)",
          "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }]
        }
      ],
      "cleanUrls": true,
      "trailingSlash": false
    }
  ]
}
```

### Cache headers, hard-won

LabForge TD taught us: **author CSS that overrides browser defaults gets cached
aggressively, and bug reports come in from yesterday's stylesheet.** HTML, JS,
and CSS therefore ship `no-cache`. Asset hashing is not in the workflow, so we
also append cache-bust query strings to JS imports in `index.html`:

```html
<script type="importmap">
{
  "imports": {
    "/js/main.js":     "/js/main.js?v=0.1.0",
    "/js/engine.js":   "/js/engine.js?v=0.1.0"
  }
}
</script>
<script type="module" src="/js/main.js?v=0.1.0"></script>
```

Bumping the version string on every deploy is part of the F.13 checklist. Belt
and suspenders against the rare edge intermediary that ignores `Cache-Control`.

`manifest.json` gets a 5-minute cache so the portal can pull updates without
hammering, but a fix lands within the same coffee break.

---

## F.8 Performance budgets

Targets: Pixel 4a (2020 mid-range Android), iPhone XS. 60fps sustained, with
graceful degradation but never below 45fps in normal play.

| Budget | Limit | Enforcement |
|---|---|---|
| Active particles | 200 | `particles.js` pool with hard cap; oldest evicts on overflow. |
| Simultaneous SFX | 6 | `audio.js` channel pool; new sound steals oldest if full. |
| Per-frame script task | 10ms | Profiled in dev with `performance.measure`; warn in console if exceeded. |
| Pre-asset bundle | 500KB | Sum of `js/` + `css/` + `index.html` + `manifest.json`. |
| Asset bundle | 2MB | Sum of `assets/`. Compressed where possible (webp, mp3 96kbps). |
| Draw calls / frame | 250 | Soft. Counted in dev overlay. |
| GC allocations / frame | 0 in hot path | Pool particles, vectors, event objects. |

Particles are the fattest load. The pool pre-allocates 200 particle objects at
boot; emit acquires from a free-list, advance moves, render iterates the active
slice. No `new` in the hot path.

`audio.js` keeps a 6-channel pool of `AudioBufferSourceNode`s — actually re-created
each play (`AudioBufferSourceNode` is one-shot by spec) but the source-creation cost
is negligible; the cap is on concurrent playing nodes, not allocations.

---

## F.9 Repo structure & docs

Top-level Markdown files, each with a single job:

- **README.md** — what is this game, how to play, how to run locally
  (`firebase serve` or any static server), how to deploy.
- **CHANGELOG.md** — versioned, dated, mirrors the `changelog` array in
  `manifest.json`. Bump both together.
- **ARCHITECTURE.md** — module dependency graph, phase state machine diagram,
  game loop diagram. The "how the code fits together" doc.
- **TUNING.md** — every constant in `tuning.js` with English description and
  acceptable range. Designers read this; programmers update both files together.

The `splashdown-spec/` series (00-BRIEF, 01-..., this file) is a *design* spec,
checked in beside the game code. It outlives any one author. ARCHITECTURE.md is
the *code* doc that walks fresh contributors through the modules; the spec is
the *intent* doc that says why.

---

## F.10 Integration with the devdev portal

The portal repo is separate from this game's repo. Splashdown's deploy artefact
is its hosting site; the portal pulls the manifest at build time.

### Three-step add-game procedure (verbatim from devdev docs)

1. **Drop the slug into the registry.** In the portal repo, edit
   `src/games-registry.ts` and append:
   ```ts
   { slug: 'splashdown', manifestUrl: 'https://splashdown.devdev-games.web.app/manifest.json' }
   ```
2. **Copy capsules and screenshots into `public/`.** Place capsule and
   screenshot PNGs at `public/games/splashdown/` matching the paths in the
   manifest's `capsules` and `screenshots` fields.
3. **Run `npm run build` in the portal repo and deploy.** The build script
   fetches each registered manifest, validates against the schema, and renders
   the catalog page. Failed validation fails the build.

The game side does nothing portal-specific beyond serving a valid `manifest.json`.

---

## F.11 Browser compatibility floor

Modern evergreen only:

- Chrome 100+
- Safari 16+ (importmap requires 16.4 specifically; documented in README)
- Firefox 100+

ES features the codebase relies on:

- ES modules with importmap
- Top-level await (in `main.js` for the boot sequence)
- Optional chaining `?.` and nullish coalescing `??`
- `Array.prototype.at`, `Object.hasOwn`
- Private class fields `#field`
- `structuredClone` (used by `storage.js` for save snapshots)
- `requestAnimationFrame`, `Performance.now`, `Performance.measure`
- Web APIs: Canvas2D, WebAudio, Pointer Events, DeviceOrientation,
  Wake Lock (with fallback), Page Visibility, `createImageBitmap`,
  `localStorage`

No transpile, no polyfill. If a browser cannot run the source as-is, it is below
the floor.

---

## F.12 Wake lock + visibility

Mobile browsers dim and lock the screen aggressively during inactivity. A 75-second
run without "active touches" qualifies as inactive on iOS.

```js
// engine.js
let wakeLock = null;

async function acquireWakeLock() {
  if (!('wakeLock' in navigator)) return;
  try {
    wakeLock = await navigator.wakeLock.request('screen');
    wakeLock.addEventListener('release', () => { wakeLock = null; });
  } catch (e) {
    // User gesture required, or permission denied. Silent fallback.
  }
}

function releaseWakeLock() {
  if (wakeLock) wakeLock.release();
  wakeLock = null;
}

document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden') {
    releaseWakeLock();
    audio.suspend();
  } else if (state.phase !== 'menu' && state.phase !== 'pause') {
    acquireWakeLock();
    audio.resume();
  }
});
```

Acquire on run start (after the user's "Start" tap, satisfying the user-gesture
requirement). Release on pause, on menu, on visibility-hidden, and on unmount.
Re-acquire on resume. If the API is absent (older Safari, Firefox without flag),
the calls are no-ops and the game proceeds unaffected — players on those browsers
get the OS default screen-timeout.

---

## F.13 Build & ship checklist

Pre-deploy, run through every line. CI is a future indulgence; for now, the
checklist is human.

1. **Syntax check every JS file.**
   `find js -name '*.js' -exec node --check {} \;` exits 0.
2. **Bump version.** `manifest.json.changelog`, `CHANGELOG.md`, and the
   `?v=` strings on every JS import in `index.html` all match.
3. **Manual smoke test, mobile.** On a real iPhone and a real Android: run all
   four phases end-to-end on Sunny Slide. Confirm touch hitboxes, action button,
   tilt control, pause, splash particle, results screen, shop purchase, replay.
4. **Manual smoke test, desktop.** Chrome and Safari: keyboard controls, all
   four phases, pause via Esc, settings persistence after reload.
5. **Validate `manifest.json`.** The portal's manifest schema is published; run
   the validator script (`scripts/validate-manifest.js`). Required fields
   present, colors in `#rrggbb` form, asset paths resolvable.
6. **Hosting headers spot-check.** `curl -I` `index.html` (no-cache),
   `assets/sprites/foo.png` (immutable, year), `manifest.json` (5min).
7. **Performance budget audit.** Open the dev overlay on Pixel 4a, peak the
   particles by triggering a Volcano Plunge belly flop. Confirm sustained 60fps,
   peak script-task < 10ms, particle count caps at 200.
8. **Save-load sanity.** Buy an upgrade, hard-reload, confirm the upgrade is
   still equipped. Manually corrupt `splashdown:save` in DevTools, reload,
   confirm graceful fallback to defaults (no white screen).
9. **Wake lock check.** Start a run on iPhone, watch for 90 seconds without
   touching, confirm screen does not dim.
10. **Portal integration check.** Hit the portal staging URL, confirm Splashdown
    capsule renders, click through, confirm game loads, manifest fields
    surfaced correctly.
11. **Deploy.** `firebase deploy --only hosting:splashdown`. Tag the commit.

If any step fails, fix and restart from step 1. Shipping a broken game on a
shared portal reflects on BLOODVOLT and LabForge TD too.
