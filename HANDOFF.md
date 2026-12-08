# HANDOFF

Living session-to-session state for Sword Forge. Updated + pushed at each session close.
Durable narrative here; volatile per-PR state (PR URL, merged SHA, branch) goes in the
continuation prompt printed at close time.

## Current state (2026-11-19): R116-R141 merged; the external tester copy is live but frozen at R118

- **PR #39 merged (2026-11-19, merge commit `30de9d9`)** carried R119-R141 (branch `minor-feedback-changes`); R116-R118 came
  in PR #34-#37 (2026-11-13) and the Godot porting brief in PR #38. Start new work on a new branch from `main`. The testers'
  copy does not have R119-R141 (see Links). Next record id: **R144**. 2026-12-08: the FTUE suite failed on Windows
  checkouts (one R56 check needed `\n`; the build is stored with CRLF); `ftue.test.mjs` now ignores line endings, and all
  nine suites are GREEN (see `LEARNINGS.md`).
- **PR #31 merged (2026-11-12, merge commit `b072248`)** carried R90-R115 and the owner's new intro pictures (branch
  `sword-forge/dragon-toasts-r90`); **PR #32 (2026-11-13, `3937e8b`)** the intro pictures' PNG sources. The Pages deploy
  succeeded. Start new work on a new branch from `main`. Each step's record: `specs/2026-10-23-ftue-smelter-rework-plan.md`.
- **Links.** Internal build (all cheats): https://lila-games-github.github.io/sword-forge/Swordforge_looptest_landscape.html
  (the site root redirects here). **Testers' copy (no cheats): https://lila-games-github.github.io/sword-forge/Swordforge_external.html**,
  generated 2026-11-12, made again 2026-11-13 (R116: the six layout and art aids and the W key off too), and again later on 2026-11-13 with R117-R118. It is **frozen**: make it again (`node tooling/external/make-external.mjs`, then its test, a browser
  check, commit, PR) only when the owner says "make the external version". Any new cheat or test aid must check `DEV`.
- 216 dialogue keys (R96 D28ca, R99 D38a, R102 D43a, R105 D28n-D28o, R106 D96a, R107 D98a-D98b, R108 D18b-D18d for D18a), last
  key D140. Tests GREEN (nine suites): external 13, FTUE 1137, smelter 160, market 84, hammer 78, hazard 45, skills 23, map 17,
  mobile-fit 21. R117: the skill tree's blink lights its picture too (as visible as the tabs'). R118: customers whose order names no shape say "Any shape is fine." (TC2, TC4, Garric, free play). R119: every customer tells a story with the order (`FTUE.orderLines` for the tutorial's gameplay customers, D93 for TC5, `CUST_STORY` one per trait for free play; lines in `specs/2026-11-10-ftue-customer-list.md`). R120: the market has no gold count of its own; the inventory panel's gold stays lit over the market's backdrop. Open: TC3 (D63) needs a Shortsword but does not say so (TC5 now does). R121: CRAFT 1 (the craft book and the trait card) opens a quick hammer after the shape window: six ungraded taps anywhere while the dragon breathes by himself (`specs/2026-11-14-quick-hammer.md`). R122: hammer sounds, placeholders (`assets/sfx/`, `specs/2026-11-16-hammer-sounds.md`): each strike plays its band's sound or a dull thud; open: no volume or mute setting yet. R123: the dialogue trait colours follow the map's five parts (`DLG_GROUP`; Blood and Cursed, on a border, placed in dark). R124: each trait word of a sword's name in a dialogue shows the trait's icon before it. R125: a picked map book's icon flies to the skill tree button like coins, and the button glows (`specs/2026-11-16-book-fly.md`). R126: each ore put in the smelter makes a puff of dust and rising specks (`specs/2026-11-16-smelter-dust.md`). R127: the smelter dust is soot brown so it shows on the yellow map. R128: health starts with the fire run's hazard lesson (`hpOn()`; before it hazards do nothing); the crafted window's Health and hammer tabs fill to their % with the % on the right (`specs/2026-11-16-health-gate-and-rows.md`). R129: the crafted window's tabs show the gold only, no percentage; open: D17b still says "Higher percentage means more money." (new wording asked). R130: a paid sale opens the sale window (gold, CLAIM flies it to the counter; the sale's next steps wait for the claim; `specs/2026-11-16-sale-window.md`). R131: the sale window opens with a gold burst (`SALE_FX`). R132: the sale window shows a star × the popularity points, and CLAIM flies the stars to the popularity counter. R133: popularity level 2 comes with Day 2's first sale and level 3 with Garric's (7 and 12 points; the tutorial holds them there; `specs/2026-11-16-popularity-levels.md`). R134: the popularity level-up window ("Popularity Up!", the level's line, the bonus, OK; lines for levels 4 on are drafts, shown to the owner). R135: popularity level 2 needs 12 points (was 7): Day 1's Epic balanced swords give 11, GC4 the 12th. R136: the shape window marks the requested shape with a down arrow (left of centre on its top edge) instead of the "Requested" tag. R137: that arrow is bigger (24 x 30), green and turned 19 degrees to point at the card's centre. R138: the requested shape's highlight is stronger (a solid gold ring and a glow that never goes out). R139: the craft book's left tab opens a list of all 25 traits (found: icon and name, opens its page; unfound: a grey "?"; `specs/2026-11-17-book-trait-list.md`). R140: the trait list fills both pages, 3 x 4 each, 24 traits (Rainbow left out of the list for now); the count is the right title ("5 / 24 Discovered"). R141: the design desk is open after the tutorial however the game got there (`deskOn()`; the GAME jump and free play had it locked; `specs/2026-11-18-desk-after-tutorial.md`). R142 (2026-12-08): the craft book's process note says "quench = dip the hanging blade in the bucket to finish the sword" (was the old loop's mug over the anvil). R143 (2026-12-08): the process line ends with the quench ("Ores -> heat -> hammer -> quench"; the second hammer is gone). Next record id: **R144**.
- **R90 is still ON TRIAL:** the toasts are said by the dragon (`specs/2026-11-05-dragon-toasts.md`; 30 cut by the owner's
  ticks in `toast-checklist.md`). If the owner does not like it, set `DTOAST.on` to `false` or revert the R90 commit.
- **What R90-R115 changed, in groups:**
  - Feel: coins fly to the BUY button (R91); every forging percent from 80 to 100 adds gold (R92, `HM_HITS.price`); the quest
    basket's still glow (R93); the map recentres on a new craft (R94); less blade swing (R98); a bigger first hazard on the fire
    run, the sword shakes and its health turns red while hurt (R103).
  - Tutorial order and economy: GC8 right after TC4 (R95); the dragon deposits blueprint gold and the player buys (R96); the
    ores come with the order, in the "Ores Acquired!" window after the order's dragon line (R108, D18b-D18d at random); only the
    order's blueprint looks buyable (R112).
  - Lessons that could be skipped, now on the dark: D38 (R99), the compare window with the dragon over it (R100-R102, Update only),
    GC2's craft book (R105, R110), TC4's tiers window and gliding 1.5x ladle zoom (R104, R106), TC4's blade pips (R107), TC2's
    record step until the inkpot is tapped (R111). The craft book's Trait Tier pips show from TC4's pip lesson (R113); the
    compare window's text, pips and ores fill its boxes (R114). SETTINGS reopens the two map windows (R97).
  - Test aids: the CUSTOMER dropdown and `ftueCust(id)`, a jump to each of the 18 tutorial customers (R109,
    `specs/2026-11-11-customer-jumps.md`); a new game now drops the last game's windows and scripted customers. The external copy
    (R115, `specs/2026-11-12-external-build.md`): the `DEV` switch removes the cheat bar, +1000 GOLD, the fog eye, the console
    helpers, `window.SF`/`SFM`, `?freeplay` and `?nointro`.
  - Art: the owner's four new intro pictures (WebP 1920x1072; the PNG sources are in `assets/backgrounds/`, Gemini names).
- **Open (ask the owner, do not decide):**
  - **D107d contradicts R83** (still open, see below).
  - `MK_ROT.laterMs` is unused since R83 (still open, see below).
  - **R113:** the pips show from TC4's pip lesson; the owner was asked whether they should show from TC4's arrival instead and
    did not answer.
  - **R111:** the owner asked for "everything except the map" dark; the craft frame is lit too, because its ring and inkpot are
    the way on (the owner was told).
  - The customer jumps' gold and exp are estimates (as the PART jumps').
  - Not done: a continuous play of Parts 2-6, any play on a phone, and a real playtest of the external copy.

## Earlier state (2026-11-05): FTUE guide fixes R63-R89 merged and live

- **PR #29 merged (2026-11-05)** carried R63-R89 (branch `sword-forge/gdd-ftue-guide-fixes`, now merged); the Pages deploy
  succeeded. Each step's record is in `specs/2026-10-23-ftue-smelter-rework-plan.md` (one bullet per R, owner's words quoted).
  Counts and tests: see the current state above.
