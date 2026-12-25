# Summon Skeleton (Charlotte spell 3)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 3 | Summon Skeleton | 12 | 8/64 | 20 | `0x82577348` variant 1 | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 3 | Summon Skeleton | `821f28d0`, `821f2d78` (member), `821f2988` (bone) | **built**, section 3c |

## Exe read (Opus 2026-11-18; CONFIRMED)
- **Bone box**: the bone class region (slot 30 `0x825786e0`) takes every box of part 0's current frame (vt+0x84), turns its four corners by the part angle (vt+0x68, negated, through `0x8222acc0`) about the part point and registers a **quad** (class `0x821e1948`, power int(`+0x110`), flags `+0xb0`): the box spins with the bone (frame 20's 10 x 10 box as a rotated square), not an axis-aligned rect. Build SK-B1.
- **Bounce gate and normal**: the tile slot `0x82577fc0` normalizes the velocity and bounces **only when** the room id (`0x823c3150`) at position + 40 x unit(velocity) (`0x821f8910`) differs from the launch room `+0x174` (written at the throw by `0x82577e10`) or the overlay byte (`0x823c2230`) at position + probe offset (`+0x34`, 0 for this class) is set; else the contact is ignored and the bone flies on (read 2026-11-27, alucard.md AL-I-14); then it takes the normal from the shared shot contact normal `0x82483d08` (FACTS "Shot contact normal": wall when its depth <= the vertical depth, else floor / ceiling, axis vectors with y up). Build SK-N1.

## Exe read 2026-11-19 (Opus): member fade axis and draw offset (CONFIRMED code + listing)
- **Fade in** (member update `0x8257cb58` state 1 -> `0x8257cf10`, listing `0x8257cf10..`): a += 0.125 per update (`0x821dc450`); part vt+0x54 (**x scale) = a** (0 -> 1), vt+0x58 (**y scale) = (1 - a) x 8 + 1** (9 -> 1, `0x821c0328`), colour white, alpha 255 a; at a >= 1: colour 0xffffffff, scale (1, 1), state 2. So the member appears as a tall thin streak that widens and shrinks to its size in 8 frames. **Fade out** (`0x8257d078`, state 3 after the shoot anim): a -= 0.125, the same x / y scale formulas and alpha, removed at a <= 0. CORRECTS the old "y-scale only" reading (x scale was not applied).
- **Draw offset** (part vt+0xa0 = draw offset, as halfh pieces): (0, -16) in states 0 / 1 (wait + fade in) and again when state 2 hands over to the fade out; (0, 0) while the shoot anim plays (state 2). The scale therefore pivots on a point 16 px above the member's anchor during the fades.
- Bone box / bounce normal: settled 2026-11-18 (SK-B1 / SK-N1, built).

Fix item **SU-F1** (`godot/characters/charlotte/attacks/charlotte_summon.gd`): fade in / out with x scale a and y scale (1 - a) 8 + 1 (a step 0.125 per frame at 60 fps), alpha 255 a, sprite offset (0, -16) during the fades and (0, 0) during the shoot anim.

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 3 (FACTS "Attack-info builder"): o0c 2, o08 150 -> **0x80000042**, knock |o08| = 150. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: the bone flies on (`0x821f2988` `0x82578448`: filter p4 1). Godot: CC-CH-4; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Tile pre-check (Opus 2026-11-28, M2/22 (b)5; CONFIRMED)
The bone's load `0x82577d78` (vtable `0x821f2988`) sets `+0x15e` = 1: the base contact check `0x82482ac0` runs the forward room trace before the bounce slot `0x82577fc0` and its 40 px gate (AL-I-14), so a bone passes solid cells of its launch room when air of that room follows within 1024 px. Godot: **PC-O2 built 2026-11-28** (DLC_ENEMIES.md "Sonnet fix list PC-O" 2, `tile_precheck_owners_test`).

