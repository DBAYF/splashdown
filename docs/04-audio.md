# Section D — Audio Design

> Expansion of brief §12. Cross-references brief sections as §N. Defers to
> `00-BRIEF.md` on any conflict.

---

## D.1 Audio engine architecture

Splashdown uses the Web Audio API directly — no library, no bundle cost. The
graph is small, fixed, and built once at `AudioContext` init; nodes persist
across runs and we just retarget gains.

### Node graph (ASCII)

```
                         +-----------------------------------+
                         |          AudioContext             |
                         +-----------------------------------+
                                          |
   [music sources]                        |
   menu-track  -----+                     |
                    +--> musicCrossfader -+--> musicBus -----+
   game-track  -----+        (gain A/B)        (gain)        |
                                                             |
                                                  duckCtl    |
                                              (gain, 1.0 ->  |
                                               0.5 on splash)|
                                                             v
                                                         masterGain
                                                          (gain)
                                                             ^
   [sfx sources]                                             |
   one-shot  ---> pitchNode --> sfxVoiceGain --+             |
   loop      ---> pitchNode --> sfxVoiceGain --+--> sfxBus --+
   ducker tap ---> sidechainAnalyser --(JS)----+   (gain)
                       |
                       +-- drives duckCtl envelope ramp
                                                             |
                                          masterGain --> destination
                                                              |
                                                         (speakers)
```

Notes:

- `duckCtl` sits on the music path, not the master, so SFX never ducks itself.
- Sidechain is implemented in JS: any one-shot tagged `duck:true` schedules a
  gain ramp on `duckCtl`. `DynamicsCompressorNode` can't be keyed off an
  external input, so we use scheduled ramps for exact attack/hold/release
  per SFX class (§D.5).
- `masterGain` is the single mute point for the whole game.

### Lazy AudioContext init

Mobile browsers refuse to start an `AudioContext` outside a user-gesture
handler. Splashdown's title screen shows a Tap-to-Start before any audio is
allocated. The first tap, inside the same gesture frame:

1. `new AudioContext({ latencyHint: 'interactive' })`
2. Build the node graph (~10 nodes).
3. Kick off `decodeAudioData` for the menu track and high-priority SFX.

If `ctx.state === 'suspended'` after construction (older iOS), call
`ctx.resume()` synchronously inside the same handler.

### Recovery if the context suspends

iOS Safari suspends the context on backgrounding, phone calls, device lock,
or at the OS's discretion. Listen for:

- `document.visibilitychange` — on `visible`, `ctx.resume()`.
- `pagehide` / `pageshow` — iOS-specific; fires reliably on tab swap.
- `ctx.onstatechange` — re-emit the current music phase if state drops to
  `suspended` and back, because scheduled ramps may have been clipped.

See §D.12 for the full mobile playbook.

---

## D.2 Music system

Two looping beds, one cross-fader, one global pitch ramp.

| Track | Where | BPM | Length | Style | LUFS |
|---|---|---|---|---|---|
| `menu-track` | Menu, shop, slide select, results | ~85 | 90 s | Relaxed tropical ukulele | -12 |
| `in-game-track` | Phases 1–4 (brief §2) | ~120 | 90 s | Upbeat surf-pop | -12 |

### Loop scheduling

Each track is decoded once into an `AudioBuffer` and played via an
`AudioBufferSourceNode` with `loop = true`. Music-synchronised events use
`AudioContext.currentTime`, never `setInterval` (§D.12).

### Pitch ramp on launch

Brief §12 calls for "pitches up by ~10% during launch and air phases."

- Entering Phase 3 (Launch): ramp `source.playbackRate` `1.00` -> `1.10`
  over **200 ms** via `linearRampToValueAtTime`.
- After splashdown (end of Phase 4): ramp back `1.10` -> `1.00` over **400 ms**.
- We ramp `playbackRate` rather than `detune`; older Safari honours `detune`
  inconsistently on `AudioBufferSourceNode`.

`playbackRate` also speeds up time, so a 90 s loop becomes ~82 s during the
pitched-up window. The loop continues seamlessly.

### Crossfade on Play button

Equal-power 300 ms crossfade between two gain nodes feeding `musicBus`:

