# Section G — Tricks System

> Expansion of brief §4. Point values, inputs, and combo multipliers derive
> from §4 of `00-BRIEF.md`. Where the brief is silent (timing windows, anim
> frame counts, cancel rules, rotation overrides) this section is
> authoritative.

---

## G.1 Scope

Specifies the eight tricks of Phase 4 (Airborne): full lifecycle, input
grammar, combo math, per-trick animation timelines, edge cases, and a
reference implementation sketch. Targets: 60 fps (1 frame = 16.6667 ms);
touch latency 50 ms pointer-down to state transition; audio + visual
feedback on every STARTING transition.

The eight tricks (brief §4):

| # | Trick              | Brief points | Anchor |
|---|--------------------|--------------|--------|
| 1 | Cannonball         | 200          | §G.5.1 |
| 2 | Front Spin         | 250          | §G.5.2 |
| 3 | Back Spin          | 300          | §G.5.3 |
| 4 | Superhero Pose     | 400 +50/s    | §G.5.4 |
| 5 | Handstand on Tube  | 500 +75/s    | §G.5.5 |
| 6 | Belly-Flop Fakeout | 600          | §G.5.6 |
| 7 | Rocket Surf        | 800          | §G.5.7 |
| 8 | Backflip Combo     | 1000         | §G.5.8 |

---

## G.2 Trick lifecycle state machine

Exactly one active trick at any moment (see §G.10).

```
              +-------+
              | IDLE  |<-----------------------+
              +---+---+                        |
                  | input matched              |
                  v                            |
            +-----------+                      |
            | STARTING  | (windup, 2-6 frames) |
            +-----+-----+                      |
                  | windup ends                |
                  v                            |
        cancel<- ACTIVE  (anim playing)        |
        |         |                            |
        |         | passes commit-frame        |
        |         v                            v
        |      COMMIT  --hit water--->     FORFEIT
        |         |                            |
        |         | anim ends                  |
        |         v                            v
        |     COMPLETE -- award score -->     IDLE
        +-------------------------------------->
```

| State    | Description                                | Transitions out                                          |
|----------|--------------------------------------------|----------------------------------------------------------|
| IDLE     | No trick. Listening.                       | input match -> STARTING                                  |
| STARTING | Windup pose. Sting cued.                   | windup timer -> ACTIVE                                   |
| ACTIVE   | Anim playing. Cancel allowed if cancellable. | cancel -> IDLE; commit-frame -> COMMIT; water -> FORFEIT |
| COMMIT   | Past point-of-no-return.                   | anim end -> COMPLETE; water -> FORFEIT                   |
| COMPLETE | Score awarded. Floater spawned.            | next-frame -> IDLE                                       |
| FORFEIT  | Water touched mid-trick.                   | next-frame -> IDLE                                       |

FORFEIT is distinct from COMPLETE so logs distinguish "dropped" from
"aborted by player." Per §G.8, water during ACTIVE/COMMIT scores 0.

---

## G.3 Per-trick timing summary (§G.6 budget compliance)

```
key:  W=windup  A=active  R=recovery  C=commit-frame index in A
                                            held bonus?
trick                W   A   R  total  C   ms     per sec
-------------------- --- --- --- ----- --- ------ -------
Cannonball            4   8   4   16  A2   267    no
Front Spin            3  12   3   18  A4   300    no
Back Spin             3  12   3   18  A4   300    no
Superhero Pose        4   N   6 10+N  A0  167+    yes +50/s
Handstand on Tube     6   N   6 12+N  A0  200+    yes +75/s
Belly-Flop Fakeout    4  16   4   24  A6   400    no
Rocket Surf           5  18   3   26  A8   433    no
Backflip Combo        3  18   3   24  A6   400    no
```

`N` = held duration, capped 240f / 4 s (§G.5.4).

---

## G.4 Input grammar

Symbols:

```
TAP_X         single press of X, hold <100 ms
HOLD_X(t)     sustained press of X, duration >= t s
THEN          strict temporal sequence
WITHIN(t)     next event within t s of previous edge
SIM           two down-edges within 80 ms simultaneity buffer
DIR_LEFT      lean-left (Left arrow / drag-left / tilt-left)
DIR_RIGHT     lean-right
```

Productions:

