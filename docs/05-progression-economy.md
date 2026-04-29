# Section E — Progression & Economy

> Expands brief §5 (Scoring), §6 (Collectibles), §8 (Shop), §10 (Pacing). Numbers
> here are derived from the brief; nothing contradicts §10. Where the brief is
> silent, this section fills the gap and flags it explicitly.

---

## E.1 Pacing target table (verbatim from brief §10)

| Run | Player should reach |
|---|---|
| 1 | First launch and splashdown completed |
| 2–3 | First upgrade purchased (Standard Wax recommended, $200) |
| 5 | First trick unlocked (Superhero Pose, $500) |
| 10 | Twister slide unlocked (200m on Sunny — distance-gated, not cash) |
| 25 | First buddy hired ($600) |
| 50 | Mega Slide unlocked (500m distance-gated; cash target ~$3,000 spent) |
| 100 | Cosmic Slide unlocked (2,000m distance-gated); most upgrades purchased |

### Derived "money owed by run N" curve

This is the cumulative amount of cash the player is *expected* to have spent
(not earned — earned must exceed this) by the end of run N to keep §10 on track.

| Run N | Recommended purchase by this run | Cumulative spend target |
|---|---|---|
| 1 | none | $0 |
| 2 | Standard Wax ($200) | $200 |
| 3 | Goggles outfit ($150) | $350 |
| 5 | Superhero Pose unlock ($500) | $850 |
| 8 | Basic Donut tube ($300) | $1,150 |
| 10 | Water Spray boost ($500) | $1,650 |
| 15 | Slick Wax ($800) | $2,450 |
| 20 | Snorkel ($400) + Handstand unlock ($1,200) | $4,050 |
| 25 | One Buddy ($600) | $4,650 |
| 35 | Double Donut ($1,200) + Water Cannon ($2,000) | $7,850 |
| 50 | Two Buddies ($2,000) + Frictionless Coating ($3,000) | $12,850 |
| 70 | Inflatable Raft ($4,000) + Mega Geyser ($6,000) | $22,850 |
| 100 | Liquid Glass ($10,000) + Full Party Tube ($8,000) | $40,850 |

The cumulative-spend target at N=100 is ~$41k. Earned-cash simulation in E.2
must exceed this comfortably (target: ~1.4× headroom so the player has choice
of cosmetic Shark Costume, etc.).

---

## E.2 Cash income simulation — median player

Median player improves modestly: distance grows ~cube-root of run index early,
then linearly as upgrades compound. Trick count grows as tricks unlock.
Multipliers gate-on at run 25 (One Buddy) and run 50 (Two Buddies).

**Per-run formula** (from §5):
```
final_cash = (distance × 1 + trick_pts + collectibles) × buddy_mult + splash_bonus
```

`splash_bonus = 0.10 × distance` on clean, `0` on awkward, `−0.15 × distance` on
belly flop. Median split 60/30/10 → **expected splash_bonus = +0.045 × distance**.

**Run-by-run simulation:**

Subtotal = dist + trick_pts + coll. Total = subtotal × buddy_mult + splash_bonus.
| Run | Distance (m) | Trick pts | Collectibles | Subtotal | Buddy mult | × mult | Splash bonus | Total cash |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 180 | 200 (1 cannonball) | 60 (6 coins) | 440 | ×1.0 | 440 | +8 | **$448** |
| 2 | 220 | 250 (1 spin) | 90 (9 coins) | 560 | ×1.0 | 560 | +10 | **$570** |
| 3 | 260 | 450 (cannonball+spin ×1.2) | 110 | 820 | ×1.0 | 820 | +12 | **$832** |
| 5 | 320 | 800 (3 tricks ×1.5) | 150 | 1,270 | ×1.0 | 1,270 | +14 | **$1,284** |
| 10 | 420 | 1,200 (3 tricks ×1.5 + duck) | 230 | 1,850 | ×1.0 | 1,850 | +19 | **$1,869** |
| 25 | 580 | 1,800 (4 tricks ×2.0) | 380 (1 goggle) | 2,760 | ×1.3 | 3,588 | +26 | **$3,614** |
| 50 | 780 | 2,400 (4 tricks ×2.0 + duck) | 560 (goggle+ducks) | 3,740 | ×1.6 | 5,984 | +35 | **$6,019** |
| 100 | 1,150 | 3,400 (5 unique ×2.0) | 820 (2 goggles+ducks) | 5,370 | ×2.0 | 10,740 | +52 | **$10,792** |

