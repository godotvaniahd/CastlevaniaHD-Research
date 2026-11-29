# Astarte (`asyu`, boss of 00_04, no base EnemyParam row)

**State (2026-11-09):** Stage C (Opus RE) is built (Sonnet, same day): cape layer passes, heart grow / burst / pause / fly / end, charm effect, die2 kirakira, death wipe + statue reveal, strips, wall break into frame 2's cells with chips + smoke and the release table. **Checklist 12 / 12.** Not seen in play by V. Godot gaps (~99 %) are listed under "Stage C" C9.

**Boss class**: built in M7 (bosses last), ask V before starting (CLAUDE.md rule 2 / roadmap M7). 
not built. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md) (grep `asyu`). Sprite `boss_asyu`. Behaviour notes are not written yet: they go into this doc as the checklist steps are read (one topic per file, CLAUDE.md rule 4).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table: every slot row has a status and its Godot function (2026-11-04, table "Routines" below; the 74 class-private functions are covered by the groups listed under it)
- [x] 2. Spawn: set.dat param (`0x82261910`: (& 0xf) x 10 s hold, 0 = 15 s; stage 00_04 entry (2824, 624) flip 1 param 0), Init `0x8225ff18` (floor drop with frame 43's box, wall objects frame 0 / 1 on the floor, cape alpha 0x80, facing from the set.dat flip), sound groups 7 / 2 (voice bank VX_ASH exported by `tools/se2godot.mjs` 2026-11-04), EnemyParam row from DLC package 01 (`EnemyAsyu.STATS`); hook: StageObjects STATIC_CLASSES / SPRITE_OF `boss_asyu` / BOSS_NAMES / REAL_BOSS_STAGES / `BOSS_ONLY_STAGES` (00_04 stays in EMPTY_STAGES: only the boss spawns, the debug chest waits dormant until the boss is removed)
- [x] 3. State machine: Think `0x82260cc8`, all 32 states (wait, idle, delay, intro, hub, walk, turn, charm 1..4, grab 1..2, chase pick, leap 1..5, swing A 1..4, swing B 1..5, death 0..4), picker `0x82261f98` and queue (turn -> walk -> move), chase pick `0x82263b30`, timers, speeds, leap numbers (150 px, apex 96 px, gravity 300 / 192), walk probe `0x822664a0`; tested (`asyu_exe_test`). Not built: online branches (`0x82263db8`, state broadcast `0x82261d20`)
- [x] 4. Draw: two parts (body anim n, cape n + 1 at alpha 0x80), pivots = frame origin (feet) with the mirror about x = 0, both facings rendered (`asyu_render.gd`); the cape in two layer passes (layer-0 cells behind the body, layer-1 cells in front; swing B 3 / 4: all cells behind; Stage C1, `opd2godot --layer-split`); wall relief objects frames 0 / 1 fixed in the world in the BG layer (depth 15000 / 15000.001, behind the fg tiles); death state `0x82265478`: body / cape wiped from the top, statue revealed from the top (C2); 2026-11-09
- [x] 5. Boxes: frame boxes of the body part (box 0 = `0x40000009` hurt + contact, box 1 = `0x40000001` contact only; flag bit 3 = hurt, bit 0 = contact), the swing's sweep box `0x40020001` (x .. x + 64 x facing, y - 44 .. y - 32, strong), `+0x11d` hit-less during the leap (`hittable()`); no box in the opening / death anims
- [x] 6. Shots and child objects: triangle bolt (Delta Spark spawner, power = her ATK), sand whirl (5 pieces, 0.1 s apart, ATK x 1.25), charm wave + hearts (7 + 3, Hard 13 + 7, created at charm 1, popped from the kiss; grow by scale, 80 px burst, 0.1 s pause, fly at the wave target, burst past the wave x or when she is gone, no end on a catch; C6), caught = input replaced (the charm input controller `0x8225e028` has no other player to drive in solo: input 0), charm effect `0x82266a00` on the held player (C7), Charlotte-type immune; all built and tested; **breakable: no for all three** (flags 0x40000002 / 0x20000 / 0x40000022 carry no bit 3; the bolt pierces); 2026-11-09
- [x] 7. Effects: die2 kirakira (anim 4 / 5, acceleration (0, -300), 0.7 s; C3), strips `0x82266de8` from the wipe line into the statue (1 s, p_com00 sparkle at both ends; C4), wall break: frame 2's 34 cells, one chip `0x822673d0` + smoke per cell, release table `0x821dd7a8`, fade (C5), heart end sparkles (C6), charm effect sparkles (C7); bolts / whirl / hearts / charm effect free themselves (tested); 2026-11-09
- [x] 8. Hit and death: vt+0x30 `0x82261958` (hits from a player, or a player's shot, outside her room are swallowed: built 2026-11-15 as `hittable_by`), vt+0x84 voice 1 in 10, vt+0x58 / 0x88 request, chain D0..D4 (0.33 + 1.05 + 5.5 + 1.0 + 1.7 (34 cells x 0.05 s) + 3.0 s, tested), the held player is released, removal at the end (`removed` wakes the dormant chest), EXP / drops from the DLC row through the session
- [x] 9. Sounds: every cue of the class wired (VX_ASH_DAM / WAZA_D / TEMP / WARAI / ATK1 / ATK2 / OUT, SE_BS_ASH_AIR_AGE / JUMP / CHAKUTI / SODE_FURI / AIR_FURI / OUT, SE_GM_KABE_KOWARERU) + the child ids 0x136 / 0x137 (hearts), 0x12e / 0x12f (whirl end), 0x132 / 0x133 (bolt); `asyu_exe_test` checks every cue has a sound. VX_ASH_WAZA_A (online grab 3) unused offline
- [x] 10. Docs: values tagged here, FACTS.md lines, ENEMY_ROUTINES "### asyu" lists every INFERRED value with its roadmap line
- [x] 11. Render looked at (`asyu_render.gd`: wall + opening, walk (cape layers), turn, charm with the heart burst / fly back, leap with bolts, swing A, swing B with the whirl, left-facing swing / charm, death: die2 kirakira, wipe + statue reveal + strips, wall break with smoke, falling cells, + after; 2026-11-09) + effects-free test (hearts with the owner, charm effect with the hold)
- [x] 12. Tests pass (`asyu_exe_test` ALL PASS incl. the Stage C checks, `stage_empty_stages_load_test` 00_04 boss only + chest wake; 2026-11-09)

**Checklist 2026-11-09: 12 [x]** (steps 4 / 6 / 7 built from Stage C). Testable on stage 00_04 (still in EMPTY_STAGES: map + the boss only, debug chest dormant until she is removed); not seen in play.

## Read from the exe (2026-11-03, Sonnet, stages A + B)
All from the patched exe decompile (`re/xe_decompiled.c`, 0x8225f5e0..0x82267c8c) and `ppcd.py` listings (functions without .pdata: death request 0x82260f50, set.dat param 0x82261910, 0x82262450, 0x82264a28), CONFIRMED unless tagged. Floats read from the PE (`fl.mjs`-style dump of the quoted addresses). Object size 0xf4d0, boss flag `+0xec` = 1, class name string `asyu`, sprite `data/opd/boss/asyu/p_asyu.opd` (257 frames, 60 OPD anims, 11 sheets). **Stats: DLC package 01 `EnemyParam01.dat` record 0** (`tools/enemyparam_dlc.mjs`; same 0x60-byte record as the base file): **HP 3000, ATK 70, DEF 20, EXP 3000**, soul category 6 / id 0 / rate 0, rare rate 20 (o48), 8 element resists (75, -50, 75, 50, 50, 50, -50, 50), ailment resists 0, bestiary picture 49 (o02). The base `EnemyParam_named.json` has no row for her, so `stats` in `enemy.json` is null; the Godot class carries the record (`EnemyAsyu.STATS`). The in-game name is not in any table read so far (the sound ids are `*_ASH_*`).

**OPD anims** (each move is a pair: anim n = body, n+1 = `mant` cape layer; both are drawn, `Function_82261F40(this, n, loop)` sets n on part list entry 0 and n+1 on entry 1 of `+0x108`): 0 sand whirl, 1 triangle, 2 big heart, 3 heart, 4 / 5 sparkle (effects, no body); 6 opening, 8 come on, 10 wait, 12 walk, 14 turn, 16 damage, 18 attack1 DANCE, 20 attack1 KISS, 22 attack1 back, 24 attack4 staff appears, 26 attack4 JUMP, 28 attack4 TRIANGLE, 30 attack4 landing back, 32 jump damage, 34 DANCE, 36 DANCE laugh, 38 DANCE back, 40 attack2 ready, 42 attack2 HAGOROMO (robe swing), 44 attack2 back, 46 attack3 staff appears, 48 attack3 ready, 50 attack3 swing, 52 attack3 shin whirl, 54 attack3 back, 56 die1, 58 die2. Frames 0..2 are the wall ("wall", "wall hontai", "wall hahen" pieces), 3..8 wall chips / "die" frames; the OPD frame names come from the file.

**State machine.** State = function pointer `+0xf420` (previous `+0xf424`), entry flag `+0xf428` (set when a state is entered, the state clears it after its first-frame work), timer `+0xf40c` (seconds, += dt every Think, reset to 0 on each change), facing `+0xf410` = +-1.0 (`0x82261e40(x)`: x >= 0 -> +1 and the part sprites get flip mode 2, else -1 and mode 0; Init calls it with the object's `+0x78`, i.e. set.dat flip), `+0x11d` = 1 in most states (the "can be hit / not in a hit-less pose" byte, written 0 only in the leap), vx `+0x80`, vy `+0x84`, last picked move `+0xf430`, queued next state `+0xf42c`, walk target time `+0xf460` / elapsed `+0xf45c`, "after walk" state `+0xf464`, "after turn" state `+0xf468`, directed-mode flag `+0xf490` (set while she chases the held player), held-player record `+0xf484` (id, timer, effect handle), cooldown-less. Think `0x82260cc8`: when the pause test `0x82242798` is false and both extra sprite objects `+0xf438 / +0xf43c` exist: if `+0x1d2` (removed) is set, vt+0x58; then call the state with dt.

| state fn | name | what it does |
|---|---|---|
| `0x82262378` | wait | needs both extra objects, visible `+0x116`, not paused, their `vt+0x28` false -> `0x82262450` |
| `0x82262450` | enter | vx = 0, state 0 |
| `0x822624b8` | 0 idle | anim 6 loop, vx 0; picks a target (`0x82266820`: a random player that is not held and stands on the same area attribute byte (`0x823c3150` at x, y-0x10) as she); when `0x82266250` (the map attribute at her point == at the target's point) -> next = move 1, state = decision delay |
| `0x82262798` | decision delay | entry: anim 10 (not when coming from state 0), `+0x11d` = 1, vx 0; waits 1.0 - `+0xf450` s (`+0xf450` = 0 offline), then runs `+0xf42c` |
| `0x822625d0` | 1 intro | anim 8 loop; calls `0x82599f08(0)` if the boss-UI object `0x8291d9d0` exists and `0x82224210(5, 0)` (event 5); after 1.05 s (0x821dd690) -> hub |
| `0x822626c8` | hub | anim 10 loop, vx 0; every Think re-targets (`0x82266820`) and, if `0x82266250` (same area), runs the picker `0x82261f98` |
| `0x82262878` | walk | anim 12 loop, vx = facing x 64 (0x821d6c94); duration `+0xf460` = rand(0.5, 1.5) unless directed; stops at the time, or turns when `0x822664a0` (wall / ledge probe ahead) fires; next = `+0xf464` or hub |
| `0x82262a30` | turn | anim 14 once, vx 0; after 0.56 s (0x821dd6a4): anim 10, facing = -facing, next = `+0xf468` or hub |
| `0x82262b50` | charm 1 | anim 18 (DANCE), voice `VX_ASH_WAZA_D`, vx 0, `+0xf46c` = 1 -> the aux update spawns the charm wave object (class 0x821ed740, size 0x1b0, `0x824fb160`; offset from her point by the facing, speed table 0x821f8fe0..); 1.84 s (0x821dd6a8) |
| `0x82262c38` | charm 2 | anim 20 (KISS) once, voice `VX_ASH_TEMP`, `+0xf491` = 1 (the wave is released: its state set to `0x824fb9f0`); 0.78 s (0x821dd6ac) |
| `0x82262d08` | charm 3 | anim 22 once; 0.07 s (0x821be5a4) |
| `0x82263690` | charm 4 | anim 10 loop; 3.0 s (0x821be748); if a player was caught (`+0xf475`) -> clear it, `+0xf474` = 0, grab; else hub |
| `0x82263790` | grab 1 | anim 34 (DANCE) once, voice `VX_ASH_WARAI`; 1.33 s (0x821dd6b8), then `0x82263858` (every player on the same area that is in state 7 gets player event 0x46 when one player is held, 0x47 when more) |
| `0x82263a70` | grab 2 | anim 36 (laugh) loop; 1.12 s (0x821dd6bc); offline -> `0x82263b30`, online -> `0x82263db8` |
| `0x82263b30` | chase pick | `+0xf490` = 1; if the held player is gone or on another area -> hub; else dx = held.x - x: |dx| >= 24 (0x821cba90) and `rand & 8 == 0` -> leap (`0x82263f08`, stop distance 24) else swing B (`0x82264be0`, stop distance 128 = 0x821c0708); farther than the stop distance -> walk first for (|dx| - stop) / 64 s (0x821df710 = 1/64) then the attack; target behind -> turn first |
| `0x82263db8` | grab 3 (online) | anim 38 once, voice `VX_ASH_WAZA_A`; 0.51 s (0x821dd6c0); releases the held players' hold flag (`+0xc` = 1) |
| `0x82263f08` | 7 leap 1 | anim 24 once, sound `SE_BS_ASH_AIR_AGE`, `+0x11d` = 1; 0.62 s (0x821dd6e4) |
| `0x82263fd0` | leap 2 | anim 26 once, 0.37 s (0x821dd6ec); then anim 28 loop, voice `VX_ASH_ATK1` (rand bit 3 clear) / `ATK2` + `SE_BS_ASH_JUMP`, `+0x11d` = 0; a ray backwards (-facing, `0x823c37d0`) bounds the jump to <= 128 (distance 150 = 0x821c4468, CONFIRMED in Stage B2); vx = d x (-facing) x 0.7 x 2.2727 (0x821dfd18), vy = -240 (0x828f602c), decel `+0xf49c` = vx x -1.125 (0x821dfd1c) |
| `0x82264348` | leap air | from 0.2 s (0x82103d38) a **triangle bolt** every 0.15 s (0x821c448c, `+0xf492` -> the Delta Spark spawner 0x82501960, see Stage B2); vy += gravity (runtime global 0x8291f43c), vx += `+0xf49c` x dt; at 0.8 s (0x821c497c) -> descend |
| `0x822645c8` | leap fall | until the ground probe `0x82240348(this, 5, 0)` is false (landed): puffs continue to 0.7, vy += 0x8291f440 x dt; vx decel; landed: `+0x11d` = 1 -> `0x82264768` |
| `0x82264768` | land | anim 30 once, sound `SE_BS_ASH_CHAKUTI`, vx 0; 0.37 s (0x821dd6ec) -> hub |
| `0x82264850` | 8 swing A 1 | anim 40 once, `+0x11d` = 1; 0.67 s (0x821dd720) |
| `0x822648f8` | swing A 2 | anim 42 (HAGOROMO) once; `SE_BS_ASH_SODE_FURI` + `VX_ASH_ATK1/2`; 0.36 s (0x821da204) |
| `0x82264a28` | swing A lunge | vx = facing x 160 (0x828f6034), decays over 0.5 s (linear decay, decel 320 = 0x8291f444 CONFIRMED), then vx 0 -> next |
| `0x82264b28` | swing A back | anim 44 once; 0.47 s (0x821dd730) -> hub |
| `0x82264be0` | 9 swing B 1 | anim 46 (staff appears), `SE_BS_ASH_AIR_AGE`, `+0x11d` = 1; 0.43 s (0x821dab24) |
| `0x82264ca8` | swing B 2 | anim 48 once; 0.3 s (0x821c1240) |
| `0x82264d60` | swing B 3 | anim 50 once; `VX_ASH_ATK1/2` (rand bit 3) and `SE_BS_ASH_AIR_FURI`; `+0xf4a4` = 1 -> the aux update spawns the swing effect object (0x82500728, size 0x194, life `+0x188` x 0.1 -> `+0xf4a8`); 0.4 s (0x821c06c4); the sweep box is live (below) |
| `0x82264e88` | swing B 4 | anim 52 loop for `+0xf4a8` - 0.4 s, sweep box live |
| `0x82264f50` | swing B 5 | anim 54 once; 0.27 s (0x821de1a0) -> hub |
| `0x82265008..0x82265d68` | death chain | below |

**Picker `0x82261f98`** (offline; CONFIRMED structure, floats from the PE). If the last move `+0xf430` != 6 and a free player is on her area (`0x82266630`), then with probability 30 % (`rand >> 3 ... % 100 < 30` where the roll is `(rand32 >> 3) % 100 <= 29`) the move is **6 (charm)** and the turn flag = the target is behind (`0x822663c8`). Otherwise the target point is the nearest-area player's point (`0x822661c0`, else `+0x2c` player) or her point + rand(-128, 128) when no player shares the area, and `r = (rand32 >> 3) % 3`: r = 0: last == 9 -> move 8 (stop distance 40) else move 9 (180); r = 1: last != 8 -> move 8 (40) else move 7 (50); r = 2: last == 7 -> move 9 (180) else move 7 (50). `far` = |dx| > stop distance (0x821d8f34 = 40, 0x821db888 = 180, 0x821c4524 = 50). Turn needed = the target is behind (`0x82266318`). The chosen state is queued: far -> walk first (`+0xf464` = chosen), behind -> turn first (`+0xf468`), then the decision delay (1 s). The move is stored in `+0xf430`. State for move 0 = `0x822624b8`, 2 = hub, 3 = delay, 4 = walk, 5 = turn, 6 = charm, 7 = leap, 8 = swing A, 9 = swing B.

**Set.dat param (vt+0x4c `0x82261910`).** `(param & 0xf) == 0` -> `+0xf48c` = 15.0 else (param & 0xf) x 10.0: how long a caught player is held (seconds, plus `0x828f6024` = 5.96).

**Catching a player (`0x82262dc0` / `0x82262ee0`).** Called when the charm wave touches a player (child callback): the target player (`0x8245cd58(id)`) must be alive, not already held (`+0x93c`), not downed / busy (player vt+0x248 / 0x9c / 0xa8 all false). It sets the player's `+0x93c` = 1 (held), `+0xa90` = 1, creates the hold effect object (`0x8225e028`, size 0x9c) and a held record {id, timer = `+0xf48c` + 5.96, effect handle}, sends the player event `0x5e`, and `+0xf474` / `+0xf475` = 1 (a player is caught). The held list is updated every aux update (`0x82263140`): timer -= dt; the hold ends (player `+0x93c` = 0, hold effect freed, event `0x5f`) when the timer runs out, the player dies or is downed. Her death / removal also releases every held player (`0x82263490`).

**Boxes (vt+0x9c `0x82267720`).** For the first visible part-list entry whose frame has boxes: a frame with exactly one box registers it as `0x40000009` (power ATK `+0x208`, strength from `+0xa8`); a frame with more registers box 0 as `0x40000009` (hurt + contact) and box 1 as `0x40000001` (contact only: flag bit 3 = hurt, bit 0 = contact); the walk stops after the first entry that registered. In states `0x82264d60` and `0x82264e88` (the swing) one more box is registered with flags `0x40020001` and power ATK: x from her x to her x + facing x 64 (0x821d6c94), y from her y - 32 (0x821f8d20) to her y - 44 (0x821f9a20) (corners; the two corner pairs are sorted by `0x824d3cb8`). **Rule 9 (breakable): the hit boxes are hers (body), not projectiles; the charm wave and the swing effect are her own objects with boxes of their own (unread, see Open).**

**Hit and damage.** vt+0x30 `0x82261958`: only when the hit bit 1 is set; if the attacker test `0x822619c8` fails the hit is ignored (bytes `+0xc` / `+0xd` = 1), else the generic path `0x82246df0`. **`0x822619c8` read 2026-11-15 (CONFIRMED):** the hit record's owner handle `+0x10` goes through `0x82248c48` (object flag bit 1 = a player: itself; bit 5 or bit 3 = a shot / summon: its owner `+0xa4`; else 0) and `0x8245cd58` (the player object, 0 if not a player); the room at that player's body centre (`0x82448730`) must equal her room `0x822667b0` = the room at her (x, y - 16) (`0x823c3150`). No player owner, or a player in another room: the hit is swallowed. It is a **room** test, not an area test, so it matters in solo (a shot fired from the next room does nothing). The same owner resolution is used by Death `0x822c63e8` and the DLL host `0x8225afa0`. Godot (built 2026-11-15): `EnemyAsyu.hittable_by` (her room point corrected from y - 8 to y - 16 for the picker too); `CharacterSpells` and `SomaGuardian` now pass the owning player to `hittable_by` like `CharacterAttack` (shots / familiars were not filtered for any room-locked boss); `asyu_exe_test` checks both rooms. vt+0x84 (damaged but alive) `0x82260dd0`: while in hub / delay / walk, one in ten hits (`rand % 10 == 0`, only if HP > 0) plays the voice `VX_ASH_DAM`. There is no stagger state: the damage anims 16 / 32 are never entered by the code read (no `Function_82261F40(.., 0x10 / 0x20, ..)` caller in the class). The first-frame stats driver `0x82260328` releases held players when `+0x220` (petrified) is set.

**Death (vt+0x58 `0x82260f50`, vt+0x88 `0x82260eb0`).** OnDeath: base `0x82247990`, records the final hitter, then the death request. Request: unless the state is already one of the five death states: prev = current, `+0x1d3` = 1, timer 0, state `0x82265008`. Chain: **`0x82265008`** (entry: boss-UI flag `+0x24` = 1; a random player (`+0xf41c`, event `0x10 | bit`) gets the victory event; anim 56 (die1) once, vx 0; 0.33 s) -> **`0x82265148`** (anim 58 loop; every 0.1 s (0x821037d8) a wall chip: frame 4 or 5 of the common sprite? the 0x8c-size object `0x82233840` with her own sprite, x = x + rand(-25, 25), y = y + rand(-40, 0), velocity (0, -300), scale `0x8291f44c`; for 1.05 s (0x821dd690) then the sprite objects freeze (`+0x4c` = 0 on both parts) and the second extra object `+0xf43c` is shown) -> **`0x82265478`** (entry: `+0xf4c0` = -1; voice `VX_ASH_OUT`, `SE_BS_ASH_OUT`; `+0x1d3` = 1; until 3.0 s (0x821be748) the "wall closing" lines are spawned every 0.02 s (0x821c2cb4) from the table 0x821dd850 (objects 0x98, `0x82266de8`, strips whose width follows the table); from 4.0 s to 5.5 s she holds; at 5.5 s (0x821dc634) the body sprites are hidden, `+0x125` = 0, `+0x1a8..` = 0 and every part of the frame is scattered (`0x82247d00` per part) with a 0x6c-size trail object each (`0x822673d0`, speed from rand(-?..)) -> **`0x82265ca0`** (1.0 s, `SE_GM_KABE_KOWARERU`) -> **`0x82265d68`** (the scatter pieces are released one by one every 0.05 s (0x821bfa40) in the order of the table 0x821dd7a8, each gets vy and fades (alpha = 255 x (1 - t/3)); at 3.0 s the object is removed (`+0x15` = 0, vt+0x44(0))). This is the generic scatter death, not a Godot-shared object.

**Sounds** (the strings at 0x821e1bd0..0x821e1cc0): `VX_ASH_DAM`, `VX_ASH_WAZA_D` (charm), `VX_ASH_TEMP` (kiss), `VX_ASH_WARAI` (laugh), `VX_ASH_WAZA_A`, `VX_ASH_ATK1` / `ATK2`, `VX_ASH_OUT`, `SE_BS_ASH_AIR_AGE`, `SE_BS_ASH_JUMP`, `SE_BS_ASH_CHAKUTI`, `SE_BS_ASH_SODE_FURI`, `SE_BS_ASH_AIR_FURI`, `SE_BS_ASH_OUT`, `SE_GM_KABE_KOWARERU`, `SE_GM_IWA_CHAKUTI`. Played with `0x825993b0(name, point, 0)` (name lookup). The cue ids behind the names are not resolved here (`tools/soundids.mjs`).

**Load / Init.** Load `0x8225fd98`: base load, `+0xf358` = 0x1a, sound / sprite groups `0x82242600(this, 7)` and `0x82242c88(this, 2)`, two extra sprite objects (`0x8223f810`, size 0x48, the same p_asyu.opd, ids 0 and 1; id 0 visible, id 1 hidden) at `+0xf438 / +0xf43c`, state = `0x82262378`, `+0xf378` = 1. Init `0x8225ff18`: facing from `+0x78`; the part sprites get the OPD-anim-frame 0x2b (wall) ... the wall pieces: the main part is hidden, a floor search (5-px steps down, 100 tries, `0x823c2d80`) puts the wall sprite object on the floor at her x (+2 px), the second wall object half a step further (facing x 6 px), alpha 0x80; the idle anim (6) is set on the part list. Reads as: she starts inside a wall that the opening anim 6 breaks (voice / sound `VX_ASH_OUT` / `SE_GM_KABE_KOWARERU` belong to the death, not the start). The wall draw and its break are UNREAD in detail (Open).

**Open (unread after this pass):** the child classes (charm wave `0x824fb160` family, swing effect `0x82500728` family, hold effect `0x8225e028`, wall-closing strips / trail objects), the full Draw `0x82260ff0` (wall objects, the glow passes), the lunge deceleration of `0x82264a28`, the exact leap numbers (ray end points; gravity globals `0x8291f43c / 40` are runtime-initialised, value 0 in the PE), the sound cue ids, the intro trigger of event 5.

## Stage B2 (read 2026-11-03, Sonnet; CONFIRMED from the decompile + PE floats unless tagged)
**Who:** Astarte (guide: bestiary No. 52 "Ashtarte" [web]; the same triangle bolt is Charlotte's Delta Spark / Soma's Astarte soul, `charlotte_delta_spark.gd`). **Runtime constants** (static init `0x827d2bf0..0x827d2d28`, CONFIRMED): rise gravity `0x8291f43c` = -240 x -1.25 = **300**, fall gravity `0x8291f440` = 96 x 2 = **192**, lunge decel `0x8291f444` = 160 x -2 = **-320** (so the swing A lunge is linear 160 -> 0 in 0.5 s, was INFERRED), `0x8291f448` = 0.25, `0x8291f450` = 2 pi; cape depths `0x8291f428 / 2c` = base +- 0.001.
**Corrections:** (1) the leap's "dust puff every 0.15 s" (`+0xf492`, aux update `0x82260368`) is **the triangle bolt**: the aux update builds the Delta Spark spawner `0x82501960` (vtable 0x821edab0, size 0x194) at her point + (facing x 31, -12), heading (cos 20 deg x facing, sin 20 deg) (`0x828f6028` = 0.349066, `0x822d2870` = sin), type 0 = 1 bolt; the bolt's power is her ATK (`0x82533878`: an enemy owner, flag `+8` bit 2, returns the owner's `+0xa8`), flags `0x40000002` | element bits of the Delta Spark row (`0x82533088`; bit 30 = enemy). (2) Leap distance is **150** (`0x821c4468`, not 128): ray from her point backwards; a hit closer than 150 -> d = hit distance - 16; vx = d x (-facing) x 0.7 x 2.2727 = d x 1.591; vy = -240; rise 0.8 s (vy += 300 dt, vx += (-1.125 vx0) dt), then fall (vy += 192 dt, vx += -2 vx dt since `+0xf494` is never written = 0) until the ground probe is false; triangles from 0.2 s every 0.15 s until 0.7 s into the fall; peak = 96 px. (3) Box bits: flag bit 3 (8) = hurt box (player attacks land), bit 0 (1) = contact / attack box (puppet.md weak doll 0x40000008 = hurt only). So `0x82267720` registers **box 0 = 0x40000009 (hurt + contact) and box 1 = 0x40000001 (contact only)**, not "hurt-only". The swing sweep box `0x40020001` is contact-only (strong 0x20000 = knock back).
**Draw (`0x82260ff0`):** two parts, body anim n and cape anim n + 1 (`mant`) at the same point; the cape part has colour alpha 0x80 (Init `vt+0x8c(0xffffff80)`); cape passes at `0x8291f42c` = 9999.999 (layer-0 cells, behind) and `0x8291f428` = 10000.001 (layer-1 cells, in front) in every state but swing B 3 / 4 (corrected in Stage C1). Frame origin = feet (frame 43 box (-6, -56, 12, 56)). Extra sprite objects `+0xf438` / `+0xf43c` = OPD frames 0 ("wall": the carved Egyptian relief with her shadow, 96 x 112, feet = bottom centre) and 1 ("wall hontai": her statue figure, hidden at start), placed at (x, floor + 2) (floor search 5 px steps, 100 tries) and (x + facing x 6, y - 20); frame 2 = cracked wall. Init floor drop uses frame 43's box (`0x82243b90`).
**Walk probe `0x822664a0`:** turn / stop when (a) a ray from (x, y - 10) forward 16 px (`0x8224eaf8`) hits a solid, or (b) the 16 px ray down from (x + facing x 16, y - 10) (`0x8224e7c0`, tiles + rooms) finds nothing (ledge).
**Area test:** `0x823c3150(map, x, y)` low byte = room / area id at a point; `0x82266250` = target and she in the same area (target `0xf414` point via `0x822661c0`); picks `0x82266630` = a free (not `+0x93c`, not vt+0x248) player on her area.
**Charm (state 0x82262b50 -> aux `0x82260368` flags):** `+0xf46c` -> wave object `0x824fb160` (vtable 0x821ed740, size 0x1b0, flags `0x40000022`, power = her ATK x 0.5, position = her point + (facing x 2, -45), +0x178 = point + (facing x 20, 20): its x difference gives the side); `+0xf491` (kiss) releases it (`0x824fb9f0`). The wave then spawns two fans of **heart particles** (`0x824fba78`, size 0x1a4): fan A (behind her, away from the facing side) 7 (Hard 13) hearts, angles -60 deg .. +60 deg across the fan, fan B (toward the facing side) 3 (Hard 7) hearts, +45 .. -45 deg (`0x82900368..74`); heading = (cos a, sin a) mirrored by the side. Heart state (corrected in Stage C6: scale grow + 80 px burst + 0.1 s pause, then the fly aims at the wave's target point): 0.2 s grow (`0x82103d38`), then fly: velocity += direction x 1000 x dt capped at 600 px/s (`0x821f8ff0`, `0x821c6d4c`), a swept box test vs players (`0x823c5098`, flags `0x40000002`); a touched player that is alive, not held, not busy (vt+0x248 / 0x9c / 0xa8 all false: **Charlotte-type characters are immune**, the guide's "males only") -> `0x82262dc0` = caught (hold). Heart damage `+0x110`: 0 for a caught-type player (vt+0xa8 false), else the wave power. SE 0x136 at its grow, 0x137 per heart at its fly (Stage C6). Breakable: **no** (flags carry no bit 3). The end / lifetime is read in Stage C6.
**Whirl (swing B 3, flag `+0xf4a4`):** spawner `0x82500728` (vtable 0x821ed990, size 0x194, `+0x188` = 5 pieces, `+0xf4a8` = 0.5 s) at her point + (facing x 60, -38) (`0x821c3000`, `0x821f9860`), heading (facing, 0), power = ATK x 1.25. It builds 5 pieces `0x82500cc0` (size 0x190, flag 0x20000 on `+0xb0`, sprite anim 0 "suna tatumaki" frames 9..12, 3 ticks each) with a start delay of (5 - i) x 0.001-ish; each piece flies along the heading at 300 px/s (`0x821f8d70`) for 3.0 s (`0x821be748`), scale 0.5 -> 2.0 over the first 0.6 s, bobs sin(4 pi t) x 20 x (scale factor) px and rolls +-30 deg, then fades out over 1/ (`0x821037d8`) s; its hit box = (10 x scale, 20 x scale) half sizes at the sprite point (`0x825011e8` -> `0x823c4c40`, flags 0x20000, power `+0x114`). SE 0x12e / 0x12f at its end. Breakable: **no**. Open: the piece start delay / spawn spacing, the exact fade time.
**Catching (`0x82262dc0` -> `0x82262ee0`)** as in the table; the held player's input is replaced (`+0x93c`, as the Imp's possession, `forced_dir` 0 = no input) and the player events 0x5e / 0x5f / 0x46 / 0x47 are DLL-side (unread: the player's charmed look / state).

## Stage C (read 2026-11-09, Opus; build spec for steps 4 / 6 / 7. CONFIRMED from `re/xe_decompiled.c`, `ppcd.py` + `vmx128.mjs` listings and PE floats unless tagged)
Conventions: f = facing (+-1), P = her point (feet), t = state timer `+0xf40c`. Floats from the flat PE image (address - 0x82000000). Depths from the static initialisers (0x827cfae8.., 0x827d2bc0.., 0x82840ea0..), re-evaluated: **body part default depth 10000** (0x8291ee88), 0x8291f424 = 10000, 0x8291f428 / 0x8291f42c = 10000.001 / 9999.999, 0x8291f430 = 15000, 0x8291f434 = 15000.001, 0x8291f438 = 14999.999, 0x8291f44c = 15000, 0x8291f454 = 25000, 0x8292be5c / 0x8292be60 = 25000. (Older text that put the cape "behind the body" in both passes was wrong.)

**C1. Cape draw (Draw `0x82260ff0`, step 4).** Not in swing B 3 / 4 (`0x82264d60`, `0x82264e88`): the cape part is drawn twice through part vt+0xd8 = `0x8225cb20` -> `0x823d6208` -> `0x823d5be8`, never through the normal draw: pass 0 at depth **9999.999** (behind the body) draws only the frame's cells whose **cell byte +0x0e (OPD cell record byte 14, "layer") == 0**; pass 1 at depth **10000.001 (in front of the body)** draws the cells with layer 1 and advances the anim (r7 = 1). Each pass is one composite: `0x823d64e0` builds (and caches by name) a texture of that layer's cells inside their bbox (`0x823d6368`, size rounded to even), drawn once as one quad with the part colour 0xffffff80, so overlapping cells of one layer blend once. Every cape (`mant`) frame has layer 0 and 1 cells (e.g. walk 67..74 "01", kiss 113 / 114 "0001", die 253..256 "001"); body cells are layer 2, the staff layer 8. In swing B 3 / 4 the cape is drawn normally (per cell, alpha 0x80 each) at 9999.999. Godot: bake each cape frame as two images (layer 0 / layer 1 cells), two sprites at alpha 0x80: layer 0 behind the body, layer 1 in front; in swing B 3 / 4 one sprite of all cells behind (per-cell alpha: draw cells separately or a CanvasGroup-free sprite set).

**C2. Death draw (state `0x82265478`, step 4).** Body, cape and statue are drawn as 1 x 1 vertex grids (part vt+0x14 = `0x8225c920` -> `0x823d4ef8`, deferred quads, vertex stride 0x28: top verts y +0x04 / +0x2c, v +0x24 / +0x4c; bottom y +0x54 / +0x7c, v +0x74 / +0x9c; D3D y-up): **body wipe** k = clamp(t / 3, 0, 1) (`0x821df680` = 1/3): top edge moved down by k x height, top v = k (the image is cut away from the top, not squashed); **cape wipe** k = clamp((t - 1.2) x 0.952381, 0, 1) (`0x821c0710`, `0x821e019c` = 1/1.05: 1.2 .. 2.25 s); **statue reveal** (`+0xf43c`, frame 1 "wall hontai") k = clamp(`+0xf4c0` / 3, 0, 1), `+0xf4c0` = -1 at the state entry, += dt (stops at 4 s): bottom edge at top + k x height, bottom v = k (revealed from the top down, t = 1 .. 4 s); then the wall (`+0xf438`, frame 0) normally. Wall objects: layer 2, depths 15000 (wall) / 15000.001 (statue); frame part f8[0] (frame 2) 14999.999, hidden. In `0x82265ca0` / `0x82265d68` only the scatter cells are drawn (C5).

**C3. Die2 sparkles (`0x82265148`, step 7; replaces the "wall chips").** Every 0.1 s for 1.05 s: effect `0x82233840` (p_asyu) with **OPD anim 4 or 5** (`kirakira`, looping; not frames 4 / 5), at P + (frand(-25, 25), frand(-40, 0)), velocity 0, **acceleration (0, -300)** (`0x821d82c0`; not a velocity), life **0.7 s with alpha 1 -> 0** (`0x822338e0` mode 1), layer 2, depth 15000. At 1.05 s both parts freeze, the statue is shown.

**C4. Strips (`0x82265478` t < 3 s -> class `0x82266de8`, vtable 0x821e1dd0, update `0x822670a0`).** Accumulator `+0xf4bc`: every 0.02 s one strip: k = clamp(1 - t / 3, 0, 1); rows A (`0x821dd850`, 12 B {a, b, thr}: (-5, -20, 0.2), (0, -25, 0.4), (10, -20, 0.5), (7, -10, 0.75), (10, -5, 1)) and B (`0x821dd88c`: (0, -10, 0.2), (30, -30, 0.7), (0, -20, 1)): per spawn the row index (`+0xf4c8` / `+0xf4cc`) steps once when its thr < t / 3; wA = frand(a, b) of row A, wB of row B; **start A = (P.x + f wA, P.y - 56 k)**, **end B = (S.x + s wB, S.y - 80 k)** (S = statue point, s = +1 when the statue part's flip is set else -1); velocity v0 = (frand(-400, 400), frand(-400, 0)); the strip = p_asyu **anim 4 / 5** (looping), layer 5, depth 15001.001; acceleration **a = 2 (B - A - v0)** (`0x821f8ab0` = 1, `0x821f8940` = 2), so with `pos += v dt; v += a dt` it reaches B after 1 s; life 1.0 s (`+0x94`). On its first update and at its end: p_com00 sparkle `0x822501b0` (FRAME 86 + rand(0, 2), layer 5, depth strip - 1, life 0.4 s, scale 0.1 -> frand(0.9, 1.1) linear, colour 0xdddd00dd, random rotation frand(-2 pi, 2 pi), from 0.2 s alpha x (1 - (t - 0.2) / 0.2) per update (compounding, as written)). So sparks flow from her wipe line into the statue. Visual only (rule 9: no box).

**C5. Wall break and scatter (t = 5.5 s and `0x82265ca0` / `0x82265d68`, step 7; replaces the frame-252 stand-in).** At 5.5 s: body hidden, `+0x125` = 0, her point = **the wall point**, f8[0] (**frame 2 "wall hahen", the cracked wall, 34 cells**) shown at the wall point, wall + statue hidden; every cell i is registered by `0x82247d00` (record 0x3c B at +0x260: centre = part point + cell centre offset, angle 0, spin 0, velocity 0, collide byte 1, bounce 0, alpha 255; `+0x24c` = 1 blocks later calls); per cell one **chip** `0x822673d0` (vtable 0x821e1e18, update `0x82267540`): p_asyu FRAME 3 + rand(0, 3) (wall chips 3..6), at the cell centre, scale frand(0.3, 0.7), velocity (frand(-20, 20), 0), gravity (0, 350) (`0x821dc8dc`), angle frand(-3, 3), spin frand(-3, 3) rad/s, layer 3, depth 15000.001 + 34 x 0.001; first update one p_com00 smoke `0x8222dd18` {start scale frand(0.6, 1), end frand(0.8, 1.2), life frand(1.8, 2.2), colour 0xdd990090, rise frand(20, 40), type 2, depth 65535}; removed on a solid tile (`0x823c31d8`). `0x82265ca0`: SE_GM_KABE_KOWARERU, 1.0 s. `0x82265d68`: every 0.05 s the next cell of **table `0x821dd7a8` = 0..9, 32, 33, 10..31** gets velocity (frand(-25, 25), 0) and spin frand(-2 pi, 2 pi); every released cell vy += 400 dt; the generic mover `0x82259fe8` does pos += v dt, angle += spin dt (wrapped), stops a cell on a solid tile (bounce 0). After the 34th: t counts, alpha of all = 255 (1 - t / 3), removed at 3 s. Cells drawn rotated about their centres, depth part + i x 0.001.

**C6. Heart (`0x824fba78`, vtable 0x821ed7d0, step 6; corrections).** The wave creates all hearts when it starts (charm 1), hidden and held; target point = wave `+0x178` (fan A: P + (20 f, 20); then `+0x178`.x -= 4 x 18 f, fan B: P + (-52 f, 20)); spawn = the wave point W = P + (2 f, -45). Wait `0x824fc0b8`; release (wave timers 0.7 / n) -> **grow `0x824fc160`**: SE 0x136, **scale = 5 t** (vt+0x50; not alpha), v = dir x 800 (`0x821d64c4`), v += dir x (-4000) dt (`0x821e0054`); at 0.2 s: pos = start + dir x (800 x 0.2 - 0.5 x 4000 x 0.04) = **start + 80 dir**, v = 0, scale 1 -> **pause `0x824fc6c0`** 0.1 s at rest -> **fly `0x824fc738`**: entry dir = normalize(target - pos), **SE 0x137 per heart here** (`0x82250ad8`); v += dir x 1000 dt, |v| capped 600; catch query with frame 16's box 0 at pos + v dt (`0x823c5098`, 0x40000002); the heart **does not end on a catch or a hit** (vt+0x80 / 0x84 empty). **End** (vt+0x6c `0x824fbff0`, fly state only): when (W.x - x) x vx < 0 (past the spawn x, moving outward), or when the owner (Asyu) handle is gone (`0x824fbec0`): end state `0x824fcfe8` = 5 p_asyu anim 4 / 5 sparkles (anim start time frand(0, 0.13), velocity (v + frand(-0.3 |v|, 0.3 |v|) per axis) x 0.5, acceleration = -velocity, life 0.5 s alpha fade, layer 5, depth 25000 + i x 0.001), SE 0x16, removed. So the hearts burst 80 px out, fly back across her and burst as they pass her x. No 3 s life, no tile end (the INFERRED values are wrong). Depth 25000, layer 5. Rule 9: no (flags 0x40000022).

**C7. Catch objects (`0x82262ee0`).** (a) `0x8225e028` (vtable 0x821e1ba4, 0x9c B, update `0x8225e178`) is the **charm input controller**, not a visual (no draw slot): it picks the nearest other live player in her area (`0x8225ece0`) and writes the held player's input words `+0x940` / `+0x944` (walk toward / jump (0x10) / attack bits via `0x8225e590` / `0x8225e910` / `0x8225ec10`, waits frand(0.2, 0.6) s between moves, 30 % the second mode); with no other player (solo) the state never runs and the input stays 0 (CONFIRMED: the catch zeroes `+0x940` / `+0x944`). Full co-op behaviour unread in detail (roadmap, M5). (b) the visual is **`0x82266a00`** (vtable 0x821e1d88, update `0x82266b30`): p_asyu **anim 3** (small heart, looping) at the player point + (0, -32), layer 5, depth 25000, follows the player; spawns sparkles (anim 4 / 5 at its point + frand(-10, 10) per axis, acceleration (0, -300), life 0.7 s alpha fade, depth 24999) at an interval lerp(0.03, 0.8, age / life); life = hold time + 5.96 s, freed when the hold ends. The Godot heart marker is replaced by this.

**C8. Built 2026-11-09 (Sonnet):** `AsyuHeart` (C6), `AsyuCharm` (C7b), `AsyuFx` (kirakira `0x82233840` with p_asyu anims 4 / 5; p_com00 sparkle `0x822501b0` as `AsyuFx.ComSpark`), `EnemyAsyu` death (`_kira`, `_grids` / `_wipe`, `_strip`, `_break_wall` / `_chip_at` / `_release_cell`, `RELEASE` = table `0x821dd7a8`) and cape (`cape0` / `cape1`, `_cape_layers`); `FxSprite.spawn_from` (any OPD's anim as a p_com00-style effect object); the bake: `opdinfo.mjs` reads the part layer (record byte 14: body 2, cape 0 / 1, wall cells 3, staff 8), `opd2godot.mjs --layer-split` writes `NNN_l0.png` / `NNN_l1.png` for frames with both layers, `enemies2godot.mjs` bakes `boss_asyu` with `--layer-split --part-pngs 2`. Tests in `asyu_exe_test` (cape passes, heart scale / 80 px / pause / target / end x / 5 sparkles / keeps flying after a catch, charm effect, die2, wipe, reveal, strip lands on B, wall break 34 + 34, release order, chain 12.58 s).

**C9. Godot gaps (~99 %, not exe gaps):** (a) swing B 3 / 4 draws the cape per cell at alpha 0x80 in the exe; Godot draws the flattened frame at 0x80, so overlapping cells blend once there (the layer passes outside the swing are composites in the exe too: exact); (b) a heart still waiting for the wave's release when Astarte is removed frees itself (the wave dies with her; the exe's wave teardown is INFERRED); (c) `rand(0, n)` read as inclusive (chip frames 3..6, sparkle frames 86..88), as the frame names "wall hahen" 3..6 suggest; (d) the cell mover stops a cell when its centre enters a solid tile (`0x82259fe8`'s probe point INFERRED as the centre); (e) D4 timing read as "34 releases (1.7 s), then the 3 s fade clock", total chain 12.58 s.

**C10. Hearts: the fan build flies them on a Bezier curve out and back to a point by her (exe: 80 px burst, pause, homing fly, burst past her x); the fan pops 9 per fan 0.1 s apart (exe 7 + 3 at 0.7 / n s). Death: the fan sends particles from her into the statue (like the strips) in 6 bursts 0.05 s apart, shows the statue in 6 stepped pictures 1 s apart and breaks the stone wall 3 s later (exe: continuous top-down wipe / reveal over 3 s, strips every 0.02 s for 3 s, the break at 5.5 s). No cape layers in the fan build. The exe values stand.

## Routines (checklist, not checked yet)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe asyu ` (2026-10-31). Every row is still **not checked**: set each to FAITHFUL (read + replicated + tested) / INFERRED (built, name the guessed part) / NOT BUILT (why), add the Godot function, and record what was tried in ENEMY_ROUTINES.md.

Generated by `tools/enemy_routines.mjs asyu`: class `asyu`, factory 0x8225fab0, ctor 0x8225f5e0, vtable 0x821e1cd8 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x8225fa58 | 0x54 | `EnemyAsyu` | FAITHFUL (Godot frees) |
| +0x8 | Load (sprites, sound groups) | 0x8225fd98 | 0x180 | `EnemyAsyu` | FAITHFUL `setup` (two sprite parts, walls) |
| +0xc | Free | 0x8225fca0 | 0xf8 | `EnemyAsyu` | FAITHFUL `_exit_tree` / `release_all` |
| +0x10 | Driver (first frame: stats + Init; boxes) | 0x82260328 | 0x40 | `EnemyAsyu` | FAITHFUL `_init_state`, `release_all` when petrified |
| +0x1c | Tick (ailments, Think, gravity) | 0x82260d70 | 0x60 | `EnemyAsyu` | FAITHFUL (base tick) |
| +0x24 | Draw | 0x82260ff0 | 0x920 | `EnemyAsyu` | FAITHFUL `_cape_layers`, `_grids` / `_wipe`, cells (Stage C1 / C2 / C5) |
| +0x30 | Hit received | 0x82261958 | 0x6c | `EnemyAsyu.hittable_by` | FAITHFUL (2026-11-15: owner player's room == her room at (x, y - 16); weapons, shots, familiars) |
| +0x4c | Set.dat param | 0x82261910 | ~0x44 | `EnemyAsyu` | FAITHFUL `param`, `hold_s` |
| +0x54 | slot 54 | 0x82260320 | jump to 0x82240b30 | `EnemyAsyu` | FAITHFUL (base) |
| +0x58 | Death request | 0x82260f50 | ~0xa0 | `EnemyAsyu` | FAITHFUL `_on_death` |
| +0x68 | Init | 0x8225ff18 | 0x404 | `EnemyAsyu` | FAITHFUL `_init_state` |
| +0x6c | Aux update (shots, parts) | 0x82260368 | 0x5a0 | `EnemyAsyu` | FAITHFUL `_wave_*`, `_whirl*`, `_triangle`, `_held_update` |
| +0x70 | Think | 0x82260cc8 | 0xa4 | `EnemyAsyu` | FAITHFUL `_think` |
| +0x74 | Move | 0x82316cc8 | 0xc8 | `EnemyAsyu` | FAITHFUL (base Move) |
| +0x84 | Damaged but alive | 0x82260dd0 | 0xdc | `EnemyAsyu` | FAITHFUL `_on_hit_alive` |
| +0x88 | OnDeath | 0x82260eb0 | 0x9c | `EnemyAsyu` | FAITHFUL `_on_death` |
| +0x9c | Register boxes | 0x82267720 | 0xb6c | `EnemyAsyu` | FAITHFUL `hurt_boxes` / `contact_boxes` |
| +0xa4 | slot a4 | 0x82266050 | 0x170 | `EnemyAsyu` | NOT BUILT (online slot, unread) |

**Status of the class-private functions (2026-11-04):** FAITHFUL = read and built in `enemy_asyu.gd`: all state functions `0x82262378..0x82264f50` (`_s_*`), picker `0x82261f98` (`_pick`), area / target helpers `0x822661c0..0x82266820`, walk probe `0x822664a0` (`_blocked_ahead`), catch `0x82262dc0 / 0x82262ee0` (`catch_player`), held list `0x82263140` (`_held_update`), release `0x82263490`, chase pick `0x82263b30` (`_chase_pick`), death `0x82265008..0x82265d68` (`_s_death`). strips `0x82266de8` (`_strip`), chips `0x822673d0` (`_chip_at`), charm effect `0x82266a00` (`AsyuCharm`), kirakira `0x82233840` (`AsyuFx.kira`). INFERRED / NOT BUILT: `0x82263858` (player events 0x46 / 0x47), `0x82263db8` (online grab 3), the charm input controller `0x8225e028` in co-op (M5). Child classes: `0x824fb160` wave + `0x824fba78` heart (`AsyuHeart`, Stage C6), `0x82500728` + `0x82500cc0` whirl (`AsyuWhirl`), `0x82501960` triangle spawner (`AsyuTriangle` over `CharlotteDeltaSpark`).

Class-private functions reached from the slots (74):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x8225fa58 | 0x54 | +0x0 | 0x8225fb00 |  |
| 0x8225fb00 | 0x1a0 | +0x0 | 0x82263490 |  |
| 0x8225fca0 | 0xf8 | +0xc | 0x82263490 |  |
| 0x8225fd98 | 0x180 | +0x8 | 0x82262378 |  |
| 0x8225ff18 | 0x404 | +0x68 | 0x82261e40 0x82261f40 |  |
| 0x82260320 | jump to 0x82240b30 | +0x54 |  |  |
| 0x82260328 | 0x40 | +0x10 | 0x82263490 |  |
| 0x82260368 | 0x5a0 | +0x6c | 0x824fb160 0x82500728 0x82263140 0x82263490 0x82260908 |  |
| 0x82260908 | 0x3c0 | +0x6c | 0x82261e40 0x822626c8 0x822624b8 0x822625d0 0x82262798 0x82262a30 ... |  |
| 0x82260cc8 | 0xa4 | +0x70 |  |  |
| 0x82260d70 | 0x60 | +0x1c |  |  |
| 0x82260dd0 | 0xdc | +0x84 | 0x822626c8 0x82262798 0x82262878 |  |
| 0x82260eb0 | 0x9c | +0x88 | 0x82261d20 |  |
| 0x82260f50 | ~0xa0 | +0x58 | 0x82265008 0x82265148 0x82265478 0x82265ca0 0x82265d68 |  |
| 0x82260ff0 | 0x920 | +0x24 | 0x82265478 0x82265ca0 0x82265d68 0x82264d60 0x82264e88 |  |
| 0x82261910 | ~0x44 | +0x4c |  |  |
| 0x82261958 | 0x6c | +0x30 | 0x822619c8 |  |
| 0x822619c8 | 0xb4 | +0x30 | 0x822667b0 |  |
| 0x82261d20 | 0x11c | +0x88 |  |  |
| 0x82261e40 | 0xfc | +0x68 |  |  |
| 0x82261f40 | 0x58 | +0x68 |  |  |
| 0x82261f98 | 0x3e0 | +0x84 | 0x82266630 0x822663c8 0x82266250 0x822661c0 0x82266318 0x82261d20 ... |  |
| 0x82262378 | 0xd8 | +0x8 |  |  |
| 0x822624b8 | 0x118 | +0x6c | 0x82261f40 0x82266820 0x82266250 0x82261d20 0x822625d0 0x82262798 |  |
| 0x822625d0 | 0xf4 | +0x6c | 0x82261f40 0x822626c8 |  |
| 0x822626c8 | 0xd0 | +0x84 | 0x82261f40 0x82266820 0x82266250 0x82261f98 |  |
| 0x82262798 | 0xdc | +0x84 | 0x82261f40 0x822624b8 |  |
| 0x82262878 | 0x1b8 | +0x84 | 0x82261f40 0x822664a0 0x82262a30 0x822626c8 |  |
| 0x82262a30 | 0x11c | +0x6c | 0x82261f40 0x82261e40 0x822626c8 |  |
| 0x82262b50 | 0xe4 | +0x6c | 0x82261f40 0x82262c38 |  |
| 0x82262c38 | 0xcc | +0x6c | 0x82261f40 0x82262d08 |  |
| 0x82262d08 | 0xb8 | +0x6c | 0x82261f40 0x82263690 |  |
| 0x82263140 | 0x350 | +0x6c |  |  |
| 0x82263490 | 0x1fc | +0xc |  |  |
| 0x82263690 | 0xfc | +0x6c | 0x82261f40 0x82263790 0x822626c8 |  |
| 0x82263790 | 0xc8 | +0x6c | 0x82261f40 0x82263858 0x82263a70 |  |
| 0x82263858 | 0x214 | +0x6c |  |  |
| 0x82263a70 | 0xbc | +0x6c | 0x82261f40 0x82263b30 0x82263db8 |  |
| 0x82263b30 | 0x284 | +0x6c | 0x822667b0 0x822626c8 0x82263f08 0x82264be0 0x82262878 0x82262a30 |  |
| 0x82263db8 | 0x14c | +0x6c | 0x82261f40 0x822626c8 |  |
| 0x82263f08 | 0xc4 | +0x6c | 0x82261f40 0x82263fd0 |  |
| 0x82263fd0 | 0x374 | +0x6c | 0x82261f40 0x82264348 |  |
| 0x82264348 | 0x280 | +0x6c | 0x82261f40 0x822645c8 |  |
| 0x822645c8 | 0x1a0 | +0x6c | 0x82264768 |  |
| 0x82264768 | 0xe8 | +0x6c | 0x82261f40 0x822626c8 |  |
| 0x82264850 | 0xa4 | +0x6c | 0x82261f40 0x822648f8 |  |
| 0x822648f8 | 0x12c | +0x6c | 0x82261f40 |  |
| 0x82264be0 | 0xc4 | +0x6c | 0x82261f40 0x82264ca8 |  |
| 0x82264ca8 | 0xb8 | +0x6c | 0x82261f40 0x82264d60 |  |
| 0x82264d60 | 0x124 | +0x24 | 0x82261f40 0x82264e88 |  |
| 0x82264e88 | 0xc8 | +0x24 | 0x82261f40 0x82264f50 |  |
| 0x82264f50 | 0xb8 | +0x24 | 0x82261f40 0x822626c8 |  |
| 0x82265008 | 0x13c | +0x58 | 0x82261f40 0x82265148 |  |
| 0x82265148 | 0x330 | +0x58 | 0x82261f40 0x82265478 |  |
| 0x82265478 | 0x828 | +0x24 | 0x82266de8 0x822673d0 0x82265ca0 |  |
| 0x82265ca0 | 0xc8 | +0x24 | 0x82265d68 |  |
| 0x82265d68 | 0x2e4 | +0x24 |  |  |
| 0x82266050 | 0x170 | +0xa4 |  |  |
| 0x822661c0 | 0x90 | +0x84 |  |  |
| 0x82266250 | 0xc8 | +0x84 | 0x822661c0 |  |
| 0x82266318 | 0xac | +0x84 | 0x822661c0 |  |
| 0x822663c8 | 0xd4 | +0x84 |  |  |
| 0x822664a0 | 0x190 | +0x84 |  |  |
| 0x82266630 | 0x17c | +0x84 | 0x822667b0 |  |
| 0x822667b0 | 0x70 | +0x30 |  |  |
| 0x82266820 | 0x1dc | +0x84 | 0x822667b0 |  |
| 0x82266de8 | 0x2b8 | +0x24 |  |  |
| 0x822673d0 | 0x16c | +0x24 |  |  |
| 0x82267720 | 0xb6c | +0x9c | 0x82264e88 |  |
| 0x82316cc8 | 0xc8 | +0x74 |  |  |
| 0x824fb160 | 0x1b8 | +0x6c | 0x824fb950 |  |
| 0x824fb950 | 0x9c | +0x6c |  |  |
| 0x82500728 | 0xb4 | +0x6c | 0x82500b10 |  |
| 0x82500b10 | 0x9c | +0x6c |  |  |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e10ac | ref | 0x82250650 0x82382ed8 0x823c6648 | +4 0x823c65b0, +c 0x82239208 | 0x82267720 | ;  | |
| 0x821e10c0 | ref | 0x82382ed8 0x823c6648 0x8244b4a8 | +4 0x823c6610, +8 0x823c6648, +c 0x823c66d8, +10 0x823c67e8 | 0x82267720 | ;  | |
| 0x821e1dd0 | ctor | 0x82266de8 | +c 0x822670a0 | 0x82266de8 | ;  | |
| 0x821e1e18 | ctor | 0x822673d0 | +c 0x82267540 | 0x822673d0 | ;  | |
| 0x821ed740 | ctor | 0x824fb160 0x824fb370 | +0 0x824fb318, +64 0x824fb3e0, +68 0x824fb8b0 | 0x824fb160 | ;  | |
| 0x821ed990 | ctor | 0x82500728 0x82500838 | +0 0x825007e0, +64 0x825008a8 | 0x82500728 | ;  | |

Shared helpers called (not walked; most-used first):

0x825993b0(14) 0x825c09a8(11) 0x823c3150(9) 0x825c0958(7) 0x82448730(7) 0x824d3cb8(6) 0x8245cd58(6) 0x825fc588(5) 0x8243f6d0(5) 0x82872dfc(5) 0x82872dec(5) 0x82242798(3) 0x822328e8(3) 0x82453960(3) 0x82441b00(3) 0x82441f48(3) 0x8225bf20(2) 0x82232ab0(2) 0x822329c8(2) 0x82247d00(2) 0x82233840(2) 0x82481d60(2) 0x823149a0(2) 0x82440f20(2) 0x825c07c8(2) 0x82240b88(1) 0x825910f0(1) 0x82242600(1) 0x82242c88(1) 0x8223f810(1) 0x82242490(1) 0x82240cb0(1) 0x822417e0(1) 0x82246df0(1) 0x82243b90(1) 0x823c2d80(1) 0x822d2870(1) 0x82501960(1) 0x822400e0(1) 0x82247990(1)

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- own (`+0xf378` = 1): aux `0x82260368` writes P + (0, -32) (`0x821f8d20`) (CONFIRMED); built AIM-2 (`enemy_aim_box_test`). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".
