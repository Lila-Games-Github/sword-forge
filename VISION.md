# Sword Forge - Game Vision

| | |
|---|---|
| **Status** | **DRAFT for owner review** (2026-12-08). Nothing here is decided until the owner approves it. |
| **Purpose** | The direction of the game: what it is, who it is for, and what every feature must serve. |
| **Authority** | This document sets direction. `GDD.md` and the dated `specs/` hold the rules and the numbers. Where a feature conflicts with a pillar here, the owner decides, and this document or the feature changes. |
| **Marks** | **[Build]** = true in the build today (from `GDD.md`). **[Proposed]** = my proposal; the owner confirms, changes or removes it. |

---

## 1. Vision statement

**[Proposed]** *Sword Forge is a cozy blacksmith game where crafting is navigation: you steer each sword across a magic map
with your metals, work it by hand at a living forge, and sell it to the people of a town you help rebuild.*

## 2. The hook

**[Build]** Every ore dropped into the smelter draws a fixed path on a fog-covered trait map. Stacking and grinding ores steers
the sword marker to a trait (fire, gale, swift and 22 more); lining it up on the trait's centre sets its tier (Weak, Fine,
Epic). The player then pumps the bellows, tilts the ladle, opens the smelter gate, hammers on marks and dips the blade in the
bucket by its handle.

**[Proposed]** The one sentence a player should repeat to a friend: "You find the magic for each sword on a map, then you
forge it yourself."

## 3. Player fantasy

**[Build]** A craftsman who learns where the good metal goes, and whose swords get visibly, sellably better.

**[Proposed]** Three feelings, in this order:

1. **Discovery:** "I found a new trait, and I know the route to it."
2. **Craft:** "I made this sword with my own hands, and it shows" (tier, forging grade, its look).
3. **Belonging:** "The town needs my forge; my shop and my name grow."

## 4. Design pillars

Each pillar has a test. A new feature must pass at least one test and break none.

| Pillar | What it means | What it does not mean | Test for a new feature |
|---|---|---|---|
| **1. Crafting is navigation** | The map is the puzzle. Knowledge of routes is the player's real progress. | Random drops, or stats that replace route skill. | Does it make the player think about where a sword goes on the map? |
| **2. Hands on the forge** | Every station is a physical, touch action with weight and feedback (bellows, ladle, gate, hammer, quench). | Menus that skip the forge, except for swords the player already mastered (the craft book). | Does it give the player's hands something satisfying to do? |
| **3. Every sword has a buyer** | Customers ask for specific swords and have small stories; a sale is a reward moment. | Faceless orders, or selling as a spreadsheet. | Does it connect a sword to a person who wants it? |
| **4. Warm, small and a little comic** | A cheeky dragon partner, a town to rebuild, light stakes, no fail-state that punishes hard. | Grimdark tone, combat, or timers that stress the player. | Would it fit a cozy evening session on a phone? |

## 5. Target player

**[Proposed]**

- **Primary:** players of cozy crafting and shop games (Potion Craft, Shop Titans, Stardew-style cozy games) who like a puzzle
  in their crafting. Adults and teens, casual to mid-core.
- **What they want:** calm sessions, visible progress, a clever "aha", collection (traits, shapes, decor).
- **What turns them away:** heavy text, unclear goals, punishing failure, pay walls in the first hour.
- **Not the target:** action or combat players, competitive players.

## 6. Platform, session and business

| Topic | Today | Proposal |
|---|---|---|
| Platform | **[Build]** Mobile web, landscape, touch first; one HTML file on GitHub Pages. A Godot port has a brief (`docs/godot-porting-brief.md`). | **[Proposed]** Mobile first (Android and iOS) through the Godot version; the web build stays the prototype and playtest build. |
| Session | **[Build]** One sword for one customer is the unit of play. | **[Proposed]** A session of 5-15 minutes: 2-4 customers. One sword takes 1-3 minutes once learned. |
| Business model | Not decided. | **[Open, owner]** Options: premium (pay once), free first chapter then unlock (the Potion Craft mobile model), or free to play with cosmetics (decor). `research/potioncraft.md` warns that Potion Craft's mobile model is unproven. |

