# Café City — Game Design Document

**Version:** 1.0
**Last Updated:** March 22, 2026
**Status:** Prototyped (v0.5 playable), ready for full scaffold

---

## 1. Concept

**Café City** is a browser-based restaurant management sim inspired by the original Facebook game *Restaurant City* (2009–2012). Players build and run a café, managing staff, ingredients, recipes, and layout to earn stars and unlock progression. The game targets a cozy, low-pressure idle/management feel with enough depth to reward engagement.

### Core Fantasy

You're a café owner. You watch your little restaurant come alive — customers walking in, waiters hustling, cooks firing orders. You tweak the layout, plan your menu around what you've grown in the garden, hire staff, and chase that next star. The satisfaction comes from a well-oiled machine you built yourself.

### Platform & Tech

- **Target:** Browser (desktop and mobile-responsive)
- **Engine:** Phaser 3 (canvas/WebGL, pixel art mode)
- **UI Layer:** HTML/CSS overlay on top of Phaser canvas
- **Persistence:** `window.storage` API (personal + shared key-value storage)
- **Multiplayer:** Async social via shared storage (Phase 2)
- **Single file deployable:** All game code in one HTML file for prototype; modular for production

---

## 2. Visual Direction

### Art Style

- **Top-down 2D** at 32×32 tile size
- **Procedural pixel sprites** — all textures generated at runtime via Phaser Graphics API (no external art assets)
- **Warm café palette:** wood browns (#c8a878, #ba9a6c), leather/amber (#c4956a, #f0d9a0), cream (#e8ddd0), sage greens for garden elements
- **Not retro-pixel — cozy-pixel.** Round edges, soft shadows under all objects, warm ambient light overlay. Think Stardew Valley's warmth, not NES crunch.

### Key Visual Elements

- **Wood plank floors** with visible grain lines in the dining area
- **Checkered tile** in the kitchen zone
- **Brick-pattern walls** with mortar lines and subtle top highlight
- **Characters** with arms, rounded bodies, visible hair/skin variety, chef hats for cooks, shadow underneath
- **Furniture** with depth: tables have tablecloths + legs + shadow, chairs have backs/seats/legs
- **Plants** are lush with layered leaf circles and terracotta pots
- **Stoves** have glowing burners with visible knobs
- **Order bubbles** are rounded with a warm-toned border and tail pointing to customer
- **Floating text** for money earned, tips, level-ups — Fredoka font, stroke outline, float-and-fade animation

### UI Style

- **Font:** Fredoka (warm, rounded, friendly) for all UI; Space Mono for speed controls
- **Panels:** Dark brown backgrounds (#2e1c12) with warm gold accents (#c4956a)
- **Cards:** Subtle gradient backgrounds with 1px borders, hover glow
- **Buttons:** Green gradient for positive actions, brown for neutral, red tint for destructive
- **Stars:** Gold (#f0c050) with subtle text-shadow glow
- **Modals:** Dark overlay with backdrop blur, slide-up entrance animation

---

## 3. Game World

### Restaurant Layout

- **Grid:** 20 columns × 16 rows (640×512px native, scales to fit)
- **Zones:**
  - **Kitchen** (rows 0–3, cols 1–13): Tile floor, stoves along row 1, counter along row 3. Staff-only area.
  - **Dining Area** (rows 4–13, cols 2–12): Wood floor. Player places tables, chairs, and decor here.
  - **Walls** (row 0 top, col 0 left, col 13 right, row 15 bottom): Brick pattern. Entrance gap at col 9–11, row 14–15.
  - **Outside** (cols 14–19): Reserved for UI panel overlay; not rendered as game space.

### Grid Occupancy System

Every cell has a type:
- `0` = empty (placeable)
- `1` = wall
- `2` = kitchen floor (not placeable by player)
- `3` = counter
- `4` = stove
- `5` = table (center)
- `6` = chair (auto-placed with table)
- `7` = plant/decor
- `8` = entrance
- `9` = entrance buffer (path must stay clear)

---

## 4. Core Gameplay Loop

```
Plant seeds → Grow ingredients → Serve dishes → Earn money → Upgrade café → Earn stars → Unlock recipes/staff → Repeat
```

### Day Cycle

- Each "day" lasts **120 game-seconds** (scales with speed: 1×/2×/3×)
- During the day: customers arrive, order, eat, pay; garden grows; staff levels up
- At end of day: **Report Card** modal shows ratings, earnings, and any unlocks
- Player clicks "Next Day" to continue; daily tracking resets

### Speed Controls

- **1×** = real-time (120s per day)
- **2×** = double speed
- **3×** = triple speed
- Phaser tween timeScale adjusts globally; dt multiplied by gameSpeed

---

## 5. Ingredients & Recipes

### Design Philosophy

Keep the ingredient list small and the recipe tree shallow. Every ingredient should appear in at least 2 recipes so farming decisions have interesting tradeoffs. Players should feel tension between "do I grow more Wheat for Pasta or save my plots for Fish to unlock Sushi?"

### Ingredients (7 total)

| ID | Name | Emoji | Seed Cost | Grow Time | Yield | Used In |
|----|------|-------|-----------|-----------|-------|---------|
| lettuce | Lettuce | 🥬 | $1 | 15s | 3 | Burger, Salad |
| tomato | Tomato | 🍅 | $1 | 18s | 3 | Salad, Pasta |
| egg | Egg | 🥚 | $1 | 12s | 4 | Salad, Soup |
| meat | Meat | 🥩 | $3 | 30s | 2 | Burger, Soup |
| wheat | Wheat | 🌾 | $2 | 25s | 3 | Pasta, Pizza |
| cheese | Cheese | 🧀 | $3 | 35s | 2 | Pasta, Pizza |
| fish | Fish | 🐟 | $4 | 40s | 2 | Sushi |

### Recipes (5 total)

| Name | Emoji | Price | Ingredients | Unlock |
|------|-------|-------|-------------|--------|
| Burger | 🍔 | $8 | Meat + Lettuce | Start |
| Salad | 🥗 | $6 | Lettuce + Tomato + Egg | Start |
| Soup | 🍲 | $7 | Egg + Meat | Start |
| Pasta | 🍝 | $10 | Wheat + Tomato + Cheese | 2★ |
| Sushi | 🍣 | $14 | Fish + Fish | 3★ |

### Removed from prototype

Bun, Rice, Pizza, Tacos, Ramen, Cake, Steak — cut for simplicity. Rice and Bun consolidated out; Pizza was redundant with Pasta (both Wheat+Cheese); high-tier recipes felt unreachable in a session. Can revisit in Phase 2 if progression feels thin.

### How Ingredients Flow

1. Player **plants seeds** in the Garden (spends money, starts a timer)
2. Crops **grow in real game-time** (affected by speed multiplier)
3. Player **harvests** ready crops → ingredients go to Pantry
4. When a **cook starts an order**, ingredients are consumed from Pantry
5. If Pantry is empty for all recipes, **customers stop spawning** and a red alert appears

### Starting Pantry

Enough for ~10–12 servings of starter recipes:
- Lettuce: 5, Tomato: 4, Egg: 5, Meat: 3, Wheat: 0, Cheese: 0, Fish: 0

This gives the player breathing room to get the garden going before running dry.

---

## 6. Garden

### Overview

The garden is accessed via the **Kitchen Modal** (📖 button in header → Garden tab). It is NOT a physical space in the restaurant — it's an abstracted system UI.

### Mechanics

- **Plots:** Start with 4, buy more for $20 each, max 8
- **Planting:** Select a seed type from the palette, click an empty plot
- **Growing:** Progress bar fills in real game-time (scaled by speed multiplier). Timer shows remaining seconds.
- **Harvesting:** Click a ready plot to collect the yield. Plot returns to empty.
- **No withering:** Crops stay ready indefinitely once grown (no punishment for not harvesting immediately)

### UI Design (reference — prototype nailed this)

- Seed palette: horizontal row of buttons with emoji + cost, selectable
- Plot grid: 4-column layout, each plot is a rounded card
  - Empty: dashed green border, "Click to plant" or "Select a seed ↑"
  - Growing: solid green border, emoji, progress bar, seconds remaining
  - Ready: glowing green border with pulse animation, emoji, "Harvest! +N"
- Expand button below grid: "🌱 New Plot · $20"

---

## 7. Staff

### Roles

| Role | Base Cost | Starting Level | Function |
|------|-----------|----------------|----------|
| Waiter | $30 | Lv.1 | Takes orders from seated customers, picks up food from counter, delivers to table |
| Cook | $40 | Lv.1 | Takes orders from queue, cooks at a stove, marks order ready |
| Senior Waiter | $60 | Lv.3 | Same as Waiter but starts at higher level. Unlocks at 2★. |
| Sous Chef | $80 | Lv.3 | Same as Cook but starts at higher level. Unlocks at 3★. |

### Leveling

- Staff earn XP from completed tasks: 1 XP for taking an order, 2 XP for delivering food / finishing cooking
- XP-to-level scales: starts at 5, increases by 1.5× each level
- Each level grants:
  - +0.15 work speed multiplier (faster order-taking, faster cooking)
  - +10 movement speed for waiters (base 80 px/s)
- At 4★ milestone: all staff get a permanent XP boost (xpToLevel reduced by 20%)

### AI Behavior

**Waiters** (state machine):
1. `idle` → scan for seated customers with no order placed → `goingToTable`
2. `goingToTable` → walk to customer → `takingOrder` (1.5s / workSpeed)
3. `takingOrder` → create order in queue → `idle`
4. `idle` → scan for `ready` orders → `goingToKitchen`
5. `goingToKitchen` → walk to counter → `pickingUp` (0.8s / workSpeed)
6. `pickingUp` → `delivering` → walk to customer → customer starts eating → `idle`

**Cooks** (state machine):
1. `idle` → scan order queue for `waiting` orders with available ingredients
2. If ingredients available: consume them, mark order `cooking`, move to stove → `cooking`
3. If ingredients NOT available: skip, stay idle (order remains in queue)
4. `cooking` → progress bar fills over cookTime (3–5s) × workSpeed → mark `ready` → `idle`

### Visual

- **Idle bob:** Staff gently bounce up/down (sin wave, 1.2px amplitude) when idle or cooking
- **Waiter:** White shirt, dark hair, skin tone
- **Cook:** White outfit with chef hat
- **Senior Waiter:** Gold/amber shirt with star indicator
- **Sous Chef:** Light blue outfit with chef hat

---

## 8. Customers

### Spawning

- Base spawn rate: every 4 seconds
- Higher rating = faster spawns: `spawnRate = max(1.5, 4 - overallRating × 0.3)`
- Customers only spawn if:
  1. There is at least one unoccupied table
  2. There is at least one recipe with available ingredients

### Behavior

1. Spawn at entrance, walk to an empty table (assigned on spawn)
2. Sit down → show order bubble with recipe emoji + patience bar
3. Wait for waiter to take order (patience drains at 1×)
4. Wait for food to be cooked and delivered (patience drains at 0.5×)
5. Eat for 4–7 seconds
6. Pay: recipe price + tip (if patience > 50% max, tip = 30% of price)
7. Walk to exit, despawn

### Patience

- Base patience: 30–50 seconds (random)
- Patience bar: green > 60%, amber 30–60%, red < 30%
- If patience hits 0: customer leaves angry (no payment, anger emoji, counts toward daily angry stat, hurts service rating)

### Variety

- 8 customer color palettes (body + shirt combos)
- 6 skin tones, 6 hair colors
- Visually distinct but mechanically identical (no customer preferences beyond menu ordering)

---

## 9. Building & Decoration

### Edit Mode

- Toggled via 🔨 button in header bar
- **Pauses the simulation** while active
- Side panel swaps from staff view to build palette
- Grid overlay appears showing valid placement cells (green for empty, red for occupied)
- "✏️ EDIT MODE" banner at bottom of screen

### Placeable Items

| Item | Cost | Size | Grid Cells | Effect |
|------|------|------|------------|--------|
| Table Set | $25 | 3 tiles (chair-table-chair) | 1× table (type 5), 2× chairs (type 6) | Adds seating; more tables = more simultaneous customers |
| Plant | $15 | 1 tile | type 7 | Boosts Ambiance rating |

### Placement Rules

- Snap to grid, click to place
- **Ghost preview** follows mouse: green/white tint if valid, red tint if invalid
- Tables require 3 contiguous empty horizontal cells
- Chairs auto-attach left and right of the table center
- Cannot place on: walls, kitchen, counters, stoves, entrance, other furniture
- Valid placement zone: rows 4–13, cols 2–12

### Removal

- Select 🗑️ Remove tool, click any player-placed item
- **50% refund** ($12 for tables, $7 for plants)
- Cannot remove a table while a customer is seated at it
- Grid cells freed up immediately

### Seating Assignment

Tables are stored with their grid position and a seat coordinate (left chair position). When a customer spawns, they're assigned the first unoccupied table and walk to its seatX/seatY.

---

## 10. Rating System

### Daily Calculation

At end of each day, four category scores (0–1) are computed:

| Category | Weight | Formula |
|----------|--------|---------|
| Service | 40% | (happyCustomers / totalCustomers) × 0.6 + (avgPatienceRemaining) × 0.4 |
| Menu Variety | 20% | uniqueRecipesServed / min(unlockedRecipes, max(2, totalCustomers × 0.3)) |
| Staff | 20% | min(1, staffCount/4) × 0.5 + min(1, (avgLevel-1)/4) × 0.5 |
| Ambiance | 20% | min(1, tableCount/6) × 0.5 + min(1, plantCount/6) × 0.5 |

**Today's score** = weighted sum × 5 (converts to 0–5 star scale)

### Cumulative Rating

- Day 1: overall = today's score
- Day 2+: `overall = overall × 0.8 + today × 0.2`
- This creates a slowly-moving average that's hard to tank and hard to climb — feels like a real review aggregate

### Star Milestones & Unlocks

| Stars | Unlocks |
|-------|---------|
| 2★ | Pasta recipe, Senior Waiters available |
| 3★ | Sushi recipe, Sous Chefs available |
| 4★ | All staff get XP boost (xpToLevel × 0.8) |

### End-of-Day Report Card

- **Modal popup** pauses the game
- Animated slide-in with category breakdown bars
- Shows: overall rating (stars), today's score, $ earned, customers served/angry
- Unlock notifications with glowing green cards
- "Next Day →" button to continue

---

## 11. Economy

### Income

- Food sales: $6–$14 per dish depending on recipe
- Tips: +30% of dish price when customer patience > 50%

### Expenses

- Seeds: $1–$4 per planting
- Staff: $30–$80 one-time hire cost
- Tables: $25 each
- Plants: $15 each
- Garden plots: $20 each

### Starting Resources

- $50 cash
- 1 Waiter, 1 Cook
- 4 Tables (pre-placed)
- 3 Plants (decorative, pre-placed)
- 4 Garden plots
- Pantry: Lettuce ×5, Tomato ×4, Egg ×5, Meat ×3

### Balance Notes

- First day should be survivable on starting pantry alone (~10–12 servings)
- Player should feel urgency to start planting by mid-Day 1
- By Day 3, garden should be the primary ingredient source
- Money should feel tight until Day 4–5, then open up for expansion
- 2★ achievable by Day 3–4 with good play; 3★ by Day 6–8

---

## 12. Persistence (Save/Load)

### What Saves (via `window.storage` personal scope)

Key: `cafe-city:save`

```json
{
  "money": 50,
  "served": 0,
  "day": 1,
  "overallRating": 0,
  "starMilestones": { "2": false, "3": false, "4": false },
  "pantry": { "lettuce": 5, ... },
  "garden": { "plots": [...], "maxPlots": 8 },
  "staff": [{ "name": "Alex", "role": "waiter", "tier": "waiter", "level": 1, "xp": 0, "xpToLevel": 5 }],
  "tables": [{ "cx": 3, "cy": 6 }, ...],
  "plants": [{ "x": 1, "y": 4 }, ...],
  "cafeLayout": "serialized grid state"
}
```

### When to Save

- Auto-save at end of each day (after report card closes)
- Auto-save when entering edit mode
- No manual save button needed for MVP

### Load

- On game start, check for save key
- If found: restore state, rebuild grid and sprites
- If not: start fresh with defaults

---

## 13. Social Features (Phase 2)

### Architecture

Each player publishes a **café profile** to shared storage:

Key: `cafe-city:profile:{username}` (shared: true)

```json
{
  "username": "john",
  "cafeName": "The Daily Grind",
  "stars": 3.2,
  "day": 12,
  "layout": { "tables": [...], "plants": [...] },
  "staffCount": 5,
  "recipesUnlocked": 4,
  "lastActive": "2026-03-22T15:00:00Z"
}
```

### Discovery

- **Open directory:** `window.storage.list('cafe-city:profile:', true)` returns all published cafés
- Browse by star rating, most recent activity, or search by name
- No friend-list needed initially — anyone can visit anyone

### Async Visit Features (priority order)

1. **Send a Waiter** — Assign one of your waiters to work a shift at a friend's café. They earn $ for you based on the friend's café activity. Waiter is unavailable in your café for N days. The friend gets a free helper during that time.

2. **Visit & Browse** — View a read-only rendering of a friend's café layout. See their star rating, staff, and menu. Window shopping / inspiration.

3. **Gift Ingredients** — Send surplus ingredients to a friend. Deducted from your pantry, added to theirs on next load.

4. **Leave a Review** — Drop a short text review + star rating. Displayed on their profile. Vanity only (doesn't affect gameplay rating).

### Social Data Keys

```
cafe-city:profile:{username}           — shared, public profile
cafe-city:gifts:{username}             — shared, incoming gifts queue
cafe-city:visiting:{username}          — shared, waiters currently working here
cafe-city:reviews:{username}           — shared, list of reviews
```

---

## 14. UI Structure

### Header Bar (always visible)

`[ 💰 Money ] [ ★★★☆☆ ] [ 👥 Served ] [ Day N ] [ ▰▰▰▰░░ day bar ] [ 📖 Kitchen ] [ 🔨 Edit ]`

### Side Panel (right, 185px)

**Play Mode:**
- Today's Menu (live dish availability: ✓/✗)
- Staff list (cards with name, role, level, XP bar, current action)
- Hire buttons
- Upgrade buttons (plants via edit mode redirect)

**Edit Mode:**
- Build palette (Table Set, Plant, Remove tool)
- Each item shows cost and size

### Kitchen Modal (centered overlay)

Three tabs:
- **🥬 Pantry:** 3-column grid of ingredient cards (emoji, count, name)
- **📖 Recipes:** Vertical list of recipe cards (emoji, name, price, ingredient list with counts, ready/missing/locked status)
- **🌱 Garden:** Seed palette + plot grid (empty/growing/ready states)

### Report Card Modal (end of day)

- Day label
- Star display (large, animated)
- Overall + today's score
- Four category bars (animated fill)
- Earnings summary
- Unlock notifications
- "Next Day" button

---

## 15. Implementation Notes

### Phaser Scene Structure

Single scene (`GameScene`) handles all rendering. HTML overlays handle all UI. Communication via global `state` object and `updateUI()` function.

### Sprite Depth Ordering

- `0` — Floor tiles
- `0.5` — Ambient light overlay
- `1` — Walls, counters, stoves
- `2` — Furniture (tables, chairs, plants, door)
- `10 + (y/100)` — Characters (customers, staff) — y-sorted for pseudo-depth
- `15–17` — Order bubbles, patience bars
- `50` — Grid overlay (edit mode)
- `55` — Ghost preview (edit mode)
- `60` — Floating text

### Tween Management

- All movement tweens use `ease: 'Linear'`
- Duration adjusted by `/ state.gameSpeed`
- Phaser's `tweens.timeScale` set globally when speed changes
- Float text uses `ease: 'Cubic.easeOut'` for the upward drift

### Performance Considerations

- Customers are object-pooled implicitly (marked `done: true`, sprites destroyed)
- Staff list innerHTML rebuilt on every `updateUI()` — acceptable at this scale, but should move to targeted DOM updates if staff count exceeds ~10
- Grid overlay is a single Graphics object, redrawn only on edit mode enter or after placement

---

## 16. Known Issues & Future Work

### Known Issues (from prototype)

- Customer table index references can desync if tables are removed while customers are in transit
- Garden timer display doesn't update live unless kitchen modal is open (refreshes every 0.5s when open)
- No pathfinding — staff teleport-walk in straight lines through furniture
- Removing a table while an order is in the cooking queue for that table can orphan the order

### Future Work (Phase 2+)

- **Sound & Music:** Ambient café sounds, sizzle SFX on cook complete, cha-ching on payment, chill lo-fi background loop
- **Customer Events:** VIP guests (2× payment), food critics (affect rating more), rush hour waves
- **More Decor:** Wall art, rugs, floor tiles, themed furniture sets (each with ambiance value)
- **Recipe Discovery:** Combine ingredients experimentally to discover new dishes
- **Achievements/Milestones:** "Serve 100 customers", "Reach 4 stars", "Grow 50 crops"
- **Seasonal Events:** Limited-time ingredients, holiday decorations
- **Mobile Touch Support:** Tap-to-place in edit mode, pinch-to-zoom

---

## 17. File Structure (Production)

```
cafe-city/
├── index.html              # Entry point, loads Phaser + mounts UI
├── src/
│   ├── main.js             # Phaser config, game init
│   ├── scenes/
│   │   └── GameScene.js    # Main game scene
│   ├── systems/
│   │   ├── grid.js         # Grid occupancy map
│   │   ├── ingredients.js  # Pantry, recipes, garden logic
│   │   ├── staff.js        # Staff AI state machines
│   │   ├── customers.js    # Customer spawning, behavior
│   │   ├── rating.js       # Daily + cumulative rating calculation
│   │   ├── economy.js      # Money, costs, tips
│   │   └── persistence.js  # Save/load via storage API
│   ├── ui/
│   │   ├── header.js       # Top bar updates
│   │   ├── sidePanel.js    # Staff list, hire, build palette
│   │   ├── kitchenModal.js # Pantry, recipes, garden tabs
│   │   ├── reportCard.js   # End-of-day modal
│   │   └── editMode.js     # Grid overlay, ghost preview, placement
│   ├── textures/
│   │   └── generator.js    # All procedural sprite generation
│   ├── data/
│   │   ├── ingredients.json
│   │   ├── recipes.json
│   │   └── config.json     # Tuning constants
│   └── state.js            # Global game state object
├── styles/
│   └── main.css            # All UI styles
└── package.json
```

---

## Appendix A: Color Palette Reference

```
Background:    #2c1810, #3d2215, #1a0e08
Panels:        #2e1c12, #261710, #3a2518
Borders:       #5a3d28, #4a3525, #3d2a1c
Gold/Accent:   #c4956a, #f0d9a0, #f0c050
Text Primary:  #e0cbb8, #f0d9a0
Text Muted:    #8a7060, #a09080, #b0a090
Green (good):  #6aaa50, #80d060, #90d070
Red (bad):     #cc4444, #804040
Blue (staff):  #4080c0, #60b0f0
Purple (amb):  #a050c0, #d080f0

Wood Floor:    #c8a878, #ba9a6c, #b89060
Kitchen Tile:  #d0ccc8, #c4c0b8
Wall Brick:    #8a6848, #906850, #6a4a30
Furniture:     #e8ddd0 (cloth), #7a5a38 (leg), #c07830 (chair)
Kitchen:       #505560 (stove), #706868 (counter)
Plants:        #4a9a40 (leaf), #3a7a30 (dark), #c07040 (pot)
```

## Appendix B: Tuning Constants

```
DAY_LENGTH_SECONDS:     120
CUSTOMER_SPAWN_BASE:    4.0
CUSTOMER_SPAWN_MIN:     1.5
CUSTOMER_PATIENCE_MIN:  30
CUSTOMER_PATIENCE_MAX:  50
CUSTOMER_EAT_MIN:       4
CUSTOMER_EAT_MAX:       7
TIP_THRESHOLD:          0.5   (patience ratio to earn tip)
TIP_PERCENT:            0.3
WAITER_BASE_SPEED:      80    (px/sec)
WAITER_SPEED_PER_LEVEL: 10
COOK_BASE_TIME:         3-5   (seconds, random)
WORK_SPEED_PER_LEVEL:   0.15
XP_BASE_TO_LEVEL:       5
XP_SCALE_FACTOR:        1.5
ORDER_TAKE_TIME:        1.5   (seconds, / workSpeed)
ORDER_PICKUP_TIME:      0.8   (seconds, / workSpeed)
RATING_MOMENTUM:        0.8   (weight of existing rating vs today)
TABLE_COST:             25
TABLE_REFUND:           12
PLANT_COST:             15
PLANT_REFUND:           7
GARDEN_PLOT_COST:       20
GARDEN_MAX_PLOTS:       8
```