- **What R63-R89 changed, in groups:**
  - Windows: the trait window bigger (R63); the gate's ready ring a pulsing circle (R64); the shape window wider (R65); the
    crafted window's lines under the dragon, tail up (R66), and that window cannot be closed during D17a, D17b, D69d (R67-R68).
  - What the player sees early: the craft frame (HUD and shelf) hidden until D42 (R69); each screen arrow hidden until the
    tutorial introduces it (R70, `FTUE_ST.exits`); the ledger only once the waiting customer's swords can be made (R80).
  - Dark lines: `SAY_DARK_CUT` dims everything but the map and the line for D69a-c, D71, D72, D32c, D33 (R71-R72, R87); no ore
    leaves the bag during D72, D32c, D33 (`tutOresHeld`, R73, R87); no gesture under a cut dim (R74).
  - One highlight at a time (R75: a screen arrow waits for a lit line's X; R88 adds D92e); the gate ring shows only when the
    guide points at the gate (R76-R78, `gateGuided`).
  - New lines: D48a "Let's go sharpen the sword!" (R79), D6a "Tap the metal to select a shape." (R85), D107ca-D107cd, the
    come-later market walk (R83, `FTUE_LATER`); the market strip now looks like the dragon's bubble (R84).
  - Bugs: no false refill when Garric comes (R81); the shape window opens on a tap on the metal, not on the drop (R82); an arrow
    tap with a hook line open closes that line first, so its next step is not lost (R86, `sayLeave`); COME LATER greyed
    until D107d (R89).
- **Open from that session (ask the owner, do not decide):**
  - **D107d contradicts R83.** R83 walks the player to BUY the gale Katana; D107d then says "I am not buying the blueprint for
    those!". With 750g or more the player can also buy the Claymore during the walk. Ask for D107d's new wording. To change
    it: the `DIALOGUE` entry D107d in the build, its line in the tutorial script SSOT, any FTUE check that quotes it, and the come-later
    paragraph of `specs/2026-10-29-rotary-market.md` (it still describes the pre-R83 auto-advance with `laterMs`).
  - `MK_ROT.laterMs` is unused since R83 (still in the table and its test). Ask the owner before removing it.
  - R89: `.cs-later.later-wait` has `pointer-events:none`, but `comeLater`'s own guard is what makes the refusal hold;
    keep both.
  - R66: the tail-up bubble is 293 px wide in the 1080 x 600 frame; not seen on a phone.
  - Not done: a continuous play of Parts 2-6, and any play on a phone.

## Earlier state (2026-11-03): the smelter-loop FTUE is merged and live

- **PR #28 merged (2026-11-02, merge commit `36d4c97`)** carried R0-R62 of `sword-forge/ftue-smelter-rework`; the Pages
  deploy succeeded, so https://lila-games-github.github.io/sword-forge/ serves it. Start new work on a new branch from `main`.
- **The whole game in one document: `GDD.md`** (repo root, 2026-11-03), written from the build and the dated records.
  `specs/game-design.md` §6-§8 were rewritten to the landscape game the same day, so it no longer describes V1.
- **R34-R62 (2026-10-29 to 10-30), on top of the bullets below:** the smelter's lit states (R34-R35); a GAME jump after
  PART 6 (R36-R37); the rotary market (R38-R39, `specs/2026-10-29-rotary-market.md`); swing effects - fire embers and
  slash, the white slash for balanced, durable and swift, the gale winds (R40-R51, `specs/2026-10-30-fire-swing-fx.md`);
  D15 waits for full heat (R52); the reward window higher, the dragon visible over it (R53); only a line's X closes it, on
  every screen (R54-R57); the player's reply before the dragon speaks (R56, `FTUE.replies`); the trait-discovery burst
  (R58-R59, `specs/2026-10-30-trait-discovery-burst.md`); replies wait for the customer's line (R60); sword names, tiers,
  "sharpened" and "customized" bold and coloured in dialogues (R61, `specs/2026-10-30-dialogue-sword-names.md`); the
  tutorial trait ring goes out once the sword is made (R62).
- **Stand-in art in the tutorial's swords (checked 2026-11-02):** the fire Katana wears the balanced Katana blade; Durable
  swords wear the balanced blade and parts; the Katana, Dagger and Claymore borrow the Longsword, Shortsword and Broadsword
  mid-blades in the minigame. Missing: `flame_katana_blade`, `gale_katana_blade`, `flame_claymore_blade`, a Durable set,
  `balanced_katana/dagger/claymore_midblade`.
- **Known, not fixed (owner said ignore, 2026-11-02):** a 2026-11-02 review listed 10 items (D15 can pause mid-hammering;
  `cs-replying` is cleared only by the reply's own tap; R62 leaves `tutHole`'s dim; replies hang on `TYPE_DONE`; and
  smaller ones). They are recorded here only so the next session does not rediscover them as new.

## Earlier state (2026-10-23): the smelter loop is the main game

- **The main game's crafting loop changed (owner, 2026-10-23).** `Swordforge_looptest_landscape.html` now carries the
  smelter loop (it was `Swordforge_looptest_landscape_smelterversion.html`, PR #26): the bellows handle moves the sword,
  the smelter gate takes the trait, the ladle beside the smelter aligns the tier, the anvil opens the shape window and the
  minigame (no mug), the shaped blade hangs from its handle and is quenched in the bucket. Loop record:
  `specs/2026-10-21-smelter-version-loop.md`. The old loop is kept as `Swordforge_looptest_landscape_hammerloop.html`
  (reference only). `?freeplay` starts free play instead of the tutorial (a test aid).
- **The tutorial is reworked to it (R0-R9, branch `sword-forge/ftue-smelter-rework`).** Plan, the owner's decisions,
  every line and code change, and the build log: **`specs/2026-10-23-ftue-smelter-rework-plan.md`**. 200 dialogue keys
  (D5, D7, D39, D40 removed; ~27 lines reworded). The FTUE test is GREEN at 856, the smelter test at 71 (R11: TC5's swift metal is allowed at the gate; R12: the trait window for a first discovery only, no craft-book toast in Part 1; R13: the dragon's blueprints cannot be bought by the player; R14: no refill after a scripted sale; R15: the drag gestures on the ladle and the bellows; R16: D13 on a dark minigame; R17: the crafted window rearranged; R18: a stored metal lands on the anvil, its heat kept; R19: the waiting customer's guide only at an empty counter, when the blueprints can be bought; R20: Day 2's way to the counter after D92; R21: an ore back from the grindstone, no ores during D72/D72a; R22: no X on the dragon's lines at the counter and in the cave; R23: Day 3, no gathering before the pickaxe upgrade; R24: the rotated iron and manganese paths - Balanced and Fire moved, the fire run is manganese then a ground iron, D70 when Fire comes into view, new D70a; R25: the craft frame - wood, inkpot, craft book, pulley ring; R26: the rail - skill tree in the day tile's place, gear bottom right, diary book and quest basket, the day on a bedroom calendar, MARKET on the counter; R27: 12 boxes above the quest basket, the fifth row fading behind it, D42 names the inkpot; R28: the ring glows and shows a down arrow for D42, and glows again to close the frame after recording; R29: the ladle appears only when TC4 arrives; R30: the counter - the shelf with the craft book, the swinging bell top right, the scroll ledger, the rotary market; R31: the craft frame's ring follows the finger, like the rotary; R32: the dragon's lines type in word by word, a tap finishes them; R33: the inventory tabs appear as they are first used).
- **Verified:** each part's crafts in the browser (staged per part), and Part 1 played continuously from a new game
  through GC1's sale. **Not yet:** a continuous play of Parts 2-6, and any play on a phone (the bellows, the ladle and the
  blade by finger). Fixed on the way: lines said as the trait window opens (D42, D76, D99, D106) had been closed at once
  since r286 - they now come back when the window closes.
- **Path test (2026-10-28, ported to the main build as R24):** `Swordforge_looptest_landscape_pathtest.html`, generated from the main
  build by `node tooling/pathtest/make-pathtest.mjs` (regenerate after main-build changes; never edit it by hand). Iron
  and manganese paths turned 30 deg each way; the fire run is 2 iron + 1 manganese, then manganese (it avoids the
  hazard; Fire comes into view on its path, D70), then one ground iron (new D70a). Record and values: `specs/2026-10-28-rotated-ore-paths-test.md`. Ported (R24);
  the test file is reference only, and its generator no longer applies to the main build.
- **Left in the file, unused:** the old forge hammer and forge mug (hidden by CSS) and their wiring; removing them is a
  separate cleanup.

## Earlier state (2026-10-14)

- **Active build:** `Swordforge_looptest_landscape.html`, the **landscape loop-test**, and the only
  file being developed. The portrait loop-test (`Swordforge_new_looptest.html`) is deliberately never
  touched. `swordforgeV2.html` / `v1.html` are older canon.
- **Repo:** https://github.com/Lila-Games-Github/sword-forge
  **Live:** https://lila-games-github.github.io/sword-forge/ (the root redirects to the landscape build)
- **Status: FTUE v3 is merged and live.** PR #24 (2026-10-14) carried r216-r230, the FTUE v3 rework
  (parts 1-6), its play-test round and the fixes after it; the Pages deploy succeeded and the live page
  serves the merged build. **203 dialogue keys** (D92m, D92n added 2026-10-15; D119a, D119b 2026-10-16; D11 and D28 removed, D18a, D28j, D28k, D28l and D28m added 2026-10-21), `lastLine()` `D140`.
- **The FTUE is v3, in six parts.** Design record, per-part build records and every owner decision:
  **`specs/2026-10-07-ftue-v3-rework.md`** (it supersedes `specs/2026-09-29-tutorial-parts-plan.md` on order
  and content). Its **"## Log"** (the last section) is the dated one-line list of every change; each
  change's full record is a bullet appended just above **"## Cross-part issues"** (which itself only holds
  the cross-part items X1-X2). Recorded values sit in the `FTUE` object (top of the main
  script), `MARKET` (blueprints), `HAZ` (hazards, incl. `HAZ.move`) and `HM_HITS`; eight test suites assert
  them (see "How to verify").