```
Cannonball       := TAP_Q
FrontSpin        := HOLD_DIR_RIGHT(t >= 0.20s)
BackSpin         := HOLD_DIR_LEFT(t >= 0.20s)
SuperheroPose    := TAP_W                  // optional HOLD_W(t) for bonus
Handstand        := TAP_E                  // optional HOLD_E(t) for bonus
BellyFlopFakeout := TAP_Q SIM TAP_W
RocketSurf       := TAP_E THEN HOLD_DIR_RIGHT(t >= 0.15s) WITHIN 0.30s
BackflipCombo    := HOLD_DIR_LEFT(t >= 0.40s) THEN TAP_W WITHIN 0.30s
```

### G.4.1 Input buffer

200 ms ring buffer of input edges (down + up). On every down-edge
the manager walks productions in priority order (§G.4.2). Two
specifics: **SIM** — when Q goes down, inspect buffer for W
down-edge in last 80 ms; if present, fire BellyFlopFakeout and
consume both edges (symmetric for W-then-Q). **THEN HOLD_DIR_*** —
arm a 300 ms follow-up window after the first event; if a matching
directional hold reaches its threshold within the window, the
sequence fires.

### G.4.2 Conflict resolution

Priority (highest first):

```
1. BackflipCombo    (HOLD_LEFT 0.40s + TAP_W within 0.30s)
2. RocketSurf       (TAP_E + HOLD_RIGHT 0.15s within 0.30s)
3. BellyFlopFakeout (TAP_Q SIM TAP_W within 80 ms)
4. BackSpin         (HOLD_LEFT 0.20s)
5. FrontSpin        (HOLD_RIGHT 0.20s)
6. Cannonball       (TAP_Q alone)
7. SuperheroPose    (TAP_W alone)
8. Handstand        (TAP_E alone)
```

Longer / more-specific patterns win over shorter prefixes
(hold-left-then-W must resolve to Backflip Combo, not Back Spin).
The manager delays committing while a more-specific production is
still possible. Max resolution latency: 300 ms. Rule of thumb:
**taps fire at down-edge, holds fire on threshold, sequences fire
on the resolving event.**

### G.4.3 Direction lock

Per brief §4: "Tricks lock in input direction — performing a Front
Spin while leaning right is fine; the spin completes regardless of
lean." Once a trick enters STARTING, lean inputs still apply to tube
rotation per the trick's override (§G.5) but cannot trigger a *new*
trick until COMPLETE/FORFEIT (§G.10).

---

## G.5 Per-trick deep specs

### G.5.1 Cannonball — `TAP_Q`, 200 pts

Frames: W4 / A8 / R4 = 16f / 267 ms; commit A2.

- **Pose:** f0 sit-up -> f4 tuck -> f8 ball (peak) -> f12 unfurl -> f16 neutral.
- **Rotation override:** DAMPEN. Angular velocity ×0.6 each tick;
  player lean torque ×0.5. Feels heavy.
- **Cancel:** No. Tuck pose at A2 locks the ball.
- **Score:** flat 200.
- **A/V:** kazoo "boi-oing" STARTING / thud-bass COMMIT; dust puff on
  tuck; eyes squeezed shut; 2-frame camera punch (zoom +3%) on COMMIT.
- **Best timing:** apex. Dampened rotation helps clean splashdown.

### G.5.2 Front Spin — `HOLD_DIR_RIGHT(t >= 0.20s)`, 250 pts

Frames: W3 / A12 / R3 = 18f / 300 ms; commit A4.

- **Pose:** body forward; tube rotates 360 deg forward over 12f (30 deg/frame).
- **Rotation override:** ADD. +30 deg/frame during ACTIVE; player
  lean still applied, capped ±10 deg/frame additional.
- **Cancel:** No once ACTIVE. The 0.20 s lean threshold *is* the
  windup window — releasing before threshold doesn't start it.
- **Score:** flat 250.
- **A/V:** rising whistle / ding; motion-blur trail; hair streams back; thrilled face.
- **Best timing:** mid-rise. Descent risks flipping past 90 deg.

### G.5.3 Back Spin — `HOLD_DIR_LEFT(t >= 0.20s)`, 300 pts

Mirror of Front Spin. Rotation override is **−30 deg/frame** (backwards).
+50 pts because backwards rotation is harder to recover.

- **A/V:** descending whistle / harmonica wah COMPLETE; trail; eyes
  wide on first frame ("oh no"), settle into thrill.