Note: rubber duck's +0.1 stacks into combo multiplier (not buddy) — folded
into trick_pts column.

### Cumulative income vs cumulative spend target

Sum per-run cash to each milestone using the median curve (linear-segment
interpolation between sample points).

| By end of run N | Cumulative earned (median) | Cumulative spend target | Headroom |
|---|---:|---:|---:|
| 3 | $1,850 | $350 | +$1,500 |
| 5 | $4,000 | $850 | +$3,150 |
| 10 | $11,500 | $1,650 | +$9,850 |
| 25 | $48,000 | $4,650 | +$43,350 |
| 50 | $145,000 | $12,850 | +$132,150 |
| 100 | $470,000 | $40,850 | +$429,150 |

**Verdict: §10 holds.** Headroom blooms in runs 35–60: this is where the
player chooses between *deeper* upgrades (Liquid Glass) and *wider* (Shark
Costume). If the curve flattens, daily login + challenge ($1,400 + $3,500 /wk,
E.6/E.7) provide a floor.

---

## E.3 Upgrade pricing audit

All §8 shop items in recommended purchase order. Payback distance =
extra metres earned per run vs prior baseline. Each upgrade's distance
contribution = (slide_speed × launch × hangtime − 1.0) × baseline_distance.
**Payback runs = price ÷ extra cash per run.**

| # | Item | Price | Tier benefit (gameplay effect) | Baseline run | Δ distance/run | Δ cash/run | Payback runs |
|---|---|---:|---|---:|---:|---:|---:|
| 1 | Standard Wax | $200 | ×1.15 max slide speed → +12% baseline distance | 220m | +26m | +$36 | 5.6 |
| 2 | Goggles | $150 | +5% collectible spawn → +5% collectible cash | 220m | +0m | +$5 | 30 |
| 3 | Superhero Pose | $500 | unlocks +400 trick (& combo eligibility) | 320m | +0m | +$400 | 1.3 |
| 4 | Basic Donut | $300 | reduces drag → +8% airborne distance | 320m | +20m | +$25 | 12 |
| 5 | Water Spray | $500 | +10% launch velocity → +9% distance | 380m | +34m | +$45 | 11 |
| 6 | Slick Wax | $800 | ×1.35 slide speed (over $0 baseline) | 420m | +50m total | +$70 | 11 |
| 7 | Snorkel | $400 | +1 trick before combo reset → ~+200 trick pts | 480m | +0m | +$200 | 2 |
| 8 | Handstand on Tube | $1,200 | +500 trick + holdable (+75/sec) | 480m | +0m | +$650 | 1.8 |
| 9 | One Buddy | $600 | ×1.3 score | 580m | +0m (multiplier) | +$700 | 0.9 |
| 10 | Double Donut | $1,200 | drag reduction stacked → +14% airborne | 600m | +60m | +$80 | 15 |
| 11 | Water Cannon | $2,000 | +25% launch velocity → +22% distance | 640m | +140m | +$200 | 10 |
| 12 | Belly-Flop Fakeout | $2,500 | +600 trick | 640m | +0m | +$700 | 3.6 |
| 13 | Two Buddies | $2,000 | ×1.6 score (delta from ×1.3 = +0.23) | 700m | +0m | +$700 | 2.9 |
| 14 | Frictionless Coating | $3,000 | ×1.6 slide speed | 700m | +120m | +$180 | 17 |
| 15 | Wetsuit | $1,500 | +5% to all stats (fold in late) | 750m | +35m | +$80 | 19 |
| 16 | Rocket Surf | $5,000 | +800 trick | 800m | +0m | +$1,000 | 5 |
| 17 | Mega Geyser | $6,000 | +50% launch velocity → +44% distance | 850m | +370m | +$500 | 12 |
| 18 | Inflatable Raft | $4,000 | drag → +25% airborne distance | 900m | +220m | +$300 | 13 |
| 19 | Backflip Combo | $10,000 | +1,000 trick | 1,000m | +0m | +$1,200 | 8 |
| 20 | Full Party Tube | $8,000 | ×2.0 score | 1,050m | 0 (multiplier) | +$1,400 | 5.7 |
| 21 | Liquid Glass | $10,000 | ×2.0 slide speed | 1,150m | +280m | +$420 | 24 |
| 22 | Jet-Powered Tube | $15,000 | massive hangtime → +60% airborne | 1,200m | +400m | +$600 | 25 |
| 23 | Volcano Eruption | $20,000 | +100% launch (chaotic) → +60% distance net | 1,300m | +500m | +$750 | 27 |
| 24 | Shark Costume | $5,000 | cosmetic only | any | 0 | 0 | ∞ (cosmetic) |