- **Owner play-testing:** the owner play-tested v3 piece by piece this session and reported each issue;
  every report is fixed. **A full play-through of the whole v3 FTUE on the live build has not happened
  yet.** Most fixes were verified in the browser pane by driving game functions, not by playing.
- **Working rule (owner, 2026-10-14): one commit per feature, made as soon as it is finished** (tests
  GREEN, browser-checked, tracker + counts updated). Push / PR / merge only when the owner asks.
- **Start a new round like this:**
  ```bash
  git checkout main && git pull
  git checkout -b sword-forge/<2-5-kebab-keywords>
  ```
  The convention is `sword-forge/<keywords>` (the owner has also named branches themselves).
- **Do not commit directly to `main`**: every push there publishes the site. Docs changes go through a
  branch and PR too.

### The FTUE v3 by part (detail: the tracker's "## Part n" sections)

| Part | Tutorial customer | Gameplay customers (GC) | Notes |
| --- | --- | --- | --- |
| 1 | Bram: first balanced sword, quests, bell | GC1-GC3 balanced Longsword / Broadsword (dragon buys) / Katana (player buys), guided through the craft | market opens here; the first crafted window teaches itself (D17a-c) |
| 2 | TC2: raw ores miss, the grindstone gift, grinding | none | TC3 (fire) has no desk, no reward |
| 3 | TC3: fire; the fire run's last ore is a choice (full iron crosses a moved speck, full manganese avoids it) | GC4 Durable lesson; GC5-GC7 fire via market and craft book | Day 1 ends; Day 2 cave stocked (20 iron/manganese) |
| 4 | TC4: Epic Durable and the pull lesson; TC5 gale | GC8 Weak stop; the waiting customer (gale Katana + fire Claymore, COME LATER) | the waiting customer's guide starts once gold covers 750g |
| 5 | Bram: swift Dagger, the sharpening wheel, the diary | GC9 gale Longsword (dragon buys) | sharpening DONE needs the green band in the lesson |
| 6 | Garric: design desk lesson, grading, the banner | none | Day 3: cave first, then the pickaxe skill (D89b-d); D140 ends the FTUE |