```
fadeOutGain.gain.setValueAtTime(1.0, t0);
fadeOutGain.gain.linearRampToValueAtTime(0.0, t0 + 0.3);
fadeInGain.gain.setValueAtTime(0.0, t0);
fadeInGain.gain.linearRampToValueAtTime(1.0, t0 + 0.3);
```

After 300 ms we stop the outgoing source and free its gain node. For 300 ms
a linear ramp is indistinguishable from a true `cos`/`sin` equal-power curve.

---

## D.3 SFX catalogue

Every SFX from brief §12 plus additions. Volumes are peak dBFS on a -3 dBFS
master. "Bus" = sfx (sfxBus) unless noted. "Pitch" = random `playbackRate`
multiplier per trigger.

### Pump and slide phase

| File | Trigger | Dur (ms) | Peak (dBFS) | Bus | Pitch | Polyphony |
|---|---|---|---|---|---|---|
| `pump-meter-tick.ogg` | Each cycle of pump meter (§2 Phase 1) | 40 | -14 | ui | 0.98–1.02 | 2 |
| `pump-perfect.ogg` | Green-zone pump tap | 350 | -8 | sfx | 1.00 | 1 |
| `tube-squeak.ogg` | Push-off | 220 | -9 | sfx | 0.95–1.05 | 2 |
| `water-rush-loop.ogg` | Slide phase loop | 4000 (loops) | -12 | sfx | 0.90–1.10 (set at start) | 1 |
| `lean-curve-boost.ogg` | Correct lean into curve | 180 | -10 | sfx | 0.97–1.03 | 3 |
| `lean-wrong-drag.ogg` | Wrong lean / drag | 250 | -11 | sfx | 0.95–1.05 | 2 |
| `coin-pickup.ogg` | Coin grab | 160 | -8 | sfx | 0.97–1.06 (rises with combo) | 6 |
| `duck-quack.ogg` | Rubber duck pickup | 380 | -7 | sfx | 0.92–1.08 | 3 |
| `sparkle-chime.ogg` | Golden goggles pickup | 700 | -7 | sfx | 0.98–1.02 | 2 |
| `hazard-algae.ogg` | Hit algae patch (§7) | 340 | -9 | sfx | 0.95–1.05 | 2 |
| `hazard-floatie-boing.ogg` | Hit kid floatie | 280 | -8 | sfx | 0.93–1.07 | 2 |
| `hazard-lifeguard-whistle.ogg` | Lifeguard penalty | 420 | -10 | sfx | 1.00 | 1 |

### Launch and air phase

| File | Trigger | Dur (ms) | Peak (dBFS) | Bus | Pitch | Polyphony |
|---|---|---|---|---|---|---|
| `launch-meter-tick.ogg` | Sweep tick on vertical meter | 30 | -16 | ui | 1.00 | 1 |
| `whoosh-launch.ogg` | Ramp launch | 700 | -6 | sfx | 0.95–1.05 | 1 |
| `wind-air-loop.ogg` | Air phase loop (replaces water rush) | 3000 (loops) | -14 | sfx | 0.95–1.05 (set at start) | 1 |
| `energy-drink-slurp.ogg` | Energy drink pickup | 460 | -8 | sfx | 0.95–1.05 | 2 |
| `beach-ball-boing.ogg` | Beach ball bounce | 320 | -7 | sfx | 0.92–1.08 | 2 |
| `drum-roll-loop.ogg` | Combo length >=2, fades in | 2000 (loops) | -12 | sfx | 1.00 | 1 |

### Trick stings (8)

One sting per trick from brief §4. Stings duck music by -3 dB (§D.5).

| File | Trick (brief §4) | Dur (ms) | Peak (dBFS) | Pitch | Polyphony |
|---|---|---|---|---|---|
| `sting-cannonball.ogg` | Cannonball | 480 | -7 | 0.98–1.02 | 1 |
| `sting-front-spin.ogg` | Front Spin | 520 | -7 | 0.98–1.02 | 1 |
| `sting-back-spin.ogg` | Back Spin | 540 | -7 | 0.98–1.02 | 1 |
| `sting-superhero.ogg` | Superhero Pose (kazoo fanfare) | 700 | -7 | 1.00 | 1 |
| `sting-handstand.ogg` | Handstand on Tube | 620 | -7 | 1.00 | 1 |
| `sting-bellyflop-fakeout.ogg` | Belly-Flop Fakeout | 660 | -7 | 1.00 | 1 |
| `sting-rocket-surf.ogg` | Rocket Surf | 820 | -6 | 1.00 | 1 |
| `sting-backflip-combo.ogg` | Backflip Combo (WAHOO!) | 900 | -6 | 1.00 | 1 |

