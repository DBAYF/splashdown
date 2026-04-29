# Splashdown — Original Brief (verbatim from user)

> This file is the canonical input that every section expansion must respect.
> Numbers, behaviours, and intent here are authoritative; sections in this
> /docs folder *expand* on this brief without contradicting it. If a later
> section needs to override something here, it must call that out explicitly.

---

# Splashdown Hero

A 2D arcade browser game. Single run lasts 60–90 seconds. The player rides a tube down a waterslide, launches off a ramp, performs mid-air tricks, and splashes down as far as possible across a lagoon. Cash earned funds upgrades that let the player go further. The loop — run, earn, upgrade, run further — is the entire game.

The game must feel **juicy**: bouncy animations, generous particles, satisfying splash sounds, snappy menus. Aim for 60fps. Mobile-first touch controls, also fully playable with keyboard on desktop.

---

## 1. Tone and look

- **Style:** Flat 2D vector. Bold outlines optional. Bright pastel palette: turquoise water, hot pink tubes, neon yellow goggles, sunny sky.
- **Mood:** Cheerful, slightly absurd, family-friendly. Cartoon. Adventure Time meets Wii Sports Resort.
- **Camera:** Side-scrolling. Smooth lerp follow during slide and air phases. Pull back during the airborne phase so the player can see how far they're flying. Subtle parallax background (palm trees, distant water park, sky).
- **Character:** Round-headed cartoon avatar. Expressive face — thrilled during slide, terrified at peak height, triumphant on a clean splash, comically flattened on a belly flop. Squash-and-stretch on every key pose.
- **Effects:** Generous water particles. Trails of droplets behind the tube. Big splash on landing scaled to launch speed. Sun-glare lens flare when collecting rare items.

---

## 2. A single run, phase by phase

Every run flows through four phases without interruption. The transitions should feel continuous, not like loading screens.

### Phase 1 — Pump (top of the slide)

The character sits on their tube at the top of the slide. A power meter is visible — a horizontal bar that fills and empties cyclically (1.5-second cycle).

The player taps the action button (or `Space` / `→`) to "push off." The point on the meter where they tapped determines starting slide speed. Tapping at peak gives ~100% start speed; tapping at the lowest point gives ~30% start speed.

