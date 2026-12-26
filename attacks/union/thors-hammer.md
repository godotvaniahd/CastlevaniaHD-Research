# Thor's Hammer (unionset row 149)

Kind: union. Stub created by `tools/attack_stubs.mjs`: nothing read from the exe yet, nothing built unless noted below. Data row: `assets/json/unionset_named.json`, id 149, game text: "Call upon the power of a
lightning god.".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. **Routines (vtable `0x821f0760`; slots not named are the skill base's):**

  | Slot | Routine | Ours | Verdict |
  |---|---|---|---|
  | ctor | `0x8254b470` | `UnionThor.setup`, `_ready` | FAITHFUL |
  | 2 Load | `0x8254b6c8` | `DraculaThor._ready` (sp05_02 / sp05_03) | FAITHFUL |
  | 4 pre-step | `0x82534b18` (`+0x16c` -> removed) | not needed: nothing sets the flag (step 10) | - |
  | 5 Tick | `0x8254b7f0` | `DraculaThor._physics_process` (hammer, bolts, 3.0 / 4.0 s) | FAITHFUL |
  | 9 Draw | `0x8254c038` | `DraculaThor._draw` (the ball between the bolts, `thor_ball_test`) | FAITHFUL |
  | 26 Update | `0x8254be40` | `_step_ball`, bolts end with it | FAITHFUL |
  | bolt 26 / 30 / draw | `0x8254ce38` / `0x8254cb40` / `0x8254d800`, `0x8254e240` | the bolt class in `dracula_thor.gd` | FAITHFUL |
  | wall spark | `0x8254ec18` | `DraculaThorSpark` | FAITHFUL |
  | hammer | `0x82568508` | `DraculaThorHammer` | FAITHFUL |