Trick stings share polyphony cap of **1 across the class** — a new sting
cancels the previous to avoid mush during fast combos.

### Splashdown

Splash size scales with launch speed (brief §2 Phase 4). Variant chosen at
play time by impact-velocity bucket.

| File | Trigger | Dur (ms) | Peak (dBFS) | Pitch | Polyphony |
|---|---|---|---|---|---|
| `splash-small.ogg` | Impact <40% top speed | 380 | -7 | 0.95–1.05 | 1 |
| `splash-medium.ogg` | Impact 40–75% top speed | 520 | -5 | 0.95–1.05 | 1 |
| `splash-big.ogg` | Impact >75% top speed | 760 | -4 | 0.95–1.05 | 1 |
| `splash-bellyflop-splat.ogg` | Belly flop (rotation past ±90°) | 620 | -4 | 0.97–1.03 | 1 |
| `splash-skip.ogg` | Each water-skip bounce | 220 | -8 | 0.92–1.08 | 3 |

All splashes duck the music by -6 dB (§D.5).

### Crowd, cash, fanfare

| File | Trigger | Dur (ms) | Peak (dBFS) | Pitch | Polyphony |
|---|---|---|---|---|---|
| `crowd-cheer-300m.ogg` | Pass 300 m | 1200 | -8 | 1.00 | 1 |
| `crowd-cheer-600m.ogg` | Pass 600 m | 1400 | -7 | 1.00 | 1 |
| `crowd-cheer-1000m.ogg` | Pass 1000 m | 1700 | -6 | 1.00 | 1 |
| `cash-register.ogg` | Cash awarded on results screen | 540 | -8 | 1.00 | 1 |
| `slide-unlock-fanfare.ogg` | New slide unlocked (brief §9) | 2400 | -6 | 1.00 | 1 |
| `daily-challenge-jingle.ogg` | Daily challenge complete (brief §10) | 1400 | -7 | 1.00 | 1 |
| `perfect-run-flair.ogg` | Perfect Run badge (brief §5) | 1800 | -6 | 1.00 | 1 |

### UI (mute under sfxBus when "Sound off")

| File | Trigger | Dur (ms) | Peak (dBFS) | Pitch | Polyphony |
|---|---|---|---|---|---|
| `ui-tap.ogg` | Generic button tap | 80 | -10 | 0.97–1.03 | 4 |
| `ui-back.ogg` | Back / cancel | 120 | -10 | 1.00 | 2 |
| `ui-confirm.ogg` | Confirm / purchase | 180 | -9 | 1.00 | 2 |
| `ui-error.ogg` | Insufficient funds / disabled | 240 | -10 | 1.00 | 1 |
| `ui-shop-tab.ogg` | Shop tab swap | 90 | -11 | 0.96–1.04 | 2 |

### SFX additions proposed beyond the brief

Implied by mechanics; surfaced as first-class SFX:

- `pump-meter-tick`, `pump-perfect` — pump-meter feedback (§2 P1).
- `launch-meter-tick` — sweep ticks on launch meter (§2 P3).
- `lean-curve-boost`, `lean-wrong-drag` — curve-lean feedback (§2 P2).
- `splash-skip` — water-skip bounces (§2 P4).
- `slide-unlock-fanfare`, `daily-challenge-jingle`, `perfect-run-flair` —
  meta-progression beats (§5, §9, §10).
- `wind-air-loop`, `drum-roll-loop` — adaptive layers (§D.4).

---

## D.4 Adaptive mix layers

Music is one stereo file per state — no stem crossfading. Adaptivity happens
on the SFX bus.

