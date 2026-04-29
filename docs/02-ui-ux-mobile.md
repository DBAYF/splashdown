# Section B — UI / UX & Mobile-First Controls

> Expands brief §3 (Controls) and §11 (UI screens) with mobile-first detail.
> Mobile portrait is primary; desktop is secondary. Numbers in the brief are
> authoritative; this section only adds layout, hitbox, transition, and
> accessibility specifics. Where this section diverges from the brief, the
> divergence is called out inline.

---

## B.1 Layout philosophy

### B.1.1 Reference viewport
Baseline: **390 × 844 CSS px (portrait)**. Canvas DPR capped at 2.0 to hold 60fps on mid-tier Android (brief §0).

### B.1.2 Safe zones (portrait)
```
              ┌────────────┐ ← notch / dyn island
 ┌────────────┴────────────┴───────────┐
 │ TOP STRIP 44px [ HUD top ]          │
 │  PLAY AREA  (canvas)                │
 │ BOTTOM STRIP 120px [ action btns ]  │
 └─────────────────────────────────────┘
              │ home-indicator 34px    │
              └────────────────────────┘
```
- Top inset: `max(env(safe-area-inset-top), 12px)`. Bottom: `max(…inset-bottom, 16px)`. Sides honoured.
- Critical readouts (Distance, Cash) sit **below** the cutout; decorative splashes may bleed under.

### B.1.3 Thumb reach (one-handed portrait, right-hand grip)
```
 ┌─────────────────────────────────────┐
 │ ░░ FAR  (info only)                 │
 │ ▒▒▒▒ MID  (secondary taps)          │
 │ ▓▓▓▓▓▓ COMFORT (action btn) ◄── btn │
 └─────────────────────────────────────┘
```
- Action button centred at `(viewportW − 88, viewportH − 120)`.
- Trick buttons (bottom-left) sit in MID for a right-hand player; left-handers mirror via Settings (B.6.4).

### B.1.4 Viewport units
| Unit | Use | Why |
|---|---|---|
| `100svh` | Layout containers, HUD anchors | Stable when URL bar is visible — buttons don't jump |
| `100dvh` | Background canvas height | Fills space as URL bar collapses |
| `100lvh` | Decorative parallax backdrop | OK to bleed behind UI |
| `100vh` | NEVER | iOS Safari bug |

Critical interactive elements use `svh`; canvas uses `dvh`.

### B.1.5 Orientation — recommend portrait
Justification: (1) Brief §3 places action/trick buttons for portrait thumb arcs. (2) Vertical launch meter (§2 Phase 3) reads naturally tall. (3) One-handed play. (4) Side-scrolling camera works because the world scrolls past a tall window — the player sees slide ahead and airborne arc upward. We attempt `screen.orientation.lock('portrait-primary')` on first user gesture; degrade silently if unsupported.

### B.1.6 Aspect-ratio bounds
- Min **9:20** (e.g. 360×800) — scale UI down 8% via `--ui-scale`.
- Max **2:3** (iPad portrait, foldables) — letterbox with parallax.
- Desktop: assume 16:10 down to 4:3; canvas max 1280 CSS px wide.

### B.1.7 Cash counter persistence (brief §11)
Visible on Main Menu, Slide Select, Pre-Run, Results, Shop, Leaderboard, Settings. **Hidden during In-Run HUD** (replaced by run-cash, same position, prefixed `+`). Same DOM node across menu screens — animated by transform only (no remount, no digit pop). Source: persistence layer (brief §13), 200ms-debounced writes. Count-up animation: B.7.4.

---

## B.2 The eight screens

### B.2.1 Main Menu (brief §11)
**Portrait**
```
┌─────────────────────────────────┐
│ ☰                       💰 1,250│
│       ░░ TITLE  ART ░░          │
│       SPLASHDOWN  HERO          │
│   ┌─────────────────────────┐   │
│   │          PLAY           │   │
│   └─────────────────────────┘   │
│   ┌─────────┐ ┌─────────┐       │
│   │  SHOP   │ │ SLIDES  │       │
│   └─────────┘ └─────────┘       │
│   ┌─────────┐ ┌─────────┐       │
│   │ LEADER  │ │SETTINGS │       │
│   └─────────┘ └─────────┘       │
│  Last run: 487m  ★ Perfects: 2  │
└─────────────────────────────────┘
```
**Landscape:** title art left, button column right, cash top-right, last-run hint bottom-left.