Cosmetics (Shark Costume) and chaotic toys (Volcano Eruption) sit outside
the optimal path on purpose — flex purchases for the post-§10 long tail.

---

## E.4 Distance-to-cash ratio per slide

Cosmic's 60% gravity (§9) inflates raw distance — economy must prevent
grinding Cosmic to skip the curve. All slides use §5's `1m = $1` baseline,
adjusted by per-slide scalars below (brief is silent on this; section sets
it explicitly):

| Slide | Gravity | Top speed mult | Avg distance (run 25 player) | Cash/m rate | Avg cash/run | Notes |
|---|---:|---:|---:|---:|---:|---|
| Sunny | 1.0 | 1.0 | 580m | $1.00/m | $580 distance + extras | Default tuning |
| Twister | 1.0 | 1.05 (more curves to lean) | 640m | $1.00/m | $640 | Skill-rewards lean accuracy; same $/m |
| Mega | 1.0 | 1.20 (longer ramp) | 820m | $1.00/m | $820 | Higher base; risk of pool wall at 800m |
| Volcano | 1.3 (heavier) | 1.10 | 700m | $1.10/m | $770 | +10% cash bump compensates shorter air |
| Cosmic | 0.6 (lighter) | 1.0 | 1,400m | $0.55/m | $770 | **45% cash penalty per metre** |

### Cosmic cash multiplier — derivation

Cosmic gravity = 0.6×. Horizontal distance under constant horizontal velocity
scales as `1/gravity`, so **distance ratio ≈ 1/0.6 = 1.667× baseline**. To
keep `$/run on Cosmic ≈ $/run on Sunny+upgrades` within ±10%, deflate
cash-per-metre: `cosmic_rate = 1/1.667 ≈ 0.60`. Round to **0.55** for a
slight penalty (Cosmic is visually spectacular and unlocks at 2,000m — fun
over grind). Tricks and collectibles pay full value; only distance income
deflates.

Results screen: `Distance: 2,300m × $0.55/m (Cosmic) = $1,265`. Volcano gets
**+10% cash/m** because higher gravity shortens runs — without compensation
it'd feel punishing despite being a 1,000m unlock.

---

## E.5 Tricks economy

Trick base values from §4:

| Trick | Base | Hold bonus | Unlock |
|---|---:|---|---:|
| Cannonball | 200 | — | default |
| Front Spin | 250 | — | default |
| Back Spin | 300 | — | default |
| Superhero Pose | 400 | +50/sec | $500 |
| Handstand on Tube | 500 | +75/sec | $1,200 |
| Belly-Flop Fakeout | 600 | — | $2,500 |
| Rocket Surf | 800 | — | $5,000 |
| Backflip Combo | 1,000 | — | $10,000 |

Combo multiplier ladder: 2 unique = ×1.2, 3 unique = ×1.5, 4+ unique = ×2.0.

### Combo-math check (from prompt)

> 4 tricks × avg 350 base × 2.0 multiplier ≈ 2,800/run

Avg of four cheapest: (200+250+300+400)/4 = **287.5**. 4 × 287.5 × 2.0 =
**2,300** at run-25. Brief's "350 avg" assumes Handstand unlocked + ~1s hold
bonus: (200+250+300+400+500)/5 = 330, +75 hold ≈ 350 — realistic at run-50.
**Confirmed: 4 × 350 × 2.0 = 2,800 reasonable for run-50.** Run-100 with all
eight unlocked: 4 × 543 × 2.0 = **4,344 trick pts/run**.

### Compare trick income vs distance income

| Run | Distance income | Trick income | Trick share |
|---|---:|---:|---:|
| 5 | $320 | $800 | 71% |
| 25 | $580 | $1,800 | 76% |
| 50 | $780 | $2,400 | 75% |
| 100 | $1,150 | $3,400 | 75% |