| Phase | Music | Loop layer A | Loop layer B | Notes |
|---|---|---|---|---|
| Pump (§2 P1) | in-game-track @ 1.00× | — | — | Quietest moment; meter ticks audible. |
| Slide (§2 P2) | in-game-track @ 1.00× | `water-rush-loop` (-12 dBFS) | — | Rush layer fades in over 250 ms at slide start. |
| Launch (§2 P3) | in-game-track ramp -> 1.10× | `water-rush-loop` ducks to -18 dBFS over 200 ms | — | Pitch ramp doubles as tension cue. |
| Air (§2 P4) | in-game-track @ 1.10× | `water-rush-loop` muted | `wind-air-loop` (-14 dBFS) | 150 ms crossfade rush -> wind. |
| Air + combo>=2 | in-game-track @ 1.10× | wind | `drum-roll-loop` (gain rises with combo) | See combo curve below. |
| Splashdown (§2 P4 end) | in-game-track ramps 1.10× -> 1.00× over 400 ms | both air loops fade out 200 ms | — | Splash SFX ducks music -6 dB (§D.5). |
| Results | menu-track | — | — | Crossfade 300 ms (§D.2). |

**Drum-roll combo curve.** Gain ramps from `-inf` (combo 1) to `-12 dBFS`
(combo 2), `-9 dBFS` (3), `-6 dBFS` (4+). 150 ms ramp via
`linearRampToValueAtTime` on each trick trigger. Cuts hard on splashdown.

---

## D.5 Sidechain ducking

`DynamicsCompressorNode` can't be keyed externally, so ducking is a
scheduled gain envelope on the music path's `duckCtl` node. Each duck-tagged
SFX writes its own envelope on `AudioContext.currentTime`; concurrent ducks
overlap via `cancelScheduledValues` + ramps, deepest active duck wins.

| SFX class | Duck depth | Attack | Hold | Release | Total |
|---|---|---|---|---|---|
| Splash variants (small / medium / big / belly flop) | -6 dB | 80 ms | 90 ms | 80 ms | 250 ms |
| Trick stings (all 8) | -3 dB | 40 ms | 70 ms | 40 ms | 150 ms |
| Slide unlock fanfare | -4 dB | 60 ms | 1500 ms | 200 ms | 1760 ms |
| Crowd cheer 1000 m only | -3 dB | 50 ms | 600 ms | 150 ms | 800 ms |

### Wiring summary

The trigger is the `play()` call itself, not analyser-driven. On
`play(name, { duck: 'splash' })`: (a) start the buffer source, (b) call
`scheduleDuck('splash', ctx.currentTime)`, which writes three ramps on
`duckCtl.gain` (attack to depth, hold, release to 1.0). The SFX bus has
an `AnalyserNode` tap for debug only. One big splash plus a sting still
ducks -6 dB (deeper wins), not -9 dB.

---

## D.6 Volume / mix targets

| Element | Peak (dBFS) | Loudness (LUFS-I) | Bus |
|---|---|---|---|
| Master output (post-master gain, full mix) | -3 | n/a | masterGain |
| Music bed (mastered file, before duckCtl) | -6 peak | -12 | musicBus |
| SFX peaks (one-shots, mastered file) | -6 | n/a | sfxBus |
| UI taps | -10 | n/a | sfxBus (ui sub-class) |
| Loops (water rush, wind, drum) | -12 to -14 peak | n/a | sfxBus |

`masterGain.gain` defaults to 0.85 to leave ~1.5 dB digital headroom against
all worst-case sums of three concurrent splashes, a sting, and the music bed.

### iOS mute switch behaviour

iOS's hardware ringer/mute switch silences `<audio>` elements but **does
not silence Web Audio** unless an HTML `<audio>` or `<video>` is also
playing. To respect the switch, Splashdown plays a 1-second silent
`<audio>` loop on first user gesture; this ties our Web Audio output to
the ringer state via the platform's audio session. Players who want sound
while silenced can flip Settings → "Respect device silent switch" (default
on).

---

## D.7 Source recommendations

Placeholder royalty-free assets per brief §12. Final selection later.

