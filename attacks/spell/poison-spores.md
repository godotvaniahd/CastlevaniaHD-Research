# Poison Spores (Charlotte spell 15)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 15 | Poison Spores | 12 | 7/56 | 15 | `0x8248ca80` -> `0x824dac28` (0x1ac) | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 15 | Poison Spores | `821ec570` (burst), `821ec600` (spore) | **built**, section 3c |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 15 Poison Spores | `0x824dac28`, spore `0x824daea8` / `0x824db270` | `CharlottePoisonSpores` | F; probe depth CONFIRMED (PS-P1) |

## Facts (verbatim)
- **Poison Spores** (`CharlottePoisonSpores`): wrapper `0x8248ca80`: burst `0x824dac28` (vtable `0x821ec570`, sprite `matan0` = the Matango) at cast + (30 dir, -5); update `0x824dad38`: n = 4 / 6 / 8 spores (type < 4 / < 8 / else) with flag 0 and n with flag 1, cue 0x50. Spore `0x824daea8` (vtable `0x821ec600`, frames 44..47 / anim 10, damage (8, 0xf)), update `0x824db270`: fade rate r = rand(100, 200) x 0.1; v = (30 (kx + 0.5 dir), 90 ky): flag 0 kx = 0.7 x (1, -1, 2, -2, ..) by index, ky = 0.6 + rand(0, 50) x 0.01; flag 1 kx = rand(-20, 20) x 0.1, ky = 0.5 + rand(0, 50) x 0.01; per frame vy -= 75 dt, |vx| > 500 braked, a wall / floor probe 5 px ahead pushes v back by 8 x the overlap (+-5); scale min(3 t, 1); fade from 0.6 s by r x 60 dt, alpha 255 - fade. Box 10 x 10 only for flag 0 while fade < 178.5; the first enemy hit turns a spore's hit off (`0x824dc360`). Probe overlap depth = the probe's return value, CONFIRMED 2026-11-18 ("Probe overlap" below, PS-P1).

## Exe read (Opus 2026-11-18; CONFIRMED)
- **Probe overlap** (spore update `0x824db270`, listing around the `0x823c2720` / `0x823c2d80` calls): the overlap stored in `+0x194` (x) / `+0x198` (y) is the **probe's return value**, not a fixed 5 px: the wall probe `0x823c2720` at (x + 5 x d, y) returns the signed penetration (negative = inside, FACTS / STAGES.md "floor probe returns min(...)"); a result >= 0 gives 0, else `+0x194` = the result (moving one way) or its negation (the other way); the floor probe `0x823c2d80` at (x, y + probe) the same for `+0x198`. The push-back is then 8 x that overlap, clamped +-5 (as built). Build PS-P1.

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 15 (FACTS "Attack-info builder"): o0c 1024, o08 100 -> **0x80004002**, knock |o08| = 100. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: the spore goes **harmless, without the push** (`0x824dc050` skips the push without an owner entity; `vt+0x84` `0x824dc360`). Godot: CC-CH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): 10 x 10 centred, flag-0 spores only, while fade < 178.5; the first enemy hit turns a spore's hit off (`0x824dc360`) (`charlotte_poison_spores.gd` HALF 5); flags 0x80004002 knock 100 (CH-F1), power category 8 row 15, re-hit 15 f; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw (2026-11-21 audit): the burst object draws nothing (spawner); spores = matan0 frames 44..47 + anim 10, scale min(3 t, 1), fade from 0.6 s at rand(10, 20) x 60 / s (built 2026-10-29, probe depth PS-P1 2026-11-18).
- [x] 9. Sounds (2026-11-21 audit): cue 0x50 at the burst (`charlotte_poison_spores.gd` SE_BURST); cast voice `VX_CHA_WAZA26` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED / GAP items, each with what we shipped:
    - hit flags 0x80004002, knock 100: shipped with no hit_flags / knock_speed meta on Charlotte objects (CH-F1, open)
    - breakable enemy shots: shipped through CharacterSpells.hit_bones and ends the spell like an enemy contact (item 6); CH-R9 tag still open in the doc
    - spore probe push (PS-P1): built 2026-11-18; push 8 x probe overlap, clamped +-5 (no gap)
  - [x] b. Cross-checked against the PS3 classes **`ShotHoshi`** (burst / spawner) and **`ShotHoshiChild`** (spore); **not** `ShotBrauSmnPoison` (that is Brauner's summon, made by `Brau::getSmnPoison`; the inventory pairing was wrong). Evidence: `ShotCreate::Learning::CreatePoisonPore` and `Soul::CreatePoisonPore` both allocate **0x1ac** (Xenon burst `0x824dac28`) and store the vtable whose slots 0 / 1 are the `ShotHoshi` destructors (TOC entry `0x2460`; Hoshi = spore). **Agrees.** `ShotHoshi::Update` (680 B, = burst update `0x824dad38`) body read: n from the type byte `+0x9e` (<= 3 -> 4, <= 7 -> 6, else 8), SE **0x50** at the burst (`StgSound::PlayPos`), then n children with flag 0 and n with flag 1: exactly the doc's '4 / 6 / 8 with flag 0 and n with flag 1, cue 0x50'. `ShotHoshiChild` (ctor `(owner, Point2, FLIP, index, flag, slot)`, object 0x1a8): `UpdateParallel` (4884 B) = spore update `0x824db270`, `SetAttackCollision` (480 B) = the 10 x 10 box, `OnHitCallback` (968 B) / `OnHitObject` (32 B) / `OnDamage` (24 B) = the contact slots (`0x824dc050` / `0x824dc360`), Initialize, PostInitLoading; no effect class. Shipped `CharlottePoisonSpores` matches structure and counts; no mismatch.
  - [x] c. Names: `ShotHoshi` / `ShotHoshiChild` are shared with the enemy Matango (`Matan0`, which has `Mash` / `Leaf` / `Smoke` spore-spray helpers; same classes the shield.md `EnemyMoldSpore` row lists). Directly read: burst object size 0x1ac, spore 0x1a8, the n-by-type ladder and SE 0x50 in `ShotHoshi::Update`. The spore's float constants (gravity 75, braking, 178.5 box gate) were not located.
  - [x] d. Nothing marked: the a-step lists no INFERRED item the demo can settle (probe push PS-P1 and the box gate are Xenon-confirmed; CH-F1 / CH-R9 are Godot build items). The structure reads (burst count ladder, SE, child counts) corroborate the Xenon values; code reads, so no 'CONFIRMED [PS3]' tag and no FACTS.md edit. Left open, with reason: the spore's PS3 body (4884 B) was not compared line by line; Xenon remains the value source.