### What changed in r207-r212

- **r207:** the hammer shows each trait and shape. Stages: metal sphere, then
  `balanced_<shape>_midblade`, then the sword's own blade (`bladeFor(skin, shape)`). Heat glow masked
  to each blade (`.hm-heat`). `hammer_sword.*` is no longer drawn.
- **r208:** swift's third shape is the **Dagger** (`swift_dagger_blade`), not the Rapier; GPC9 gives the
  swift Dagger blueprint. Gale keeps the Rapier.
- **r209:** **hit points.**
  - The orb has 1 point, struck 3 times. Then 3 random points sit on the mid-blade's solid pixels.
  - An aim ring sits below the hammer head (`HM_HITS.ring` 55%, 46.5%). Drag the hammer to move it;
    tap the hammer to strike. Over a point, the ring is yellow, blue or red for the band that strike
    would get.
  - A strike off every point is free. A counted strike still needs heat.
  - The 6 accuracies average into a band: 85% Masterwork, 60% Good, else Crude. The band is stored as
    `w.quality` / `w.forge` and multiplies the base price (x1.3 / x1.0 / x0.8).
  - SKIP HAMMER, recipe crafts and old saves count as Good. New line D15a.
- **r210:** D57 says the bonus is from sharpening; `{b}` is the sharpening bonus alone (the design
  bonus is still paid).
- **r211:** the owner's art.
  - All fire and gale parts are real now (`DD_ALIAS` is empty); gale blades are in `DD_BLADES`.
  - Balanced grips, guards and pommels 5-6 are Garric's gift (`DD_BONUS`). `pommel5` moved there,
    because the balanced set never showed more than 4.
  - The shop banner is `assets/Decor/Banner.webp`.
- **r212:** Garric's old rewards (r131/r132) open in the reward window when he leaves:
  `FTUE.garricRewards`, new reward kinds `gold` and unlock `garricParts`. The sale no longer pays the
  tip.
- **r213:** the owner's dialogue review. 18 lines reworded (record: the r213 sections of the tutorial
  script and the FTUE design record); five new lines: D28b (GPC1), D58a (GPC3), D92a (GPC4), D93a
  (TC4, why copper), D140 (the shared close after every Garric ending); D57 moved before Bram's D114;
  D110 ends "I'm Bram, by the way.", and Bram's name tag is "???" until that line has typed out; no curly
  quotes in any line.
- **r214:** selling Garric a sword short of his best grade (Epic + customized + sharpened) first opens
  "Sell this sword?" (`#sfGarricAsk`), naming what the sword lacks; "No, keep it" leaves it on the
  counter. Garric only; every other sale is unchanged.
- **r215: hazard integrity** (design record `specs/2026-10-01-hazard-integrity.md`, test
  `tooling/hazard/hazard.test.mjs`, 28 checks). The sword keeps its health (`w.hp`) and the zones it
  crossed (`w.haz`, each zone once). Health lowers the base price (x 0.5 + 0.5 x health); 3+ zones drop
  every trait one tier, 5+ two (owner chose the trait tier; Claude set the numbers, owner may rework).
  Recipes keep their route's health and zones, so bulk craft cannot dodge it. Craft window: Integrity
  row. Tutorial: D69b names the cost; new D69d over the fire sword's craft window (the bubble lifts
  above the window, `.say-over-modal`); the island the part 4 gale route crossed is removed (`HAZ.clear`).
- **r216:** D69a-D69c play the first time the sword crosses a hazard **during the fire sword build**
  (`TUT_FIRE_BUILD` stages), not on the first crossing ever; earlier crossings no longer spend them,
  and the PART 2-3 jumps no longer mark them said.
- **r217:** "Integrity" is "Health" to the player; the craft window's Health row shows the gold lost, in
  red. D69d: "See its health? ...".
- **r218: four new skills** (design record `specs/2026-10-06-skill-tree-trade-ore.md`, test
  `tooling/skills/skills.test.mjs`): Improved Trading Skills (yellow node 0, 20 ranks, +5% base price a
  rank, x2 at 20); Ore Extraction Upgrade (green 4, 5 ranks, 5-25% chance a seam holds 3-4 more, rolled
  once per seam); Pickaxe Upgrade (green 5, 5 ranks, 10% faster swings a rank); Ore Bountifulness
  (green 6, 10 ranks, +1 ore a seam a rank). 1 point a rank. The ore skills skip the tutorial's
  scripted caves (`script:true` seams). Yellow nodes 1-3 and green node 7 are still empty.
- **r219:** the hammer's hit marks show the heat as a smooth gradient: yellow (1.0) → orange (0.7) →
  red (0.45) → grey (0.35, too cold to strike) (`HM_HITS.heat`, `hmHeatColor()`).
- **r220:** a trait icon on the map opens the craft book on that trait's newest page (record
  `specs/2026-10-06-map-trait-links.md`, test `tooling/map/map.test.mjs`). A still tap on the map, not a
  drag; undiscovered: "Discover this trait first"; no page: "No saved page for <Trait> yet"; fogged: nothing.
- **r221:** during the tutorial the waiting customer's trait is ringed on the map (`#custSpot`), only if
  discovered; TC2 and Bram's return carry `want` (balanced, swift) for it.
- **r222:** until the grinder can be used (TC2), the path preview shows only its solid part, not the
  dotted grinding tail (`ftueGrindHidden()`).
- **r223:** tutorial ore arrows follow the metal: part 1 moves from Iron to Manganese after 2 iron; the
  fire sword's first half (D68) gets ore arrows (Iron, then Manganese; wheel, turn, smelter).
- **r224:** the first book's "+50" stays on screen, lit above the pause's dim layer, until D9 is closed.
- **r225:** tier colours: purple Epic, blue Fine, dark grey Weak (`tierColor()` and the tier legend); yellow
  Epic did not read on the beige windows.
- **r226:** the hammer's accuracy popup is 26 px, lasts 1.6 s and rises almost to the top before fading.
- **r227:** after D22 the player clicks "I can give you a sword." before D23 appears; the counter-screen
  dragon is 25% smaller (17.25% wide).