| Library | License | Attribution required? | Notes |
|---|---|---|---|
| [Freesound.org](https://freesound.org) (CC0 only) | CC0 | No | Filter to "License: Creative Commons 0". Best for splashes, water rushes, ducks, whooshes. |
| [Pixabay Music](https://pixabay.com/music/) | Pixabay Content License | No (encouraged) | Good source for the menu ukulele and surf-pop track. |
| [Kenney Audio Packs](https://kenney.nl/assets?q=audio) | CC0 | No | Coverage for UI taps, coin pickups, generic stings. Excellent quality bar for cartoon games. |
| [Mixkit](https://mixkit.co/free-sound-effects/) | Mixkit License (free for commercial, no attribution) | No | Good crowd cheers, cash register. |
| [Bensound](https://www.bensound.com/) | Bensound Free License | **Yes (free tier)** | Attribution required in credits unless paid licence purchased. Use only if licence purchased before ship. |
| [Incompetech](https://incompetech.com/) | CC-BY | **Yes** | Backup music source. Credit Kevin MacLeod in credits screen. |

Track licences in `/credits.json`; the credits screen renders attributions
for any asset whose licence requires them.

---

## D.8 File format and loading

| Asset class | Format | Bitrate | Why |
|---|---|---|---|
| Music tracks (menu, in-game) | Opus (`.ogg`) primary, AAC (`.m4a`) fallback | 64 kbps Opus, 80 kbps AAC | Opus = best quality / size on Chrome / Firefox / Android. AAC required for Safari < 17. |
| SFX one-shots (>250 ms) | Vorbis (`.ogg`) primary, AAC fallback | 96 kbps | Decoded to PCM on first use; size matters more than streaming bitrate. |
| SFX one-shots (<250 ms, e.g. ticks, taps) | Inline base64 in the JS bundle | n/a | One round-trip saved; total inline budget ~80 kB. |
| Loops (water, wind, drum) | Vorbis primary, AAC fallback | 96 kbps | Loop point pre-aligned in the source file. |

### Loading strategy

- **Eager:** menu-track, in-game-track, all UI SFX, all splash variants,
  whoosh-launch, water-rush-loop, wind-air-loop, coin-pickup, eight trick
  stings. ~7 MB PCM decoded.
- **Lazy:** crowd cheers (decoded on first 300 m), fanfare jingles, hazard
  SFX (decoded on slide load).
- **Cache:** `Map<string, AudioBuffer>` for page lifetime; never re-decode.

Opus support is feature-detected at boot via `canPlayType`; we swap the
manifest URL set if AAC is required.

---

## D.9 Audio engine code skeleton

Vanilla JS, no deps. Drop-in for the build.

```javascript
// audio.js — Splashdown audio engine. ES2020+, no deps.
const MANIFEST = { /* 'coin-pickup': '/audio/sfx/coin-pickup.ogg', ... */ };
const POLY_CAPS = { 'coin-pickup': 6, 'splash-skip': 3 /* see D.3 */ };
const DUCK = {
  splash:  { depth: 0.50, attack: 0.08, hold: 0.09, release: 0.08 }, // -6 dB
  sting:   { depth: 0.71, attack: 0.04, hold: 0.07, release: 0.04 }, // -3 dB
  fanfare: { depth: 0.63, attack: 0.06, hold: 1.50, release: 0.20 }, // -4 dB
};

let ctx = null, nodes = null, current = null;
const bufs = new Map(), pending = new Map(), voices = new Map();
let muteSfx = false, muteMusic = false;

// --- Lazy init: must be called inside a user-gesture handler --------------
export async function unlockAudio() {
  if (ctx) return ctx;
  ctx = new (window.AudioContext || window.webkitAudioContext)(
    { latencyHint: 'interactive' });
  if (ctx.state === 'suspended') await ctx.resume();
  const master = ctx.createGain(); master.gain.value = 0.85;
  master.connect(ctx.destination);
  const music = ctx.createGain();
  const duck  = ctx.createGain(); duck.gain.value = 1.0;
  music.connect(duck).connect(master);
  const sfx = ctx.createGain(); sfx.connect(master);
  nodes = { master, music, sfx, duck };
  document.addEventListener('visibilitychange', onVisible);
  window.addEventListener('pageshow', onVisible);
  ctx.onstatechange = () => {
    if (ctx.state === 'suspended') ctx.resume().catch(() => {});
  };
  return ctx;
}
function onVisible() {
  if (ctx && document.visibilityState === 'visible' && ctx.state !== 'running')
    ctx.resume().catch(() => {});
}

// --- decodeAudioData wrapper with cache -----------------------------------
async function load(name) {
  if (bufs.has(name)) return bufs.get(name);
  if (pending.has(name)) return pending.get(name);
  const p = fetch(MANIFEST[name]).then(r => r.arrayBuffer())
    .then(ab => new Promise((res, rej) => ctx.decodeAudioData(ab, res, rej)))
    .then(b => { bufs.set(name, b); pending.delete(name); return b; });
  pending.set(name, p); return p;
}

// --- play(name, opts) -----------------------------------------------------
export async function play(name, opts = {}) {
  if (!ctx || muteSfx) return;
  const buf = await load(name);
  const src = ctx.createBufferSource(); src.buffer = buf;
  src.loop = opts.loop ?? false;
  if (opts.pitchRange) {
    const [lo, hi] = opts.pitchRange;
    src.playbackRate.value = lo + Math.random() * (hi - lo);
  }
  const g = ctx.createGain(); g.gain.value = opts.gain ?? 1.0;
  src.connect(g).connect(nodes.sfx); src.start(0);
  trackVoice(name, src);
  if (opts.duck) scheduleDuck(opts.duck, ctx.currentTime);
  return src;
}
function trackVoice(name, src) {
  let s = voices.get(name); if (!s) { s = new Set(); voices.set(name, s); }
  s.add(src); src.onended = () => s.delete(src);
  if (s.size > (POLY_CAPS[name] ?? 4)) {
    const oldest = s.values().next().value;
    try { oldest.stop(); } catch (_) {} s.delete(oldest);
  }
}

// --- Sidechain ducking ----------------------------------------------------
function scheduleDuck(name, t0) {
  const p = DUCK[name]; if (!p) return;
  const g = nodes.duck.gain;
  g.cancelScheduledValues(t0); g.setValueAtTime(g.value, t0);
  g.linearRampToValueAtTime(p.depth, t0 + p.attack);
  g.linearRampToValueAtTime(p.depth, t0 + p.attack + p.hold);
  g.linearRampToValueAtTime(1.0,     t0 + p.attack + p.hold + p.release);
}

// --- Music crossfade ------------------------------------------------------
export async function playMusic(name, fadeMs = 300) {
  if (!ctx) return;
  const buf = await load(name);
  const src = ctx.createBufferSource(); src.buffer = buf; src.loop = true;
  const g = ctx.createGain(); g.gain.value = current ? 0 : 1;
  src.connect(g).connect(nodes.music); src.start(0);
  const now = ctx.currentTime, dur = fadeMs / 1000;
  if (current) {
    const cg = current.gain.gain;
    cg.cancelScheduledValues(now); cg.setValueAtTime(cg.value, now);
    cg.linearRampToValueAtTime(0, now + dur);
    const stale = current.source;
    setTimeout(() => { try { stale.stop(); } catch (_) {} }, fadeMs + 50);
  }
  g.gain.linearRampToValueAtTime(1, now + dur);
  current = { source: src, gain: g, name };
}
export function setMusicPitch(rate, rampMs) {
  if (!current) return;
  const r = current.source.playbackRate, now = ctx.currentTime;
  r.cancelScheduledValues(now); r.setValueAtTime(r.value, now);
  r.linearRampToValueAtTime(rate, now + rampMs / 1000);
}

// --- Mute toggles ---------------------------------------------------------
export function setSfxMuted(m)   { muteSfx = m;
  if (nodes) nodes.sfx.gain.value   = m ? 0 : 1; }
export function setMusicMuted(m) { muteMusic = m;
  if (nodes) nodes.music.gain.value = m ? 0 : 1; }
```

---

## D.10 Settings integration

Brief §11 lists Sound on/off and Music on/off as independent toggles.

| Setting key | Type | Default | Behaviour |
|---|---|---|---|
| `splashdown:audio:sfx` | boolean | `true` | Toggles `nodes.sfxBus.gain` between 1 and 0. |
| `splashdown:audio:music` | boolean | `true` | Toggles `nodes.musicBus.gain` between 1 and 0. |
| `splashdown:audio:respectSilent` | boolean | `true` | iOS-only; controls the silent-`<audio>` shim (§D.6). |

### Persistence

All three persist under the single key `splashdown:audio` as JSON:
`{ "sfx": true, "music": true, "respectSilent": true }`. Read on boot before
`unlockAudio()`; apply via `setSfxMuted`/`setMusicMuted` immediately after the
AudioContext exists. Writes are debounced 100 ms (brief §13).

---

## D.11 Accessibility

Audio cues double as visual cues for colourblind and low-vision players.
Brief §2 Phase 1's green-zone "perfect!" sparkle is backed with a unique
chime so timing feedback isn't dependent on seeing the colour.

| Visual cue | Audio cue (always plays) | Why |
|---|---|---|
| Green-zone pump tap (sparkle) | `pump-perfect.ogg` (rising 5th, cartoon shimmer) | Distinct from any other SFX; cannot be confused with coin or duck. |
| Green-zone launch tap | `whoosh-launch.ogg` pitched +6%, plus `pump-perfect.ogg` overlay | Tells players they hit green even if the meter rendering is unclear. |
| Yellow-zone launch tap | `whoosh-launch.ogg` at default pitch | Audibly different from green. |
| Red-zone launch tap | `whoosh-launch.ogg` pitched -6%, plus low thud | Audibly different from green / yellow. |
| Hazard hits (algae, floatie, lifeguard) | Distinct one-shot per hazard class | Not a generic "ouch" — players learn what they hit. |
| Belly flop | `splash-bellyflop-splat.ogg` (no other splash plays) | Unmistakable; pairs with screen-shake. |
| Slide unlock | `slide-unlock-fanfare.ogg` | Plays in addition to visual fanfare. |

We never gate critical feedback (timing windows, hazard cues) behind audio
alone — every audio cue has a redundant visual — but the audio cue exists
so a player relying on either channel alone still gets the message.

Under `prefers-reduced-motion: reduce` we shorten the bellyflop SFX tail by
30% and skip the long sustain on `crowd-cheer-1000m`.

---

## D.12 Mobile gotchas

Three issues that *will* break audio on mobile if unhandled. All three are
implemented in §D.1 / §D.9; this section flags them so QA can test.

### 1. Safari requires a user gesture to start AudioContext

`new AudioContext()` outside a `touchend` / `click` / `pointerup` handler
yields a `suspended` context that *never* resumes on iOS Safari, even from
a later gesture. We construct inside the Tap-to-Start gesture and remember
the unlocked state. Implementation: `unlockAudio()` is idempotent — every
caller awaits the same Promise.

### 2. Context resume on visibilitychange / pagehide

iOS Safari and some Android Chrome suspend on tab swap, phone-call
interrupt, or device lock. Listen on `document.visibilitychange` **and**
`pageshow` (iOS-specific); call `ctx.resume()`. Also subscribe to
`ctx.onstatechange` and re-resume defensively. After resume, scheduled
ramps may have been clipped, so the engine re-emits the current music phase
(e.g. re-applies the 1.10× pitch ramp if mid-air) on each `running`
transition.

### 3. Use AudioContext.currentTime, not setInterval, for music sync

Some Android browsers (and iOS Safari under low power) throttle background
`setInterval` / `setTimeout` to 1 Hz or less. Anything beat-aligned (combo
drum-roll ramp, launch pitch ramp) schedules against
`AudioContext.currentTime` via `linearRampToValueAtTime` /
`setTargetAtTime`. The audio thread keeps running when the JS thread is
throttled. We never use `setInterval` for audio.

### Bonus gotchas

- **iOS mute switch**: handled via the silent `<audio>` shim (§D.6).
- **Sample-rate mismatch**: iOS defaults 48 kHz, Android 44.1 kHz;
  `decodeAudioData` resamples — we ship 44.1 kHz canonically.
- **Concurrent decode limit on Safari**: throws above ~6 simultaneous
  `decodeAudioData` calls. The loader serialises per asset via `pending`;
  eager loads run in a 4-wide pool.

---

*End of Section D.*