| Element | Position | Size px | Hitbox | Font |
|---|---|---|---|---|
| Cash counter | top-right inset+12 | auto×32 | n/a | 18 SemiBold |
| Title art | top 38% | full×38% | n/a | — |
| PLAY | centre 60% Y | 280×72 | 280×80 | 24 Bold |
| SHOP / SLIDES | row 70% Y | 132×56 | 132×64 | 18 SB |
| LEADER / SETTINGS | row 78% Y | 132×56 | 132×64 | 18 SB |
| Last-run hint | bottom centre | auto×16 | n/a | 12 R |

Transitions: in = parallax fade 200ms ease-out + title scale 0.96→1.0, 220ms cubic-bezier(.2,.8,.2,1.05) (juicy overshoot, brief §1). Out = cross-fade 180ms.

Focus order: PLAY → SHOP → SLIDES → LEADERBOARD → SETTINGS.

### B.2.2 Slide Select (brief §11, §9)
```
┌─────────────────────────────────┐
│ ←                       💰 1,250│
│        WATER PARK MAP           │
│   ╭───╮ Sunny (UNLOCKED) 487m   │
│   │ ☼ │  ╭───╮ Twister 200m ✓   │
│   ╰───╯  │ 🌀│                  │
│   ╭───╮  ╰───╯                  │
│   │ 🔒│ Mega — 500m to unlock   │
│   ╰───╯  ╭───╮ ╭───╮            │
│          │🌋 │ │🌌 │            │
│          ╰───╯ ╰───╯            │
│   ┌─────────────────────────┐   │
│   │   START on SUNNY ▶      │   │
│   └─────────────────────────┘   │
└─────────────────────────────────┘
```
Landscape: nodes laid horizontally as a path; START fixed bottom-right.

| Element | Pos | Size | Hitbox | Font |
|---|---|---|---|---|
| Back arrow | top-left | 40×40 | 56×56 | 24 |
| Slide node | per layout | 88×88 | 110×110 | label 14 SB |
| START | bottom centre | 280×64 | 280×72 | 22 Bold |

Locked nodes: greyscale + unlock copy; tap shakes 200ms with tooltip. Transitions: in slide-up 240ms cubic-bezier(.2,.8,.2,1); node select 120ms scale 1→1.08 ease-out; out cross-fade 180ms. Focus: Back → nodes (unlock order) → START.

### B.2.3 Pre-Run Loadout (brief §11)
```
┌─────────────────────────────────┐
│ ←   SUNNY SLIDE         💰 1,250│
│ ┌────────────┐  ┌──────────┐    │
│ │ CHARACTER  │  │ TUBE   → │    │
│ │ PREVIEW    │  │ WAX    → │    │
│ │ on tube    │  │ BOOST  → │    │
│ │            │  │ OUTFIT → │    │
│ └────────────┘  │ BUDDIES→ │    │
│                 └──────────┘    │
│   ┌─────────────────────────┐   │
│   │         START           │   │
│   └─────────────────────────┘   │
└─────────────────────────────────┘
```
Landscape: preview left half, chip column right; START bottom-right.

| Element | Pos | Size | Hitbox | Font |
|---|---|---|---|---|
| Back | top-left | 40×40 | 56×56 | 24 |
| Slide-name label | top centre | auto×24 | n/a | 16 SB |
| Loadout chip | right column | 168×64 | 168×72 | 14R/16SB |
| START | bottom centre | 280×72 | 280×80 | 24 Bold |

Each chip's `→` jumps to the matching Shop tab (lazy-mounted, B.10.4); returning preserves scroll. Transitions: in slide-left 240ms; chip→Shop shared-element morph 280ms. Focus: Back → chips top-down → START.

### B.2.4 In-Run HUD — full spec in §B.3.

