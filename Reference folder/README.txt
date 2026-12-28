# Pyrate SQL Quest

**A 2D pirate platformer that teaches SQL.** Play as Captain Meow, an orange tabby pirate cat, across three worlds. In the educational mode, every checkpoint asks one SQL question.

| | |
|---|---|
| **Genre** | 2D side-scrolling arcade platformer with an educational quiz |
| **Hero** | Captain Meow |
| **Modes** | SQL Quest (30 questions) and Play Game (no questions) |
| **Worlds** | Pirate Island, Pirate Jungle, Treasure Fortress |
| **Length** | 30 checkpoints, 35 diamonds, about 20–40 minutes for a first run |
| **Platforms** | Any modern browser on Windows, macOS, Linux, Android or iOS (desktop and mobile) |
| **Players** | Single player, no account or internet connection needed |
| **Saving** | Automatic, in the browser |

---

## Contents

1. [Getting started](#1-getting-started)
2. [Game modes](#2-game-modes)
3. [Controls](#3-controls)
4. [How to play](#4-how-to-play)
5. [The three worlds](#5-the-three-worlds)
6. [Enemies and hazards](#6-enemies-and-hazards)
7. [Items and collectibles](#7-items-and-collectibles)
8. [Checkpoints and SQL questions](#8-checkpoints-and-sql-questions)
9. [Scoring and results](#9-scoring-and-results)
10. [Saving and progress](#10-saving-and-progress)
11. [Tips for captains](#11-tips-for-captains)
12. [SQL topics covered](#12-sql-topics-covered)
13. [For developers](#13-for-developers)
14. [Troubleshooting](#14-troubleshooting)

---

## 1. Getting started

### Play straight away
Open **`Pyrate-SQL-Quest-PLAY.html`** (or `dist/index.html` inside the project) in any modern browser. The whole game is in that one file, so there is nothing to install.

If you received the file by email as `Pyrate-SQL-Quest-PLAY.txt`, rename it to end in **`.html`** first, then double-click it.

### Play online
Upload the `dist` folder to Netlify (see [For developers](#13-for-developers)) and share the web address. Anyone with the link can play.

### Recommended setup
- **Browsers:** Chrome, Edge, Firefox or Safari (recent versions).
- **Desktop:** keyboard, with a mouse optional.
- **Mobile:** hold the phone or tablet sideways (landscape).
- **Sound:** turn it on for music and effects. The game starts its music after your first click or key press.

---

## 2. Game modes

The main menu offers two modes. Both use the same worlds, character, physics and collectibles.

### SQL Quest: learn while you play
1. Choose **Start SQL Quest**.
2. Enter your name and press **Start Adventure**.
3. Explore all three worlds. Each world has 10 checkpoints, and each checkpoint asks **one SQL multiple-choice question**.
4. After each answer you see whether it was right, which option is correct, and a short explanation.
5. At the end you get a full results board: SQL score, accuracy, time, diamonds and a review of all 30 answers.

### Play Game: pure arcade adventure
1. Choose **Start Playing**.
2. Run, jump, climb and shoot through all three worlds.
3. Checkpoints still activate and save your position, but **no questions appear**.
4. At the end you see your completion time, diamonds and worlds completed.

Each mode keeps its **own separate save**, so you can have a quest and an arcade run going at the same time.

---

## 3. Controls

### Keyboard and mouse

| Action | Keys |
|---|---|
| Move left / right | **←  →** or **A  D** |
| Walk slowly | Hold **Shift** while moving |
| Jump | **Space** (also **↑** or **W** when you are not at a ladder) |
| Higher jump | Hold the jump key longer. A quick tap gives a short hop. |
| Climb up / down | **↑  ↓** or **W  S** at a ladder, rope, vine or mast |
| Jump off a ladder | **Space** while climbing |
| Drop down through a platform | **↓** or **S** while standing on it |
| Shoot | **X**, **J** or **left mouse click** (after you find the pistol) |
| Pause | **Esc** or the pause button |
| Sound on / off | Speaker button (top right) |

### Answering questions

| Action | Input |
|---|---|
| Choose an answer | Click it, or press **1–4** or **A–D** |
| Continue after the explanation | **Continue adventure** button or **Enter** |

### Touch screen (phones and tablets)
On-screen buttons appear automatically:

| Button | Action |
|---|---|
| ◀ ▶ (bottom left) | Move |
| ▲ ▼ (bottom right) | Climb up and down, or drop through platforms |
| **Jump** | Jump |
| **Fire** | Shoot |
| Pause button (top right) | Pause menu |

---

## 4. How to play

### Your goal in each world
1. **Secure all 10 checkpoints, in order.** The next checkpoint has a glowing flag with its number.
2. **Reach the finish gate.** It stays locked with bars until all 10 checkpoints are secured, then glows open.
3. Walk into the open gate to complete the world.

Complete all three worlds to win the game.

### Finding your way
- The **next checkpoint** shows a golden medallion with its number and a pulsing glow.
- When it is off-screen, a **golden arrow** at the edge of the screen points towards it. Once all checkpoints are done, the arrow points to the finish gate.
- Secured checkpoints fly a red Jolly Roger flag and show a green tick.

### The heads-up display (HUD)

| Area | Shows |
|---|---|
| Top left | Captain Meow, the current world, **checkpoints in this world (e.g. 03/10)**, and in SQL Quest, **questions answered (e.g. 13/30)** |
| Top centre | **Diamonds** collected, **time** played, and **pistol shot** remaining |
| Top right | **Lives** (5 hearts), sound button, pause button |

### Lives and falling
- Captain Meow has **5 hearts**. Touching an enemy, a cannonball, spikes or fire costs one heart, then he blinks and is briefly safe.
- Falling into the sea, swamp or lava costs one heart and returns you to your **last secured checkpoint**.
- If all hearts run out, Captain Meow returns to the last checkpoint with **full hearts**.
- **There is no game over.** You never lose quiz answers, diamonds or checkpoints.

### The pistol
- In World 1, the pistol is on the platform above checkpoint 1. Captain Meow can't shoot until he picks it up, and he keeps it for the rest of the game.
- It starts with 15 shots. Powder pouches add more.
- If you run low, it **slowly refills up to 3 shots**, so you can always clear a blockade.

### Pause menu
Press **Esc** or the pause button for:
- **Resume.**
- **Sound** on or off.
- **Save and exit to menu.** Continue later from the menu.
- **Restart from World 1.** This asks for confirmation, then erases that mode's progress.

The timer stops while the game is paused.

---

## 5. The three worlds

### World 1: Pirate Island (easy)
*Sun-bleached docks, rope ladders and a crew of grumpy crabs.*

This tropical island is built from the original hand-drawn level map. It has wooden docks over a blue ocean, palm trees, pirate ships on the horizon and an arched stone bridge to the finish.

- **You learn to:** run, jump, climb rope ladders, ropes and a ship's mast, find the pistol, and shoot crate blockades.
- **Dangers:** crabs and two cannons (one on the long top beam, one on the lower deck).
- **Diamonds:** 10. **Questions:** 1–10.

### World 2: Pirate Jungle (medium)
*Mossy ruins, floating logs and a hidden temple deep in the trees.*

This dense jungle has ancient ruins, moss-covered stone ledges, a tall waterfall, light shafts and fireflies. The path climbs from the jungle floor to the treetop bridges, then drops down a long vine into a **hidden cave** with the temple gate.

- **New challenges:** a floating log you ride across a gap, spike traps, snapper plants and longer jumps.
- **Dangers:** rat buccaneers, snapper plants, spikes, two cannons and swamp water.
- **Diamonds:** 12. **Questions:** 11–20.

### World 3: Treasure Fortress (hard)
*Skeleton guards, fire traps and the greatest hoard on the seven seas.*

This dark stone fortress has glowing red gothic windows, flickering torches, skull banners and a lava pit below. The final climb leads down into a vault full of giant treasure chests.

- **New challenges:** crumbling stones over a spike floor, timed fire jets, a rising cage lift, a sliding lift and a crumbling bridge over lava.
- **Dangers:** skeleton guards that chase you, swooping bats, fire jets, spikes, two cannons and lava.
- **Diamonds:** 13. **Questions:** 21–30.

### Between worlds
After you finish a world, Captain Meow celebrates under a shower of confetti. The scene then fades into a preview of the next world, with your route map, that world's diamonds, your time and (in SQL Quest) your score for the world. Press **Continue** when you're ready.

---

## 6. Enemies and hazards

| Enemy or hazard | World | Behaviour | Hits to clear |
|---|---|---|---|
| Crab | 1 | Scuttles back and forth on its platform | 2 |
| Rat buccaneer | 2 | Patrols, then charges when you get close | 2 |
| Snapper plant | 2 | Stays put and bites when you come near | 3 |
| Skeleton guard | 3 | Patrols, then chases you quickly | 3 |
| Bat | 3 | Flutters about and swoops towards you | 1 |
| Cannon | All | Fires cannonballs along its deck when you are in front of it | 3 (World 1), 4 (World 2), 5 (World 3) |
| Cannonball | All | Flies straight. Jump over it or **shoot it down**. | 1 |
| Crate blockade | All | A stack of 2–3 crates blocking the path. Shoot each crate. | 1 per crate |
| Spikes | 2, 3 | Cost a heart and bounce you up | – |
| Fire jet | 3 | Flickers as a warning, then blasts flames upwards | – |
| Crumbling stone | 3 | Shakes when you stand on it, then falls. It returns a few seconds later. | – |
| Sea, swamp, lava | 1, 2, 3 | Costs a heart and returns you to the last checkpoint | – |

Defeated enemies stay down until you leave the world. **Cleared cannons and crate blockades stay cleared, even after you reload.**

---

## 7. Items and collectibles

| Item | What it does |
|---|---|
| 💎 **Diamond** | The main collectible. Glowing, floating diamonds are hidden across every world, some on platforms, some over gaps, some in hidden corners. Each can only be collected once. |
| **Flintlock pistol** | Found once, in World 1. Lets Captain Meow shoot and gives 15 shots. |
| **Powder pouch** | +8 shots. |
| **Fish** | Restores 1 heart. It stays in place if your hearts are already full. |

| World | Diamonds |
|---|---|
| Pirate Island | 10 |
| Pirate Jungle | 12 |
| Treasure Fortress | 13 |
| **Total** | **35** |

Diamonds are scored separately from the SQL questions.

---

## 8. Checkpoints and SQL questions

### How checkpoints work
- Each world has **10 checkpoints**, 30 in total.
- They must be taken **in order**. Touching a later one shows a reminder of which number comes next.
- Each checkpoint covers the full height above its flag, so **jumping over a flag still activates it**. You can't skip one by accident or on purpose.
- When activated, Captain Meow stops, the flag rises with sparkles and fanfare, and your respawn point moves here.

### Questions (SQL Quest only)
- A parchment scroll opens with the question and **four answers (A–D)**. The game pauses behind it, including enemies, cannons and hazards.
- The popup **cannot be closed** without answering: Esc doesn't work and there is no close button.
- After you choose, the correct answer turns **green**. If you picked wrong, your choice turns **red**. A short explanation follows.
- **Wrong answers never block you.** Every answered question counts as completed, and the adventure continues either way.
- Each answer is **saved immediately** and its question **never appears again**, even after a reload.
- Questions appear in a fixed order: World 1 asks 1–10, World 2 asks 11–20 and World 3 asks 21–30.

---

## 9. Scoring and results

### SQL Quest results
You reach the results board only after all 30 checkpoints and all 30 questions. It shows:

- **SQL knowledge:** correct answers out of 30.
- **Incorrect answers.**
- **Accuracy:** percentage correct.
- **Total time.**
- **Diamonds collected:** out of 35.
- **Diamond collection:** percentage.
- **Checkpoints completed:** 30 / 30.
- **Worlds completed:** all three, ticked.
- **Review all 30 answers:** every question, marked correct or missed, with the right answer shown for any you missed.

### Play Game results
- Completion time.
- Worlds completed.
- Diamonds collected and percentage.
- Checkpoints reached.

No quiz statistics are shown in this mode.

### After the results
- **Play again** starts the same mode fresh. In SQL Quest it keeps your name.
- **Restart game** clears that mode's save and returns to the main menu.

### How the timer works
- It starts when gameplay begins and **carries across all three worlds**. It never resets between worlds.
- It runs while you play and while you answer questions.
- It **stops** while paused, during the between-world scenes and after the game ends.
- It measures real elapsed time, so a fast or slow screen doesn't change your result.

---

## 10. Saving and progress

Progress is saved **automatically** in your browser:

- your name (SQL Quest);
- the current world and checkpoint;
- every answer submitted and your correct count;
- diamonds collected and items picked up;
- cleared crate blockades and cannons;
- lives, pistol and shot;
- time played.

If you close or refresh the page, the main menu shows **Continue** with your world, checkpoint and time. You resume at your last secured checkpoint. Choose **New adventure** to start that mode again.

**Good to know**
- Saves belong to the **browser and device** you played on. A different browser or computer starts fresh.
- Clearing your browser data or using a private window erases saves.
- SQL Quest and Play Game saves are kept separately.

---

## 11. Tips for captains

- **Look for the golden arrow.** It always points to your next objective.
- **Hold jump for height, tap for a hop.** Long gaps need a running start and a full jump.
- **Shoot cannonballs.** A well-timed shot knocks them out of the air.
- **Take out cannons early.** It makes the decks much safer.
- **Fire jets flicker before they blast.** Wait for them to die down, then dash.
- **Don't stand on crumbling stones.** Keep moving.
- **Diamonds over gaps** are meant to be grabbed mid-jump.
- **Fish are healing.** Leave them for later if your hearts are full; they stay in place.
- **Read the explanations,** even when you're right. The later questions build on earlier ones.

---

## 12. SQL topics covered

| World | Level | Topics |
|---|---|---|
| 1. Pirate Island | Beginner | What SQL stands for, `SELECT`, `INSERT`, `WHERE`, `DROP`, `ASC`, `COUNT()`, `UPDATE`, `IN`, `SELECT *` |
| 2. Pirate Jungle | Intermediate | `GROUP BY`, `MAX()`, `HAVING`, primary keys, `INNER JOIN`, `NOT NULL`, `DISTINCT`, `LIKE`, `ALTER`, foreign keys |
| 3. Treasure Fortress | Advanced | Subqueries vs. aggregates, `LEFT JOIN`, second-highest salary, `COUNT(*)`, `EXISTS`, `UNION`, `LIKE` patterns, logical query order, `GROUP BY … HAVING`, `DELETE` vs. `TRUNCATE` |

---

## 13. For developers

### Project structure
```
index.html             page shell and every screen
css/style.css          UI styling
assets/                Captain Meow artwork
js/core/               config (physics), input, synthesised audio, storage, utilities
js/data/questions.js   the 30 SQL questions and explanations
js/art/                animated Captain Meow, sprites, terrain, parallax backgrounds
js/worlds/             world1.js, world2.js, world3.js (level data only)
js/engine/             game loop and state machine, level, player, enemies, particles
js/ui/                 HUD, question popup, menus, transitions, results
tools/build.js         builds the single-file version into dist/
tools/validate-levels.js  checks every world can be completed in order
dist/                  ready-to-deploy build
```

### Technology
- HTML5 Canvas with plain JavaScript and CSS. There are no frameworks and no dependencies.
- All characters, enemies and scenery are drawn in code, so they animate smoothly at any screen size.
- All sound effects and music are generated in the browser with the Web Audio API, so there are no audio files.
- Physics runs on a fixed 120 Hz timestep, so movement feels the same on every screen.
- There is no server, database or backend.

### Run, build and deploy
```bash
# run the source version (or just open index.html)
npx serve .

# build the single-file version  →  dist/index.html
node tools/build.js

# check all three levels are completable
node tools/validate-levels.js
```

**Netlify drag-and-drop:** go to app.netlify.com, open **Add new site**, then **Deploy manually**, and drag the **`dist`** folder in. **Netlify via Git:** `netlify.toml` already sets the build command and publish folder.

**Editing levels:** each world file lists its platforms, ladders, enemies, cannons, crates, hazards, checkpoints, diamonds and decorations as plain data. After editing, run the validator.

**Testing shortcut:** add `?debug` to the address to enable `PSQ_DEBUG.toCheckpoint(n)`, `PSQ_DEBUG.toFinish()` and `PSQ_DEBUG.give()` in the browser console.

---

## 14. Troubleshooting

| Problem | Fix |
|---|---|
| The file opens as text | It still ends in `.txt`. Rename it to `.html`. |
| No sound | Click or press a key once (browsers block sound until you interact). Check the speaker button and your device volume. |
| Titles use a plain font | The pirate fonts load from the internet. Offline, the game uses a standard font and plays the same. |
| Phone shows "Turn your device sideways" | Rotate to landscape. |
| Progress disappeared | Saves are per browser. Private windows and clearing site data remove them. |
| Can't shoot | Pick up the pistol on the platform above checkpoint 1 in World 1. |
| Out of shot | Wait a moment, it refills up to 3. Or grab a powder pouch. |
| A checkpoint won't activate | Earlier checkpoints come first. Follow the golden arrow. |
| The finish gate is locked | Secure all 10 checkpoints in that world first. |

---

*Pyrate SQL Quest: hoist the colours, Captain, and may your queries always return rows.*
