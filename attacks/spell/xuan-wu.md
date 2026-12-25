# Xuan Wu (Maria RB, states 0x25 / 0x26 / 0x27)

Kind: spell. Used by: [Maria](../../characters/maria.md).
Migrated 2026-11-01 from `docs/MARIA.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Beast (global id) | MP o24 | ATK L1 o1c | Max o1e | Re-hit o28 (f) | o08 | o0a | o0c | o26 | Item id |
|---|---|---|---|---|---|---|---|---|---|---|
| 3 | Xuan Wu (141) | 0 | 0 | 0 | 10 | 0 | 1 | 0 | 2 | 2214 (RB) |

## Section copy (verbatim)
- Start `Function_8349B148(state)` (same body as Charlotte's start): ground mode, not busy, hit type `obj+0x2b4` 0, **RB press** (input word 2 bit 8), MP (`vt+0x90`) >= `obj+0x2fc`,
  then `ChangeState`, **pays `obj+0x2fc`**. The stand states ask for 0x25, back-dash / walk-type Updates (`0x83491900`, `0x83492388`, `0x834925e8`) for 0x26, the air ones (`0x83491b90`,
  `0x83491be8`, `0x83492200`) for 0x27.
- **0x25 stand**: Enter `0x83492060` plays **0xd9 -> OPD 33** (22 steps x 2 t, ~44-53 t), zeroes the air speeds (she stands still) and calls **`vt+0x218(1)`** (the same flag the Jonathan
  forward dash sets for 20 f, CHARACTER_PHYSICS.md; = obj+0x2b8 **no damage** (invulnerable), CONFIRMED, see CHARACTER_PHYSICS.md 0x25 row (`0x8244bf10`) and FACTS "Maria RB (Xuan Wu)"); Update `0x83492110` clears it (`vt+0x218(0)`) when the state timer `obj+0x238` reaches **0.5 s**
  (`0x83482144`); the end (`0x83492188`) clears it again and returns to idle.
- **0x26 crouch / 0x27 air**: Enter `0x83491c40` / `0x83491e78` play **0xea / 0xeb -> OPD 32** (2 steps x 20 t, a held pose), zero the speeds, set `obj+0x2bc = 0.5`, play sound **0x1e5** (entering
  from a state other than 0x27); the Updates (`0x83491d28`, `0x83491f50`) end the state when **RB is up** (-> idle / fall); the air Update turns into 0x26 on landing (sound **0x1e7**). Both sounds were missing in Godot until 2026-12-25 (`player.se`, test `characters/rb_sounds_test`).
- **No MP drain**: neither Update calls the MP slot (`vt+0x94`); Charlotte's per-frame drain (`Function_831C1FE8`) has no counterpart. The only cost is the press cost `obj+0x2fc`.
- **Press cost = 0 (CONFIRMED 2026-11-22, code + listing; was INFERRED from record o24)**: dllMaria's vt+0x22c / vt+0x230 (vtable `0x83483388`, slots -> `0x83493fc0` setter `stw` kind `+0x2f4` / id `+0x2f8` / cost `+0x2fc` / `+0x300`, `0x83493fd8` getter of kind / id) are never called by the DLL (no `0x22c` call in `re/dllMaria_decompiled.c`), and the ctor `0x834927a8` zeroes `+0x2f4..+0x300`. The host player init `0x82445d78` then reads (kind 0, id 0) through vt+0x230 and writes back `vt+0x22c(0, 0, 0x823ca298(0, 0), 0)`; `0x823ca298` returns 0 for kind 0 (default case). So the RB press costs **0 MP**; the Xuan Wu `beast4set` record `o24` = 0 is not read for it (the value agrees by coincidence). Same host path as Charlotte (bound-spells.md "Host caller of vt+0x22c").
- There is **no host object** for Xuan Wu (factory case 7, id 3 returns 0). What "protect you" does (damage immunity? block? a visible tortoise?) is not in the DLL beyond the `vt+0x218` flag;
  the tortoise art, if any, would be the 22-step OPD 33 anim. OPEN (V question).

## Routines table (checklist step 1, Opus 2026-11-15)
DLL states only (no host object: factory case 7 id 3 returns 0).
| Routine | Address | Role (read 2026-11-15) | Status | Godot |
|---|---|---|---|---|
| start | `0x8349b148` | ground mode, not busy, hit type 0, RB press, MP >= `obj+0x2fc`, ChangeState, pay | FAITHFUL | `MariaXuanWu.can_start` |
| 0x25 stand Enter / Update / end | `0x83492060` / `0x83492110` / `0x83492188` | anim 0xd9; speeds zeroed; **vt+0x218(1) = invulnerable** (the same slot as Jonathan's art invulnerability windows, art docs) until the state timer reaches 0.5 s | FAITHFUL (the flag meaning now CONFIRMED) | `invulnerable()` |
| 0x26 crouch / 0x27 air Enter | `0x83491c40` / `0x83491e78` | anims 0xea / 0xeb (held pose), speeds zeroed, **guard factor `obj+0x2bc` = 0.5** (DLL line `0x83482144`), SE 0x1e5 | Godot misses the guard factor (XW-G1) | `_enter` |
| 0x26 / 0x27 Update | `0x83491d28` / `0x83491f50` | end on RB up; air -> 0x26 on landing (SE 0x1e7) | FAITHFUL | `_skill_update` |
| hurt check | `0x8349a298` | **while vt+0x21c (`obj+0x2bc`) > 0 only hit types 0xb / 0xc enter a hurt state (0x1e); every other hit leaves her in the hold**; the resolver also cuts the damage by `1 - 0.5` (COMBAT.md) | built (XW-G1, `maria_fix_test`) | `PlayerDamage` |

- **What Xuan Wu does (closes the V question)**: tapping RB on the ground gives **0.5 s of invulnerability**; holding RB crouched or in the air is a **guard: half damage and no flinch** (except hit types 0xb / 0xc), exactly the Belmont Guard's guard factor. No MP drain, no object.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-15).
- [x] 2. Costs and gates: press cost `obj+0x2fc` = 0 (CONFIRMED 2026-11-22: kind 0 -> host init writes 0; record o24 not read), RB press, ground / air, not busy; built (`personal_skill_cost` default 0; comment fix MA-P1-1).
- [x] 3. Cast state: 0x25 / 0x26 / 0x27 anims, release ends the holds; built.
- [x] 4. Spawn: none (no host object).
- [x] 5. Object state machine: DLL states only; built.
- [x] 6. Boxes: none of its own; defence: invulnerable 0.5 s (stand), guard factor 0.5 and no flinch (holds). Built (closing pass 2026-11-21): XW-G1 `MariaXuanWu` (`maria_fix_test` "XW-G1 crouch hold: x 0.5, flinch only types 0xb / 0xc", "XW-G1 stand state: no guard").
- [x] 7. Damage: none dealt; damage taken x 0.5 in the holds (XW-G1).
- [x] 8. Effects and draw: anims 0xd9 / 0xea / 0xeb only; no effect object.
- [x] 9. Sounds: SE 0x1e5 at the hold start (not from 0x27), 0x1e7 on landing; built.
- [x] 10. Edge cases: hurt types 0xb / 0xc break the hold; RB up ends it; co-op per player.
- [x] 11. Docs: FACTS Xuan Wu line updated 2026-11-15.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/maria_yoko_attacks_render.gd -- maria` (Doves, the four beasts, Hymn, Xuan Wu: level 5, both facings, a hit dummy, snapshots 0.1 s .. 3 s, leftover nodes after 8 s = 0, looked at) + `maria_yoko_attacks_free_test.gd` (level 1 / 9 / air, both facings, caster removed mid-flight: nothing left; Xuan Wu = state, no object; its half damage / no flinch stay in `maria_fix_test`). Fixes: Zhu Que afterimage trail never freed (now stops with the bird and frees itself), Hymn notes called a freed spell host after the caster was removed (bound method).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included. **CLEAN: Xenon confirms the shipped two-regime behaviour (2026-12-12).**
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - RB press cost: 0 MP (was INFERRED from record o24; CONFIRMED 2026-11-22 from code, `0x823ca298` returns 0 for kind 0; o24 not read)
  - [x] b. Shipped behaviour cross-checked against the PS3 class and settled against Xenon (value source), 2026-12-12. PS3 has two Genbu action classes `MariaAction_GenbuStand` / `MariaAction_GenbuAir` (no sit / crouch twin) vs three Xenon states 0x25 / 0x26 / 0x27; both Initialize/Term call `PlayerAction::SetDamageReduceRate`, both Updates run `CheckDamage` / `Pad::IsPressed`. **Xenon answers to the three questions (CONFIRMED, `re/dllMaria_decompiled.c` + DLL image `_scratch/mx/Maria.pe`, base 0x83480000):**
    - Value passed to `SetDamageReduceRate`: the **crouch Enter `0x83491c40`** (and air Enter `0x83491e78`) write `obj+0x2bc = 0x83482144 = 0.5` (image read: `0x83482144` = 0.5). This is the guard factor. The **stand Enter `0x83492060` does NOT** write `+0x2bc`; the stand tap uses `vt+0x218(1)` (full invulnerability) instead. So the "damage-reduce rate 0.5" belongs to the hold states (0x26 / 0x27), not the tap (0x25).
    - 0.5 s limit in Update: **yes, in the stand Update `0x83492110`** — it clears `vt+0x218(0)` once the state timer `obj+0x238` (`p[0x8e]`) reaches `0x83482144 = 0.5` s; the end `0x83492188` clears it again and returns to idle 1. (The crouch/air Updates `0x83491d28` / `0x83491f50` have no timer — they end only on RB-up.)
    - Which posture enters it: the **tap** (0.5 s i-frames) is the stand state 0x25; the **hold** (0.5 damage-reduce + no flinch) is the crouch 0x26 / air 0x27. Exactly the shipped `MariaXuanWu` behaviour.
    - `0x83492060` has no `.pdata` entry so it is absent from the decompile (known gap, GHIDRA.md); its `vt+0x218(1)` is corroborated by the stand Update and end both clearing `vt+0x218`.
    - **Agrees.** The PS3 2-class design (Stand sets the reduce rate and has no timer) merges tap+hold differently and is an older/different demo design, so that PS3-vs-Xenon difference stays INFERRED for Xenon; Xenon is the value source and confirms the shipped build. No mismatch, no fix.
  - [x] c. more from the demo: names `MariaAction_GenbuStand` / `MariaAction_GenbuAir` (Initialize, Update, Term, onFinishAnime), `PlayerAction::SetDamageReduceRate` (the real name of `obj+0x2bc`), `PlayerAction::CheckDamage` / `SetDamageSpeed`; confirms no host object (no `Genbu` shot class anywhere in the symbol index). No shader / data.
  - [x] d. INFERRED items the demo settles: the RB press cost was already CONFIRMED from Xenon code (not from the demo). The stand/crouch/air split is CONFIRMED from Xenon above (not CONFIRMED [PS3]: Xenon-read, not directly-read compiled data). Nothing left open; the PS3 2-state merge is noted INFERRED-for-Xenon in b and does not change the shipped build.

## Sonnet fix list (Xuan Wu)
1. [x] **XW-G1** `MariaXuanWu`: `damage_factor()` = 0.5 in the crouch / air holds (as `BelmontGuard.damage_factor`), `flinches(hit_type)` false except types 0xb / 0xc; stand state keeps `invulnerable()` for 0.5 s (now CONFIRMED). Update the header (no more "OPEN").