### B.2.5 Results (brief §11)
```
┌─────────────────────────────────┐
│        RUN COMPLETE             │
│           ┌──────────┐          │
│           │   487m   │   64 Bold│
│           └──────────┘  count-up│
│        ┌─NEW BEST!─┐            │
│        └───────────┘            │
│  Distance ............... 487   │
│  Tricks (Cannonball) .... 200   │
│  Tricks (Front Spin) .... 250   │
│  Combo ×1.2 ............. +90   │
│  Coins (×14) ............ 140   │
│  Splash (clean +10%) .... +98   │
│  ─────────────────────────────  │
│  TOTAL ..............  $1,165   │
│ ┌────────┐ ┌────────┐ ┌──────┐  │
│ │CONTINUE│ │ REPLAY │ │ MENU │  │
│ └────────┘ └────────┘ └──────┘  │
└─────────────────────────────────┘
```
Landscape: distance left, breakdown right column; buttons bottom-right.

| Element | Pos | Size | Hitbox | Font |
|---|---|---|---|---|
| Distance | centre 22% Y | auto×80 | n/a | 64 Bold |
| New Best banner | overlay 30% Y | 220×44 | n/a | 18 Bold |
| Breakdown | 40–70% Y | full−32 | n/a | 16 Mono |
| TOTAL | end of breakdown | full−32 | n/a | 22 Bold |
| CONTINUE / REPLAY / MENU | bottom row | 110×56 | 110×64 | 16 SB |

Transitions: in scale-fade 320ms cubic-bezier(.2,.8,.2,1.1); count-up B.7.4; CONTINUE→Shop slide-left 240ms; REPLAY→run smash-cut 80ms with white flash 60ms; MENU slide-right 240ms. Focus: CONTINUE → REPLAY → MENU.

### B.2.6 Shop (brief §11, §8)
```
┌─────────────────────────────────┐
│ ←                       💰 1,250│
│ TUBE | WAX | BOOST | FIT | BUDS │
│ ┌────────────────────────────┐  │
│ │ Pool Noodle      EQUIPPED  │  │
│ │ Basic Donut         $300   │  │
│ │  "More float, less drag"   │  │
│ │ Double Donut      $1,200   │  │
│ │ Inflatable Raft   $4,000   │  │
│ │  Need $2,750 more (greyed) │  │
│ └────────────────────────────┘  │
└─────────────────────────────────┘
```
Landscape: tabs top, two-column card grid below.

| Element | Pos | Size | Hitbox | Font |
|---|---|---|---|---|
| Tab strip | y=44 | full×44 | tab 76×44 | 14 SB |
| Card | scroll list | full−24×88 | full card | 16 SB / 13 R |
| Buy | per card right | 80×36 | 80×44 | 14 Bold |

Tab switch x-fade 160ms (snappy, brief §11). Buy success: card shake 180ms + sparkle, cash counter ramp B.7.4. Focus: Back → tabs → cards top-down → buy.

### B.2.7 Leaderboard (brief §11)
```
┌─────────────────────────────────┐
│ ←   LEADERBOARD         💰 1,250│
│      [ ALL-TIME ] [ DAILY ]     │
│  1. pufferfish99 ........ 4,820 │
│  2. surfdaddy ........... 4,615 │
│ ─────────────────────────────── │
│ 17. YOU ★ ............... 1,287 │
│ ─────────────────────────────── │
│ 18. toastmaster ......... 1,250 │
│ 19. ducky ............... 1,201 │
│ ...  (top 100, virtualised)     │
└─────────────────────────────────┘
```
Landscape: tabs top-centre, two-column list.

| Element | Pos | Size | Hitbox | Font |
|---|---|---|---|---|
| Tab toggle | top | 240×36 | 240×44 | 14 SB |
| Player row pinned | sticky | full×44 | full×44 | 16 SB |
| List item | scroll | full×36 | full×36 | 14 R |

Player's row has `★`, stays visible while scrolling. Transitions: in fade 180ms; tab x-fade 120ms. Focus: Back → tab toggle → list (PageUp/PageDown).

