# Mimic (`mimi00`)

Enemy class from the exe's spawner table (factory `0x823358c0`, ctor `0x8223fbb0`, vtable `0x821e4748`; 44 slots, base `0x821e1500`). Source: patched `default.xex` 0.0.2.4 decompile (`re/xe_decompiled.c`: Init `0x82335978`, OnDeath `0x823364a0`, helpers `0x823365c0` / `0x823368b0` / `0x82336a30`, the chest `0x823a87a0`) and the `ppcd.py` + `vmx128.mjs` listing of the Think `0x82335ab0` (2026-11-07: Ghidra lost its switch, a `bdzf` chain at `0x82335b90`) and of the chest update `0x823a8f78`; constants from the PE. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md). Godot: `godot/enemies/mimic/enemy_mimic.gd`, test `tests/enemies/mimic_exe_test.gd`, render `tests/tools/mimi00_render.gd`.

> **Placement (CONFIRMED 2026-11-07):** no set.dat names `mimi00`: every **treasureBox of type 6** spawns one at its own point (chest init `0x823a87a0`: `0x8224c478("mimi00", chest x, snapped floor y, p1 != 0, 0, 0)`, handle `+0x160` while `+0x164` < 500). Type 6 chests: 00_03 x5, 00_04 x4, 00_07 x3, 00_08 x4, 00_09 x3, 00_10 x2, 00_11 x3 (normal and Hard). The earlier "not placed in any stage" and STAGES.md's "Hard set uses type 6 for the small ones" were wrong.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-07)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-07: spawned by its type 6 chest at the chest point with the chest's p1 as the facing flag; Init `0x82335978`: part vt+0xc0(0), first-frame drop `0x82243b08(this, 0x12)` (frame 18's box, bottom 0 = the feet; Godot `EXE_DROP` 0), flip from `+0x78`, body part **hidden**, anim 0 looped; placed in all seven stages above (`stage_enemies_probe`))
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-07, listing; section State machine)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02; one body part, pivot (0, 0); 2026-11-07: hidden until woken, death colour (255, 255, 255, int(255 (1 - t / len))))
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-02; the OPD frame boxes of the shown anim: none on anim 0 / 1, one on the walk / charge frames; power ATK 20; nothing while hidden)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): **no shots** (contact only)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-02; no particles, anim 4 + fade only)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-07: OnDeath `0x823364a0` unless in 7 / 8: air time 0, v 0, anim 4 once (forced), `+0xf3a8` = anim 4 length, SE 0xce, state 7; 7 fades the alpha and hides the part at the anim end -> 8)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-07: 0xcd `SE_EN_MIMIC_KAMITSUKI` each time OPD frame 18 starts showing (the reveal and every hop / charge cycle, flag `+0xf3b1`), 0xce `SE_EN_MIMIC_OUT` at the death; the chest's open SE 0x24 `SE_SYS_GET_TRESURE` (handler `0x823a9c20`) plays when its chest is opened)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-07)
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (2026-11-07: `mimi00_render.gd`, both facings: hidden, reveal, charge, brake, hop, death; 5 s after nothing left)
- [x] 12. Tests pass (2026-11-07; `mimic_exe_test` (incl. the 00_03 chest link), `chest_test`, all_enemy_sprites)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): BT-2, built 2026-12-04: Init `0x82335978` (`0x82243b08(18)`) on `exe_terrain`, own charge gravity (+300 dt) on top; `enemy_bt2_terrain_test`
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-11, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED items and what we ship: none open. Two stale tags fixed in this audit: the "INFERRED stand-in for the base collision `0x82243ea8`" (State machine, Routines) was replaced by the base terrain step on `exe_terrain` on 2026-12-04 (BT-2, step 13). Unchecked details only: whether the Mimic is ever seen to turn mid-hop in play (not seen in play). No INFERRED value.
  - [x] b. Cross-checked against the PS3 class `Mimic` (vtable map) and, because the ELF is unencrypted, the PS3 code itself (`tools/ppcdis.mjs game/ps3demo/elf/USRDIR/EBOOT.BIN <va> <n> 0x10000`): **agrees; no fix**. Own overrides vs Xenon vtable `0x821e4748` (Xenon N = PS3 N+1; five slots): 3 `Initialize` = +0x08 Load (jump `0x82347750`); 17 `ReceiveMessage(GameObjectMessage const*)` = +0x40 `0x82336590` (PS3 104 B, disassembled: `msg & 0x7fffffff == 521 (0x209)` and `+0xf3b0 == 0` -> `+0xf3b0 = 1`, else the base handler: the wake flag exactly as the doc); 27 `PostInitLoading` = +0x68 Init `0x82335978` (256 B vs 0x134 = 308); 29 `UpdateParallel` = +0x70 Think `0x82335ab0` (2572 vs 0x9f0 = 2544); 35 `OnDead` = +0x88 `0x823364a0` (296 vs 0xec = 236; disassembled: state `+0xf3a4` > 6 skips it (states 7 / 8 untouched), else anim 4 once, SE 206 = 0xce `0x25cd40`, `+0xf3ac` = 0, state = 7, as `_on_death`). Private `IsActive` (`+0xf3a4 != 0`, the chest's "Mimic state is not 0" test), `checkTurn` (364 vs 0x178 = 376) = `0x82336a30`, `checkTargetInRect(float x4)` (384 B = 0x180) = the wake box `0x823368b0`, `IsWalk` (580 vs 0x2ec = 748) = the path probe `0x823365c0`, `CreateObj` (128 B, disassembled: allocates 0xf3b4 bytes and clears the state fields `+0xf3a4` / `+0xf3a8` / `+0xf3ac` / `+0xf3b0` / `+0xf3b1`, the same field map as the doc). States are inlined in `UpdateParallel`. No `OnDamage` override, no shot / child class on PS3 (the chest `Gimic::TreasureBox` makes the Mimic; not examined), so **rule 9 stays: nothing to break** (contact only). Godot `enemy_mimic.gd` read against the doc: states 0..8, the 120 / 300 / 400 accelerations with caps 60 / 250, wake box 200 x 150, near 400, behind 40, stop distance vx^2 / 800 + 16, creak SE 0xcd on frame 18, death alpha fade and SE 0xce, nothing hurts while hidden or dying: matches.
  - [x] c. More from the demo: names (`IsActive`, `checkTurn`, `checkTargetInRect`, `IsWalk`, `CreateObj`) and the directly readable PS3 code of `ReceiveMessage` / `OnDead` / `CreateObj` (agree). No data / shader.
  - [x] d. INFERRED items the demo cannot settle: none left open. Newly CONFIRMED by the PS3 disassembly (and the Xenon routines): the message 0x209 wake flag and the OnDeath state guard (the doc already had them CONFIRMED from the Xenon listing; the FACTS.md Mimic line needs no change).

Result: **12 ticked** (2026-11-07). Behaviour changes 2026-11-07: the Mimic now exists in the game (type 6 chests); it wakes only when a player opens its chest (was: within 80 px), charges at a target inside +-200 x +-150 (up to 250 px/s), hops at +-60 px/s otherwise, brakes at walls / ledges / overshoot, fades out at death; the type 6 chest gives no item while its Mimic lives and vanishes when it reveals.

## Class (CONFIRMED)
- EnemyParam row 38: HP **50**, ATK **20** (`o0e`), name CONFIRMED ("Mimic", "A creature that disguises itself as treasure, then awaits its prey."). `p_mimi00.opd`: 5 anims: **0 `wait`** (frame 0, the disguised chest), **1 `attack start`** (frames 0..14, the reveal), **2 `walk`** (frames 15..21, the hop), **3 `damege`** (17, 18; used as the charge loop), **4 `die`** (22..38). The walk frames carry one box each (26 x 24 at (-11, -24) on some, 22 x 27 on others), pivot (0, 0). The art faces LEFT, flip 2 = faces right, mirror axis x = 0. The chest's own OPD (`p_coffer00`) uses the `p_mimi00` sheets for its small chest.

## The chest link (treasureBox type 6, CONFIRMED 2026-11-07)
- The chest stays an ordinary small brown chest (anim 0, palette 0) while its Mimic is hidden. Opening it (RT, message 0x209 -> handler `0x823a9c20`: SE 0x24, opened, opener) makes its update `0x823a8f78` (listing `0x823a94b8..0x823a9590`) post message **0x209** to the Mimic (handle `+0x160`; dropped when the Mimic is gone or removed (`+0x17`), and then the chest is an ordinary chest with its loot) and go to state 8: **no loot roll**. Every update after that the chest checks the Mimic's state `+0xf3a4`; once it is not 0 the chest sets its u16 `+0xe` = 0 and state 9 (it is gone). Godot `GimmickChest.MIMIC` / `mimic` / `_mimic_alive`, `StageObjects._add_chest`.

## State machine (step 3; Think `0x82335ab0`, CONFIRMED 2026-11-07 from the listing)
- Every update first: OPD frame 18 shown (`0x823d4098` = 0x12) and `+0xf3b1` clear -> SE 0xcd, flag set; another frame clears the flag. After the state function: airborne (`0x82240348(this, -1, 0)`) -> vel.y += **300** dt (`0x821d9470`).
- **0 hidden**: waits for `+0xf3b0` (set only by message **0x209**, vt+0x40 `0x82336590`: a player opened its chest; there is no proximity wake); then shows the body part -> 1.
- **1**: anim 1 (the reveal, looped) -> 2. **2**: at the first wrap of the anim (part `+0x4a` == 0) face the target (`0x82336a30`: target x > body x -> right, else left); target inside the wake box (`0x823368b0`: |dx| <= **200**, |dy| <= **150** around the body point, `0x821f8c40` / `0x821f8fd0`) -> anim 3 looped, **5**; else anim 2 looped, **3**.
- **3 hop**: vx = clamp(vx + facing x **120** dt, -**60**, **60**) (`0x821f8eb0`, `0x821ec8d8` / `0x821c3000`), vy = 0; at each anim end: air time and v = 0, face, wake box -> anim 3, 5; else anim 2 restarted (not looped). Every update the path probe; blocked -> anim 2 (looped, restarted), **6**.
- **4 pick** (after a brake): at the anim end face; path clear and |target - body| < **400** (`0x821eb7e0`) -> anim 3, 5; path clear and farther -> anim 2, 3; blocked -> stays.
- **5 charge**: dx = target x - body x; path clear and the target behind (dx x facing < 0): no push, and when |dx| >= **40** (`0x821d8f34`) -> 6; otherwise (target ahead, or the path blocked) vx = clamp(vx + facing x **300** dt, -**250**, **250**) (`0x821f8d70`, `0x821db648` / `0x821c4440`), vy = 0; then the path probe again: blocked -> 6.
- **6 brake**: vx -= facing x **400** dt (`0x821f8ea0`), vy = 0; once vx x facing < 0: air time and v = 0, anim 2 looped, **4**.
- **7 death**: t `+0xf3ac` += dt; colour (255, 255, 255, int(255 x (1 - clamp(t / `+0xf3a8`)))) (vt+0x8c, `0x821ddf30`); at the anim end the body part is hidden, alpha 0 -> **8** (removed). The old reading "state 1 fades in" was this death fade.
- **Path probe `0x823365c0`**: L = vx^2 / **800** (`0x821f8fc0`, the stop distance at 400 px/s^2) + **16** (`0x821bdd38`); blocked when the wall ray `0x8224eaf8` from the body point - (0, **8**) (`0x821f8e40`) along the facing over L hits, or the 5 px ray down `0x8224e7c0(q, 5, 1)` at q = body point + (facing L, 0) finds no floor.
- Godot: `EnemyMimic._think` (states 0..8), `_path_clear`, `_in_wake_box`, `_face`; movement: the base terrain step on `exe_terrain` (BT-2, 2026-12-04; step 13), own charge gravity on top.

## Routines (checked 2026-11-02)
Status of every row (the generated lists keep their addresses): **FAITHFUL** (read, built, tested): dtor `0x82335868`, Load (generic), Init `0x82335978`, Think `0x82335ab0` (states 0 / 1 / 8), OnDeath `0x823364a0`, the helpers `0x823365c0` / `0x823368b0` / `0x82336a30`. Think states 0..8 read from the listing and built 2026-11-07 (section State machine); vt+0x40 `0x82336590` (message 0x209 -> `+0xf3b0`) FAITHFUL (`wake`). No INFERRED row left (the collision response runs on `exe_terrain` since BT-2, 2026-12-04).

Generated by `tools/enemy_routines.mjs mimi00`: class `mimi00`, factory 0x823358c0, ctor 0x8223fbb0, vtable 0x821e4748 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x82335868 | 0x58 |  | |
| +0x8 | Load (sprites, sound groups) | 0x82347750 | jump to 0x82240b88 |  | |
| +0x40 | slot 40 | 0x82336590 | ~0x30 |  | |
| +0x68 | Init | 0x82335978 | 0x134 |  | |
| +0x70 | Think | 0x82335ab0 | 0x9f0 |  | |
| +0x88 | OnDeath | 0x823364a0 | 0xec |  | |

Class-private functions reached from the slots (9; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x82335868 | 0x58 | +0x0 |  |  |
| 0x82335978 | 0x134 | +0x68 |  |  |
| 0x82335ab0 | 0x9f0 | +0x70 | 0x82336a30 0x823368b0 0x823365c0 |  |
| 0x823364a0 | 0xec | +0x88 |  |  |
| 0x82336590 | ~0x30 | +0x40 |  |  |
| 0x823365c0 | 0x2ec | +0x70 |  |  |
| 0x823368b0 | 0x180 | +0x70 |  |  |
| 0x82336a30 | 0x178 | +0x70 |  |  |
| 0x82347750 | jump to 0x82240b88 | +0x8 |  |  |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|

Shared helpers called (not walked; most-used first):

0x822400e0(5) 0x8225cec0(3) 0x82599310(2) 0x82241df0(1) 0x825fc588(1) 0x82243b08(1) 0x823d4098(1) 0x82240348(1) 0x82247990(1) 0x823d3460(1) 0x8224eaf8(1) 0x8224e7c0(1)

Read against the original side by side 2026-12-26 (M8/06): the parts the decompiled text shows of `0x82335ab0`: same as ours.

Read against the original side by side 2026-12-27 (M8/06): main states in the raw code `0x82335b80..0x823364a0`: same as ours after one fix: the path test `0x82335df8` also runs in the update that turns a hop into a charge (`mimic_hop_test`).
