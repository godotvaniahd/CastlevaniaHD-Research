# Thunderbolt (Charlotte spell 13)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 13 | Thunderbolt | 15 | 8/48 | 15 | `0x8248c930` -> `0x824fd480` (0x3d8) | **built** (3c, log) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 13 | Thunderbolt | `821ed868` | wrapper `0x8248c930`: cast point + (?, -5); `0x824fd480` (0x3d8, sprite name at `0x821ed860`, speed field 100 `0x821c4464`), update `0x824fd988` (1604 B): 6 states with anims 0 / 1 / 2 on two parts, 20 bolt segments of 0x1c bytes rebuilt by `0x824fdfd0`, cue 0x81 at the start and 0x7f every 10 frames; the duration field `+0x3cc` comes from the sprite setup (`0x824fd638`, not read) - **built** from V's log `charl_rest`, section 3c |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 13 Thunderbolt | `0x824fd480`, update `0x824fd988` | `CharlotteThunderbolt` | F from V's log + code; bolt segments N |

## Facts (verbatim)
- **Thunderbolt** (`CharlotteThunderbolt`, `p_ram05`): at cast point + (35 dir, -5), fixed in place (does not follow). State 1 = anim 0 (frames 0..6, 18 ticks, no box; cue 0x81) -> MEASURED: moves 18 frames after the spawn. State 3 = anim 1 (the ball, frame boxes 44 x 44): speed from 100 (`0x821c4464`) minus `100 / (2 x duration)` per s, **duration +0x3cc = 0.1 x type + 0.5** (`0x821037d8`; MEASURED 100 -> 48.3 px/s in 31 frames = 100 / s^2 at level 1), cue 0x7f every 10 frames. State 4 = anim 2 (no box): speed x 30 dt per frame (MEASURED halving), alpha fade, removed (MEASURED 5 frames). **Life 55 frames (0.92 s), travel 40.5 px** in all 3 casts (air the same). Then open: the 20 trailing bolt segments (+0x164, 0x1c bytes, `0x824fdfd0`); CONFIRMED since as the echoes. **Read 2026-11-18 ("Exe read" below):** the "segments" are up to 6 expanding additive halo copies of the ball frame drawn on the ball (they carry the 44 x 44 box too), both ball parts are additive at alpha 204, the setup runs twice (SE 0x81 twice), it pierces enemies and ends on a breakable shot.