### B.2.8 Settings (brief §11, §13)
```
┌─────────────────────────────────┐
│ ←   SETTINGS            💰 1,250│
│ Sound          [ ON ] [ OFF ]   │
│ Music          [ ON ] [ OFF ]   │
│ Tilt controls  [ ON ] [ OFF ]   │
│ Reduce motion  [ ON ] [ OFF ]   │
│ Colourblind    [ ON ] [ OFF ]   │
│ Audio cues     [ ON ] [ OFF ]   │
│ Left-hand mode [ ON ] [ OFF ]   │
│ Calibrate tilt → [ CALIBRATE ]  │
│ ─────────────────────────────── │
│      [ RESET PROGRESS ]         │
└─────────────────────────────────┘
```
Landscape: two columns of rows, RESET full-width bottom.

| Element | Pos | Size | Hitbox | Font |
|---|---|---|---|---|
| Setting row | stacked | full×56 | full×56 | 16 R |
| ON/OFF segmented | row right | 120×36 | 120×44 | 14 SB |
| CALIBRATE | inline | 110×36 | 110×44 | 14 SB |
| RESET PROGRESS | bottom | 220×48 | 220×56 | 16 Bold |

Tilt row disables with tooltip "Not available — tilt permission denied" if iOS denied (B.5.3). RESET opens confirm modal (B.7.3). Transitions: in slide-up 220ms; toggle ripple 120ms ease-out. Focus: Back → rows → CALIBRATE → RESET PROGRESS.

---

## B.3 In-Run HUD (canvas-rendered — see B.10.1)

Anchors computed from container `svh` so URL-bar collapse during gameplay does not move HUD elements.

```
┌─────────────────────────────────┐
│ 0:42        487m         ⏸      │ top: timer · distance · pause
│             +$320               │ run-cash below
│      ░░ phase overlays ░░       │
│                                 │
│         (action button)         │
└─────────────────────────────────┘
```
Persistent top-bar:
| Element | Pos | Size | Notes |
|---|---|---|---|
| Distance | top centre | 96×36 | 28 Bold `XXXm` |
| Run-cash `+$X` | below distance | 80×20 | 14 SB |
| Pause | top right | 36×36 visual / 56×56 hitbox | B.3.5 |
| Mute (mobile shortcut) | top left | 36×36 / 56×56 | optional |

### B.3.1 Phase 1 — Pump (power meter)
```
┌─────────────────────────────────┐
│            487m                 │
│        ░░ idle character ░░     │
│   ┌─────────────────────────┐   │
│   │■■■■■■░░▓▓▓░░░░░░░░░░░░░░│   │
│   └─────────────────────────┘   │
│              ┌─────────┐        │
│              │   GO!   │        │
│              └─────────┘        │
└─────────────────────────────────┘
```
Bar 280×24 at 70% Y. Sweet spot ▓ green = 15% near peak (brief §2). 1.5s sweep cycle. 2-second pulse on action button — first run only (B.8.3).