- **Best timing:** rising arc, well before apex; time to counter-lean.

### G.5.4 Superhero Pose — `TAP_W` (hold for bonus), 400 +50/s

Frames: W4 / A=N (60-240) / R6 = 10+N; commit A0 (instantly).

- **Pose:** spread arms (f0-f4) -> cape pose (one fist forward) ->
  hold -> on release: 6f return.
- **Rotation override:** LOCK. Angular velocity = 0 each tick;
  lean torque ×0.3. Iconic "hovering hero."
- **Cancel:** YES. While ACTIVE, lean *opposite* to current tilt
  cancels (fast recovery, no score). Releasing W ends the hold
  normally and scores.
- **Score:** `400 + 50 * floor(held_seconds * 100) / 100`. Hold capped
  at 4.0 s (max bonus +200; total max 600). 1-frame minimum implied.
- **A/V:** trumpet 4-note fanfare / sparkle chime; cape billows
  (3f loop); gold sparkle every 6f; sun-glare flicker.
- **Best timing:** peak hang. Release ≥ 6f before water or FORFEIT.

### G.5.5 Handstand on Tube — `TAP_E` (hold for bonus), 500 +75/s

Same shape as Superhero. Differences:

- **Pose:** crouch (3f) -> kick legs up (3f) -> handstand hold ->
  collapse (3f) -> seated (3f).
- **Rotation override:** SOFT-LOCK. Angular velocity ×0.4 each tick
  (handstands wobble). Lean torque applies but **inverted** (left
  lean tips right) — intentionally tricky.
- **Cancel:** YES. Same rule as Superhero.
- **Score:** `500 + 75 * held_seconds_floor_hundredth`, hold capped
  4.0 s (max bonus +300; total max 800).
- **A/V:** drum-roll / cymbal crash; concentrated face; tube wobbles
  1 px on a 6f cycle.
- **Best timing:** post-launch (long time), or Cosmic Slide low-grav.

### G.5.6 Belly-Flop Fakeout — `TAP_Q SIM TAP_W`, 600 pts

Frames: W4 / A16 / R4 = 24f / 400 ms; commit A6; fake reveal at A10.

- **Pose:** f0 outstretched belly-flop -> f4-f10 hold (face terrified)
  -> f10 wink -> f10-f16 graceful pike -> f16-f24 recover.
- **Rotation override:** LOCK then BOOST. Frames 0-10: zero angular
  velocity (sells the fake). From f10: +20 deg/frame forward.
  "Fake belly-flop, real pike."
- **Cancel:** No. Commit at A6.
- **Score:** flat 600.
- **A/V:** horn stab / record-scratch at f10 ("sike") / cheer-applause
  COMPLETE; monochrome-vignette filter f0-f10; colour pops at f10
  with 8-particle confetti burst.
- **Best timing:** mid-flight, ≥ 0.5 s before splashdown.

### G.5.7 Rocket Surf — `TAP_E THEN HOLD_DIR_RIGHT(t >= 0.15s) WITHIN 0.30s`, 800 pts

Frames: W5 / A18 / R3 = 26f / 433 ms; commit A8; peak thrust at A12.

- **Pose:** crouch (5f) -> stand one-foot-forward (3f) -> arms-back
  wind-tunnel (8f peak) -> wind-down (4f) -> seated (3f).
- **Rotation override:** LOCK + propel. Angular velocity zeroed.
  Tube receives +12% horizontal velocity per second, stacking
  linearly across 18 active frames (the "rocket").
- **Cancel:** No. Once windup completes the player is committed.
- **Score:** flat 800. Velocity bonus extends distance, indirectly
  feeding brief §5 final cash.
- **A/V:** rocket ignition whoosh / sustained whoosh / pop; flame
  trail (8f loop); pure determination; mild screen-shake (1 px, 12f).
- **Best timing:** early air phase. Bonus pays off when distance remains.

### G.5.8 Backflip Combo — `HOLD_DIR_LEFT(t >= 0.40s) THEN TAP_W WITHIN 0.30s`, 1000 pts

Frames: W3 / A18 / R3 = 24f / 400 ms; commit A6; apex of flip at A9.

- **Pose:** lean back (3f, overlapping the 0.40 s left-hold windup)
  -> tube rotates 540 deg backward over 18f (30 deg/frame)
  -> last 3 active frames straighten into stuck landing pose -> 3f recovery.