- **r228:** the counter's DENY button (a placeholder) is hidden during the FTUE (class `ftue-off` until `FTUE_ST.done`).
- **r229:** the rotating turn arrow shows whenever ore is on the grinder and can still be ground, on the forge screen, in every stage (`grindSpinWanted()`, refreshed every frame in `tick()`).
- **r230:** the fog edge is a soft gradient: `#fogHoles` is blurred by `#fogSoft` (feGaussianBlur 24 world units) inside the mask. Not yet checked for frame rate on a phone.
- **r231:** the customer's dialogue text is 50% bigger: 17px -> 25.5px in `.cs-dlg p` and `.cs-bram-dlg p`.
- **r232:** the inventory tabs are icons (iron ore, ingot, a balanced Longsword, the banner), named by `title`/`aria-label`; the fourth tab is "Decor", not "Items & Decor".
- **r233:** the Ingots tab icon is the shelf's own metal orb (`.mt-orb .inv-orb`), not the ingot bar.
- **r234:** the customer's dialogue text is 25% smaller than r231: 25.5px -> **19.125px** (the current size).
- **r235:** the "Sword crafted!" card shows the health % and the forging % under the heart and the hammer (`#cwHpPct`, `#cwHmPct`; "-" when the hammer was skipped).
- **r236:** every return to the forge screen puts the dragon back at his top-left LAYOUT spot; `homeDragon()` now reapplies `LAYOUT` (it used to drop him bottom left).
- **r237:** the table sword's art box (`.cs-sword`) takes no taps, so it no longer covers the sharpening wheel; its strip (`.cs-swordbox`) grabs the sword.
- **r238:** `takeCounter()` refused whenever `TUT_BRAM_STATE` was set, and it stays 'done' all game, so no counter sword could go back to the inventory after part 1; it now refuses only during Bram's scene.
- **r239:** the craft-book guide re-runs when a window closes (`ftueBookModal()` in `ftueBookSig()`), so CRAFT 1 stops blinking after the craft; in the FTUE, `ftueCraftLocked()` disables CRAFT 1 while the customer's order is already made.
- **r240:** every arrival in the cave lights the pickaxe (`PICK_HINT`, `.cv-hint` = `tutGlow` on its image) until the player touches it.
- **r241:** the cancel-craft X opens a confirmation (`#sfCancelAsk`); only "Yes, cancel" resets the run. Open: Restore Ore can still return some ore, though the line says none comes back.
- **r242:** `.tut-blink` is the dialogue OK glow (`tutLitCtl`); the rail buttons blink like the inventory tabs (`tutBlinkTab`); the clipped halo `tutBlinkHalo` is gone.
- **r243:** the blade's health is a ring around the sword marker on the map (`#swordHpRing`, driven by `updateHpPill()`); the top-right bar `#sfHp` is gone. Owner to confirm the amber/red warning colours.
- **r244:** the customer's line is left-aligned across its box, so it types left to right.
- **r245:** GC5 (map route): D92m "Let's go to the forge."; on the forge the map scrolls fire into view and `#tutHole` darkens everything but the trait while D92n says "Tap on the trait to open the craft book directly."
- **r246:** player-facing text says "tap", never "click" (owner: the game is for mobile; their "click" means tap). D92n reworded; a test bars "click" in dialogue.
- **r247:** Garric's D130 has no "Let me try to do it on my own." answer; its lit OK goes on to D130b and the design desk (`SAY_AFTER.D130`).
- **r248:** the customer's trait ring on the map (`#custSpot`) goes once a sword with that trait is crafted (`custTraitMade`), whatever its shape or tier.
- **r249:** leaving the basement puts the table sword back in the bag (`workAutoReturn()`, no message since r250); the take steps move to their way-back stage. Open: `#sfToast` takes taps and covers the up exit while it shows.
- **r251:** `ROUTE_FAST` { irons:5, mul:2 }: a route at least 5 fully ground irons long (1000 units, drawn length) runs the sword x2; hazard damage takes the same factor (same cost per distance).
- **r252:** gameplay customers thank you after a sale: a random `CUST_THANKS` line by the sword's best tier (5 each; a Weak sword they asked for gets a Fine line), shown for 3.2 s by the display-only `CUST_BYE`.
- **r253:** the part 4 come-later customer is guided to MARKET first (both blueprints shown and lit, then Close), then D107d and COME LATER (`FTUE_LATER`).
- **r254:** the GC4 map window (basic vs elemental) shows `assets/ui/MAP_parts2.webp`; the five-parts window keeps `MAP_parts.webp`.
- **r255:** after the part 1 quest list, D119a teaches "tap me for help": close it, tap the glowing dragon (`tutGlowBig`), D119b, then the bell (D27, D28) as before.
- **r256:** the blade's health is now a fill inside the sword disc (`#swordHpFill`, top 100% down to 0%, clipped to the disc, 60% opaque); r243's ring covered the tier alignment ring.
- **r257:** the health fill always shows on the sword marker, from the start point (full when there is no run).
- **r258:** the two tutorial books and the EXP line D9 are on the second sword's route (GC1), not the first (Bram's); `BOOK_LESSON_STAGES` (the `p1-craft-*` stages) replaces `FIRST_CRAFT_STAGES`.
- **r259:** the mug quench plays steam puffs and a full-screen mist (`quenchFx`, `QUENCH_FX`, 1.55 s) before the trait window; the trait itself is gained at once.
- **r260:** the quench mist is a soft plain white gradient, not the tiled smoke art.
- **r261:** metal on the anvil is drawn hot only while it has heat; a quench leaves it grey.
- **r262:** the hammer minigame's mug plays the same steam and mist (`quenchFx` with a spot in `#hmFx`, the mist lifted over the minigame) before `finishBlade()`.
- **r263:** the white idle-nudge arrows are gone: the drag nudge is the guide's dashed arrow (metal -> furnace), the tap nudge the metal's glow.
- **r264:** the metal's glow is `tutGlowOrb`, a white ring with a gold halo (a gold drop-shadow alone vanished on the parchment).
- **r265:** the white arrow images (`assets/ui/arrow.*`, `arrow_point_down.*`) are deleted, with their asset-diet entries.
- **r266:** the owner's new `map_base.png` is in the game: `map_base.webp` regenerated (2048 wide, q 0.82) and its manifest entry updated. The PNG itself went in with r260 by mistake (`git add -A`); commits now name their files.
- **r302:** the intro: four pictures (`FTUE.intro`, `assets/Illustrations/intro_*.webp`) with the old portrait intro's texts show on load, before D1; tap to move on, SKIP ends it, `?nointro` skips it. The slides follow the story, not the owner's paste order (see "The intro" in the rework spec). The four Gemini source PNGs (`assets/backgrounds/Gemini_Generated_Image_*.png`, 10-11.6 MB each) are not committed
- **r301:** the first sword's Shortsword blinks; an unaffordable BUY is greyed; in the tutorial only an order's blueprint can be bought (`ftueBlueprintOk`, D28m in the shape window and the market).
- **r300:** the tutorial buys blueprints at the shape window: no market trip; the order lines end on a lit OK that starts the craft guide (`SAY_THEN`, `ftueOrderGo`); `ftueShapeOpened` / `ftueShapeDone` run the dragon's or the player's purchase there. `say-over-modal` is z 1011 (the shape window is 1010). GC9 keeps its market lesson.
- **r299:** a locked shape in the shape window shows "BUY <price>g" and buys there (`shapeBuy`, the market's rules).
- **r298:** the first sword goes on the counter only after D23 (`TUT_BRAM_GIVE_OK`, `counterShut`); earlier drops stay in the bag with a toast.
- **r297:** Day 2 morning: D89's OK is lit first; the arrow to the counter blinks only with D92.
- **r296:** D32c joins `SAY_DARK` and `SAY_GO_GLOW`: a dark screen, OK lit.
- **r295:** the refill skips a sword on the counter or the table and treats the first sword as open only on its craft steps (`FIRST_SWORD_STAGES`); the ore reward waits for the customer's goodbye to end.
- **r294:** the ore rewards come after each sale (`FTUE_ST.orePending` at the craft, `ftueOreSold` in the sale flows: Bram after D26, `ftueGpcSold`, `ftueTc4Sold`, `tutGaleThanks`, `ftueAfterDiary`).
- **r293:** the refill: when the bag can no longer make the open order the dragon gives the shortfall (D28l, `ftueRefillTick`, `FTUE_ST.oreRound`) and the guided craft restarts (`CRAFT_REWIND`). Open: no refill for GC9 while it waits; no rewind for TC2's regrind, TC3's fire run, TC5's gale run, Bram's Dagger.
- **r292:** the craft lock: while an order is open, CRAFT 1 / CONTINUE on another trait's page, another shape, or a pour on another trait is refused with D28k (`ftueOrderOpen`, `ftuePageOk`, `ftuePourOk`). Over a frame window the dragon speaks from the frame bubble (`sayWhere`), since the counter's bubble is under them.
- **r291:** the ore chain, step 1: the bag starts with 2 Iron + 2 Manganese and after each tutorial sword the dragon gives the next sword's ores (`FTUE.oreChain`, reward kind 'ore', D18a / D28j over the window); the Day 2 cave holds 2 Nickel. The craft lock is r292, the refill r293.
- **r290:** fixed the minigame's D13 replay: `tutHmStep` says D13 only after the first sword's shape pick (`TUT_HM_FIRST`); GC4/TC4/GC8 keep their stage, so their counter pointer works again.
- **r289:** every market ask (D28b, D28e, D28g, D92h-D92j, D111b, D113a) has no close button.
- **r288:** D15 pauses the game under the dark screen until its OK (`SAY_PAUSE_ONE`); D28b has no close; a `SAY_NO_X` line has no button anywhere in a run (D23 had become an OK behind a stale run).
- **r287:** D118 and D27 have no close button; D28 ("Go ahead, try it!") removed (198 keys). The script doc's play-order section is updated with each line change (edit it by hand: add, remove or renumber the entry).
- **r286:** the trait window (`showAcquire`) closes the dragon's open line (D10) first.
- **r285:** the tutorial script doc reads in play order (all 199 lines, parts 1-6). Found while tracing: the minigame's D13 replay (fixed in r290); the v3 record's Katana price (50g) differs from the build (150g / 200g).
- **r284:** D24 has no close button (`SAY_NO_X`).
- **r283:** D15 "It is hot enough.", D15a "Pick up your hammer, line up the ring..."; after D21 or D22 the player taps "I just crafted a sword. You can have it." before D23; D23 has no close.
- **r282:** D10 and D11 are one line (D10), no close button; D11 removed (199 keys).
- **r281:** `SAY_NO_X`: the first sword's instruction lines (D3-D7, D11, D12, D14, D15a, D17, D18) show no close button; D8, D9, D16, D19 keep it. `.say-go.none` now beats `#dragonSay .go`, so a hidden button no longer leaves an empty frame.
- **r280:** the route (`#pathline`) is dark brown `#4a2c17`; the held ore's preview stays red at opacity 0.45 / 0.3 (values Claude's proposal).
- **r279:** `SCREEN_TAB`: the forge opens on the ingredients tab, the basement, the counter and the shop on the swords tab (`goScreen`); the bedroom and the cave keep theirs.
- **r278:** a trait icon on the map opens a small trait card (icon, name, description; CRAFT 1, CONTINUE FROM HERE, CRAFT BOOK, and a close the owner did not ask for), not the book. GC5's map route points at the card's CRAFT 1. Open: D92n still says "open the craft book".
- **r277:** the hammer minigame takes a press on what is under the finger: the hammer's own pixels first, then the metal's or blade's, else nothing (`wireHmTouch`, `hmOnHammer`, `hmOnWork`, `HM_HITS.touch` slack 6/8 px, Claude's proposal). The box pads (`#hmGrip`, `#hmAimPad`, `#hmStrikePad`) no longer take presses; the metal's box used to turn a tap on the hammer's handle into dragon fire.
- **r276:** `STAGE_DARK.travel` (hammering to the '?'): map window, anvil and metal lifted. Open: the hammer is not lifted (owner's list), so it hides behind the anvil while held there.
- **r275:** `STAGE_DARK.quench` (D10, D11): anvil, metal, bucket, mug lifted (bucket/mug rules `!important` over their inline z); the dim lifts while `#quenchFog` has `.catch`.
- **r274:** `.dark-lit.dragging` (z64 !important) keeps a lifted prop over the dim mid-drag; `.dragging` alone (35 !important) put it under.
- **r273:** the ore step also shows the map's highlight, path and sword: a fog window (`#tutHoleMap`, a soft hole per `#fogHoles` circle via the fog rect's screen CTM, `FOG_EDGE` 40).
- **r272:** `STAGE_DARK` (stage -> lifted elements / cut windows, replaces r271's ORE_DARK_*): D3-D7 stay dark around what each step uses; D8 cuts a window over the map, and `tutPause` leaves `#tutDim` off in a dark stage.
- **r271:** the ore step (D3 until 2+2 ores are in) is dark too: `#stSmelt` lifted over the dim, a window cut for `#matPanel` (`ORE_DARK_CUT`/`ORE_DARK_LIFT`, `tutDarkLayout`).
- **r270:** D1 and D2 are read on a dark screen (`tutDark`, `SAY_DARK`: the r245 `#tutHole` dim with no hole; the dragon and `#dragonSay` at z61).
- **r269:** the owner's second `map_base.png` update: `map_base.webp` regenerated (2048 wide, q 0.82, 583 KB), manifest updated.
- **r268:** a paid sale flies coins from SELL to the gold panel (`flyCoins`, as a quest claim); the HUD count waits for them (`setGoldShown`).
- **r267:** an order of several swords is sold one sword at a time (`orderHandOver`, `CUSTOMER.held`); the gold, REP, popularity and XP for all of them come with the last sale. COME LATER returns held swords.
- **FTUE v3 (history; now built, merged and live, see "Current state"; `specs/2026-10-07-ftue-v3-rework.md`):** shared systems built on `sword-forge/ftue-v3-rework`: the MARKET button and window (blueprints per trait and shape, 50g, closed until part 1 opens it), the dragon buying with flying coins (`marketGift`), shaped orders, Durable as a trait key, SKILL TREE as a tree icon, no CRAFT 5. Test: `tooling/market/market.test.mjs` (50). **Part 1 built:** three shaped GCs (Longsword, Broadsword bought by the dragon; Katana bought by the player, gold topped up to 50 if short), no part 1 rewards, 9 + 9 ore. **Part 2 built:** TC2 starts at 1 + 1 ore, the raw route misses Balanced, the dragon gives the grindstone and returns the ores; no bulk order; TC3 skips the design desk and gives no reward. **Part 3 built:** Day 2 without the skill tree; GC4 Durable (map window, cave with nickel, 2 ground nickel; Durable moved to (1577, 740): Fine without the pull, Epic with it); GC5-GC7 fire Longsword/Broadsword (dragon buys) and Katana (player buys). **Part 4 built:** TC4 Epic Durable (cave trip, the pull lesson parks the sword on Durable), TC5 gale with the reminder, GC8 Weak balanced Longsword (the hammer parks in the Weak band); orders can name a tier. **Part 5 built:** Bram's swift Dagger (the dragon buys the blueprint), the sharpening wheel locked until his reward window, the diary, GC9 gale Longsword (the dragon buys). **Part 6 built:** Garric gives the design desk (D130b) and its lesson, the banner in every outcome and its lesson, then the second night, Day 3 and the skill tree; D140 ends the FTUE. GC1-GC3 are guided through the whole craft by pointers (owner, 2026-10-08). **FTUE v3 is complete; owner play-test pending.** 2026-10-09: a new Sword crafted window (card + sliding details paper), and recipes keep their hammering; a new quest list (two pages of seven, 20g + 20 xp each); the customer waiting system (COME LATER, the waiting list on the ledger, a two-sword customer sent there at the end of part 4). Blueprint prices rise (50 x (trait place + shape step); balanced Katana 150, fire Katana 200), and the market slides across all 25 traits. 2026-10-09 play-test fixes: exits from the screen map, the dragon on every FTUE screen, GC5/GC6 craft-book guides, the Day 2 cave holds all of Day 2 + 5 (TC4 has no cave trip, Garric no refill).

## Next steps

**Next session's focus (owner, 2026-11-05): polish, fix bugs, and a few changes.** As since 2026-10-14: The owner drives the work beat
by beat from play-testing; expect fresh reports. For each: reproduce, write the test first, fix, check in
the browser, add the change's record to the tracker, update the counts in CLAUDE.md and here (test checks; and the
dialogue-key count / last key when a line is added), then **commit that one feature**.
- **The tracker is `specs/2026-10-23-ftue-smelter-rework-plan.md`** ("## Build log"; R0-R89 are there). The next change is
  **R90**: append one bullet at the end of the file, in the R89 form (owner's words quoted, what changed, "Asserted by the FTUE
  test (written first)"). A patch adds its check at the end of `tooling/ftue/ftue.test.mjs`, just before its
  `console.log('[ftue] GREEN` line. (The older tracker, `specs/2026-10-07-ftue-v3-rework.md` with "## Cross-part issues" and
  "## Log", is history.)
- A changed tutorial line also goes in the script SSOT, `specs/2026-09-15-looptest-landscape-tutorial-script.md`. A changed
  mechanic or value also goes in `GDD.md` and `specs/game-design.md` (see "Documentation drift").
- If the handoff PR (#30) is still open, ask the owner to merge it first: R90+ commits change HANDOFF.md and CLAUDE.md
  counts, so a branch from an older `main` conflicts with it. Run `git checkout main && git pull` (local `main` may be far behind).
- Work on a new branch from `main`, named `sword-forge/<2-5-kebab-keywords>` (e.g. `sword-forge/ftue-polish-r90`).
- The four `assets/backgrounds/Gemini_Generated_Image_*.png` are the owner's untracked files: never stage them (stage named
  files only, never `git add -A`).

1. **Owner play-test of the whole v3 FTUE on the live build** - none has been done end to end. Ask the owner for the
   next report; also ask the D107d question above (Current state, "Open from this session").
2. **Owner items still open (ask, do not decide):**
   - 24 of the 25 craft-book sword descriptions (`SWORD_DESC`) are placeholders; balanced is the owner's.
   - Craft-book headings: the owner asked for "Crafting process" / "Shapes unlocked"; the updated wireframe
     labels them "Recipe" / "Shapes discovered". The owner's words were kept; confirm.
   - The waiting customer's guide starts as soon as gold reaches 750g - possibly right after that customer
     says "come back when you are richer". Confirm the timing.
   - (Resolved by R24, 2026-10-28: D70 now plays when Fire comes into view on the manganese path.)
   - `assets/Game-elements/polishing_desk.png` is in the repo but deliberately not shown yet.
3. **A reload mid-part loses the tutorial position.** The save keeps `FTUE_ST` but not `TUT_STAGE`. Not
   built; ask the owner before building.
4. **Art still to come:** see the "art" list, `specs/2026-10-07-ftue-v3-art-list.md`.
5. Older owner questions (from 2026-10-01, still open; the forging price multipliers were settled by R92): Garric's gift as 6 balanced parts; (settled by R115: the PART 1-6 buttons and every cheat stay in the internal build only);
   D67a wording; 4 empty skill nodes (yellow 1-3, green 7).

## How to verify current state

```bash
git log --oneline -3
node -e "const s=require('fs').readFileSync('Swordforge_looptest_landscape.html','utf8');[...s.matchAll(/<script>([\s\S]*?)<\/script>/g)].forEach(m=>new Function(m[1]));console.log('parses OK')"
node tooling/external/external.test.mjs
node tooling/ftue/ftue.test.mjs
node tooling/smelter/smelter.test.mjs
node tooling/hammer/hammer.test.mjs
node tooling/hazard/hazard.test.mjs
node tooling/market/market.test.mjs
node tooling/skills/skills.test.mjs
node tooling/map/map.test.mjs
node tooling/mobile-fit/fit.test.mjs
bash .claude/hooks/verify-living-docs.sh --audit
```
Then `preview_start` (name `sword-forge`, port **5679**; `autoPort` is on, so use the port it reports) and navigate explicitly to
`http://localhost:5679/Swordforge_looptest_landscape.html`. Expect 216 dialogue keys, `lastLine()`
`"D140"`, and `ftuePart(3)` to land at TC3's bell (`TUT_STAGE` `bell2`). The testers' copy,
`http://localhost:5679/Swordforge_external.html`, has `DEV` false: no cheat bar, `ftuePart(3)` answers "Not available".

**Baselines, not regressions:** the external test prints GREEN at 13 checks; the FTUE test GREEN at 1137 checks; the smelter test GREEN at 160 (R131: the sale window's gold burst; R126-R127: the smelter dust; R40-R44: the fire swing effect, dragged swords and the forge blade; R42: the stored blade ends; R45-R46: the white slash for balanced, durable and swift; R47-R51: the gale winds; R58: the trait window's burst); the market test GREEN at 84 (R38: the rotary market); the hammer test GREEN at 78 (R121: the quick hammer; R122: the sounds); the hazard test GREEN at 45; the skills test GREEN at 23; the map test GREEN at 17;
the mobile-fit test GREEN at **21** cases (its summary line can print only "GREEN /" in some shells);
the living-docs audit prints **10 `ORPHAN` lines** for `docs/wiki/` and exits 0.

## Gotchas

- **Check line endings with Node, never `grep`/`awk` here** - they read through carriage returns. The
  tracked text files are CRLF in the working copy; a Node patch script (normalise to LF, patch, restore CRLF)
  keeps them so; `sed -i` in Git Bash and some tools silently write LF. One-liner:
  `node -e "const s=require('fs').readFileSync('FILE','utf8');console.log((s.match(/(^|[^\r])\n/g)||[]).length)"` (0 = clean).
- **A new tutorial action step needs a `TUT_SKIP` entry** (stage -> a check on game state + the call that moves
  on), or a player who acts before the line stalls the guide. Its "done" must also be true once the player
  has gone further. "Go to screen X" steps go in `TUT_SKIP_SCREEN`.
- **Side guides that run beside the tutorial keep their own state** (the waiting customer's guide:
  `FTUE_ST.wq`) and speak only at a free moment (`wqFree`), so they never touch `TUT_STAGE`.
- **Shell escaping eats backslashes** in heredocs and `node -e`: write patch scripts and regex-bearing test
  lines with the Write/Edit tools.
- **The verify commands are bash** (Git Bash is present). On PowerShell use
  `.claude/hooks/verify-living-docs.ps1`.
- **Tests that run here (eight):** `tooling/ftue`, `tooling/smelter`, `tooling/market`, `tooling/hammer`, `tooling/hazard`, `tooling/skills`, `tooling/map` and `tooling/mobile-fit`.
  `tooling/anchor-match` and the `docs/wiki/` search script need Python, which is not installed.
  (`tooling/asset-diet` is a manifest generator and converter page, not a test.)
- **GitHub Issues is empty**, although `CLAUDE.md` routes work through it. Every open item lives here.
- **A recorded value is changed in three places together:** the design record, the config object
  (`FTUE`, `MARKET`, `HAZ`, `SKILLS` or `HM_HITS`), and the test. Write the test change first and watch it fail.
- **"Grindstone" is two things.** In the FTUE it is the forge's ore grinding wheel (`#stMortar`, art
  `anchor_grindwheel.webp`). `assets/forge/grindstone.webp` is the **basement sharpening wheel**.