## 7. Experience goals

| When | The player should | Evidence today |
|---|---|---|
| **First 15-30 minutes** | Get the "aha": the map is the puzzle, and they can steer it. Make and sell a first sword. | **[Build]** The six-part tutorial; Part 1 teaches the first craft and sale with Bram. |
| **First day of play** | Know 3-5 traits, use grinding and the ladle, buy a blueprint, place a first decor. | **[Build]** Tutorial Parts 2-6 (grinding, fire run, ladle, gale, Garric's test). |
| **First week** | Plan routes to new traits, fill the craft book, grow popularity, decorate the shop. | **[Proposed]** Free play needs more depth first (see section 10). |
| **Long term** | Master the map's outer traits and multi-trait swords; meet the characters of Bram's diary. | **[Proposed]** Content not built yet. |

## 8. Comparables and difference

| Game | What we share | How Sword Forge differs |
|---|---|---|
| **Potion Craft** | Crafting as movement on a map; ingredients draw paths. | Swords, not potions: a physical forge after the map (hammer, quench), shapes and blueprints, and a dragon partner who talks. Built for touch and landscape mobile. |
| **Shop Titans** | Crafting and selling to customers; shop growth. | No timers or worker queues; each sword is crafted by hand, and the puzzle is the route, not the resource count. |

**[Proposed]** The difference in one line: *the map puzzle of Potion Craft, with the hands-on forge of a blacksmith sim, on a
phone.*

## 9. Tone and look

- **[Build]** Hand-painted 2D art; warm forge light; a fog-covered parchment map split into five parts (fire, air, light,
  water, dark), each with its own colours. Story told by four intro pictures and short dialogue lines.
- **[Build]** Dialogue is short and says "tap", never "click".
- **[Proposed]** Audio: warm and physical (hammer, bellows, steam); no music decision yet. The hammer sounds are placeholders
  (R122).

## 10. Scope

**In scope for the first release [Proposed]:**

- The full tutorial (six parts) and free play that holds a player for a week: customers whose orders are checked, a day with
  a purpose, routes to the outer traits, the empty skill nodes filled.
- Save and load; a volume or mute setting.
- The missing art listed in `GDD.md` section 12, and swing effects for the traits that have none.

**Out of scope for now [Proposed]:**

- Combat, multiplayer, trading between players.
- Real-time timers, energy systems.
- Other crafted items (armour, potions).

## 11. How we will know it works

**[Proposed]** Playtest questions, first with Reddit testers (r/PotionCraft, r/playmygame):

1. Without help, can the player say how ores move the sword on the map, by the end of Part 1?
2. Does the player finish the tutorial? Where do they stop?
3. Which station feels best by finger, and which feels bad (bellows, ladle, hammer, quench)?
4. Does the player want to play one more customer at the end of a session?
5. Does the player understand why a sword sells for more (tier, forging grade, shape)?

## 12. Risks

| Risk | Why it matters | Mitigation **[Proposed]** |
|---|---|---|
| The map "aha" does not land on a small screen. | The whole game rests on pillar 1. | Test Part 1 on phones first; the routes and the sword must read at phone size. |
| Physical controls feel bad by finger. | Pillar 2 turns into a chore. | Play on a phone (open in `HANDOFF.md`); tune the bellows, ladle and blade dip. |
| Free play is shallow after the tutorial. | No reason to return after day one. | Section 10 scope: checked orders, purposeful days, outer traits. |
| Too close to Potion Craft. | Players and press may call it a clone. | Lean on the forge stations, shapes, customers and the dragon; say the inspiration openly. |

## 13. Decisions the owner must make

1. The vision statement (section 1): keep, change or replace.
2. The four pillars (section 4): are these the right four?
3. The target player (section 5).
4. Platform and business model (section 6).
5. First-release scope (section 10).
6. The playtest questions (section 11).