- **Rotation override:** OVERRIDE. Angular velocity fixed at
  −30 deg/frame for 18f; player lean ignored. Precise 540 deg every time.
- **Cancel:** No. Predictability is the value.
- **Score:** flat 1000.
- **A/V:** snare-roll during left-hold (windup-recognised cue) +
  kazoo arpeggio (no voice acting, brief §12) / applause; rotation
  blur; hands-on-knees flip tuck for middle 12f; gold confetti burst.
- **Best timing:** mid-flight. 1.5 turns ends facing forward (usually clean). Too late risks FORFEIT.

---

## G.6 Animation budget

```
                       min  max  target
trick anim length (f)   12   24   16-20
windup length (f)        2    6    3-5
recovery length (f)      3    6    3-4
                  ms   200  400  267-333
```

All eight tricks fall in this band; Rocket Surf is longest at 26f
(433 ms) — accepted because its velocity bonus needs runway. Holdable
tricks (Superhero, Handstand) have fixed windup+recovery (10-12f)
plus variable hold capped 240f / 4 s.

---

## G.7 Combo system math

### G.7.1 Multiplier ladder (brief §4)

```
unique tricks landed   multiplier
--------------------   ----------
        1                 1.0
        2                 1.2
        3                 1.5
        4 or more         2.0
```

A "landed" trick reached COMPLETE (not FORFEIT). "Unique" = distinct
trick IDs. Repeats add base+duration but **do not** advance the
unique-trick counter.

### G.7.2 Score formula

```
trick_run_score = (sum of (base + duration_bonus) over COMPLETE tricks)
                * effective_multiplier
```

### G.7.3 Reset

Combo state (running sum, unique-trick set) resets when the tube
touches water. It does **not** reset between tricks. It does **not**
reset on FORFEIT — accrued combo still counts; only the forfeited
trick contributes 0.

### G.7.4 Rubber Duck collectible (+0.1 multiplier per duck)

Per brief §6: "Rubber Duck — +0.1 to combo multiplier." Resolved:
each duck collected during the **same run** adds +0.1 to the *final*
combo multiplier (additive after ladder lookup):

```
effective_multiplier = combo_multiplier(unique_count) + 0.1 * ducks_this_run
```

3 unique tricks (×1.5) + 2 ducks → ×1.7. No cap (cap emerges from
"uncommon" duck spawn rarity, brief §6). Ducks do **not** persist
across runs.

### G.7.5 Snorkel outfit interaction (brief §8)

Snorkel: "+1 trick during airborne phase before combo resets."
Resolved as a **skip-bounce trick window**: without Snorkel, water
contact resets the combo immediately. With Snorkel, combo state
survives the *first* water contact and resets on the *second*.
This grants one extra trick attempt during a multi-bounce skip
(brief §2):

```
contact 1   skip up   short air   skip down   contact 2
  combo  ----------> trick OK  -----------> combo resets
  HOLDS                                        (or rest)
```

Skip-air interval is typically 6-12 frames (brief §2). Tricks
realistically completable in that window: Cannonball, Front/Back
Spin, very-short Superhero, Belly-Flop Fakeout. Constraint, not bug.

Snorkel does **not** add a ladder rung — at 5 unique tricks the
multiplier is still 2.0. Its tangible value is the extra slot.

---

## G.8 Forfeit on land

If the tube touches water while in `STARTING`, `ACTIVE`, or `COMMIT`,
the trick scores **0** and transitions to `FORFEIT` (consistent with
brief §4). The forfeited trick does **not** count toward the unique
combo counter. If STARTING has begun but the anim hasn't visibly
progressed, the trick still forfeits; the STARTING audio sting will
already have fired (accepted as juice, not refunded).

---

## G.9 Anti-spam and lockout

While any trick is in STARTING/ACTIVE/COMMIT, additional same-button
inputs are ignored. Rapid-tap of the same button: only first
registers; lockout ends at COMPLETE/FORFEIT. Cross-button input
during non-cancellable trick: ignored. Cross-button input during
cancellable trick (Superhero / Handstand): consumed and ignored —
but lean-opposite still cancels per §G.5.4 / §G.5.5.

---

## G.10 Edge cases

### G.10.1 Trick during trick

> "What if player taps Q while a Front Spin is mid-flight?"