## Exe read (Opus 2026-11-18; CONFIRMED from the decompile + listing unless tagged)
Routines (vtable `0x821ed868`): ctor `0x824fd480` (0x3d8 B), dtor slot 0 `0x824fd5e0`, sprite setup slot 2 `0x824fd638`, step slot 7 = the shared shot step `0x824823a0`, draw slot 9 = the shared draw `0x824827f0`, after-hit slot 12 `0x824fe3b8`, init slot 24 `0x824fd7c0`, update slot 26 `0x824fd988`, tile slot 27 (vt+0x6c) `0x824fe388`, region slot 30 = the shared frame-box region `0x824844b8`, contact slot 33 (vt+0x84) `0x824fe418` (listing; no .pdata entry); echo update `0x824fdfd0`.
- **Spawn** (wrapper `0x8248c930`): point = cast point + (35 d, -5) (`0x821d8ecc` = 35, `0x821f9130` = -5; d = -1 for facing flag 1), direction `+0x394` = (d, 0), start `+0x39c` = the point; `+0x9e` = type (level - 1); speed `+0x3b0` = 100 (`0x821c4464`); an enemy owner sets the hold byte `+0x3d4` (enemies/thdm.md).
- **Setup** (slot 2): two anim parts of `data/opd/skill/ram/p_ram05.opd` (anim 0 and anim 1, both hidden) and 20 static frame parts (frame 0x12, hidden); **duration `+0x3cc` = 0.1 x type + 0.5**; flags = builder(8, 13) = 0x80000402 (CH-F1), power `+0x110` = `0x82533878(8, 13, owner, type)`, re-hit `+0x114` = 15 / 59.94 s.
- **Init** (slot 24): every part's sprite `+0x8c` = 1 = **additive blend**, colour white **alpha 204** (0xcc), depth `+0x3c8` + 0.001 x id.
- **States 0 and 1** (the common block after the switch): state 0 sets `+0x3d5` = 1 (and returns while held: enemy owner only); then both anim parts are shown, deceleration `+0x3b4` = 100 / (2 x duration), pos = start, **both anim parts play anim 0** (`0x8225cec0`: restart, loop flag 1), anim part 1 gets **scale 1.1** (`0x821c4a90`), static part 1 alpha 153 (overwritten later), **SE 0x81** at pos, state += 1. A player cast is in state 0 on its first update, so the block runs twice (frames 1 and 2: anim 0 restarted, SE 0x81 played twice); the Thunder Demon's held bolt runs it once at the release.
- **State 2** (appear): timer `+0x3c4` += dt; waits until part 0's anim flag `+0x4a` clears (set by the anim start; the log: anim 0 = 18 ticks) **and** the timer > 0.1 s, then both anim parts play **anim 1** (the ball), timer 0, state 3.
- **State 3** (flight): velocity `+0x44` = direction x speed (the speed before this frame's step), then speed -= `+0x3b4` x dt, clamped at 0; timer += dt; **SE 0x7f** when int(timer x 60) % 10 == 0; part 0's flag clear and timer > 0.1 -> `+0x3ac` += 1; **`+0x3ac` > 1 and timer > duration -> both anim parts play anim 2, timer 0, state 4**. Echo counter `+0x3a8` += 1, back to 0 when > 20; then the echoes (below). Movement by the shared step (no tile blocking: `+0x15e` = 0, the base tile test never runs).
- **State 4** (end): velocity = direction x speed, speed x= 30 dt (half per frame at 60 fps); running echoes keep updating (no restarts); **alpha = max(0, 204 - f)** on both anim parts, f += 960 x dt (`0x821c2098` = 204, `0x821038a0` = 960); timer += dt; part 0's flag clear and timer > 0.1 -> state 5 = removed (`+0x17`). **Length read 2026-11-19 (pass 2, below): 13 frames** (anim 2's first loop), not the log's 5.
- **Echoes** (`0x824fdfd0`, 0x1c-byte records from `+0x164`, static parts `+0xc8`): each flight frame, for i = 0 .. 19: echo i is (re)started or stepped when 4 i <= counter or it is running; a finished one (state 2) restarts. With the counter 1..20 cycling only **echoes 0..5** ever run. Start: frame = the ball's current frame (part 0) if it is 7..14, else 7; scale 1; fade 0; grow `+0x178` = 0.0666. Step: scale += 0.0666, fade += 478.2 x (1/60), **alpha = max(0, 127.5 - fade)**, shown; alpha 0 -> hidden, finished (16 frames: scale 1 -> 2.07). The record also gets a point (pos + velocity / 60 + direction x 5), but the shared draw puts every part at the object point (`+0x10d` = 1), so **the echoes draw centred on the ball**: an expanding additive halo of the ball frame.
- **Boxes** (slot 30 = `0x824844b8`): every shown part registers every box of its current OPD frame at its position, **unscaled** (`+0x15a` = 0 -> `0x823d34e0`): p_ram05 frames 7..14 carry one 44 x 44 box centred on the pivot, so the box is 44 x 44 on the ball while anim 1 plays (both anim parts), while anim 2 shows frames 14 / 13 (its steps 3 / 4) and while an echo (frames 7..14) is visible, i.e. into state 4. **Settled 2026-11-19 (pass 2, below): the state-4 boxes exist** (no gate in the region pass); the log's missing box is a log gap. All boxes share the object's id (one 15 f re-hit timer).
- **Contacts**: the after-hit filter `0x8224fdd0` (owner id, 1, 0) passes ~~only players, shots (type 8), weapon objects and~~ only region flag 0x10 (corrected 2026-11-23, listing `0x8224ff54`: the player / shot / weapon test needs p5, which is 0 here; a flag-8 region fails because p4 = 1), so **it pierces enemies, candles and breakable enemy shots**; in state 3 a guard region runs vt+0x84: velocity.x x -0.5, state 4 (the end). Tile vt+0x6c (types 2 / 3 in state 3 -> state 4) is never called by the base (`+0x15e` = 0).
- **Sounds**: SE 0x81 twice at the start (frames 1 / 2), SE 0x7f every 10 flight frames.
- **Edge cases**: no owner link after the spawn (lives on when Charlotte is hit or dies); parts are its own (freed with it); the Thunder Demon variant holds in state 0 (thdm.md).

