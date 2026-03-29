# PIXIE -- Design Specification

**Version:** 1.0
**Type:** Browser Virtual Pet Game
**Tagline:** Tamagotchi meets browser game
**Engine:** Vanilla JS + HTML5 Canvas (pixel art rendered at runtime)
**Save System:** Cloud save via JH Games API + localStorage fallback
**Target:** Desktop & mobile browsers

---

## Table of Contents

1. [Game Overview](#1-game-overview)
2. [Pets](#2-pets)
3. [Naming System](#3-naming-system)
4. [Pet Stats](#4-pet-stats)
5. [Actions](#5-actions)
6. [Growth Stages](#6-growth-stages)
7. [Accessories / Dress Up](#7-accessories--dress-up)
8. [Mini-Games](#8-mini-games)
9. [Mood & Animations](#9-mood--animations)
10. [Coins & Economy](#10-coins--economy)
11. [Achievements](#11-achievements)
12. [Multiple Pets](#12-multiple-pets)
13. [UI Layout](#13-ui-layout)
14. [Cloud Save](#14-cloud-save)
15. [Admin Panel](#15-admin-panel)
16. [Audio](#16-audio)
17. [Technical Architecture](#17-technical-architecture)
18. [Data Schemas](#18-data-schemas)
19. [Implementation Order](#19-implementation-order)

---

## 1. Game Overview

PIXIE is a cute pixel-art virtual pet that lives in your browser. Players adopt a pet, name it, feed it, play with it, dress it up, and watch it grow through three life stages. Stats decay in real time, mini-games earn coins, and accessories let players customize their companion. Cloud save keeps pets alive across sessions.

### Core Loop

```
Adopt Pet -> Name It -> Care for It (feed, play, sleep, clean)
    |                        |
    |                   Stats decay over time
    |                        |
    +--- Earn Coins (mini-games, passive) -> Buy accessories / new pets
    |
    +--- Pet grows (Baby -> Teen -> Adult)
    |
    +--- Unlock achievements
```

---

## 2. Pets

Six pets total. Two free starters, three unlockable with coins, one admin-exclusive legendary.

| # | Pet | Personality | Unlock Condition | Base Color Palette |
|---|-----|-------------|------------------|--------------------|
| 1 | Cat | Independent, playful | Free (starter) | Orange, cream |
| 2 | Dog | Loyal, energetic | Free (starter) | Brown, tan |
| 3 | Bunny | Shy, cute | 300 coins | White, pink |
| 4 | Dragon | Fierce, proud | 500 coins | Red, gold |
| 5 | Robot | Logical, quirky | 800 coins | Silver, blue |
| 6 | Jerry the Alpaca | Goofy, fluffy, legendary | Admin only | White, rainbow scarf |

### Pet-Specific Traits

Each pet type has a unique passive bonus and a unique adult-stage special ability:

| Pet | Passive Bonus | Adult Special Ability |
|-----|---------------|----------------------|
| Cat | Happiness decays 20% slower | "Cat Nap" -- instant +20 energy, 10 min cooldown |
| Dog | +1 coin per play action | "Fetch" -- mini-game variant, 2x coin reward |
| Bunny | Energy decays 20% slower | "Burrow" -- stats freeze for 5 minutes |
| Dragon | Health never drops below 10 | "Fire Breath" -- +50 happiness, 15 min cooldown |
| Robot | Coin earning rate +25% | "Self-Repair" -- +30 all stats, 20 min cooldown |
| Jerry the Alpaca | All decay rates 30% slower | "Alpaca Spit" -- random stat +50, 10 min cooldown |

---

## 3. Naming System

- Text input prompt appears immediately after adopting a pet
- **Max length:** 12 characters
- **Allowed characters:** Letters, numbers, spaces, hyphens, underscores
- **Blocked:** Empty string, pure whitespace, profanity filter (basic word list)
- **Display:** Pet name rendered above the pet sprite at all times, pixel font
- **Rename cost:** 50 coins
- **Default name (if skipped):** Pet type name (e.g., "Cat", "Dog")

---

## 4. Pet Stats

Four core stats, each ranging from 0 to 100. Stats decay in real time, even when the browser tab is in the background (calculated on return).

| Stat | Starting Value | Decay Rate | Critical Threshold | Critical Effect |
|------|---------------|------------|-------------------|-----------------|
| Hunger | 80 | -5 per hour | Below 20 | Pet gets sick (health starts dropping) |
| Happiness | 80 | -3 per hour | Below 20 | Pet gets sad (mood change, no coin bonus) |
| Energy | 80 | -4 per hour | Below 20 | Pet falls asleep (can't do actions for 60 sec) |
| Health | 100 | 0 (conditional) | At 0 | Pet gets very sick (all other decay 2x, red warning) |

### Health Decay Rules

Health only decays under these conditions:

| Condition | Health Decay Rate |
|-----------|-------------------|
| Hunger below 20 | -3 per hour |
| Happiness below 20 | -2 per hour |
| Both hunger AND happiness below 20 | -6 per hour |
| All stats above 20 | No decay (health stable) |

### Offline Decay

When the player returns after being away, stats are recalculated:
- Apply decay based on elapsed time
- Cap minimum at 0
- If health hit 0 during absence, pet is in "very sick" state on return
- Inactive pets (not currently selected) decay at 50% rate

---

## 5. Actions

All actions are buttons displayed at the bottom of the screen. Each has a cooldown timer shown visually on the button.

| Action | Stat Effect | Cost | Cooldown | Animation | Availability |
|--------|------------|------|----------|-----------|-------------|
| Feed | +30 hunger | 5 coins | 30 sec | Eating animation, food item appears | Always |
| Play | +25 happiness, -10 energy | Free | 1 min | Jumping/spinning, toy appears | Energy > 10 |
| Sleep | +50 energy | Free | 5 min | Eyes close, Z's float up, 30 sec real-time | Always (pet unresponsive during) |
| Medicine | +30 health | Free | 2 min | Pill/bandage icon, sparkle effect | Only when health < 50 |
| Pet/Stroke | +10 happiness | Free | 10 sec | Heart particles, purring animation | Always |
| Clean | +15 health, +10 happiness | Free | 2 min | Bubbles, sparkle, brush animation | Always |
| Treat | +15 hunger, +15 happiness | 10 coins | 1 min | Special food animation, hearts | Always |

### Action Notes

- Stats cap at 100 (no overflow)
- If a pet is asleep (from Sleep action or forced sleep), no actions except waiting
- Feed and Treat require sufficient coins; button grayed out if not enough
- Cooldown timers show remaining seconds on the button itself

---

## 6. Growth Stages

Pets grow based on cumulative active play time (tab must be open and pet must not be in "very sick" state).

| Stage | Unlocks After | Sprite Size | Features Unlocked |
|-------|--------------|-------------|-------------------|
| Baby | Start | 32x32 px (rendered at 4x = 128x128) | Basic animations, basic actions |
| Teen | 1 hour of active play | 48x48 px (rendered at 4x = 192x192) | New idle animations, accessory slots unlock, memory match mini-game |
| Adult | 3 hours of active play | 64x64 px (rendered at 4x = 256x256) | All accessories, special ability, all mini-games, unique idle animation |

### Growth Event

When a pet reaches a new stage:
- Screen flash / sparkle animation (2 seconds)
- "Your pet evolved!" message with new sprite preview
- +50 coins bonus
- Achievement unlocked
- Pet fully healed (all stats set to 100)

---

## 7. Accessories / Dress Up

Accessories are cosmetic items bought with coins. Each pet can wear one item per slot simultaneously.

### Accessory Slots

| Slot | Position on Sprite |
|------|--------------------|
| Head | Top of pet sprite |
| Face | Eyes/nose area |
| Neck | Below head |
| Body | Torso/back area |

### Accessory Catalog

| # | Item | Cost | Slot | Unlock Condition | Visual Description |
|---|------|------|------|------------------|--------------------|
| 1 | Flower | 20 | Head | None | Small pixel flower, pink |
| 2 | Bandana | 25 | Neck | None | Red bandana |
| 3 | Bow Tie | 30 | Neck | None | Black bow tie |
| 4 | Party Hat | 35 | Head | None | Striped cone, pom-pom |
| 5 | Sunglasses | 40 | Face | None | Black pixel shades |
| 6 | Top Hat | 50 | Head | None | Black top hat |
| 7 | Cape | 80 | Body | Teen stage | Red cape, flows behind |
| 8 | Crown | 100 | Head | Teen stage | Gold crown, gem |
| 9 | Wizard Hat | 120 | Head | Adult stage | Purple, stars and moon |
| 10 | Angel Wings | 150 | Body | Adult stage | White feathered wings |

### Dress Up UI

- Opens as a modal/overlay
- Shows pet preview with current accessories
- Grid of owned + purchasable items
- Drag or click to equip/unequip
- Owned items shown in color, unowned items grayed with price tag
- "Buy" button with coin cost, confirmation dialog

---

## 8. Mini-Games

Three mini-games that earn coins. Each has its own screen/overlay.

### 8.1 Catch the Ball

| Property | Value |
|----------|-------|
| Duration | 30 seconds |
| Mechanic | Pet throws pixel balls from random positions; click/tap to catch before they hit ground |
| Reward | +5 coins per catch |
| Difficulty | Ball speed increases every 10 seconds |
| Max reward | ~30 coins per round (6 catches typical) |
| Unlock | Available from start |

### 8.2 Memory Match

| Property | Value |
|----------|-------|
| Duration | Until all pairs matched or 60 sec timeout |
| Mechanic | 4x4 grid (8 pairs) of pixel cards showing pet-themed icons; flip two to match |
| Reward | Base 10 coins + time bonus (1 coin per second remaining) |
| Difficulty | Cards shuffle each game |
| Max reward | ~50 coins (fast completion) |
| Unlock | Teen stage |

### 8.3 Feed the Pet

| Property | Value |
|----------|-------|
| Duration | 45 seconds |
| Mechanic | Food items fall from top of screen; drag pet left/right to catch food; avoid trash/bad food items |
| Reward | +3 coins per food caught; -5 coins per bad food |
| Good food | Apple, carrot, fish, cake, candy |
| Bad food | Trash can, old shoe, rotten apple |
| Max reward | ~40 coins per round |
| Unlock | Available from start |

### Mini-Game Cooldown

- Each mini-game has a 3-minute cooldown after completion
- All mini-games share independent cooldowns (can play different games back to back)

---

## 9. Mood & Animations

The pet's visual state is determined by its stats. Moods are evaluated every tick (1 second) and trigger corresponding animations.

### Mood Priority (highest priority first)

| Priority | Mood | Condition | Idle Animation | Particle Effects |
|----------|------|-----------|----------------|-----------------|
| 1 | Sleeping | Sleep action active | Eyes closed, body rises/falls gently | Z's float up (3 at a time) |
| 2 | Sick | Health < 20 | Green tint, swaying | Dizzy swirls above head |
| 3 | Eating | Feed/Treat action playing | Mouth open/close cycle | Food particles |
| 4 | Playing | Play action playing | Jumping up/down, spinning | Star particles |
| 5 | Tired | Energy < 20 | Droopy eyes, slow sway | Yawn bubble periodically |
| 6 | Hungry | Hunger < 20 | Drooling, looking at ground | Stomach rumble icon (thought bubble) |
| 7 | Sad/Bored | Happiness < 20 | Looking around, tapping foot | Rain cloud above head |
| 8 | Happy | All stats > 50 | Bouncing, sparkle eyes | Heart/sparkle particles |
| 9 | Neutral | Default | Gentle idle bob, blinking | None |

### Animation Frame Rates

| Animation Type | Frame Count | FPS | Loop |
|---------------|-------------|-----|------|
| Idle (all moods) | 4 frames | 4 | Yes |
| Action (feed, play, etc.) | 6 frames | 8 | Once, then return to idle |
| Growth transition | 12 frames | 12 | Once |
| Particle effects | N/A (code-driven) | 30 | Continuous while active |

---

## 10. Coins & Economy

Coins are the single in-game currency. No real money, no microtransactions.

### Earning Coins

| Source | Amount | Condition |
|--------|--------|-----------|
| Starting bonus | 100 | One time on first play |
| Passive income | 1 per minute | While tab is open and pet is alive |
| Catch the Ball | ~15-30 per game | 5 per catch |
| Memory Match | ~10-50 per game | Based on speed |
| Feed the Pet | ~20-40 per game | 3 per food, -5 per bad food |
| Achievement | 10 per achievement | On unlock |
| Growth bonus | 50 | On reaching Teen or Adult |
| Admin panel | +100 or +1000 | Admin only |

### Spending Coins

| Expense | Cost |
|---------|------|
| Feed action | 5 |
| Treat action | 10 |
| Rename pet | 50 |
| Accessories | 20-150 (see catalog) |
| New pet slot | 200 |
| Unlock Bunny | 300 |
| Unlock Dragon | 500 |
| Unlock Robot | 800 |

### Economy Balance Notes

- A player earns roughly 60 passive coins per hour
- Mini-games add approximately 30-120 coins per hour depending on activity
- Full accessory set costs 650 coins total
- All unlockable pets cost 1600 coins total
- Estimated time to buy everything: ~10-15 hours of play

---

## 11. Achievements

20 achievements total. Each awards 10 coins and a notification toast on unlock.

| # | Achievement | Name | Condition | Icon |
|---|------------|------|-----------|------|
| 1 | First Feed | "Nom Nom" | Feed your pet for the first time | Food bowl |
| 2 | First Play | "Playtime!" | Play with your pet for the first time | Ball |
| 3 | First Sleep | "Sweet Dreams" | Put your pet to sleep for the first time | Moon |
| 4 | First Treat | "Spoiled Rotten" | Give your pet a treat | Candy |
| 5 | Name Tag | "What's in a Name?" | Name your pet | Name tag |
| 6 | Growing Up | "Teenager!" | Reach teen stage | Up arrow |
| 7 | All Grown Up | "Adulting" | Reach adult stage | Star |
| 8 | Fashionista | "Looking Good" | Buy your first accessory | Hat |
| 9 | Fashion Icon | "Style Icon" | Own 5 accessories | Wardrobe |
| 10 | Full Wardrobe | "Dressed to the Nines" | Own all 10 accessories | Crown |
| 11 | Best Friends | "BFF" | Use the Play action 100 times | Two hearts |
| 12 | Healthy Pet | "Fit as a Fiddle" | Keep health above 80 for 1 continuous hour | Heart+ |
| 13 | Rich Pet | "Money Bags" | Accumulate 1000 total coins earned | Coin stack |
| 14 | Mini-Game Rookie | "Game On" | Win your first mini-game | Controller |
| 15 | Mini-Game Master | "Pro Gamer" | Complete 50 mini-games | Trophy |
| 16 | Pet Collector | "Gotta Pet 'Em All" | Own 3 or more pets | Three pets |
| 17 | Dedicated Owner | "Loyal Companion" | Play for 5 cumulative hours | Clock |
| 18 | Doctor | "Dr. Feelgood" | Use medicine 10 times | Pill |
| 19 | Clean Freak | "Squeaky Clean" | Use clean action 25 times | Bubbles |
| 20 | Pet Whisperer | "Gentle Touch" | Use pet/stroke 200 times | Hand |

### Achievement Tracking

- All progress tracked in save data
- Partial progress shown in achievements panel (e.g., "Play: 47/100")
- Toast notification on unlock: slide in from top-right, 3 second display
- Achievement list accessible from UI (button in top-right area)

---

## 12. Multiple Pets

Players can own and switch between multiple pets.

### Rules

| Rule | Detail |
|------|--------|
| Starting slots | 1 (first pet is free) |
| Additional slots | 200 coins each |
| Max pets | 6 (one of each type) |
| Switching | Instant, via pet selector bar |
| Inactive decay | 50% of normal decay rates |
| Active pet | Full decay rates, full interaction |

### Pet Selector UI

- Horizontal bar above the main pet display (or side panel on mobile)
- Shows small icon of each owned pet + their name
- Empty slots show "+" button (buy new slot)
- Current pet highlighted with border glow
- Health warning icon on pets with any stat below 20

---

## 13. UI Layout

### Desktop Layout (min-width: 768px)

```
+----------------------------------------------------------+
|  PIXIE Logo          |  Coins: 350  |  Achievements  |  Settings  |
+----------------------------------------------------------+
|            |                              |               |
|  HUNGER ===|====                          |               |
|  HAPPY  ===|======                        |               |
|  ENERGY ===|===                           |  [Wardrobe]   |
|  HEALTH ===|========                      |  [Mini-Games] |
|            |        ~~~Pet Name~~~        |               |
|            |         +---------+          |               |
|            |         |         |          |               |
|            |         |   PET   |          |               |
|            |         |  SPRITE |          |               |
|            |         |         |          |               |
|            |         +---------+          |               |
|            |                              |               |
+----------------------------------------------------------+
|  [Pet Selector: Pet1 | Pet2 | Pet3 | + ]                 |
+----------------------------------------------------------+
|  [Feed] [Play] [Sleep] [Medicine] [Pet] [Clean] [Treat]  |
+----------------------------------------------------------+
```

### Elements

| Element | Position | Details |
|---------|----------|---------|
| Logo | Top-left | "PIXIE" in pixel font |
| Coin counter | Top-center-right | Coin icon + number, updates live |
| Achievements button | Top-right | Opens achievement list overlay |
| Settings button | Top-right | Sound toggle, save, logout |
| Stat bars | Left panel | Colored bars (green>yellow>red), labels, numeric values |
| Pet name | Above pet, center | Pixel font, always visible |
| Pet sprite | Center | Animated, largest element on screen |
| Wardrobe button | Right panel | Opens dress-up overlay |
| Mini-Games button | Right panel | Opens mini-game selector |
| Pet selector | Below pet | Horizontal strip of owned pets |
| Action buttons | Bottom bar | Icon + label, cooldown overlay, grayed when unavailable |

### Mobile Layout (below 768px)

- Stats become a compact horizontal bar across the top (below header)
- Pet sprite fills center
- Action buttons become a scrollable row or 2-row grid
- Wardrobe and Mini-Games move to a hamburger menu or bottom tab bar
- Pet selector becomes a swipeable carousel

### Color Palette

| Use | Color | Hex |
|-----|-------|-----|
| Background | Soft cream | #FFF8E7 |
| UI panels | Light lavender | #E8E0F0 |
| Primary accent | Warm pink | #FF6B8A |
| Secondary accent | Sky blue | #6BC5FF |
| Coin gold | Gold | #FFD700 |
| Health bar (high) | Green | #4CAF50 |
| Health bar (mid) | Yellow | #FFC107 |
| Health bar (low) | Red | #F44336 |
| Text | Dark charcoal | #2D2D2D |
| Pixel font | Off-black | #1A1A2E |

---

## 14. Cloud Save

### Save System

- Primary: JH Games API (same auth system as other JH Games projects)
- Fallback: localStorage (if not logged in or API unreachable)
- Auto-save: Every 60 seconds
- Manual save: Via settings menu
- Save-on-close: `beforeunload` event triggers save

### Save Data Structure

```
{
  userId,
  lastSaveTimestamp,
  coins,
  totalCoinsEarned,
  totalPlayTime,
  achievements[],
  pets[
    {
      id,
      type,
      name,
      stage,
      playTime,
      stats: { hunger, happiness, energy, health },
      accessories: { head, face, neck, body },
      isActive
    }
  ],
  ownedAccessories[],
  unlockedPets[],
  petSlots,
  settings: { musicOn, sfxOn },
  actionCounts: { feed, play, sleep, medicine, pet, clean, treat, miniGamesPlayed },
  miniGameCooldowns: {},
  lastActiveTimestamp
}
```

### Offline Reconciliation

On load:
1. Read `lastActiveTimestamp`
2. Calculate elapsed seconds
3. Apply stat decay for elapsed time (inactive rate for all pets)
4. Apply passive coin income (1 per minute, only if tab was open -- use `lastSaveTimestamp` not `lastActiveTimestamp`)
5. Render current state

---

## 15. Admin Panel

Accessed by typing "admin" anywhere on the game screen (keystrokes: a-d-m-i-n). No visible button.

### Admin Commands

| Command | Effect |
|---------|--------|
| Max All Stats | Set hunger, happiness, energy, health to 100 for active pet |
| +100 Coins | Add 100 coins |
| +1000 Coins | Add 1000 coins |
| Unlock Jerry | Unlock Jerry the Alpaca (bypasses admin-only restriction) |
| Unlock All Accessories | Add all 10 accessories to inventory (free) |
| Instant Grow: Teen | Set active pet to teen stage immediately |
| Instant Grow: Adult | Set active pet to adult stage immediately |
| Reset Pet | Reset active pet to baby stage, default stats, remove accessories |
| Unlock All Achievements | Unlock all 20 achievements |

### Admin Panel UI

- Dark overlay modal
- Grid of buttons, each labeled with command name
- Close button (X) in top-right corner
- No confirmation dialogs (instant action)
- Console-style log at bottom showing actions taken

---

## 16. Audio

All audio is generated or sourced as 8-bit/chiptune style. Player can toggle music and SFX independently.

### Music

| Track | Context | Style | Loop |
|-------|---------|-------|------|
| Main Theme | Default gameplay | Gentle, cute chiptune, major key | Yes |
| Mini-Game | During any mini-game | Upbeat, faster tempo chiptune | Yes |
| Sleep | While pet is sleeping | Soft lullaby, music box feel | Yes |
| Achievement | On achievement unlock | 3-second fanfare jingle | No |

### Sound Effects

| Sound | Trigger | Description |
|-------|---------|-------------|
| Feed | Feed or Treat action | Crunching / nom nom |
| Play | Play action | Bouncy boing sound |
| Sleep start | Sleep action begins | Soft descending notes |
| Wake up | Sleep action ends | Bright ascending notes |
| Pet/Stroke | Pet action | Soft purring / happy sound |
| Clean | Clean action | Bubble/splash sound |
| Medicine | Medicine action | Pill pop / healing chime |
| Coin earn | Any coin gain | Classic coin collect ding |
| Achievement | Achievement unlock | Triumphant short jingle |
| Button click | Any UI button press | Soft click |
| Error | Insufficient coins / cooldown | Buzz / denied sound |
| Growth | Stage transition | Magical ascending scale |

### Pet-Specific Sounds

| Pet | Sound | When |
|-----|-------|------|
| Cat | Meow | On pet/stroke, random idle |
| Dog | Bark / pant | On play, random idle |
| Dragon | Roar (cute) | On play, special ability |
| Bunny | Squeak | On pet/stroke, random idle |
| Robot | Beep boop | On any action, random idle |
| Jerry the Alpaca | Hum / spit sound | On pet/stroke, special ability |

---

## 17. Technical Architecture

### Stack

| Layer | Technology |
|-------|-----------|
| Rendering | HTML5 Canvas (2D context) |
| Game logic | Vanilla JavaScript (ES modules) |
| Styling | CSS3 (minimal, for UI chrome around canvas) |
| Pixel art | Drawn in code or loaded as sprite sheets (PNG) |
| Audio | Web Audio API + preloaded audio buffers |
| Save | Fetch API (JH Games backend) + localStorage |
| Build | None (or simple bundler if needed) |
| Hosting | Cloudflare Pages |

### File Structure

```
pixie/
  index.html
  css/
    style.css
  js/
    main.js              -- Entry point, game loop
    pet.js               -- Pet class, stats, growth
    actions.js           -- Action handlers, cooldowns
    renderer.js          -- Canvas rendering, animations
    sprites.js           -- Sprite data / sheet management
    particles.js         -- Particle effects system
    ui.js                -- UI overlay management (modals, buttons)
    minigames/
      catch.js           -- Catch the Ball
      memory.js          -- Memory Match
      feed.js            -- Feed the Pet
    accessories.js       -- Wardrobe system
    achievements.js      -- Achievement tracking + definitions
    economy.js           -- Coin management
    save.js              -- Save/load (API + localStorage)
    audio.js             -- Audio manager
    admin.js             -- Admin panel
    constants.js         -- All game constants, tables, config
  assets/
    sprites/             -- Pet sprite sheets (if not code-drawn)
    audio/               -- Sound files (mp3/ogg)
    fonts/               -- Pixel font files
  DESIGN_SPEC.md
```

### Game Loop

```
1. Initialize (load save, setup canvas, preload assets)
2. Main loop (requestAnimationFrame):
   a. Calculate delta time
   b. Update stats (apply decay based on delta)
   c. Evaluate mood
   d. Update animations (advance frames)
   e. Update particles
   f. Check achievements
   g. Render frame:
      - Clear canvas
      - Draw background
      - Draw pet sprite (current animation frame)
      - Draw accessories on pet
      - Draw particles
      - Draw pet name
   h. Update UI (stat bars, coin counter, cooldown timers)
3. Auto-save every 60 seconds
4. Handle input events (clicks, touches)
```

### Performance Targets

| Metric | Target |
|--------|--------|
| FPS | 30 (capped, no need for 60 for pixel art) |
| Load time | Under 2 seconds |
| Memory | Under 50 MB |
| Save size | Under 10 KB JSON |

---

## 18. Data Schemas

### Pet Type Definition (constants.js)

```javascript
{
  id: "cat",
  displayName: "Cat",
  personality: "Independent, playful",
  unlockCost: 0,           // 0 = free
  unlockType: "coins",     // "coins" | "admin"
  passiveBonus: {
    type: "decayReduction",
    stat: "happiness",
    amount: 0.2
  },
  specialAbility: {
    name: "Cat Nap",
    description: "Instant +20 energy",
    effect: { stat: "energy", amount: 20 },
    cooldown: 600,          // seconds
    requiredStage: "adult"
  },
  sounds: {
    idle: "meow",
    play: "meow",
    pet: "purr"
  }
}
```

### Action Definition (constants.js)

```javascript
{
  id: "feed",
  label: "Feed",
  icon: "food_bowl",
  effects: [
    { stat: "hunger", amount: 30 }
  ],
  cost: 5,
  cooldown: 30,            // seconds
  condition: null,          // null = always available
  animation: "eating",
  sound: "feed"
}
```

### Achievement Definition (constants.js)

```javascript
{
  id: "first_feed",
  name: "Nom Nom",
  description: "Feed your pet for the first time",
  icon: "food_bowl",
  condition: {
    type: "actionCount",
    action: "feed",
    count: 1
  },
  reward: 10
}
```

### Accessory Definition (constants.js)

```javascript
{
  id: "top_hat",
  name: "Top Hat",
  slot: "head",
  cost: 50,
  requiredStage: "baby",   // minimum stage to buy/equip
  spriteOffset: { x: 0, y: -12 }   // offset from pet sprite origin
}
```

---

## 19. Implementation Order

Build in this order. Each phase is a playable milestone.

### Phase 1 -- Core Pet (MVP)

**Goal:** One pet on screen that you can interact with. Playable in browser.

1. Project scaffolding (index.html, CSS, main.js, canvas setup)
2. Game loop (requestAnimationFrame, delta time)
3. Pet sprite rendering (single pet type: Cat, baby stage, idle animation)
4. Pet stats system (hunger, happiness, energy, health with decay)
5. Stat bars UI (left panel, colored bars with values)
6. Basic actions: Feed, Play, Sleep, Pet/Stroke (buttons, effects, cooldowns)
7. Mood evaluation (happy, hungry, tired, sick, neutral)
8. Mood-based idle animations (at least 3 moods)
9. Naming system (input on first play, display above pet)
10. localStorage save/load

**Deliverable:** A cat you can name, feed, play with, and keep alive. Stats decay. Saves locally.

### Phase 2 -- Economy & Growth

**Goal:** Coins, growth stages, and the full action set.

1. Coin system (display, earning passive income)
2. Feed and Treat now cost coins
3. Remaining actions: Medicine, Clean, Treat (with all effects)
4. Growth stage system (baby -> teen -> adult based on play time)
5. Growth transition animation and event
6. Sprite size changes per stage
7. Pet-specific special abilities (adult stage)
8. Action cooldown UI (visual timer on buttons)

**Deliverable:** Pet grows over time. Coins matter. All 7 actions work.

### Phase 3 -- All Pets & Accessories

**Goal:** All 6 pet types, accessories, multiple pet support.

1. Dog sprites and animations
2. Bunny sprites and animations
3. Dragon sprites and animations
4. Robot sprites and animations
5. Jerry the Alpaca sprites and animations
6. Pet selection screen (on new game and when buying)
7. Pet unlock system (coin costs)
8. Accessory system (slots, equip/unequip)
9. All 10 accessories (sprites, positioning per pet type)
10. Wardrobe UI (overlay, buy, equip)
11. Multiple pet slots (buy, switch, inactive decay)
12. Pet selector bar UI

**Deliverable:** All pets playable. Dress them up. Own multiple.

### Phase 4 -- Mini-Games

**Goal:** Three playable mini-games that earn coins.

1. Mini-game framework (enter/exit game, overlay, shared UI)
2. Catch the Ball (click-based, timer, scoring)
3. Memory Match (card flip, pair matching, time bonus)
4. Feed the Pet (falling items, drag controls, scoring)
5. Mini-game cooldowns
6. Mini-game button and selector UI

**Deliverable:** Three fun mini-games that make coin-earning interactive.

### Phase 5 -- Achievements & Polish

**Goal:** Achievement system, particle effects, full mood animations.

1. Achievement tracking system (condition evaluation, progress storage)
2. All 20 achievement definitions
3. Achievement notification toast
4. Achievement list UI (overlay with progress bars)
5. Particle effects system (hearts, sparkles, Z's, bubbles, etc.)
6. All mood animations (8 moods, per pet type)
7. UI polish (transitions, hover effects, responsive layout)
8. Mobile layout and touch support

**Deliverable:** Achievements motivate play. Everything looks polished.

### Phase 6 -- Audio & Cloud Save

**Goal:** Sound, music, and persistent cloud saves.

1. Audio manager (Web Audio API, preloading, volume control)
2. Background music tracks (main, mini-game, sleep)
3. All sound effects (actions, UI, coins, achievements)
4. Pet-specific sounds
5. Sound settings UI (music toggle, SFX toggle, volume)
6. JH Games API integration (auth, save, load)
7. Auto-save system (60-second interval)
8. Offline reconciliation (stat decay on return)
9. Save conflict resolution (cloud vs local)

**Deliverable:** Full audio experience. Cloud saves keep pets alive forever.

### Phase 7 -- Admin & Final

**Goal:** Admin panel, final testing, launch.

1. Admin panel (keystroke detection, overlay UI)
2. All admin commands (max stats, coins, unlocks, grow, reset)
3. Profanity filter for names
4. Edge case handling (zero coins, all stats zero, rapid clicking)
5. Performance optimization (sprite caching, render culling)
6. Cross-browser testing (Chrome, Firefox, Safari, Edge)
7. Mobile testing (iOS Safari, Android Chrome)
8. Final balance pass (decay rates, coin costs, cooldowns)
9. Deploy to Cloudflare Pages

**Deliverable:** Ship it.

---

## Appendix: Quick Reference Tables

### All Decay Rates (per hour)

| Stat | Active Pet | Inactive Pet |
|------|-----------|-------------|
| Hunger | -5 | -2.5 |
| Happiness | -3 | -1.5 |
| Energy | -4 | -2 |
| Health (when hungry) | -3 | -1.5 |
| Health (when sad) | -2 | -1 |
| Health (otherwise) | 0 | 0 |

### All Coin Costs

| Item | Cost |
|------|------|
| Feed | 5 |
| Treat | 10 |
| Rename | 50 |
| Flower | 20 |
| Bandana | 25 |
| Bow Tie | 30 |
| Party Hat | 35 |
| Sunglasses | 40 |
| Top Hat | 50 |
| Cape | 80 |
| Crown | 100 |
| Wizard Hat | 120 |
| Angel Wings | 150 |
| New pet slot | 200 |
| Bunny unlock | 300 |
| Dragon unlock | 500 |
| Robot unlock | 800 |

### All Cooldowns

| Action/Item | Cooldown |
|-------------|----------|
| Pet/Stroke | 10 sec |
| Feed | 30 sec |
| Treat | 1 min |
| Play | 1 min |
| Medicine | 2 min |
| Clean | 2 min |
| Mini-game (each) | 3 min |
| Sleep | 5 min |
| Cat Nap (Cat ability) | 10 min |
| Alpaca Spit (Jerry ability) | 10 min |
| Fetch (Dog ability) | 10 min |
| Fire Breath (Dragon ability) | 15 min |
| Self-Repair (Robot ability) | 20 min |
| Burrow (Bunny ability) | 10 min |