**Decision: NO. One active trick at a time.** The Q tap is consumed
and discarded (does not buffer past the current trick's COMPLETE).
Keeps rotation overrides deterministic and animations readable.

### G.10.2 Trick at water contact

If COMPLETE and water contact land on the same tick, COMPLETE wins.
Tick order: (1) advance anim timers and run state transitions;
(2) award scores for COMPLETE this tick; (3) run physics;
(4) check water contact, FORFEIT any non-COMPLETE trick.

### G.10.3 Phase transitions

Tricks only available in Phase 4. Trick buttons hidden on mobile in
Phases 1-3 (brief §3). Desktop Q/W/E outside Phase 4 ignored. Held
left/right from Phase 2 carries into Phase 4: a Back/Front Spin can
fire on Phase 4 entry if the hold has already exceeded 0.20 s.
Hold-timer does not reset across the Phase 3 -> 4 transition.

### G.10.4 Conflicting holds

If both left and right are held simultaneously, more-recent edge
wins. Front/Back Spin hold timers reset on the most recent press.

### G.10.5 Volcano Eruption launch upgrade

Volcano Eruption (brief §8) adds chaotic upward rotation to the *base*
angular velocity at launch. Trick overrides still apply per §G.5:
LOCK and OVERRIDE fully suppress the chaos for the trick's duration;
ADD compounds with it (Front Spin during a Volcano launch is
extreme — accepted as fun chaos).

---

## G.11 Tutorial nudges

Per brief §10 and §11. **Nudge rule:** the *first time* a player
enters Phase 4 in any run with at least one unlocked trick, flash
that trick's button(s) on the mobile HUD for 30f (500 ms): 1-px
glow halo, 30%-scale pulse over the first 8f returning to baseline.
On desktop, highlight the corresponding key hint in the HUD's
controls overlay.

Save key `tutorial_trick_nudge_seen` (extends brief §13). If the
player performs any trick that air phase, suppress for all future
runs. Otherwise fire once more on the next run, then suppress.

---

## G.12 Trick scoring display

On COMPLETE, spawn a short-lived UI element above the tube:

```
+---------------------+
| CANNONBALL    +200  |  bold caps, 14 px, drop shadow
+---------------------+
```

- Origin: tube centre, offset −24 px screen-space Y.
- Motion: floats up 32 px over 30f (500 ms), eases-out.
- Opacity: 1.0 first 18f; lerps to 0 over last 12f.
- Colour: white; gold tint for tricks ≥500 pts.
- Combo flair: when this trick advances the unique counter, append
  the new multiplier in smaller text below: `x1.5 COMBO`.
- Stacking: two tricks close together (only via Snorkel
  skip-bounce, §G.7.5) — second floater offset 16 px right.

---

## G.13 Audio sting summary (brief §12)

```
trick                  STARTING sting          COMPLETE sting
---------------------  ----------------------  --------------------
Cannonball             kazoo "boi-oing"        thud-bass
Front Spin             rising whistle          ding
Back Spin              descending whistle      harmonica wah
Superhero Pose         trumpet 4-note fanfare  sparkle chime
Handstand              snare drum-roll         cymbal crash
Belly-Flop Fakeout     dramatic horn + scratch cheer + applause
Rocket Surf            rocket ignition whoosh  pop
Backflip Combo         snare-roll + kazoo arp  applause
```

No voice acting (brief §12). All stings ≤500 ms.

---

## G.14 Implementation pseudocode (trick manager)

Stateful per run; constructed at Phase 4 entry, torn down at splashdown.

```javascript
 1  // TrickManager — owns trick lifecycle and combo state during Phase 4.
 2  class TrickManager {
 3    constructor(physics, hud, audio, outfit) {
 4      this.phys = physics; this.hud = hud; this.audio = audio;
 5      this.snorkel = outfit.snorkel === true;
 6      this.state = 'IDLE';
 7      this.activeTrick = null;     // { def, frame, holdFrames, ... }
 8      this.buffer = [];            // recent edges, pruned to 200 ms
 9      this.uniqueSet = new Set();  // trick ids landed this air phase
10      this.scoreSum = 0;           // base + duration bonus, pre-mult
11      this.ducksThisRun = 0;       // updated by duck-pickup callback
12      this.armedSequence = null;   // {expectedNext, deadlineT}
13      this.waterContactCount = 0;  // Snorkel skip-bounce (§G.7.5)
14    }
15    onInputEdge(edge) {
16      this.buffer.push(edge); this._pruneBuffer(edge.t);
17      if (this.state !== 'IDLE' && !this._isCancelInput(edge)) return;
18      const match = this._matchProduction(); // §G.4.2 priority walk
19      if (match) this._startTrick(match);
20      else if (this._maybeArmSequence(edge)) { /* wait follow-up */ }
21      else if (this._isCancelInput(edge)) this._cancelActiveTrick();
22    }
23    onTick(dtFrames) {
24      if (this.state === 'IDLE') return;
25      const t = this.activeTrick;
26      t.frame += dtFrames;
27      this._applyRotationOverride(t);
28      if (this.state === 'STARTING' && t.frame >= t.def.windup) {
29        this.state = 'ACTIVE'; this.audio.play(t.def.startSting);
30      }
31      if (this.state === 'ACTIVE'
32          && t.frame >= t.def.windup + t.def.commitOffset)
33        this.state = 'COMMIT';
34      if (t.def.holdable && this.state === 'ACTIVE') {
35        if (this._isHoldKeyDown(t.def.holdKey)) {
36          t.holdFrames += dtFrames;
37          if (t.holdFrames > 240) this._releaseHold(t);
38        } else this._releaseHold(t);
39      }
40      if (this._animComplete(t)) this._onComplete(t);
41    }
42    onWaterContact() {
43      this.waterContactCount += 1;
44      if (['STARTING','ACTIVE','COMMIT'].includes(this.state)) {
45        this.state = 'FORFEIT'; this.activeTrick = null;
46        this.audio.play('forfeit_dud');
47      }
48      // Snorkel: combo survives the first water contact (§G.7.5)
49      const shouldReset = this.snorkel
50          ? this.waterContactCount >= 2 : true;
51      if (shouldReset) this._resetCombo();
52    }
53    _onComplete(t) {
54      this.state = 'COMPLETE';
55      const dur = Math.floor(t.holdFrames / 60);
56      const earned = t.def.base + dur * (t.def.holdBonus || 0);
57      this.scoreSum += earned;
58      const isNewUnique = !this.uniqueSet.has(t.def.id);
59      if (isNewUnique) this.uniqueSet.add(t.def.id);
60      this.hud.spawnFloater(t.def.name, earned,
61          isNewUnique ? this._mult() : null);
62      this.audio.play(t.def.completeSting);
63      this.state = 'IDLE'; this.activeTrick = null;
64    }
65    finalScore() { return Math.round(this.scoreSum * this._mult()); }
66    _mult() {
67      const n = this.uniqueSet.size;
68      const base = n <= 1 ? 1.0 : n === 2 ? 1.2 : n === 3 ? 1.5 : 2.0;
69      return base + 0.1 * this.ducksThisRun; // §G.7.4
70    }
71  }
```

(71 lines.)

Helpers elided: `_matchProduction` (§G.4.2 priority walk),
`_pruneBuffer`, `_maybeArmSequence`, `_applyRotationOverride`
(mutates `phys.angularVelocity` per §G.5), `_animComplete`,
`_isCancelInput`, `_isHoldKeyDown`, `_releaseHold`,
`_cancelActiveTrick`, `_resetCombo`. Trick definitions live in a
static table by id (base, hold bonus, frame counts, commit offset,
stings, rotation override mode).

---

## G.15 Cross-references

Brief §4 (point values, multipliers, unlock costs); §5 (trick total
feeds `final_cash`); §6 (Rubber Duck +0.1); §8 (Snorkel combo-slot,
Volcano launch); §10 (first trick unlocked at run 5); §11 (combo
meter, name flash); §12 (sting list, no voice acting); §13
(`tutorial_trick_nudge_seen` extension); §14 (MVP ships Cannonball,
Front Spin, Superhero only).

---

## G.16 Open items (flagged for tuning)

- 0.20 s Front/Back Spin hold may feel long on short Phase 4 windows
  (Sunny Slide). Consider 0.15 s if Phase 4 is consistently <1.5 s.
- 80 ms Belly-Flop Fakeout simultaneity buffer may be tight on touch.
  Bump to 120 ms if mobile playtests show frequent misfires.
- Snorkel skip-bounce depends on §2 skip-physics. If skips never
  re-airborne the tube ≥6f, the mechanism never triggers and Snorkel
  becomes a no-op outside the 4+ ceiling. Verify with §2.

End of Section G.
