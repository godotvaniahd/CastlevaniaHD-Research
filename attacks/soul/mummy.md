# Mummy (soulset row 59, local 0x2c)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 59: MP o2a 12, ATK o22 13 .. o24 78, cap o34 9, re-hit o2e 15 f, element o12 2, knock o10 +200. Game text: "Extend bandaged arms.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: the Mummy's ribbon (bandage) shot
Dispatcher `0x82488ae8` case 0x2c -> `0x8248c2b8(owner, cast point, facing flag, type, slot kind)` -> ctor `0x824ec878(obj 0x20c B, owner, point, right flag, type, slot)` (vtable `0x821ecc10`): the Mummy enemy's ribbon ([mum.md](../../enemies/mum.md) "Ribbon shot", built as `MumRibbon`).

## Player-owned values
- **Spawn**: point = cast point + (**3** x s, **-13**) (`0x821be748` 3 x the facing sign, `0x821f9760` -13); the ctor stores (point - owner body centre `0x82448730`) at `+0x1f8` and, for an owner with object flag bit 1 (a player), the ribbon **follows Soma**: P0 = body centre + that offset every frame (`0x824ece80`). Right flag: facing flag 0 -> 2 -> `+0x168` = 0 -> direction x = +cos a.
- **Aim**: `+0x1a8` = 1 from the ctor (`param_1[0x6a]` = 1) and only the enemy's Aux changes it, so the soul always uses mode 1: a = **0.25 rad** (`0x82103a2c`): direction (s cos 0.25, -sin 0.25) = (0.969 s, -0.247).
- **Reach by level**: `+0x9e` = type for a player owner (8 for an enemy), and the start `0x824ed238` takes v0 = direction x (kx, ky) from the table `0x821c6268` at index type: **kx = 40 + 5 type, ky = 72 + type** (40 / 72 at level 1 .. 80 / 80 at level 9, the enemy's values); then the shared curve: out 0.2 s (E = P0 + v0 s + 0.5 (50 nx, 50 ny + 55) s^2, s = u (2 - u), u = 5 t), return 0.15 s, removed (status 2, `+0x17`). Start sound 0x90 at the point.
- **Boxes**: one region per ribbon point (9, Bezier P0 / M / E), half size **2** (corrected 2026-12-26: rect (x - 2, y - 2) .. (x + 2, y + 2) per point; the 0.4 below was the neighbour constant: the region `0x824ee058` builds all four lanes of `0x821f8938` = (0.4, 0.4, 2, 2) but packs only lane 0 of each sum into the rect words; read 2026-11-22, CONFIRMED); while `+0x208`.
- **Damage**: power `0x82533878(0, 0x2c, owner, type)` (13 .. 78), flags `0x82533088(0, 0x2c)` = element o12 2 -> 0x40, knock +200 -> **0x80000042**, knock 200; re-hit 15 f. A player owner makes the object flags `+8` |= 8 (enemy owner: 0x10).
- **Breakable enemy shots** (rule 9 reverse): the ribbon's regions run the shared host contact (breakable shots hit like enemies); the ribbon itself is not breakable (no bit 8 in its flags).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x821ecc10`: base after-hit `0x82484918` -> `vt+0x80` blr). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x2c -> `0x8248c2b8` -> ctor `0x824ec878`, start `0x824ecc50`, out `0x824ed238`, return `0x824ed9c8`, follow / ribbon `0x824ece80`, draw `0x824ed0f0`, regions `0x824ee058` (mum.md; `MumRibbon` built for the enemy, player branch built 2026-11-21).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice (vt+0x45c(3, 0x2c) = 0).
- [x] 4. Spawn: cast point + (3 s, -13), following Soma's body centre.
- [x] 5. Object state machine: out 0.2 s / return 0.15 s, reach (40 + 5 type, 72 + type), aim 0.25 rad.
- [x] 6. Boxes: 9 point regions; flags 0x80000042 knock 200.
- [x] 7. Damage: soul row 59 (13 .. 78), re-hit 15 f.
- [x] 8. Effects and draw: hand frame 25 of `p_mum`, 8 quads half width 4 (mum.md).
- [x] 9. Sounds: SE 0x90 `SE_EN_MAMMY_UDENOBI` at the start point (positional `0x82250ad8`; mum.md step 9, CONFIRMED).
- [x] 10. Edge cases: follows Soma while out (a cut cast after the push does not remove it; Soma's death: the follow reads the owner handle, no removal path); one per cast.
- [x] 11. Docs: FACTS "Mummy / Yorick / Specter souls" line (2026-11-21); build item SO-E3.
- [x] 12. Render + test: Built 2026-11-21 (SO-E3): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `mummy`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep of the doc: none; values CONFIRMED from the exe, box size read 2026-11-22)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (structure by vtable map + symbol sizes, no Ghidra; name-level matches stay INFERRED): PS3 `ShotMum` (see enemies/mum.md b: agrees, no fix; the soul reuses the enemy's ribbon). `ShotCreate::Soul::CreateMummy` (336 B, `(owner, Point2, DIR, uchar type, uint slot)`) is the soul factory for the same `ShotMum(owner, Point2, FLIP, uchar, uint)` ctor (984 B = Xenon ctor `0x824ec878`; the match is by signature, the factory body was not disassembled). Compared: `Initialize` 448 B, `PostInitLoading` 212 B, `UpdateParallel` 1084 B, states `MainTaskShot` 1944 B (out curve) / `MainTaskReturn` 1520 B / `MainTaskFadeOut` / `MainTaskEnd` = the shared out 0.2 s / return 0.15 s curve, `SetAttackCollision` 540 B = the nine-point region (half size 2), `Draw` 536 B; no `OnDamage` / hit override (Shot base) = not breakable (rule 9 agrees). The type-by-level reach table, cast offset (3 s, -13) and follow-owner are soul-side values read on Xenon. [name-only pairing, no value depends; closed for C.3]
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names (`Soul::CreateMummy`, `ShotMum` state methods); the PS3 ELF is disassemblable (`tools/ppcdis.mjs`) if the reach table / follow-owner ever need a cross-read; no data / shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item here; the soul-only values stay Xenon-CONFIRMED.