- **"Quality" is two things.** The craft window's **Quality** row is the trait tier (Weak/Fine/Epic);
  the r209 hammer grade is **Forging** (Masterwork/Good/Crude, `w.quality`). Do not merge the names.
- **The hammer's tap pad sits above the dragon's.** `#hmAimPad` (hold the metal to heat it) covers the
  anvil, so `#hmStrikePad` on the hammer head is z-index 7. A new layer over the anvil must keep that
  order, or taps on the head heat the metal instead of striking.
- **The tutorial owns the screen in tests.** Driving the hammer from a fresh load, a cold strike speaks
  D16 and pauses under `#tutDim`, and `#dragonSay` covers the scene top. See LEARNINGS (2026-10-01).
- **Owner art arrives as PNG; the game loads WebP.** Convert in the preview page and save through the
  dev server's `/__save` (CLAUDE.md, `assets/sword-parts/`). Never crop sword parts.
- **The shelf rebuilds its slots on every change**, so a blink put on a slot is lost. Pointers that
  mark a slot are recomputed from state after every `buildShelf()` (`ftueDecorStep`, `ftueBulkStep`).
- **A new CSS class can already be taken.** `rw-row` belonged to the rack window and broke the reward
  window's layout (renamed `rwd-`). Grep a class name before using it.