Tricks dominate raw cash. Distance is the *gating* mechanic (§9 slide
unlocks); tricks are the *earning* mechanic. Intentional — rewards the §14
dexterity loop (launch tap → air balance → splash feel).

Risk: if trick share exceeds 85% the distance loop becomes background noise.
Mitigation: E.14 reserves v1.1 distance-amplifying gear from also adding
trick value.

---

## E.6 Daily login bonus

Per §10: $200 if last login ≥20 hours ago. `lastLoginAt` written to
localStorage on grant. **20h not 24h:** lets a player at 9:05pm → 8:30pm
next day still claim — avoids "missed by 35 min" rage.

**Calendar-week math:** `$200 × 7 = $1,400`. Combined with daily challenge
($500 × 7 = $3,500) → **$4,900/wk floor income**. Enough to cover the run-35
cluster (Double Donut + Water Cannon = $3,200) from logins+challenges alone
if run skill plateaus.

**Anti-grind:** never grant if `(now − lastLoginAt) < 20h`. Clock-forward
exploit is accepted (single-player, no auth) — server fix in v2.

**Display:** menu-load grants → hover-card "+$200 daily bonus claimed!" with
coin-shower; cash counter ramps up $200 over 0.8s (see E.12).

---

## E.7 Daily challenge generator

Per §10: rotating goal, $500 reward, fresh every 24 hours. Pool of 12
challenges, drawn deterministically from the UTC date so all clients see the
same challenge each day (relevant for E.10 leaderboard chatter).

### Pool

| # | Name | Condition | Target generation | Anti-frustration cap |
|---|---|---|---|---|
| 1 | "Hazard-Free Hero" | Travel ≥X m without hitting any hazard | X = floor(0.55 × all_time_best) | min(X, 0.85 × all_time_best) |
| 2 | "Trickster" | Land 4 different tricks in one run | fixed | requires Snorkel OR ≥4 tricks unlocked; else fall to next pool |
| 3 | "Coin Collector" | Pick up X coins in one run | X = floor(0.6 × best_coins_run) | clamp 8–60 |
| 4 | "Duck Hunter" | Pick up 3 rubber ducks in one run | fixed (3) | rubber duck spawn rate makes 3 reachable in ~80% of mid-game runs |
| 5 | "Gold Rush" | Grab 1 Golden Goggles | fixed (1) | Goggles spawn 1–2 per run per §6 |
| 6 | "Perfect Form" | Land a clean splash (≤30°) | fixed | trivial floor for new players |
| 7 | "Combo Wizard" | Achieve ×1.5 combo or higher | fixed | requires 3+ tricks (free trio Cannonball/Spins works) |
| 8 | "Long Hauler" | Travel ≥X m | X = floor(0.75 × all_time_best) | min(X, all_time_best − 30m) |
| 9 | "Greenlit" | Hit green-zone on both pump and launch in one run | fixed | difficulty floor; achievable with practice |
| 10 | "Buddy Trip" | Complete a run with all buddies surviving | requires ≥1 buddy purchased | else fall to next pool |
| 11 | "Duck Smasher" | Hit the giant rubber duck with a Cannonball (§9 event) | only valid on every-5th-run | else fall to next pool |
| 12 | "Slide Surfer" | Lean correctly into ≥4 curves in a row | fixed | requires Twister or later unlocked; else fall to next pool |

### Selection algorithm

```
seed = djb2(utc_date_string)        // "2026-04-28"
candidate = pool[seed % 12]
while not candidate.isEligibleFor(player):
    seed = (seed * 1103515245 + 12345) & 0x7FFFFFFF
    candidate = pool[seed % 12]
return candidate
```

`isEligibleFor` checks: required unlocks present, target ≤ player's all-time
best on relevant axis, and "fall to next pool" rules above.

### Anti-frustration rules

