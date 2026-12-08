# Gaibon (soulset DLC package 3 row 2, local 0x39)

Kind: soul (RB familiar, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 3 id 2: slot o0c 5 (RB familiar), MP o2a 2 per second, ATK o22 8 .. o24 64, cap o34 9, re-hit o2e 20 f, element o12 1 (bit 0), knock o10 +150. Game text: "Summon Gaibon as a familiar.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-16**.

## Source: `dllshotPSgaibonsoul` (registry (0, 0x39))
The RB driver `0x824501d0` (SOULS.md "Driver") starts it through `0x82487ef8(0, 0x39, owner, body middle 0x82448730, facing, 0, type)` -> registry (0, 0x39) = `dllshotPSgaibonsoul` (base `0x84e00000`, decompile `re/dllshotPSgaibonsoul_decompiled.c`, vtable `0x84e01d88`; descriptor 0x4000004a, 10.0, 0.0), sprite list 0 = `data/shot/GS14/p_gs14.opd`. The familiar is the cast object itself (host shell `0x8248e1c8`): flags **0x80000022** (element bit 0 -> 0x20, knock +150), knock 150, power 8 .. 64, re-hit 20 f (no DLL box records). Second base-library layout (part list `+0x258`; flip vt+0x24c, layer vt+0x278, colour vt+0x258, anim swap vt+0x280(f, part, anim, loop)).

## Host inputs (CONFIRMED in the shell pre-update `0x8248faf8`)
- Owner point DLL `+0x48/+0x4c` = Soma's body middle (`0x82448730`, DLL vt+0x88), every frame.
- **Owner facing** DLL `+0x54` (vt+0x94, asked through vt+0x7c): 2 when the player faces left (`0x82449f80`), else 0.
- **Ending** DLL `+0x1f1` (read by vt+0x54) = shell byte `+0x165`, set by shell vt+0x5c (the host's release of a soul object: RB released / MP out / owner death through the guardian driver, as `+0x16d` of the base-game RB classes, brauner.md); **removal** DLL `+0x1f2` (vt+0x5c) = shell `+0x164`, set by shell vt+0x58.

## The familiar (init `0x84e11ab8`, update `0x84e11cc8`)
- **Init**: dir = +1 for facing flag 0, else -1; position = cast point (body middle) + (**-50 dir, +50**) (behind and below Soma); speed `+0x32c` = **539.46**, alpha `+0x330` = 0, heading `+0x334` = **-0.9599 rad** (dir > 0) or **-pi + 0.9599** (dir < 0) (up and forward, exe angle with y down); attack cooldown `+0x33c` = (8 - rank) x 0.1875 + 1.5 clamped [1.5, 3] = **3.0 s at level 1 .. 1.5 s at level 9** (rank = level - 1, DLC_ENEMIES.md "Shell <-> DLL sync phases"); part = **p_gs14 anim 0** (vt+0x2cc(0, 1, 0)), flip 2 when dir >= 0, layer 5, **hit off**.
- **Update** (skipped while vt+0x1c0 is set):
  - removal flag -> hit off, state 5; else ending flag in state < 4 -> hit off, state 4 (timers reset).
  - dir follows the owner facing (`+0x54` != 0 -> -1).
  - **State 0 (launch, 0.5 s)**: speed -= **1078.92 dt** (min 59.94), alpha += **2.997 dt** (max 1); at 0.5 s speed 59.94, alpha 1, state 1.
  - **State 1 (follow)** `0x84e12120`: flip toward the owner facing (2 when dir > 0, else 0); home point H = owner point + (**-50 dir, -60**); d = |position - H|. d >= **100**: speed += **359.64 dt** up to **119.88**. d < 100: the enemy search (below) -> found -> **state 3**; else d >= **30**: speed eases to 59.94 (down 299.7 dt / up 59.94 dt); d < 30: speed -= 59.94 dt (clamp [0, 59.94]). While the cooldown byte `+0x340` is set its clock `+0x338` runs; At the cooldown (3.0 .. 1.5 s) it clears. d >= 30: the heading turns **0.1 rad per update** toward H the short way (snap within 0.1; same code shape as [killer-fish.md](killer-fish.md), listing-checked there). Speed 0 -> **state 2**.
  - **State 2 (hover)**: the enemy search -> found -> state 3. Else `0x84e12408`: the cooldown clock; the owner point moved since the last frame or |y - (owner y - 60)| > **50** -> state 1; else a bob: heading -pi/2 (up), speed rises **29.97 dt** to 29.97, falls 29.97 dt to 0, heading flips sign, repeat.
  - **State 3 (attack)** `0x84e12528`: sub 0: flip toward the target, **anim 1** (vt+0x280(0, 0, 1, 1)), speed 0, cooldown byte on, **hit on**, an afterimage trail of the part (vt+0x494: life 0.3, scale0 1.5, interval 0.02, depth part - 0.001; handle `+0x320`), **SE 0x215**; sub 1: waits **0.5 s**, flips toward the target, heading = atan2 toward the stored target point `+0x34c`, speed **539.46**, sub 2; sub 2: speed -= **779.22 dt** to 0 (a ~0.69 s, ~187 px dash), the trail follows (vt+0x498); sub 3: **hit off**, anim 0, trail released (vt+0x49c) -> state 1.
  - **State 4 (ending)**: speed 0, alpha -= 2.997 dt; at 0.5 s alpha 0 -> state 5. **State 5**: removed (vt+0x158).
  - Every update: v = (cos h, sin h) x speed (vt+0xac), colour alpha = 255 x alpha, last owner point = owner point.
- **Enemy search** `0x84e12008` (only while the cooldown byte is clear): no target -> the shell's target search (DLL_FCdeath.md "shell tracker `0x82495ab8`") armed at the familiar's position, **range 200 px** (vt+0x4e4(1), vt+0x4f4(200.0), vt+0x4fc(0) = room test on, vt+0x504(owner point) = the reference point: the target's room must equal the owner's room; search shape / order: DLC_ENEMIES.md "Shell target search"); a player owner searches with 0x80000000 -> **enemies**; once it reports: target point -> `+0x34c` (vt+0x510), handle cleared -> attack.
- **Hit slots**: every contact slot is a stub (`0x84e10010`): it flies through walls and pierces enemies.
- **Rule 9 (reverse)**: no hurt record: enemy attacks cannot break it.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x39) -> shell + DLL init `0x84e11ab8`, update `0x84e11cc8`, search `0x84e12008`, follow `0x84e12120`, hover `0x84e12408`, attack `0x84e12528` (built 2026-11-21: SO-B2-16, soma_souls_b2b_test, driven by `SomaGuardian`).
- [x] 2. Costs and gates: MP 2 / s; RB slot; guardian driver gates (start MP >= max(2 dt, 1)); level 1..9 (DLC package 3).
- [x] 3. Cast state: none (the RB driver starts / releases it while Soma acts freely).
- [x] 4. Spawn: body middle + (-50 dir, +50), launch heading -55 deg forward at 539.46 px/s decelerating.
- [x] 5. Object state machine: launch 0.5 s, follow to (-50 dir, -60) of the body middle, hover bob 29.97 px/s, attack an enemy within 200 px (0.5 s wind-up, 539.46 px/s dash braking 779.22), cooldown 3.0 s (level 1) .. 1.5 s (level 9), release fade 0.5 s.
- [x] 6. Boxes: p_gs14 anim 1 frame boxes during the attack only, flags 0x80000022, knock 150; pierces; no tile contact.
- [x] 7. Damage: soul formula on package 3 row 2 (8 .. 64), re-hit 20 f.
- [x] 8. Effects and draw: anims 0 / 1, flip by facing / target, alpha 2.997 / s in and out, afterimage trail (0.3 s, scale0 1.5, 0.02 s, colour 0xffffff40; the shared trail: ghosts grow to 1.5 x as they age, alpha x f; gap pass 2, DLC_ENEMIES.md "Afterimage trails of a DLL shot", SO-G6) on the dash.
- [x] 9. Sounds: SE 0x215 at each attack start.
- [x] 10. Edge cases: owner gone -> the owner point is the shell's own point (DLC_ENEMIES "Owner point"); removal flag ends at once; the cooldown shortens with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-16.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-16): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `gaibon`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