- [x] 2. (COOP.md "Dual Crush", built `stage/dual_crush.gd`) MP o14 = 60 from EACH player (both >= 60, each pays on own console), 0.05 s contact in |dx| <= 24 / |dy| <= 8, idle states 1 / 4, not in Survival. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. (COOP.md, built) DLL 0x22 standby anim 0xec -> 0x23 -> 0x24 anim 0xed: joiner glide 0.3 s, wait 0.5 s, push, then o1a / 59.94 s = 3.00 s; early ends floor loss / host abort. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn (CONFIRMED 2026-12-11, built `0313541`): union object `0x8254b470` (vt `0x821f0760`, row 5) at the owner's **body centre** (`0x82448730`), placing the hammer at point + `(0, -16)`; ctor delay `+0x188` = **1.0 s** (DRA3 sets 1.5), param 1 -> kind `+0x184` (0 = normal, 1 = mirrored); first tick (slot 5 `0x8254b7f0`) spawns one hammer object `0x82568508` (Mjollnir, weaponskillset id 124 / category 4 row 10), then four bolts `0x8254c578` after the delay.
- [x] 5. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04; 2026-12-11): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Push spawn point (was "owner's feet"): shipped owner body centre (`union_thor.gd:23-24`), hammer at point + `(0, -16)` (`union_thor.gd:35`); built in `0313541`.
    - Joiner param 1 = ctor kind 1 (mirrored, `+0x184` = -1, INFERRED from DRA3's two calls): shipped `thor.kind = 1 if param == 1 else 0`, `sgn = -1 / +1` (`union_thor.gd:30-31`); now CONFIRMED from Xenon below.
    - Hammer knock (was 0 / weaponskillset row 10 o08 unchecked): shipped **100** (`HAMMER_KNOCK`, `union_thor.gd:7,13`; built in `0313541`).
  - [x] b. Shipped behaviour cross-checked against the PS3 classes: **agrees on all shipped gameplay after `0313541`.**
    - PS3 twins (EBOOT; Xenon slot N = PS3 slot N + 1 for N >= 1): **`CShot_ThorsHammer`** (parent), **`CShot_ThorsHammer_Thunder`** (bolt), **`CShot_ThorsHammer_ThunderHit`** (wall spark).
    - Parent: PS3 3 `Initialize` (`0x005856c0`) -> Xenon 2 Load `0x8254b6c8` (`sp05_02.dds` / `sp05_03.dds`); PS3 6 `UpdateSerial` (`0x006f2194`) -> Xenon **5 Tick `0x8254b7f0`** (first tick spawns hammer `0x82568508` at point + `(0, -16)` with flip = `(kind != 0)`; second tick sets hammer power `+0x110 = union_p' * 1.2` (`0x821c0710`); counts down `+0x188`; spawns 4 bolts; at 3.0 s sets bolt `+0x214 = 1` once; at 4.0 s calls `vt+0x58` end); PS3 27 `UpdateParallel` (`0x005a0ec8`) -> Xenon **26 Update `0x8254be40`** (on owner-gone `+0x16c` or release `+0x16d`, calls `vt+0x58` on every live bolt handle `+0x1cc..+0x1d8`, then `+0x17 = 1`); PS3 10 `Draw` (`0x005d988c`) -> Xenon 9 base Draw `0x824827f0`; PS3 25 `PostInitLoading` (`0x00571ca8`) -> Xenon 24 Init stub `0x825f4170`.
    - Bolt & spark: PS3 `CShot_ThorsHammer_Thunder` 6 `UpdateSerial` (`0x006a33e4`) / 27 `UpdateParallel` (`0x005873f4`) -> Xenon 26 Update `0x8254ce38` (157-point jittered chain, 0.08 s wall spark); PS3 31 `SetAttackCollision` (`0x00646e3c`) -> Xenon 30 Region `0x8254cb40` (±15·w px band while `w >= 0.25`). PS3 `CShot_ThorsHammer_ThunderHit` 10 `Draw` (`0x005c7464`) / 27 `UpdateParallel` (`0x00587274`) -> Xenon `0x8254ec18` (no OPD part -> registers no box, harmless).
    - **Joiner kind 1 mirroring CONFIRMED in Xenon `0x8254b7f0`:** `v = (+0x184 <= 0)` is passed to `Function_82568508` (hammer flip), and bolt 0 is constructed with heading `+0x184` (`fStack_110`) while bolts 1..3 use `(i-1)·2π/3 + π` — matching `union_thor.gd:30-31`.
  - [x] c. More the demo can give for this file: names the three-way split (`CShot_ThorsHammer` / `_Thunder` / `_ThunderHit`) and confirms the parent bolt-handle cleanup loop (`0x8254be40`) on host release; no additional gameplay values needed.
  - [x] d. Settled: body-centre spawn + `(0, -16)` hammer offset, ctor delay 1.0 s, hammer knock **100** (weaponskillset id 124 / category 4 row 10 o08 -> `hammer +0x18` via `0x82533088`; bolts keep row 149 knock 300), and joiner param 1 = kind-1 mirror (all CONFIRMED from Xenon `0x8254b470` / `0x8254b7f0` / `0x8254be40` + weaponskillset; built in `0313541`). (The 2D approximation left open here is replaced: DRA3.md pass 5 / 8.)
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. (COOP.md / FACTS, built `UnionTable.power`) d = o0e 50 (TU), x 2 on Hard, d + (d/64 + 0.25) x INT, INT averaged with the partner's when +0xa70 resolves; re-hit o18 / 59.94 = 0.334 s per object; flags 0x80220402; knock |o08| 300. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself.
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 9. Sounds: every SE / voice with its trigger.
- [x] 10. **Edge cases (read 2026-12-26, CONFIRMED):** state 0x24 pushes the object with slot argument 0 (`0x830ab720(index, 0xb, param, 0, 0, 0, 6)`), and the host ends only the slots 1..4 of a hurt, dead or skeleton player (`0x8244ce88`, vt+0x58 = `0x8249c270` sets `+0x16c`). Nothing else sets `+0x16c` on it, so a hit, a petrify or the death of the caster never ends it: it runs by its own clock. Hits are held during 0x24 anyway (`dual_crush_test` "hit rule"). N players: one object per console. No target is kept, so none can be lost. Test: `dual_crush_test` "ends by its own clock after the owner is gone".
- [x] 11. Docs: values tagged; no INFERRED value left.
- [x] (`tests/coop/dual_crush_test.gd`, `tests/tools/dual_crush_render.gd`, the same object, reused) 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.

## Godot (M5/14, 2026-12-07)
- Built: `characters/common/union/union_thor.gd` = DRA3's `DraculaThor` (+ hammer object 0x82568508, 4 bolts) at the point + (0, -16), ctor delay **1.0 s** (DRA3 sets 1.5), bolts end 3.0 s, object 4.0 s. Bolts: union power / re-hit / flags; hammer: int(p' x 1.2), re-hit 0.0667 s, flags 0x80000402, its own re-hit list.
- Settled 2026-12-11 (`0313541`): the push's point is the owner's **body centre** (`0x82448730`), the joiner's param 1 = ctor kind 1 (mirrored, `+0x184` = -1, confirmed in `0x8254b7f0`), and the hammer's knock = **100** (weaponskillset id 124 o08; bolts keep 300).
- The "2D approximation" noted here until 2026-12-26 was out of date: the draw routines were read in DRA3.md pass 5 / 8 and are built with their projection and strips.

## Shots (rule 9)
- Breakable by player attacks: **no** (DRA3.md: flags without bit 3, no hurt box; the hammer object 0x40000402 / player 0x80000402 has no bit 3 either). Union objects never hurt players.

## PS3 audit fix list
- [x] `PS3-thors-hammer-1` (**built** in `godot` commit `0313541`; tests: `dual_crush_test` 165 PASS / 0 FAIL, `dracula_form3_shots_test` 76 PASS / 0 FAIL): hammer knock corrected 0 -> **100** (weaponskillset id 124 / category 4 row 10 o08 = 100 -> `hammer +0x18` via `0x82533088`; `UnionThor.HAMMER_KNOCK`); spawn confirmed at owner body centre (`0x82448730`) with hammer at point + `(0, -16)` and joiner param 1 = kind-1 mirror (`0x8254b7f0`).
