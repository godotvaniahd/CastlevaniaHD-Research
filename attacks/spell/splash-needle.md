# Splash Needle (Charlotte spell 9)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 9 | **Splash Needle** | 15 | 4/32 | 1 | `0x824f6388(8, 9)` -> Merman spit holder (as Soma's Merman soul) | **built** |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 9 Splash Needle | holder `0x824f6388(8, 9)` | `SomaSoulMerman` (Charlotte offset / interval) | F; ground / air flag I |

## Facts (verbatim)
- **Splash Needle**: holder `0x824f6388` with category 8: offset (30 dir, -5) (`0x821bfa84`, `0x821f8a10`), interval multiplier 1.0 -> a needle every **0.12 s** (Soma's soul: offset (12, -15), 2.0 -> 0.24 s), sound 0x9b per needle, shot = the Merman spit
  (`SoulWater`, box half-height 1 + 0.2 x type). Released with the cast (flag 1 ground = state change, 4 air = anim change) -> the 28 t cast spits **4 needles**. Re-hit 1 f.

## Exe read 2026-11-19 (Opus): ground / air release flag (CONFIRMED code)
- The cast Enters push the request through `0x831caf88(obj, local, kind 5, 0, release, anim)`: stand `0x831c16a0`: release = (local == 9) -> **1** for Splash Needle (0 for every other spell); air `0x831c1920`: local 9 -> release **4** with anim 0xf0, others 0. Crouch casts are rewritten to the stand state 0x17 (so release 1). Release 1 = the held shot is let go when the DLL state changes (the cast state ends or is cut); 4 = when the anim changes (the air cast anim 0xf0 ends, or a landing / hurt switches the anim). Same rule as Soma's Merman soul (FACTS "B soul cast"). CONFIRMED (was INFERRED). The holder `0x824f6388` gets: r6 owner, r7 cast point, r8 facing flag, r9 type (`+0x9e`), r10 slot kind (`+0x9f`) (factory case 9 at `0x824895c4`).

No new fix item if `SomaSoulMerman` already releases the Charlotte holder on the cast state end (ground) / cast anim end (air); otherwise **SN-R1** (`godot/characters/charlotte/attacks/charlotte_spells.gd` or the shared `SomaSoulMerman` hook): ground = release at the cast state end, air = release when the air cast anim stops (landing included).

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 9 (FACTS "Attack-info builder"): o0c 16, o08 100 -> **0x80000202**, knock |o08| = 100. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: each water shot is **removed** (Merman shot `+0x94` `0x8249c280`). Godot: CC-SO-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): the Merman spit (`SoulWater`) box of Soma's Merman soul (half-height 1 + 0.2 type; shared object, `SomaSoulMerman`), flags 0x80000202 knock 100 (CH-F1), power category 8 row 9, re-hit 1 f; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw (2026-11-21 audit): the spit look and splash of Soma's Merman soul (shared object `SomaSoulMerman`, its look tracked by the Soma Merman soul checklist, roadmap/M1/13); the Charlotte holder draws nothing of its own.
- [x] 9. Sounds (2026-11-21 audit): SE 0x9b per needle (shared holder); cast voice `VX_CHA_WAZA20` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners); release flag 1 ground / 4 air (SN-R1 check: `CharacterSpells._end` releases the holder).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Release flag: 1 for stand / crouch casts (air: 4 with anim 0xf0); 0 for other spells (was INFERRED; now CONFIRMED)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (2026-12-11, vtable map + symbol sizes only, no Ghidra; name-level, INFERRED until bodies are read): PS3 `CShot_SplashNeedle` (holder, `CShot_PlayerShot` family; two ctors / `Create`s: (owner, Point2, DIR, ...) and a `SHOT::KIND` one = our `0x824f6388(category, local)` shared with Soma's Merman soul) + `CShot_SplashNeedle_Needle` (the spit shot) = 2 classes, as the Xenon holder `0x821ed3a8` + shot `0x821ed440`; no extra child / effect class in the demo. Holder own overrides: Initialize 68 B, UpdateSerial 1072 B (= the 0.12 s spawn timer + follow `0x824f66c0`), Draw 1944 B (= the holder glow / swell / fade that `SomaSoulMerman` -> `EnemyMermanHolder` builds for Charlotte too), PostInitLoading, UpdateParallel 232 B; Needle: Initialize, UpdateSerial 52 B, Draw 1328 B (= the droplet blob), UpdateParallel 224 B, SetAttackCollision 352 B (= half-height box), OnHitObject / OnShieldHitCallback / OnNoneShieldHitCallback tiny stubs (= end on tile / guard / enemy contact, `0x8249c280`). No mismatch found. Note for the parent: this doc's step 8 text "the Charlotte holder draws nothing of its own" is stale against the shipped code (`soma_soul_merman.gd` builds the glow for every owner) and the PS3 holder `Draw` (1944 B); text left untouched
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none beyond names: `CShot_SplashNeedle` / `CShot_SplashNeedle_Needle` name the Xenon holder and `SoulWater` shot (the Xenon "Merman spit" is the Splash Needle in the PS3 code); both Merman-soul and Charlotte uses are one PS3 class pair (the `SHOT::KIND` ctor). No shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none settled, none can be: the one item in step a (release flag 1 ground / 4 air) is already CONFIRMED from the Xenon cast Enters `0x831c16a0` / `0x831c1920`; the PS3 cast code (`CharlotteAction_Learning*`) is a different class pair and its flag values are not readable from the vtable map (a Ghidra cross-check, not run); interval 0.12 s / offset (30, -5) are CONFIRMED Xenon values and stay as they are
