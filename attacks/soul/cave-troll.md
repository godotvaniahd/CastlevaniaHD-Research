# Cave Troll (soulset row 43, local 0x1c)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 43: MP o2a 10, ATK o22 9 .. o24 72, cap o34 9, re-hit o2e 20 f, element o12 4, knock o10 +150. Game text: "Attack with a tongue lashing.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: the Cave Troll's tongue
Dispatcher `0x82488ae8` case 0x1c (listing `0x82488efc`: r3 owner, r4 point, r5 facing flag, r6 type, **r7 = r29 = the dispatcher's last argument**) -> `0x8248be68` -> `0x824ac220(f1 = max length, obj 0x330 B, owner, point, &direction)` (vtable `0x821eada8`, base `0x82534a18` skill 0x1c): the Cave Troll enemy's tongue ([cyupa.md](../../enemies/cyupa.md) "Tongue", built as the enemy tongue).

## Soul values
- **Cast**: one of the two hold casts: dllSoma Enter with local 0x1c plays anim **0xdf** (p_soma 78, 59 ticks) and pushes the shot **at once** (release mode 1 = released when the DLL state changes) (SOULS.md "B cast in the DLL").
- **Point / direction**: the cast point itself; direction (s, 0) (`0x8248be68`: +1 for facing flag 0, -1 otherwise, y 0).
- **Max length = the slot kind** (listing `0x8248bf04..0x8248bf34`: f1 = float(r7), r7 = r29 = dispatcher r8 = the last argument, which for a bullet soul is the slot kind 2..5, SOULS.md "Hits of soul shots"): **B 2 (32 px), Up+B 3 (48 px), Side+B 4 (64 px), Down+B 5 (80 px)** at 16 px per length unit (the enemy passes 5 lash / 9 spin). No level term in the length (the level is only in `+0x9e` = type, the damage). Question for V (roadmap): the fan guide says more souls make the tongue longer; the code says the button direction does.
- **Object** (cyupa.md): update `0x824ac4e8`: sub 0 SE **0x5f**, step = max x 0.1; sub 1 grows (step x 0.95 per update) to max; sub 2 shrinks (step 1.5 x max x 0.04) to 0.01, removed. Follows the player owner while out. Mesh of `p_cyupa` frame 0x22 stretched along the direction.
- **Boxes**: only while growing (sub 1, `0x824ace50`): a quad along the tongue line, 1 px each side.
- **Damage**: power `0x82533878(0, 0x1c, owner, type)` (9 .. 72), flags `0x82533088(0, 0x1c)` = element o12 4 -> 0x80, knock +150 -> **0x80000082**, knock 150; re-hit 20 f.
- **Breakable enemy shots** (rule 9 reverse): the growing quad runs the shared host contact (breakable shots hit like enemies); the tongue itself is not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (shot base contact `0x82534be0` -> `+0x94` = blr `0x825f4170`). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x1c -> `0x8248be68` -> `0x824ac220`, update `0x824ac4e8`, region `0x824ace50`, draw `0x824acab8` (cyupa.md; the enemy tongue is built, the player branch built 2026-11-21).
- [x] 2. Costs and gates: MP 10; bullet slots; hold-cast gates; level 1..9.
- [x] 3. Cast state: hold cast anim 0xdf 59 ticks, pushed at Enter (SOULS.md); no cast voice (vt+0x45c(3, 0x1c) = 0).
- [x] 4. Spawn: cast point, direction (s, 0), max length = slot kind.
- [x] 5. Object state machine: grow / shrink as above, follows Soma.
- [x] 6. Boxes: line quad while growing; flags 0x80000082 knock 150.
- [x] 7. Damage: soul row 43 (9 .. 72), re-hit 20 f.
- [x] 8. Effects and draw: stretched frame 0x22 mesh (cyupa.md).
- [x] 9. Sounds: SE 0x5f at the start.
- [x] 10. Edge cases: the tongue length depends on the bullet slot (B / Up / Side / Down); the hold cast releases the shot when the DLL state changes (vt+0x5c `0x8249c260` sets `+0x16d`): the tongue update `0x824ac4e8` then goes to state 3 and is **removed at once**; at the normal 59-tick end the tongue (about 14 grow + 17 shrink updates) is already gone, but a cut (hurt, back-dash, landing) removes it mid-lash; one per cast.
- [x] 11. Docs: FACTS "Cave Troll soul" line (2026-11-21); V check in the roadmap Questions; build item SO-E4.
- [x] 12. Render + test: Built 2026-11-21 (SO-E4): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `cave_troll`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: (1) no INFERRED tag in this doc; inherited from enemies/cyupa.md: the tongue growth lane 0.95 (constant CONFIRMED, lane INFERRED) and the 2 px line sampling instead of the exe's 1 px quad are what Godot ships for the soul tongue too; (2) length = slot kind 2..5 (32..80 px) CONFIRMED.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: same class `ShotCyupa` (Xenon tongue `0x824ac220`, vtable `0x821eada8`) audited in enemies/cyupa.md (b: agrees, no fix; Initialize / SetAttackCollision / UpdateParallel / SetPos / Draw match); soul form = player owner (max length = bullet slot kind instead of 5 / 9, follows Soma, MP 10, soul row 43 values, flags 0x80000082).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `ShotCyupa` (`SetPos`, `SetAttackCollision`, `Draw`); no data or shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing new: the 0.95 lane and 2 px sampling stay open as in enemies/cyupa.md d (compiled quad code on PS3 not read).