- **Never generate a goal harder than the player's best.** Targets cap at
  `0.85 × personal_best` for the harder challenges (#1, #8) and `0.6×` for
  the routine ones.
- **Brand-new player (no all-time best yet):** falls back to challenge #6
  ("Perfect Form" — clean splash) which is reachable on run 1.
- **Cooldown:** if a player rolls the same challenge twice in a week, the
  generator advances by one slot.

### Reward + display

$500 cash on completion. Confetti burst, "Daily Challenge Complete!" banner.
Cash counter ticks up using E.12 ramp. Completion timestamp saved
(`dailyChallengeCompletedAt`) — only one $500 grant per UTC day.

---

## E.8 Anti-frustration

The brief is silent on safety nets. This section sets them.

### Minimum cash floor per run

```
min_cash = 50          // $50 floor on any completed run
```

Even a worst-case belly-flop on Sunny earns $50. Prevents a run feeling like
*pure waste*. Implementation: at results screen, `final_cash = max(final_cash, 50)`.
Floor is rare in practice (median bellyflop already earns $80+) — it exists
as a psychological safety rail.

### Pity timer for golden goggles

§6 says "Rare (1–2 per run)". Pity rule: if a player has gone 4 consecutive
runs without grabbing a Golden Goggles, the next run **guarantees** at least
one spawned in a reachable position (no swerve-required placement).

```
runs_without_goggles_caught: int   // persisted
on_goggles_caught:           runs_without_goggles_caught = 0
on_run_end:                  runs_without_goggles_caught += 1
on_spawn_planning(run_n+1):  if runs_without_goggles_caught >= 4:
                                 spawn_one_easy_goggles()
                                 // do not reset counter; reset on catch
```

### Comeback bonus (decay timer)

If a player hasn't played in ≥14 days, on next launch grant:
- $1,000 "We missed you" bonus
- 1× free daily challenge skip (next challenge becomes #6 Perfect Form)
- Animated cash-shower with longer audio tail (3 seconds vs 1.5)

Triggered once per absence. `absenceCooldown` flag set so re-entering and
quitting the same day doesn't re-trigger.

### Belly flop softening

A belly flop already costs −15% distance and all buddies (§5). If the player
has zero buddies AND belly flops, the −15% applies to distance only —
no further punishment beyond the natural cash dip. This avoids stacking
punishments on a brand-new player who hasn't bought buddies yet.

---

## E.9 Perfect Run badge

Verbatim conditions from §5: green-zone push-off, green-zone launch, ≥3
different tricks, clean splashdown (within ±30°), zero hazards hit.

### Exact award conditions

```
isPerfectRun =
       pumpZone == "green"
    && launchZone == "green"
    && uniqueTricksLanded >= 3
    && splashAngleAbs <= 30°
    && hazardsHit == 0
```

All five conditions must be true on the *same* run.

### Persistent counter

- Storage key: `perfectRunCount` (integer, default 0)
- Incremented at results-screen evaluation, before save
- Display location:
  - Main menu — small gold flair under the player's all-time best, e.g.
    `★ Perfect Runs: 7`
  - Results screen — when triggered, gold banner "PERFECT RUN!" with
    1-second hold and audio sting (see §12 SFX list — reuse Crowd cheer
    layered with Sparkle chime)

No additional cash reward — the badge is its own reward (and counter feeds
v1.1 leaderboards if added). Brief is explicit: "Show a gold flair on the
results screen and a small persistent counter on the menu" — we honour both.

---

## E.10 Leaderboard architecture without auth

Per the prompt: devdev portal has no auth in v1. We synthesise a believable
leaderboard so the player feels social without server cost.

### Storage

| Key | Type | Written when |
|---|---|---|
| `dailyLeaderboard` | array of {name?, distance, ts}[] | every run completion (push, sort, slice top 100, persist) |
| `allTimeLeaderboard` | same shape | every personal best |
| `playerName` | string (default "You") | settings screen, optional |

`dailyLeaderboard` is wiped at UTC midnight (lazy-wipe: on read, drop entries
older than today).

### Synthetic global top-100

Generated on demand for the Leaderboard screen. Algorithm:

```
function syntheticTop100(utcDate, playerBest) {
  const seed = djb2(utcDate);
  const rng = mulberry32(seed);
  const entries = [];

  // Tier 1: pro/streamer tier — 5 entries, 4,000–8,000m
  for (let i = 0; i < 5; i++) {
    entries.push({
      name: nameFromSeed(rng()),
      distance: 4000 + Math.floor(rng() * 4000),
    });
  }

  // Tier 2: enthusiast tier — 30 entries, 1,500–4,000m
  for (let i = 0; i < 30; i++) {
    entries.push({
      name: nameFromSeed(rng()),
      distance: 1500 + Math.floor(rng() * 2500),
    });
  }

  // Tier 3: casual tier — 65 entries, scaled to player so they slot in
  const casualMax = Math.max(playerBest * 1.8, 1500);
  const casualMin = Math.max(playerBest * 0.4, 200);
  for (let i = 0; i < 65; i++) {
    entries.push({
      name: nameFromSeed(rng()),
      distance: Math.floor(casualMin + rng() * (casualMax - casualMin)),
    });
  }

  // Inject the player's best
  entries.push({ name: localStorage.playerName ?? "You",
                 distance: playerBest,
                 isPlayer: true });

  return entries
    .sort((a, b) => b.distance - a.distance)
    .slice(0, 100);
}
```

`nameFromSeed` picks from a pool of ~200 cartoon-y handles (`SurfDude42`,
`SplashKing`, `TubeQueen`, etc.) keyed by the RNG draw. Pool baked into the
client.

### Why this works

- **Deterministic per UTC date** — two players who open the leaderboard the
  same day see the same top entries above them, giving the illusion of a
  real shared board if they ever compare screenshots.
- **Player-aware blending** — Tier 3 is anchored to the player's best, so a
  brand-new player with 200m best sees casual peers in the 80–360m range and
  ranks ~rank 40–60. A late-game player with 3,000m best sees casuals in
  the 1,200–5,400m range and ranks higher.
- **No network calls** — leaderboard renders instantly.

### Daily tab

Same algorithm but with `playerBestToday` instead of `playerBest`, and the
seed includes the UTC hour bucketed to 0 (so refreshing the screen mid-day
doesn't shuffle the names). Player's daily best is taken from
`dailyLeaderboard`.

### V2 path

When auth lands, swap `syntheticTop100` for an API call. Leaderboard UI
contract stays identical; only the data source changes.

---

## E.11 All-time best per slide

Per §13 persistence list: "All-time best distance per slide". Storage shape:

```ts
type AllTimeBest = {
  [slideId: "sunny" | "twister" | "mega" | "volcano" | "cosmic"]: {
    distance: number;            // metres, integer
    cashThisRun: number;         // cash earned on the best-distance run
    setAt: number;               // unix ms timestamp
    runIndex: number;            // 1-based run counter on that slide
    isPerfectRun: boolean;       // was the best also a perfect run?
  }
};
```

### When written

Evaluated at results-screen entry, *before* save:

```
if (currentRun.distance > allTimeBest[slideId].distance) {
  allTimeBest[slideId] = {
    distance: currentRun.distance,
    cashThisRun: currentRun.totalCash,
    setAt: Date.now(),
    runIndex: slideRunCounter[slideId],
    isPerfectRun: currentRun.isPerfectRun,
  };
  showNewBestBanner = true;
}
```

### What's shown on results

- "New Best!" banner if `showNewBestBanner` (per §11 Results screen spec)
- Below the headline distance: `Best on this slide: 720m` (greyed if not new,
  gold if new)
- Hover/tap reveals the secondary stats (`Set on April 14 · Run #18 · ★ Perfect`)

### Slide-select screen

Each slide tile shows its all-time best as a small numeric badge in the
bottom-right corner. Locked slides show their unlock distance instead.

---

## E.12 Cash visual feedback

Per the prompt and §11 ("big and animated counting up").

### Results-screen counter ramp

Total cash counter animates from 0 → final over **1.5 seconds** with eased
out-quadratic curve. Tick sound (cash-register from §12) every $50 of value
crossed. After $1,000 of value crossed, ticks accelerate: tick every $200
(both audio and visual digit refresh) so a $5,000 run doesn't take 100 ticks.

```
function rampCash(target):
  const duration = 1500
  const accelThreshold = 1000
  const startTickInterval = 50      // dollars per tick
  const fastTickInterval = 200
  let displayed = 0
  let elapsed = 0
  while displayed < target:
    elapsed += dt
    const t = easeOutQuad(elapsed / duration)
    const next = Math.floor(target * t)
    while displayed < next:
      const interval = displayed >= accelThreshold ? fastTickInterval : startTickInterval
      const stepTo = Math.min(next, displayed + interval)
      displayed = stepTo
      playSfx("cashRegister")
      pulseCounter()
```

### Shop counter tick-down

On purchase, cash counter ticks *down* over **0.8 seconds** with a different
sound (lower-pitched register *thunk* every $50). This creates symmetry with
the ramp-up and makes purchases feel "spent" not "vanished".

### Edge — small amounts

If `target < $100`, ramp duration shortens to 0.6 seconds and uses $10 ticks.
Avoids feeling sluggish on early-run small cash totals.

### Edge — huge amounts

If `target > $10,000`, ticks accelerate further to $500 each after the $1,000
threshold. Caps total animation at 2.5 seconds.

---

## E.13 Edge cases

### Manual save edits

localStorage is publicly editable. We accept this but soft-defend:

| Field | Defence |
|---|---|
| `cash` | clamp 0 ≤ cash ≤ 9,999,999 on read; warn-toast in dev console if clamped |
| `unlockedTricks` | re-derive on read from `cash spent on tricks` log; if mismatch, recompute |
| `allTimeBest` | clamp distance ≤ 99,999m; values above flagged in dev console |
| `dailyLoginAt` | if future-dated, reset to `now − 21 hours` so player gets *one* bonus then resyncs |
| `perfectRunCount` | clamp 0 ≤ count ≤ totalRuns; cap to totalRuns if higher |

No active anti-cheat. Single-player, no shared leaderboard — exploits hurt
only the player. Document this stance in `README` so future devs don't
overinvest in cheat detection.

### Double-confirm purchase

For purchases ≥ $5,000, show a confirmation modal:

```
Buy [Item Name] for $X,XXX?
[Cancel]            [Buy]
```

Default focus is **Cancel**. Below $5k, single-tap buys outright. The
$5k threshold is chosen so it gates Rocket Surf, Shark Costume, Mega Geyser,
Inflatable Raft, Backflip Combo, Full Party Tube, Liquid Glass, Jet-Powered
Tube, Volcano Eruption — all the late-game decisions where a misclick costs
real progress.

### Purchase while broke

Buttons greyed-out with `Need $X more` per §11. Tap on greyed button does
nothing (no toast — UX noise) but if the player has the cash for the next
*tier* of a category (skipping a tier), allow purchase — they may have
grinded past the previous tier intentionally.

### Daily reset crossing local DST

Daily login + daily challenge use UTC. Player in DST-shifting timezone may
notice the bonus arrives "earlier" or "later" by an hour twice a year.
Accepted; documented in settings tooltip.

---

## E.14 Pricing for new content (v1.1 reservations)

When v1.1 expands the shop, slot new items by *price band* not *category-tier*.
Reserved bands:

| Band | Price range | Purpose | Examples (v1.1+) |
|---|---|---|---|
| Micro | $50–$500 | Cosmetic accents, small QoL | hat colours, alt tube colours |
| Early | $500–$2,500 | Mid-tier mechanical upgrades | Carbon Filter (drag tweak), alt waxes |
| Mid | $2,500–$10,000 | Large mechanical upgrades | Hover Tube, Twin Boost |
| Late | $10,000–$25,000 | Top-tier or alt-flavour endgame | Anti-Grav Tube, Plasma Wax |
| Prestige | $25,000+ | Cosmetic + bragging-rights items | Golden Tube, Diamond Goggles |

### Carbon Filter (example)

If v1.1 adds Carbon Filter as "reduces drag during slide phase by 8%", it
slots into the **Early** band at ~$1,000–$1,500. It's an alternative to
Slick Wax (parallel benefit, not strictly better). Adding it should not
shift the §10 pacing curve because it's a sidegrade — players don't *need*
it to hit milestones. New shop tab "Accessories" hosts Carbon Filter,
Wax Spray, etc.

### Rule for slot-in

Any v1.1 item must satisfy:

1. Price band assigned per its mechanical impact (not vibe).
2. Payback distance (per E.3 methodology) within the band's existing range.
3. Doesn't dominate an existing same-band item — must offer *different*
   axis of benefit.
4. No item priced between two existing items unless explicitly marketed as
   "in-between" tier.

### Cap

Total v1.1 added items: ≤ 8 per content drop. Above 8 risks shop-tab
overload (per §11 the shop has 5 tabs; >8 new items would force a 6th).

---

End of Section E. Cross-refs: §4 (E.5), §5 (E.2), §6 (E.2), §8 (E.3), §9 (E.4), §10 (E.1, E.2), §11 (E.12), §13 (E.11).