## PS3 audit RE 2026-12-12 (Opus): `SmnSkelBone::OnDamage` = bone vt+0x84 (Xenon-settled)
Settles box-13 b. Bone vtable `0x821f2988` read from `_scratch/rebuild/default.pe`; PS3 `SmnSkelBone` slots from `vtables.tsv`. **Slot shift confirmed Xenon N = PS3 N+1** on three anchors: Xenon vt+0x6c `0x82577fc0` (tile bounce) = PS3 slot 28 `SmnSkelBone::OnHitObject(unsigned char)`; Xenon vt+0x30 `0x82578448` (contact filter) = PS3 slot 13 `SmnSkelBone::OnHitCallback`; Xenon vt+0x78 `0x825786e0` (rotated-quad box, SK-B1) = PS3 slot 31 `SmnSkelBone::SetAttackCollision`.
- Therefore **PS3 `SmnSkelBone::OnDamage()` (0x00589480) = Xenon bone vt+0x84 `0x82578360`** (PS3 slot 34 = Xenon slot 33). The doc already had its counterpart under the name "vt+0x84" (summon-gunman.md Facts): `0x82578360` spawns one p_com00 anim-0 effect at the bone point (`0x8222d4d0`, scale 1.0), clears the region bytes `+0x5f` / `+0x15` / `+0x30` = 0, vt+0x44(0), sets state `+0x61` = 2 -> remove. (Re-read 2026-12-12 and matches.) So **`OnDamage` is the Shot-framework "my attack landed / was blocked" reaction** (pop the hit spark, end the bone), **not** "the bone took damage".
- **Rule 9 / breakable.** The bone is a **player-owned shot** with the rotated quad attack box, **no hurt region, no HP**. `OnDamage` (vt+0x84) is called only by the bone's `OnHitCallback` (vt+0x30 `0x82578448`) on contacts the filter `0x8224fdd0(.., 1, 1)` accepts (a guard region 0x10, or a player / shot / weapon object's attack region); **enemy bodies / breakable shots (flags 0x18) do not trigger it (arg 4 = 1), so the bone damages enemies and flies on**. The bone is **not breakable and has no HP** -> matches shipped (step 6: "player shot, not breakable"; candle note: "flies on"). No gameplay gap, no fix.
- It pairs with **vt+0x84** (`0x82578360`), **not** vt+0x30 `0x82578448` (that is `OnHitCallback`, the contact gate). Xenon vt+0x80 `0x825f4170` and the base `OnHitVictim` are stubs (no victim override).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): the members have no region; the bone box = frame 20's 10 x 10 box turned with the bone (a quad, `0x825786e0`, built SK-B1: `CharlotteSummonShot.bone_quad` / `overlaps`), flags 0x80000042 knock 150 (CH-F1), power category 8 row 3; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. (built 2026-11-19) fade axes + draw offset (SU-F1)
- [x] 9. Sounds (2026-11-21 audit): SE 0xc8 at the summon (`charlotte_summon.gd` SE_SKEL); cast voice `VX_CHA_WAZA14` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left). Render: fade-in, bones (arcing) and fade-out checked on both facings; the fade-in axis is CONFIRMED ("Exe read 2026-11-19" above, SU-F1).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - None: no INFERRED, INFERRED, GAP or by-eye tag in the doc, and no hedged reading found
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **AGREES (RE'd 2026-12-12, see "PS3 audit RE 2026-12-12" above).** The open question is settled: `SmnSkelBone::OnDamage` (0x00589480) = Xenon bone **vt+0x84 `0x82578360`** (already documented behaviour: com00 spark, hide, state 2 -> remove); it is the "attack landed / blocked" reaction, fired only on guard / player-side contacts, so the bone is **not breakable / has no HP** and flies through enemy bodies (rule 9, as shipped). No mismatch, no fix.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names / structure (2026-12-11, vtable map + symbol sizes only, no Ghidra): the three Xenon classes map by name to three PS3 classes: root `0x821f28d0` = `ShotSmn` (shared base of the summon family: `ShotSmn::CreateChild` 3872 B builds the members, `ShotSmn::UpdateParallel` 772 B; ctor (owner, Point2, FLIP, uchar, uchar, uint) = our variant / type bytes; `ShotCreate::Learning::CreateSummonSkeleton` 404 B is the factory), member `0x821f2d78` = `SmnSkel` (own: Initialize, PostInitLoading, Update 612 B, UpdateParallel 1388 B, SetAttackCollision 12 B = no region, matching "the members have no hit region"; private `gMGSmnDisp` 384 B / `gMGSmnEnd` 360 B = our fade in / fade out; ctor (owner, Point2, FLIP, int, int, uint) = member index + type), bone `0x821f2988` = `SmnSkelBone` (own: Initialize, Terminate, PreUpdate 24 B, UpdateParallel 616 B, OnHitCallback 888 B, OnHitObject 1232 B = tile bounce `0x82577fc0` + 40 px gate, SetAttackCollision 3960 B = the rotated quad `0x825786e0`, OnDamage 336 B). `SkeltonBone` (3964 B collision, 1620 B hit callback) is the enemy Skeleton's bone (ya_skl.md), not this spell. Nothing else (shader / data) in the demo for this file. **b RESOLVED 2026-12-12: `OnDamage` = bone vt+0x84 `0x82578360` (see "PS3 audit RE 2026-12-12" above).** Prior question: `SmnSkelBone::OnDamage` (`0x00589480`, 336 B) is a real override (the plain player shots keep the 0x00573830-style `Shot::` stub; real ones are enemy-style shots with HP such as `ShotAxe` / `ShotAllow`) and the doc has no counterpart for it: question = what does it do (pop / end the bone when it is damaged, i.e. is the bone breakable or does it have HP) and which Xenon bone-vtable slot it pairs with (`0x82578448` candle contact `flies on`, or `vt+0x84`)? Answered by the PS3 body `0x00589480` against the Xenon bone vtable `0x821f2988` slots (+0x80 / +0x84).
  - [x] d. The `OnDamage` -> vt+0x84 `0x82578360` pairing is matched AND the Xenon routine agrees (re-read 2026-12-12), so CONFIRMED in this doc. No INFERRED value remained to upgrade (a = none); nothing left open.

## Facing (2026-12-25, CONFIRMED)
The member's side word `+0x174` (0 left, 2 right; read as the sign of the spawn offset and the shot in `0x8257cb58`) goes unchanged to the part flip in the draw (`0x8257c858` Gunman and flash, `0x8257e310` Skeleton), layer 5. The art of p_mg15 / p_mg14 faces left, so a right cast is mirrored. Godot had it the other way round (they stood with their backs to the enemy). Test `characters/charlotte_summon_facing_test`.
