# Featherblades (Charlotte spell 14)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 14 | Featherblades | 10 | 9/54 | 1 | `0x824d6c10` (offset +-20) | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 14 | Featherblades | `821ec2e8` | **built**, section 3c (the Harpy soul class) |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 14 Featherblades | `0x824d6c10`, blade `0x824d6d88` / `0x824d70c8` | `CharlotteFeatherblades` | F; box I |

## Facts (verbatim)
- **Featherblades** (`CharlotteFeatherblades`, the Harpy soul class): factory case 14: cast + (20 dir, -5); `0x824d6c10`: n = 1 / 2 / 3 for type < 4 / < 8 / else, heading (dir, 0); blade `0x824d6d88` (vtable `0x821ec2e8`, `p_harpy.opd` anim 8, damage (0, 0x20) = soul 32 Harpy 9 / 54, re-hit 1 f). Update `0x824d70c8`: angle by index (n odd: 0, then -/+ pi/6 / (n - 1) steps; n even: -/+ 15 deg), cue 0x3e for the middle blade; hidden 0.1 s; v = heading x 300, scale +0.1 per frame; after 1 s, a tile contact (`0x824d7750`, kinds 1 / 8 excluded) or the first enemy hit (`0x824d77e0`): hit off, alpha -= int(960 dt) per frame, removed. Box = the harpy frame's own 10 x 10 box about the pivot, not scaled (FB-B1), frame drawn about its OPD pivot, not centred (FB-D1): both CONFIRMED, see below.

- **Box** (Opus 2026-11-18): the class region slot 30 is the shared frame-box region `0x824844b8`: every shown part registers every box of its current OPD frame, taken through `0x823d34e0` (box minus the frame pivot, mirrored with the part flip) **without scale or rotation** (the scaled path `0x823d3700` runs only when `+0x15a` is set, and no Charlotte class writes `+0x15a`: capstone scan of `0x82480000..0x82580000` finds writes only in `0x82481f30` (base), `0x8249230c`, `0x8252a99c`, `0x8252ddd0`). So each blade's box is the harpy frame's own box, **not scaled** (FB-B1).

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 14 (FACTS "Attack-info builder"): o0c 4, o08 100 -> **0x80000082**, knock |o08| = 100. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

## Exe read 2026-11-21 (Opus): blade frame placement (CONFIRMED data + shared draw)
- The shared part draw places the OPD frame so that its pivot sits on the part point (`0x823d34e0`, FACTS rows 347 / 389). Harpy anim 8 frames 18..21: pivot (8, 8), canvas offset (1, 1) / (1, -4) / (1, -1) / (1, -4), sizes 16 x 16 / 16 x 24; box (3, 3, 10, 10) -> (-5, -5, 10 x 10) about the pivot (as built). Godot draws the frame centred, which is 1 px left (and 1 px up on the 16 x 16 frames): fix item **FB-D1** (`charlotte_featherblades.gd`): offset = (ox - px, oy - py) with `centered = false` (as `charlotte_flame_shot.gd`), rotation about the pivot.

- **Candle contact (2026-11-23, CONFIRMED)**: the blade **fades** (`0x824d7780` filter p4 0 -> `vt+0x84` `0x824d77e0`). Godot: CC-CH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects. (frame boxes unscaled / unrotated, read 2026-11-18)
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw (FB-D1 built 2026-11-21, `charlotte_test` "FB-D1"; the text below is the audit before the build): blades scale +0.1 / frame, alpha -= int(960 dt) after the end, turned a + pi, never mirrored (built); no trail in the exe; the frame is drawn centred in Godot but the exe places the OPD pivot (8, 8) on the point (frames 18..21: 1 px right / down): FB-D1.
- [x] 9. Sounds (2026-11-21 audit): cue 0x3e for the middle blade (`charlotte_featherblades.gd` SE); cast voice `VX_CHA_WAZA25` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left). Render: blades fan out and fade on both facings. **Art turn read 2026-11-19 (Opus)**: the blade part is never mirrored (start `0x824d6f60` sets no flip); at the launch (update `0x824d70c8` state 0) its angle (part vt+0x64) is set once to -(a) - pi with a = acos(heading.x) signed by heading.y (`0x825c0368`) = the heading angle: Godot rotation = a + pi (a right-going blade is the left-pointing art turned half round). Built in `CharlotteFeatherblades._ready`; render re-run: the feathers point along their flight on both sides. The start also sets scale 0.3 (vt+0x50, `0x821c1240`) before the 0.1 per frame growth.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - none tagged INFERRED / INFERRED / GAP in the body; every value is CONFIRMED
    - frame placement (FB-D1, was centred): shipped OPD pivot placement, built 2026-11-21
    - art turn (CONFIRMED 2026-11-19): shipped rotation = heading angle + pi, never mirrored
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: **TRIAGE 2026-12-11: CLEAN (vtable map + symbol sizes + call lists, no Ghidra; name-level matches stay INFERRED). Inventory correction: the twin is `ShotHarpyAura` (PS3 name of the "Feather Edge" soul / Featherblades spell), not the `Harpy` enemy and not `Effect::Feather`** (those are the enemy's own death / trail feathers, harpy.md). Link: `ShotCreate::Learning::CreateFeatherEdge` (0x6deefc) and `Soul::CreateFeatherEdge` (0x6e43a0) both end in `ShotHarpyAura::Create(uint, Point2 const&, PLAYER::DIR, int, uint)` (0x6c91e8, 520 B = our wrapper `0x824d6c10`: n blades by type, offset +-20 x dir); harpy.md already INFERRED the same pairing. Own overrides of `ShotHarpyAura` vs Xenon vtable `0x821ec2e8` (Xenon N = PS3 N+1): `Initialize` 228 B, `PostInitLoading` 560 B, `UpdateParallel` 3444 B (= update `0x824d70c8`: hidden 0.1 s, v = heading x 300, scale +0.1 per frame, 1 s then contact end, fade), `OnHitObject(uchar)` **48 B = our tile slot `0x824d7750`** (`0x824d7780 - 0x824d7750` = 0x30 exactly: identical size corroborates), `OnHitCallback` 124 B (= `0x824d7780` filter p4 0 -> vt+0x84; Xenon span 0x60 = 96 B), `OnDamage` 28 B (= `0x824d77e0`, the first-enemy hit that starts the fade), and **no child / effect routine** (no `Add*` / `Effect::` call in the class names), agreeing with "no trail in the exe". Godot `charlotte_featherblades.gd` has the matching set (angles by index, scale +0.1, 960 / s fade, box 10 x 10 about the pivot, `on_hit` fade). No mismatch, no fix.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `ShotHarpyAura` (the blade class; harpy.md says SE `AURABIRD`), the creators `ShotCreate::{Learning,Soul}::CreateFeatherEdge` (the PS3 spell name "Feather Edge"), and the identical 48 B tile slot. Possible follow-up (Ghidra, not run): `ShotHarpyAura::Create` / `UpdateParallel` constants (300 px/s, 0.1 s wait, pi/6 steps, 960 fade) as a cross-check only; already CONFIRMED from Xenon. No shader / data read.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none to settle: `a` has no INFERRED item (every value CONFIRMED from Xenon, FB-D1 built). The mapping `Xenon blade class `0x821ec2e8` = PS3 `ShotHarpyAura`` stays INFERRED (name + sizes, bodies not read); recorded here and in harpy.md, no FACTS.md change.