Visual cue: the meter has a clear green "sweet spot" near the peak (~15% of the bar's range). Hitting the green zone gives a small sparkle effect and a "perfect!" sound.

Phase 1 lasts until the player taps. No timeout.

### Phase 2 — Slide (riding the flume)

The character is on rails — they automatically follow the slide's spline path. The player's only input during this phase is **lean** (left/right).

The slide has a sequence of curves. Each curve has a correct lean direction. Leaning correctly into a curve gives a small speed boost (+5% per curve, additive). Leaning the wrong way or not at all incurs drag (−8%).

Coins, ducks, and goggles spawn along the slide path, sometimes off-centre — the player has to lean to grab them. Hazards (algae patches, small inflatable obstacles) also spawn; touching one slows the tube briefly and triggers a wobble (1 second of disabled lean).

The slide lasts roughly 8–12 seconds depending on speed. End of slide → Phase 3.

### Phase 3 — Launch (the ramp)

The most important moment in the run. The slide ends in an upward-curving ramp. As the tube approaches the lip, a vertical timing meter appears on screen with a moving indicator that sweeps up and down rapidly (one full cycle every ~0.6 seconds).

The player taps once. The position of the indicator at the moment of tap determines launch power:
- Green zone (centre, ~20% of the bar): 100% of slide-speed converted to launch
- Yellow zones (above and below green, ~40% combined): 80% conversion
- Red zones (extremes): 50% conversion plus a small forward-rotation penalty

If the player doesn't tap before the tube reaches the ramp lip, default launch is 60% conversion.

The launch flings the tube into the air with the calculated velocity. Camera pulls back. → Phase 4.

### Phase 4 — Airborne (the flight)

The tube is now a free-flying object subject to gravity. The player has two inputs:

1. **Lean** (left/right) — applies rotational torque to the tube. The tube's rotation at splashdown determines whether it's a clean splash or a belly flop.
2. **Trick buttons** (three of them) — perform tricks for points. See section 4.

Mid-air collectibles float in the path: coins in arcs, rare goggles at peak height, energy drinks that grant a 1-second forward speed boost when grabbed.

The phase ends when the tube hits the water. Splashdown evaluation:
- Tube within ±30° of horizontal at impact: **clean splash**, distance bonus +10%, big splash particle
- Tube between ±30° and ±90°: **awkward landing**, no bonus, no penalty
- Tube past ±90° (upside down): **belly flop**, distance penalty −15%, all buddies are knocked off and lost

The tube can skip across the water for additional distance. Each skip adds 5–15% to final distance and a little splash. Skips happen automatically based on impact angle and speed; player has no input here.

Run ends when the tube comes to rest. Cut to results screen.

---

## 3. Controls

### Desktop (keyboard)
| Action | Key |
|---|---|
| Push off / Launch tap / Confirm | `Space` or `↑` |
| Lean / Balance | `←` / `→` |
| Trick 1 (Cannonball) | `Q` |
| Trick 2 (Spin) | `W` |
| Trick 3 (Superhero) | `E` |
| Pause | `Esc` |

### Mobile / touch
- Large circular **action button** at bottom-right — used for push, launch tap, and confirm. Hitbox at least 80×80px on a standard phone.
- **Lean:** drag-left or drag-right anywhere on the screen, OR tilt the device. Both work simultaneously; player can choose. Provide a settings toggle to disable tilt.
- **Trick buttons:** three smaller buttons appear at bottom-left **only during the airborne phase**. Hidden during slide/launch to avoid clutter.
- Pause button top-right corner.

Touch hitboxes must be generous and forgiving. Lag-free input is critical — the launch tap especially.

---

## 4. Tricks

Tricks are performed during the airborne phase only. Each tap of a trick button starts the trick animation; the trick must complete (animation finishes or player lands) to score. If the player lands mid-trick, the trick is forfeit.

| Trick | Input | Points | Unlock cost |
|---|---|---|---|
| Cannonball | Tap Q | 200 | Default |
| Front Spin | Hold → mid-air | 250 | Default |
| Back Spin | Hold ← mid-air | 300 | Default |
| Superhero Pose | Tap W (hold for duration bonus, +50/sec) | 400 | $500 |
| Handstand on Tube | Tap E (hold, +75/sec) | 500 | $1,200 |
| Belly-Flop Fakeout | Q + W simultaneously | 600 | $2,500 |
| Rocket Surf | E + hold → | 800 | $5,000 |
| Backflip Combo | Hold ←, then tap W mid-rotation | 1,000 | $10,000 |

**Combos:** chaining different tricks within one airborne phase multiplies total trick points:
- 2 different tricks: ×1.2
- 3 different: ×1.5
- 4+ different: ×2.0

Repeating the same trick does not extend the combo multiplier (but still scores its base points).

Tricks lock in input direction — performing a Front Spin while leaning right is fine; the spin completes regardless of lean.

---

## 5. Scoring

Total cash awarded at the end of a run:

```
final_cash = (distance_in_metres × 1)
           + (total_trick_points)
           + (collectible_value_total)
all multiplied by buddy_multiplier
plus splashdown_bonus
```

**Distance:** 1 coin per metre measured from launch ramp to splashdown rest position.

**Buddy multiplier:** ×1.0 solo, ×1.3 with one buddy, ×1.6 with two, ×2.0 with full party tube. Buddies must survive the run. A belly flop loses all buddies (they have to be re-bought from the shop).

**Splashdown bonus:** +10% on clean splash, 0 on awkward, −15% on belly flop.

**Perfect Run badge:** awarded when all of the following are true in one run — green-zone push-off, green-zone launch, ≥3 different tricks, clean splashdown, zero hazards hit. Show a gold flair on the results screen and a small persistent counter on the menu.

---

## 6. Collectibles

| Item | Frequency | Value | Effect |
|---|---|---|---|
| Coin | Common | 10 | None |
| Rubber Duck | Uncommon | 50 | +0.1 to combo multiplier |
| Golden Goggles | Rare (1–2 per run) | 500 | None |
| Energy Drink | Uncommon, mid-air only | 0 | 1-second forward speed boost |
| Beach Ball | Rare, mid-air only | 0 | One free extra "bounce" — adds upward velocity when bounced off |

Spawn collectibles along the slide path and in arcs through the air. Place rare items in slightly risky positions — requiring a swerve, or near the peak of an unusually high jump.

---

## 7. Hazards

| Hazard | Where | Effect |
|---|---|---|
| Algae patch | Slide | −15% slide speed for 1.5 seconds |
| Kid floatie | Slide | Wobble — 1 second of disabled lean |
| Lifeguard zone | Slide | If passing too slow (under 50% top speed), small cash penalty (−$30) |
| Pool wall | At 800m+ in lagoon | Crash. Run ends. Awards "Wall Breaker" badge first time |

Hazards should be telegraphed clearly — at least 1 second of visible warning before the player can hit them.

---

## 8. Upgrade shop

Five categories. Upgrades persist across runs. Show all tiers visually with icons, effect descriptions, and price tags. Greyed-out tiers if the player can't yet afford them.

### Tube — affects airborne float / glide
1. Pool Noodle — $0 (default; comically slow drift)
2. Basic Donut — $300
3. Double Donut — $1,200
4. Inflatable Raft — $4,000
5. Jet-Powered Tube — $15,000

Each tier reduces in-air drag and increases minimum forward velocity, extending hang time.

### Slide Wax — affects slide-phase top speed
1. Sticky Slide — $0 (default)
2. Standard Wax — $200
3. Slick Wax — $800
4. Frictionless Coating — $3,000
5. Liquid Glass — $10,000

Each tier multiplies max slide speed by 1.0, 1.15, 1.35, 1.6, 2.0 respectively.

### Launch Boost — adds to ramp launch power
1. None — $0
2. Water Spray — $500 (+10% launch velocity)
3. Water Cannon — $2,000 (+25%)
4. Mega Geyser — $6,000 (+50%)
5. Volcano Eruption — $20,000 (+100%, but adds chaotic upward rotation; harder to control)

### Outfit — cosmetic + small bonuses
- Plain trunks — $0 (default)
- Goggles — $150 (+5% collectible spawn rate)
- Snorkel — $400 (+1 trick during airborne phase before combo resets — useful for chaining)
- Flippers — $800 (slower slide, +20% air balance / lean responsiveness)
- Wetsuit — $1,500 (+5% to all stats)
- Shark Costume — $5,000 (cosmetic only; unique splash animation; hilarious)

Outfits are cosmetic — visually swap on the character — and stack one at a time (player picks one).

### Buddies — score multiplier
- Solo — $0 (default)
- One Buddy — $600 (×1.3 score)
- Two Buddies — $2,000 (×1.6 score)
- Full Party Tube (four) — $8,000 (×2.0 score)

Buddies appear visually on the tube. If the player belly flops, all buddies fall off and are lost — must be re-bought.

---

## 9. Slides (levels)

Each slide has its own physics tuning and aesthetic. Players unlock new slides by reaching distance milestones on any slide. Players can replay any unlocked slide.

| Slide | Unlock | Vibe | Tuning notes |
|---|---|---|---|
| Sunny Slide | Default | Bright sunny day, gentle curves | Standard physics. Tutorial slide. |
| Twister | 200m on Sunny | Winding, more curves | More lean opportunities; higher reward for clean leaning |
| Mega Slide | 500m on any slide | Long, fast, big launch ramp | Higher top speeds, longer air time |
| Volcano Plunge | 1000m on any slide | Dark, dramatic, lava-orange water | Higher gravity. Bigger splashes. Volcanic eruption visual at the launch ramp. |
| Cosmic Slide | 2000m on any slide | Neon space theme, low gravity | 60% gravity. Air phase is dramatically longer. |

Slide unlocks should feel like a milestone — fanfare, animated intro to the new slide on first unlock.

### Optional event: Giant Rubber Duck
Every 5th run on a given slide, a giant rubber duck blocks the lagoon at around 600m. Hitting it mid-air with a Cannonball trick awards a $2,000 bonus. Not gated progression, just a recurring fun moment.

---

## 10. Progression pacing

Tune economy so this rough schedule holds:

| Run | Player should reach |
|---|---|
| 1 | First launch and splashdown completed |
| 2–3 | First upgrade purchased (Standard Wax recommended) |
| 5 | First trick unlocked (Superhero Pose) |
| 10 | Twister slide unlocked |
| 25 | First buddy hired |
| 50 | Mega Slide unlocked |
| 100 | Cosmic Slide unlocked, most upgrades purchased |

Daily login: free $200 if last login was at least 20 hours ago.
Daily challenge: rotating goal (e.g. "travel 600m without hitting a hazard," "land 4 different tricks in one run") — completing it awards $500. New challenge every 24 hours.

---

## 11. UI screens

### Main menu
- Title art with animated character on a tube
- Buttons: **Play**, **Shop**, **Slides**, **Settings**, **Leaderboard**
- Cash counter top-right, persistent across screens
- Last run's distance shown as a subtle background detail

### Slide select
- Visual map of the water park
- Each slide shown as an interactive icon
- Locked slides display the unlock requirement clearly
- Tap to select, button to confirm and start a run

### Pre-run loadout
- Shows currently-equipped tube, wax, boost, outfit, and buddy count
- Quick-swap shortcuts to shop tabs
- Big **Start** button

### In-run HUD
- Distance counter top-centre, large and bold
- Cash earned this run top-right
- Phase-specific elements:
  - Pump phase: power meter centre-bottom
  - Slide phase: speed indicator left side, lean prompts on curves
  - Launch phase: vertical timing meter centre-right
  - Air phase: trick combo meter centre-top, current trick name flashes when triggered
- Pause button top-right corner, small

### Results screen
- Headline distance number, big and animated counting up
- Breakdown: distance, tricks (list each), collectibles, multipliers, total cash
- "New Best!" banner if applicable
- Buttons: **Continue** (to shop), **Replay** (skip shop, run again), **Menu**

### Shop
- Five tabs: Tube, Wax, Boost, Outfit, Buddies
- Each tab shows tiers as cards: artwork, name, effect text, price
- Currently-equipped tier highlighted
- Buy buttons; greyed-out cards show "Need $X more"
- Big cash counter top of screen

### Leaderboard
- Two tabs: All-Time and Daily
- Player's own best score highlighted
- Top 100 entries

### Settings
- Sound on/off
- Music on/off
- Tilt controls on/off (mobile)
- Reset progress (with confirmation dialog)

All transitions under 400ms. The Continue → Shop → Play loop must feel snappy.

---

## 12. Audio

Use placeholder royalty-free assets initially; final asset selection can come later.

- **Music:** Two tracks. Menu = relaxed tropical ukulele. In-game = upbeat surf-pop, pitches up by ~10% during launch and air phases for tension.
- **SFX needed:**
  - Tube squeak on push-off
  - Sliding water rush (loops during slide phase)
  - Coin pickup ping
  - Duck quack on rubber duck pickup
  - Sparkle chime on golden goggles
  - Whoosh on launch
  - Trick stings (kazoo, "WAHOO!", drum roll — varies per trick)
  - Splash on landing (size/intensity scales with launch speed)
  - Belly flop *splat* (comedic)
  - Crowd cheer at distance milestones (300m, 600m, 1000m)
  - Cash register on cash earned
  - UI taps and menu transitions

Avoid voice acting. Cartoon stings only.

---

## 13. Persistence

Save the following to local storage:
- Total cash
- All purchased upgrades (per category, current tier)
- Equipped outfit
- Current buddy count
- Unlocked slides
- Unlocked tricks
- All-time best distance per slide
- Daily challenge state and last completion timestamp
- Daily login timestamp
- Settings (audio, tilt)

Load on startup. Save on every meaningful state change (purchase, run completion, settings change).

---

## 14. Build order — MVP first

Build this slim version first and confirm the loop is fun before expanding.

**MVP scope:**
- One slide only (Sunny Slide)
- All four phases working end-to-end
- Three tricks (Cannonball, Front Spin, Superhero Pose)
- Three upgrade categories (Tube, Wax, Boost) with three tiers each
- Coins and Rubber Ducks only
- Local high score saved
- Desktop keyboard + mobile touch controls

Critical tuning order — do not move on until each feels right:
1. **Launch tap timing.** This is the heartbeat of the game. The window must feel fair, the feedback (visual + audio) must be instant, and the difference between green/yellow/red zones must be felt clearly in the resulting jump.
2. **Air balance / lean.** Rotation must feel responsive but not twitchy. The player should feel they have meaningful control over their splashdown angle.
3. **Splash impact feel.** Big particles, satisfying sound, screen shake on big splashes. This is the dopamine moment.

Only after those three feel great should additional tricks, slides, hazards, or polish get layered in.

---

## 15. Acceptance criteria

The MVP is done when an unfamiliar player can:
- Start the game and complete their first run within 60 seconds of opening it
- Understand the launch timing meter without explanation
- Earn enough cash on run 1 to buy their first upgrade
- Notice the difference that upgrade made on run 2
- Want to play a third run

If any of those fail in playtesting, fix before adding scope however