### B.3.2 Phase 2 — Slide (lean prompts + speed)
```
┌─────────────────────────────────┐
│ ▎ 78%       487m                │
│ ▎      ←← LEAN  (curve hint)    │
│ ▎      ░ slide spline ░         │
└─────────────────────────────────┘
```
- Speed indicator: vertical bar, left edge, 70% height, value % above.
- Lean prompts rendered 600ms before each curve (curves are not hazards, so shorter than brief §7's 1s hazard rule — explicit divergence).
- Action and trick buttons hidden.

### B.3.3 Phase 3 — Launch (vertical timing meter)
```
┌─────────────────────────────────┐
│             487m                │
│                       ┌─┐       │
│                       │░│ red   │
│                       │▒│ yellow│
│                       │▓│ GREEN │
│                       │▓│ 20%   │
│  (ramp on LEFT)       │▒│       │
│                       │░│       │
│                       └─┘       │
│              ┌─────────┐        │
│              │  TAP!   │        │
│              └─────────┘        │
└─────────────────────────────────┘
```
Meter 32×220 at **70% X, centred Y** — off the ramp (which sits left-centre as the camera scrolls right). Does not block ramp visual. Sweep 0.6s/cycle (brief §2). Bands: red 30% ends, yellow 40%, green 20% centre. Action button label flips to "TAP!" with 1px outline pulse @ 4Hz.

### B.3.4 Phase 4 — Airborne (combo + trick flash)
```
┌─────────────────────────────────┐
│ ┌───── COMBO ──────┐  487m      │
│ │ Cannon→Spin ×1.5 │            │
│ └──────────────────┘            │
│       *  CANNONBALL  *          │
│ ┌──┐ ┌──┐ ┌──┐                  │
│ │Q │ │W │ │E │  (no action btn) │
│ └──┘ └──┘ └──┘                  │
└─────────────────────────────────┘
```
Combo meter 220×36 below distance; slide-in 180ms on first trick, slide-out 220ms on splashdown. Trick name flash: 320ms scale 0.7→1.1→1.0, 200ms hold, 240ms fade. Renders at 35% Y so it doesn't overlap the tube. Three trick buttons appear bottom-left only during this phase (brief §3).

### B.3.5 Pause button — top-right, mis-tap mitigation
Brief §11: "Pause button top-right corner, small." Top-right is also where Cash sits in menus and where grip-adjustments mis-tap. Mitigations:
| Mitigation | Behaviour |
|---|---|
| Visual size | 36×36 |
| Hitbox | 56×56 (generous) |
| Debounce | 250ms — second tap inside window ignored |
| Confirm | Pause overlay slides in 180ms; tapping outside dialog auto-resumes (accidental open costs <500ms) |
| Edge inset | Hitbox inset 8px from screen edge to dodge swipe-down system gestures |

---

## B.4 Touch controls

Brief §3: "Lag-free input is critical — the launch tap especially." All listeners use `pointerdown` (not `click`); `{passive:false}` only when `preventDefault()` is needed.

### B.4.1 Action button
| Spec | Value |
|---|---|
| Visual | 96×96 |
| Hitbox | 96×96 (≥ brief §3 minimum 80×80) |
| Position | bottom-right `(viewportW−88, viewportH−120)` |
| Press | scale 1→0.92 in 60ms, restore 120ms ease-out |
| Audio | UI tap on press, even if no game effect |
| Visibility | Phases 1 & 3 only |

### B.4.2 Drag-to-lean
| Spec | Value |
|---|---|
| Origin | first `pointerdown` x |
| Dead zone | ±16 CSS px from origin |
| Gain curve | piecewise (below) |
| Update | every `pointermove`, capped at rAF (60Hz) |
| Multi-touch | first finger owns lean; trick taps via separate touch IDs |
| Reset | on `pointerup`, lean decays to 0 over 180ms |

```
gain(d):
  d ≤ 16        → 0
  16 < d ≤ 48   → (d−16)/32                    ← 0→1.0 linear
  48 < d ≤ 120  → 1.0 + ((d−48)/72)^1.4        ← 1.0→2.0 accelerating
  d > 120       → 2.0 (clamped)
```

### B.4.3 Tilt + drag — priority
Brief §3: "Both work simultaneously; player can choose." Resolution:
1. Tilt sampled 60Hz, quantised to ±1.0.
2. Drag → ±2.0 (heavy swipe doubles tilt's reach).
3. Effective lean = `clamp(drag + tilt, −2.0, +2.0)`.
4. If `|drag| > 0.4` for >120ms in last 200ms, **drag wins** — tilt scaled to 0 over 180ms (player has chosen touch). Reverts to additive when finger off ≥600ms.

Rationale: mid-game grip changes cause spurious tilt; the active touch is the player's intent.

### B.4.4 Trick buttons (bottom-left, air phase only)
| Button | Pos | Size | Hitbox |
|---|---|---|---|
| Q (Cannonball) | (28, viewportH−120) | 64×64 | 76×76 |
| W (Spin/Superhero) | (108, viewportH−120) | 64×64 | 76×76 |
| E (Handstand) | (188, viewportH−120) | 64×64 | 76×76 |

- Opacity 0 outside Phase 4. Slide-up 200ms entrance on Phase 4 start; slide-down 200ms on splashdown.
- Q+W simultaneous combos (brief §4 Belly-Flop Fakeout) verified by separate `pointerId` tracked per button.
- Pressed visual: bg darkens 20%, scale 0.92, label flashes white.

### B.4.5 Pause button — see B.3.5.

---

## B.5 Tilt controls

### B.5.1 DeviceOrientation setup
Listen on `deviceorientation` for `gamma`. Convert to lean: `clamp(gamma/25, −1, 1)`. Low-pass filter `α=0.25` to suppress jitter.

### B.5.2 iOS permission UX
iOS 13+ requires `DeviceOrientationEvent.requestPermission()` from a user gesture. Prompted on **first PLAY tap**, never on cold load (avoids modal-on-arrival).
```
┌─────────────────────────────────┐
│   Use device tilt to lean?      │
│   You can also drag to lean.    │
│   [ ALLOW TILT ] [ NO THANKS ]  │
└─────────────────────────────────┘
```
ALLOW → `requestPermission()`; granted = tilt-on, denied = tilt-off + Settings tilt row disabled. NO THANKS = tilt-off; re-enabling in Settings re-prompts.

### B.5.3 Calibration
- On Phase 1 start, sample `gamma` 200ms → store as zero-offset.
- Settings → CALIBRATE re-runs for 1s with copy "Hold the phone how you want to play."

### B.5.4 Dead zone & curve
- Dead zone ±2°.
- Curve `sign(g) * pow(|g|/25, 1.2)`, clamped — gentle near zero, accelerates toward edges.
- Settings sensitivity slider 0.5×–1.5× scales the divisor.

### B.5.5 Fallback
If permission denied or API absent → tilt-off, drag-only, one-time toast on Phase 2 start: "Drag anywhere to lean."

---

## B.6 Keyboard mapping

### B.6.1 Game (brief §3 verbatim, plus alts)
| Action | Primary | Alt |
|---|---|---|
| Push off / Launch / Confirm | `Space` | `↑` |
| Lean left | `←` | — |
| Lean right | `→` | — |
| Cannonball (Q) | `Q` | `1` |
| Spin (W) | `W` | `2` |
| Superhero (E) | `E` | `3` |
| Pause | `Esc` | `P` |

### B.6.2 Menu
| Action | Key |
|---|---|
| Focus next / prev | `Tab` / `Shift+Tab` |
| Activate focused | `Enter` or `Space` |
| Back / cancel | `Esc` |
| Tab change (Shop / Leaderboard) | `[` / `]` |
| Quick replay (results) | `R` |
| Continue (results) | `Enter` |

### B.6.3 Focus-visible style
```
:focus-visible {
  outline: 3px solid #FFD400; /* sunny-yellow accent (palette §1) */
  outline-offset: 3px;
  border-radius: inherit;
}
```
Suppressed for mouse modality via `:focus:not(:focus-visible)`.

### B.6.4 Accessibility shortcuts
- `M` toggles mute.
- `Shift+R` opens reset-progress confirm (with typed-text confirmation to prevent fat-finger).
- Holding `?` shows transient keys overlay (≤1.5s).
- Left-hand mode: Settings toggle mirrors trick buttons to bottom-right and action button to bottom-left (touch only).

---

## B.7 Animations & transitions

Brief §11: "All transitions under 400ms." Brief §1: "snappy menus."

### B.7.1 Page-to-page table
| Origin → Target | Style | Duration | Easing |
|---|---|---|---|
| Menu → Slide Select | slide-left | 240ms | cubic-bezier(.2,.8,.2,1) |
| Slide Select → Pre-Run | slide-left | 240ms | cubic-bezier(.2,.8,.2,1) |
| Pre-Run → Run start | radial wipe + cross-fade | 320ms | ease-in-out |
| Run → Results | scale-fade | 320ms | cubic-bezier(.2,.8,.2,1.1) |
| Results → Shop | slide-left | 240ms | cubic-bezier(.2,.8,.2,1) |
| Results → Run (replay) | flash-cut | 80ms | linear (white flash 60ms) |
| Any → Menu | slide-right | 240ms | cubic-bezier(.2,.8,.2,1) |
| Settings open | slide-up | 220ms | cubic-bezier(.2,.8,.2,1) |
| Modal in / out | scale-fade | 180 / 140ms | cubic-bezier(.2,.8,.2,1.1) / ease-in |

### B.7.2 Button-press squash
60ms scale 1→0.92, 120ms 0.92→1.0 with overshoot to 1.03 and back to 1.0. Total 180ms. Shadow disabled mid-squash to sell the press.

### B.7.3 Modal entrance
Backdrop fade 120ms (`#000` 0→0.5α). Dialog scale 0.92→1.0 in 180ms cubic-bezier(.2,.8,.2,1.1). Focus auto-traps inside; first focus on the safe option (Cancel). Esc / outside-tap dismisses, except destructive confirms (need explicit Cancel tap).

### B.7.4 Results count-up ramp
- Number animates `0 → final` over `min(1200ms, final * 1.6ms)` with ease-out-quart.
- Every multiple of 50 plays a `coin-tick` SFX (brief §12 cash-register variant) — subtle, not per-digit.
- Settle: scale 1.0→1.06→1.0 over 180ms.

### B.7.5 "New Best!" banner choreography
Triggered if `distance > stored-best`.
- t=0: spawn off-screen left at 30% Y, scale 0.6.
- 0–200ms: slide to centre, scale 1.0, ease-out-back (overshoot 6%).
- 200–500ms: hold; gradient shimmer sweeps across in 280ms.
- 500–700ms: subtle ±3° wobble.
- 700–1100ms: settle above breakdown.

Total ≤ 1.1s. Never blocks input — CONTINUE / REPLAY remain tappable.

---

## B.8 First-time-user experience

Brief §15 target: complete first run within 60 seconds. No tutorial walls.

### B.8.1 Cold load
Boot canvas + parallax (≤1.2s on mid Android) → Main Menu with PLAY pulsing softly (8% scale wobble at 0.4Hz). No modals.

### B.8.2 First PLAY tap
Tilt permission prompt (B.5.2) appears here, after the user has committed to playing — better grant rate than cold-load nag. Either choice → Slide Select. **First-run only:** auto-select Sunny and skip to Pre-Run after 600ms; subsequent visits show the map normally.

### B.8.3 First Phase 1 — single 2-second pulse
A semi-transparent ring expands from the action button — scale 1.0→1.4, opacity 1→0, 1.0s; second ring offset 0.3s; then fade. Shown only when `firstRunComplete=false` in storage. **No textual instruction** ("no tutorial walls" — brief). The pulse + the visible meter teach the loop.

### B.8.4 Subsequent runs
No pulses, no prompts. Game starts with the meter sweeping and onboarding silence.

---

## B.9 Accessibility

### B.9.1 Text scale
`font-size: clamp(14px, 1rem * var(--ui-scale, 1), 22px)`. Settings → "Larger text" multiplies `--ui-scale` by 1.2 (cap 1.4). HUD reflows but absolute positions are preserved.

### B.9.2 Colourblind palette
Launch meter (§B.3.3) and Phase 1 sweet spot (§B.3.1) zones must read distinctly.
| Zone | Default | Colourblind palette |
|---|---|---|
| Sweet spot (centre) | bright green `#3DDC4A` | bright cyan `#00C8FF` + inset chevrons `>>` |
| Yellow band | `#FFD400` | white `#FFFFFF` + diagonal stripes |
| Red band | `#FF4747` | dark navy `#0E1B45` + solid block + `X` icon |

Patterns + iconography distinguish bands even in greyscale. Phase 1 meter swaps `▓` for `>>`.

### B.9.3 Reduced motion
Honour `prefers-reduced-motion: reduce` automatically; also a Settings toggle.
- Replace screen-shake with a 90ms full-screen flash (`#FFFFFF` α 0.18).
- Kill parallax — single static background layer.
- Particle count −60%.
- Page transitions cap at 140ms ease-in-out (no overshoot).
- "New Best!" banner appears statically — no shimmer, no wobble.

### B.9.4 Audio-only feedback for launch timing
Setting "Launch audio cues." Sweep emits a subtle metronome tick at top/bottom of each cycle and a higher-pitched tick when entering green band (~100ms before exit). Tap fires success-chime vs muted-thud so the player hears which zone they hit.

---

## B.10 Mobile performance tactics for UI

### B.10.1 DOM HUD vs canvas HUD
**Recommendation:** DOM for menus and out-of-run screens; canvas for in-run HUD overlays. Pause button stays DOM on top of the canvas (interaction-critical, low-frequency repaint, accessibility-tree presence). Justification: menus benefit from DOM (free a11y tree, native focus rings, system fonts, easy reflow / i18n; updates infrequent). In-run HUD must update at 60Hz alongside the game; reflowing DOM text on every distance change causes layout thrashing on low-end Android — canvas overlay (sibling layer composited by the same render loop) keeps frame pacing stable and avoids cross-process composition. Pause is low repaint, high interaction value — DOM gains a11y for free.

### B.10.2 CSS containment
- `contain: layout paint style` on each top-level screen.
- `contain: strict` on fixed-size sub-panels (cards, rows). Reduces invalidation scope when Cash counter updates.

### B.10.3 will-change
- Apply `will-change: transform` only while an element is animating.
- **Remove after the animation ends** — leaving it on pegs the GPU layer and exhausts memory on iOS.
- Never apply to large containers (`#root`) — fragments compositing.

### B.10.4 Lazy-mount of off-screen panels
- Each screen is its own component, mounted on navigation.
- Shop tabs lazy-fetch card data on first visit; cached after.
- Leaderboard list virtualised (±20 rows around viewport).
- Results breakdown rows mount progressively in sync with count-up.

### B.10.5 Wake lock
On Phase 1 start, `navigator.wakeLock.request('screen')`. Release on run-end (Results mount) and on Pause (so the screen may dim). Re-request on resume. Silently degrades if API absent.

---

## B.11 Pause behaviour

Brief §3 lists Pause via `Esc` and the top-right button.

### B.11.1 What pauses
| System | On pause |
|---|---|
| Physics simulation | frozen at current state |
| Player input (game) | ignored except resume / quit |
| Music | ducked to 30%, not stopped |
| SFX | new SFX suppressed; in-flight fade out 200ms |
| Particles | frozen (no integration); existing remain on screen |
| Camera | frozen |
| Wake lock | released |

### B.11.2 What keeps animating
- Subtle background sky parallax cloud — one layer, very slow drift. Sells "alive" without distracting.
- Pause overlay UI itself (button hovers, dialog entrance).

### B.11.3 Pause overlay
```
┌─────────────────────────────────┐
│           PAUSED                │
│      [    RESUME       ]        │
│      [    RESTART      ]        │
│      [  QUIT TO MENU   ]        │
└─────────────────────────────────┘
```

### B.11.4 Resume re-sync (launch meter fairness)
The Phase 3 vertical meter sweeps with phase-locked timing (0.6s/cycle, brief §2). Pausing mid-sweep would let an attentive player study the indicator and tap risk-free.

**Re-sync rule on resume during Phase 3:**
1. Freeze the meter for an additional 700ms ramp-in.
2. 3-2-1 countdown overlay (60px digits, 200ms each).
3. Meter restarts from a **random phase offset** uniform in `[0, 0.6s)` — not where it paused.
4. Player tap is **disabled until 200ms after** the meter resumes — eliminates "tap-buffered-during-pause" exploits.

Phase 1 power meter: same approach (countdown + random phase offset + 200ms tap-disable). Phases 2 and 4 do not need re-sync (no tap-timing dependency); they get only the 3-2-1 countdown for clarity.

### B.11.5 Cross-refs
Pause hitbox & debounce B.3.5. Resume animations B.7.1 (modal-out 140ms) then countdown. Brief §11 preserved: "small, top-right."

---

## B.12 Cross-reference index
- §1 (tone) → B.1.4, B.7. §2 (phases) → B.3.1–B.3.4, B.11.4. §3 (controls) → B.4, B.5, B.6.
- §7 (telegraphing) → B.3.2 — lean prompt 600ms; curves are not hazards, so shorter than §7's 1s hazard rule — explicit divergence.
- §11 (UI screens) → B.2.1–B.2.8. §12 (audio) → B.9.4, B.7.4. §13 (persistence) → B.1.7, B.8.3 firstRunComplete flag. §15 (acceptance) → B.8 FTUE 60s goal.