- **Chained customer lines replace each other at once.** `typeAfter` fires the moment a line finishes,
  so a second `custLine` wipes the first unread. Bram's D111 + D111a are one typed speech for this reason.
- **Rewards and coins time out; they never wait on an animation.** A hidden pane freezes animations,
  so `flyCoins` lands the gold on a `setTimeout`, not `onfinish`.
- **`ftuePart(n)` builds an approximate state** (gold, exp, fog and books are guesses), and part of it
  settles after a delay. It is a test aid for jumping to a part, not a save. `ftuePart(7)` (the GAME button, R36)
  is just after the tutorial: Day 3, Garric served at his best grade, `FTUE_ST.done`, no waiting-customer guide (R37).
- **Verify through the path a player takes.** Drive real `tick()` frames and real `PointerEvent`s, and
  click through `elementFromPoint`. See LEARNINGS.
- **There is one arrow.** `#tutArrow` is the dashed pointer. Since r263 the idle nudges use it too (written to `TUT_ARROW`
  as `HINT_ARROW_REF`, cleared only by the nudge) or the metal's glow; the white arrow images are gone. A guide arrow
  still makes the nudge stand down.
- **A halo near a clipped edge does not read.** `#rail` and `#frame` are `overflow: hidden`; since r242 `.tut-blink`
  is `tutLitCtl` (its inset glow survives clipping) and every rail button uses the tabs' face swap (`tutBlinkTab`).