## Tick-box notes (source copy)
- Log-built (6, 12, 13, 21): [x] 1 [x] 2 [x] 3 [x] 4 [~] 5 (MEASURED paths; Ghost Chaser spline, Piercing Beam reach target, Ice Fang level dependence then INFERRED, all re-read from the exe 2026-11-17..19 since (charlotte.md tick-box copy); V recordings in roadmap Questions) [~] 6 [x] 7 [~] 8 [~] 9 [~] 10 [x] 11 [x] 12 test yes, render `charlotte_spells_render` (all spells, 2026-11-19).

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 13 (FACTS "Attack-info builder"): o0c 32, o08 200 -> **0x80000402**, knock |o08| = 200. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

## Exe read, pass 2 (Opus 2026-11-19): end-state length and state-4 boxes (CONFIRMED code)
- **What `+0x4a` is**: the anim part's "still running" byte, written **by the part draw**, not by the update: the draw slots (`0x8225c688` / `0x8225c7d8` / `0x8225cc08` / `0x8225cd88`) store the return of `0x823d31c8`, which advances the anim clock `0x823d3330`: `+0x68` += speed `+0x20` x dt; length L = (anim ticks + `+0xa8` - 1) x (1 / 59.94) (`0x821d4848`; `+0xa8` = 0, `0x823d71f8`); a looping anim wraps and returns 0 **on the wrap frame only**, a one-shot clamps and returns 0 from then on. The play call `0x8225cec0(0.0, part, anim, loop 1, 0, 1)` sets `+0x4a` = 1 and the clock to 0. Thunderbolt plays every anim **looping** (fourth argument 1), so `+0x4a` = 0 marks the end of each loop.
- **State 4 length**: p_ram05 anim 2 = 7 steps x 2 ticks = 14 ticks -> L = 13 / 59.94 s = 0.2169 s; the 13th draw after the switch wraps the clock, the next update sees `+0x4a` = 0 with timer > 0.1 s -> state 5 (removed). So the end state lasts **13 frames** (0.217 s), and the alpha fade 204 - 960 t reaches 0 at 0.2125 s, the same moment (the fade is timed to the anim). CORRECTS the MEASURED 5 frames (V's log `charl_rest` listed the object for 5 frames; the code has no path that removes it earlier: probably a sampling gap of the log tool).
- Same rule elsewhere: state 2 waits for anim 0's first loop (17 ticks of 18 -> 0.284 s; the log's 18 ticks agree) and state 3 counts anim 1 loops (`+0x3ac`; 20 ticks, L = 19 / 59.94 s) as read in pass 1.
- **State-4 boxes exist** (CONFIRMED code; was "code reading, not verified"): the region pass slot 30 `0x824844b8` registers the boxes of every **shown** part (part vt+0x24 visible, or `+0x159` forced) with no state, alpha or flag gate; nothing in state 4 hides the parts or clears the region. Anim 2 shows frames 15, 16, 14, 13, 17, 18, 19 (2 ticks each): frames 14 / 13 carry the 44 x 44 box -> the ball has a box during **state-4 frames 4..7**; every echo started in state 3 keeps its frame 7..14 box until it hides (alpha 0 after 16 frames). V's log saw none: the log did not list echo / end boxes (log gap).

Fix items, pass 2 (`godot/characters/charlotte/attacks/charlotte_thunderbolt.gd`):
- **TB-1b**: the end state lasts until anim 2 has played 13 ticks (13 frames at 59.94 fps, 0.2169 s) and the state timer > 0.1 s, then the object is freed (replaces the MEASURED 5 frames).
- **TB-4b**: keep the 44 x 44 boxes in the end state (anim-2 frames 14 / 13 = end-state frames 4..7, and every visible echo); retag CONFIRMED (drop the INFERRED tag of TB-4).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x824fe3b8`: filter p4 1, p5 0). Godot: CC-CH-4; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing. (read 2026-11-18; end-state length read 2026-11-19: 13 frames, TB-1b; build pending)
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects. (read 2026-11-18: frame boxes 44 x 44 of every shown part, pierces, breakable shot ends it; build TB-4 / TB-5 pending)
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. (read 2026-11-18: additive parts, halo echoes; build TB-2 / TB-3 pending)
- [x] 9. Sounds: every SE / voice with its trigger. (SE 0x81 x 2, 0x7f every 10 frames; TB-1)
- [x] 10. Edge cases: hit or death mid-cast, petrify, co-op / N players, target loss. (2026-11-18: no owner link after the spawn)
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
