# Specter (soulset row 41, local 0x1a)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 41: MP o2a 10, ATK o22 11 .. o24 66, cap o34 9, re-hit o2e 12 f, element o12 8, knock o10 +200. Game text: "Throw lanterns.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: the Specter's lantern class
Dispatcher `0x82488ae8` case 0x1a -> `0x824f4460(obj 0x1a4 B, owner, cast point, facing flag, type, slot kind)` (vtable `0x821ed200`, base weapon object `0x82534a18` category 0 row 0x1a): the lantern the Specter enemy holds ([spec00.md](../../enemies/spec00.md) "Shots: the lantern", built as `SpecterLantern`). The enemy owner takes the HELD branch; **any other owner takes the THROWN branch**, which is this soul.

## Thrown lantern (player owner; first update `0x824f4680`)
- **Throw**: pos = cast point + (**16** x s, **-12**) (`0x821bdd38` 16 x the side sign from `+0x178`, `0x821f8a00` 12, corrected 2026-12-26), v = (**120** x s, **-100**) (`0x821c3110`, `0x821d8780`), mode 1 (`+0x194` = 1), spin on (`+0x1a0`), `+0x106` = 1; s = -1 when the left flag `+0x178` (the facing flag) is set. Layer 5. Glow trail `0x824f5830` made (1 s points of `candle_light.dds`, additive).
- **No box on the lantern itself**: `+0xc0` = 0 for every owner (`0x824f491c`), so the flying lantern neither hits enemies nor can be struck.
- **Flight** (update `0x824f4b28` mode 1): angle += pi dt (spin), **vy += 588 dt while vy < 300**; vx kept (120 px/s); glow point every 0.02 s. Age > **10 s** (pre-update `0x824f4a00`, thrown only) -> dead without a fire.
- **Break** on a solid tile at the object point (base mover -> vt+0x6c `0x824f4f10`, thrown or mode != 0): mode 2, stopped, hidden; next pre-update `0x824f4e00`: **SE 0xb0** (`SE_EN_SPECTOR_LAMP`), rand[3, 6) + 2 shards (`0x824f5300`, p_com00 `brock05..10`, 0.3 s), and **one fire** `0x824f4fd0(owner = the lantern's owner, break point, type, slot kind)`.
- **Fire = the damage** (`0x824f4fd0`, vtable `0x821ed298`, 0x178 B, base `0x82534a18(.., 0, 0x1a, 9, type)`): at the break point exactly (listing `0x824f507c..0x824f50dc` copies the point); **boxes on (`+0xc0` = 1) because the owner is a player** (owner flags bit 1, listing `0x824f5064..0x824f5074`; spec00.md corrected); init `0x824f51d8`: p_spec00 **anim 1 once** (frames 13..20, which carry the hit boxes), **SE 0xab**; removed when the anim stops (`0x824f5290`) or after 5 s (`0x824f5258`). Hit boxes = the shown frame's OPD boxes (base frame-box walk with `+0xc0` set).
- **Damage**: category 0 row 0x1a = this soul row: power `0x82533878(0, 0x1a, owner, type)` (11 .. 66); flags `0x82533088(0, 0x1a)` = element o12 8 -> 0x100 (fire), knock +200 -> **0x80000102**; re-hit 12 f while the fire burns.
- **Breakable enemy shots** (rule 9 reverse): the lantern has no box (passes everything); the fire's frame boxes run the shared host contact (breakable enemy shots in it are hit like enemies).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (shot base contact `0x82534be0` -> `+0x94` = blr `0x825f4170`). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x1a -> `0x824f4460`; lantern slots `0x824f4638` / `0x824f4680` / `0x824f4a00` / `0x824f4b28` / `0x824f4f10`, burst `0x824f4e00`, fire `0x824f4fd0` / `0x824f51d8` / `0x824f5290` / `0x824f5258`, shard `0x824f5300`, glow `0x824f5830` (spec00.md; `SpecterLantern` built for the held branch, thrown branch built 2026-11-21).
- [x] 2. Costs and gates: MP 10; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice (vt+0x45c(3, 0x1a) = 0).
- [x] 4. Spawn: cast point + (16 s, -16), v (120 s, -100).
- [x] 5. Object state machine: spin pi rad/s, gravity 588 up to 300 px/s, break on a solid tile, 10 s age; fire anim once / 5 s.
- [x] 6. Boxes: lantern none; fire = p_spec00 anim 1 frame boxes, flags 0x80000102 knock 200.
- [x] 7. Damage: soul row 41 (11 .. 66), re-hit 12 f.
- [x] 8. Effects and draw: lantern frame 6 turning, glow trail, shards, fire anim (spec00.md "Effects").
- [x] 9. Sounds: SE 0xb0 at the break, 0xab at the fire.
- [x] 10. Edge cases: a lantern thrown into open air with no floor dies at 10 s without a fire (no damage); the lantern / fire do not depend on Soma (no owner removal); one per cast.
- [x] 11. Docs: FACTS "Specter soul" line (2026-11-21); spec00.md fire-gate correction; build item SO-E2.
- [x] 12. Render + test: Built 2026-11-21 (SO-E2): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `specter`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds only this box's own text); all values Xenon-CONFIRMED
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `CShot_Specter` (see enemies/spec00.md b); the thrown lantern is the thrown branch of the same class (PS3 `CShot_Specter` with `CShot_Specter_Fire` / `CShot_Specter_Splinter` as the break children); the held / thrown split, no-box lantern, 10 s age and break-on-tile are the Xenon routines audited there
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `CShot_Specter`, `CShot_Specter_Fire`, `CShot_Specter_Splinter`, `CEffect_SpecterLight` (the glow trail); no data or shader
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; names confirm structure only