- **A pointer or line is retired only if something retires it.** Setting the next stage is not enough
  unless that stage speaks or points.
- **`TUT_TICK_STAGES` gates the idle pointer.** A new branch in `tutNudgeApply()` is dead unless its
  stage is in that list.
- **`refundOre()` is the Restore Ore talent, not a refund.** For a real restore, loop `segs` and
  `gainOre` (as `ftueRetry` does).
- **One file, terse style.** Never put an inline `//` comment mid-line; it silently deletes the rest of
  the line. Block or own-line comments only.
- **Patch by script, not by hand.** Anchored `replace` with a uniqueness check, and **syntax-check each
  `<script>` block separately** (there are two). The working tree is CRLF: normalise to LF, patch,
  restore CRLF. Write regex-bearing lines with the Edit tool or a quoted heredoc (LEARNINGS).
- The Browser pane reports `innerWidth: 0` until `resize_window`, and a **hidden pane freezes
  `requestAnimationFrame` and CSS animations/transitions**. Drive `tick()` by hand.

## Documentation drift you will hit

- **The FTUE v3 record (`specs/2026-10-07-ftue-v3-rework.md`) wins over the tutorial script SSOT and the
  2026-09-29 parts plan on order, content and rewards.**
  Since r285 `specs/2026-09-15-looptest-landscape-tutorial-script.md` opens with the whole script in play
  order (as of r284, text copied from the build); its build history below that is the pre-FTUE order
  (sharpening in the TC2 run, the quest list with the diary, the Day 2 cave after TC4's order). When a line
  or step changes, update the play-order section too. The 2026-09-29 parts plan is superseded. Within the v3 record a
  later dated entry supersedes an earlier one (e.g. the Day 3 cave over D48).
- `INDEX.md`'s "WHERE CANON LIVES NOW" table is correct for the build; the per-section split lower down
  is superseded.
- `docs/wiki/` describes `index.html`/`swordforgeV2.html`. The 10 audit orphans are these pages.
- **`specs/game-design.md`** (rewritten 2026-11-03) and **`GDD.md`** (new, 2026-11-03) describe the current build in full;
  the dated specs still win on any conflict. A mechanic change updates its dated record, `game-design.md` and `GDD.md`.
- `README.md`, `specs/README.md` and `ONBOARDING.md` were brought to the current build on 2026-11-03.
- The tutorial script's play-order section was checked line by line against `DIALOGUE` on 2026-11-03 (every text matches)
  and brought to R62 (the R56 replies, R17's D17b-first order, R18, R52, R57). Its build history below stays as written.
- `plan.md`'s "Next up" is V1/V2 scope; the current list is its smelter-loop section.
