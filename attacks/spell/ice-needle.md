# Ice Needle (Charlotte spell 7)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 7 | Ice Needle | 15 | 6/24 | 1 | `0x8248c830` -> `0x824cfba0` (0x188, offset +-30) | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 7 | Ice Needle | `821ebf78` (spawner), `821ec030` (needle) | **built**, section 3c (the Frozen Shade soul class) |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 7 Ice Needle | `0x824cfba0`, needle `0x824cfe48` / `0x824d0388` | `CharlotteIceNeedle` | F; back-off y, box CONFIRMED 2026-11-18, trail built (IN-T1) |

## Facts (verbatim)
- **Ice Needle** (`CharlotteIceNeedle`, the Frozen Shade soul class): wrapper `0x8248c830`: spawner `0x824cfba0` at the cast point, ring offset (30 dir, -5); 4 needles at 0.26 / 0.52 / 0.79 / 1.05 s (90 (i + 1) < 343.775 t, `0x824cfd00`). Needle `0x824cfe48` (vtable `0x821ec030`, `p_mg06.opd` frame 7 or 8, damage (0, 0x28) = soul 40 Frozen Shade 6 / 24, re-hit 1 f); ring centre = body centre + offset every frame (`0x824d01c8`). Update `0x824d0388`: cue 0x1f3; ring for 2.75 s: x = cx + 15 s sin 6t, y = cy + 40 cos 6t, scale 1 - 0.25 sin 6t, brightness 204 + 51 cos 6t, alpha +600 / s (hit on at 255); back-off 250 px/s for 0.17 s; then vx = 800 s (cue 0x1f4), after 10 s alpha -500 / s; a tile contact (`0x824d0c68`, kinds 1 / 8 excluded) or an enemy hit (`0x824d0ce0`): cue 0x17c, hit off, vx = -150 s, spin 20 deg / frame, alpha -300 / s, removed. Back-off y (follows the ring) and box (frame 7 / 8 box 44 x 8, unscaled, unrotated) CONFIRMED 2026-11-18, frost trail read and built (IN-T1): see below.

- **Box** (Opus 2026-11-18): the class region slot 30 is the shared frame-box region `0x824844b8`: every shown part registers every box of its current OPD frame, taken through `0x823d34e0` (box minus the frame pivot, mirrored with the part flip) **without scale or rotation** (the scaled path `0x823d3700` runs only when `+0x15a` is set, and no Charlotte class writes `+0x15a`: capstone scan of `0x82480000..0x82580000` finds writes only in `0x82481f30` (base), `0x8249230c`, `0x8252a99c`, `0x8252ddd0`): the needle frames 7 / 8 box (-22, -4, 44, 8) as built, also during the turn (not rotated).

- **Back-off y** (Opus 2026-11-18, needle update `0x824d0388` state 1): during the 0.17 s back-off the y line still runs every frame: y = ring centre y (`+0x16c`, the caster's body centre + offset, refreshed each frame) + 40 cos(6 t) with t (`+0x17c`) still advancing; only x leaves the ring (x -= 250 s dt from its own value). So the build's "y keeps following the ring" is **CONFIRMED** (no change; the y switch to its own `+0x30` base is reached only after the back-off, when the state changes the same frame).

## Exe read 2026-11-19 (Opus): the frost trail (CONFIRMED code + VMX listing; lifetime see the note)
- **Emission** (needle update `0x824d0388`): in state 1 (ring, once t > 0.1 s) and state 2 (flight), every update where int(t x 60) mod (5 + rand(-2, 2)) == 0 (a fresh divisor 3..6 each update, `0x825c08c8`) calls `0x824d0d50`.
- **Particle** (`0x824d0d50` -> ctor `0x824d0f98`, 0x9c B, base `0x822334a8` with `data/opd/skill/mg/p_mg06.opd`, vtable `0x821ec0c0`, update `0x824d1430`; VMX read with `tools/ghidra/vmx128.mjs`): **p_mg06 frame 11 + rand(0, 7)** (frames 11..17: 16 x 16 / 16 x 8 ice crystals), at the needle point + (**-20 x s + rand(-100, 100) x 0.1**, 0) (s = +1 facing right, -1 left: 20 px behind the needle, +-10 px jitter), normal blend, alpha 255; stores minus the needle's velocity (+0x74), the ring point, a flight flag (state 2).
- **Motion** (`0x824d1430`): factor k (+0x7c) starts 0; in the ring phase k -= 80 dt with a floor of 0.1 (so k = 0.1 from the first update) and the crystal moves at -needle velocity x k (the ring needle's own velocity is 0: it does not move); in the flight phase k stays 0 (it never moves) and only its stored vy grows by 5 / s (unused while k = 0). Alpha = 255 - fade x t. **Corrected 2026-12-28 (IN-T3): the start values here (k = 0, fade 0) are only the constructor's; the on-load routine replaces them, see "Exe read 2026-12-28" below.**

Fix item **IN-T1** (`godot/characters/charlotte/attacks/charlotte_ice_needle.gd`): drop a p_mg06 frame 11..17 crystal (static, normal blend) 20 px behind the needle (+-10 px x jitter) on frames where int(t x 60) % randi_range(3, 6) == 0, during the ring (t > 0.1 s) and the flight; stand-in life: free them with the room (stage clear of effects) or after 10 s until V answers (superseded by IN-T2: no cull, CONFIRMED below).

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 7 (FACTS "Attack-info builder"): o0c 20, o08 200 -> **0x80000282**, knock |o08| = 200. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

## Exe read 2026-11-21 (Opus): frost crystal life (**WRONG, superseded by "Exe read 2026-12-28"**: the on-load routine was missed)
- The crystal (`0x824d0f98`, update `0x824d1430`) returns "remove" only when its alpha or life runs out, and both are disabled (fade 0, life 65535 s). Nothing else culls it: the effect list add `0x822328e8` and the per-frame flush `0x82232d20` / `0x82232d80` (`0x82232628` adds, `0x82232720` removes) only move entries into the scheduler's update / draw lists, with no position, camera or room test; the effect base update `0x822285a8` only integrates velocity and tests the remove flag `+0x35`; the list is torn down only at game shutdown (`0x82221d60`). So **the frost crystals stay where they fell** for the rest of the stage (drawn wherever the camera shows them). Not read: a cap on live effects in the scheduler (if the pool fills, the allocation `0x825fc4b0` fails and new effects are simply not made).
- Fix item **IN-T2** (`godot/characters/charlotte/attacks/charlotte_ice_needle.gd`): no 10 s life on the crystals; they stay until the stage is left (free them with the stage / scene).

- **Candle contact (2026-11-23, CONFIRMED)**: the needle **shatters** (`0x82498bc8` -> `vt+0x84` `0x824d0ce0`: SE 0x17c, state 3). Godot: CC-CH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects. (frame boxes unscaled / unrotated, read 2026-11-18)
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw (2026-11-21): frost trail built (IN-T1); **crystal life corrected 2026-12-28, IN-T3**; before: read 2026-11-21 ("Exe read 2026-11-21"): no timer and no cull; **IN-T2 built 2026-11-21**: crystals stay until the stage is freed (render shows ~200 left after 8 s: by design; `charlotte_spells_free_test` ignores them).
- [x] 9. Sounds (2026-11-21 audit): SE 0x1f3 (ring start), 0x1f4 (launch), 0x17c (contact) (`charlotte_ice_needle.gd`); cast voice `VX_CHA_WAZA18` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners); the ring centre follows the caster until launch (`0x824d01c8`).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED / GAP items, each with what we shipped:
    - hit flags 0x80000282, knock 200: shipped with no hit_flags / knock_speed meta on Charlotte objects (CH-F1, open)
    - breakable enemy shots: shared hit_bones path only, no shot reaction for Charlotte (CH-R9, open)
    - frost crystals: no timer, no cull, stay until the stage is freed (IN-T2, built 2026-11-21); open (not read): whether the effect scheduler caps live effects
  - [x] b. Cross-checked against the PS3 classes **`ShotFreeze`** (spawner) and **`ShotFreezeChild`** (needle); `ShotCreate::Learning::CreateIceNeedle` allocates **0x188** (Xenon spawner `0x824cfba0`, 0x188 B) and stores the `ShotFreeze` vtable (TOC `0x2480`); `ShotIceBreak` / `ShotCocytus` are unrelated (other casters). **Agrees.** `ShotFreeze` overrides only Initialize / Terminate / PostInitLoading / `Update` (580 B, = spawner update `0x824cfd00`: needle count 4 stored at `+0x178`, compares `ToDegree(t x rate)` with `(i + 1) x (constant / count)`, the doc's '90 (i + 1) < 343.775 t', one needle per step; constants not pinned). `ShotFreezeChild` overrides Initialize, PreUpdate, `Update` (392 B), `UpdateParallel` (3636 B) = needle update `0x824d0388`, PostInitLoading, `OnHitCallback` (124 B), `OnHitObject(uchar)` (312 B) = tile `0x824d0c68`, `OnDamage` (276 B) = `0x824d0ce0`, and `AddEffect(Point2)` (828 B) = the frost-crystal drop `0x824d0d50` (body read: `RandRange(-100, 100)` jitter, `RandRange(0, 7)` frame offset, `Effect::OpdPattern` of 0x98 B (Xenon 0x9c B) registered with the effect manager, no fade parameter beyond that). Both contact bodies (OnHitObject and OnDamage) play **SE 0x17c** and set state 3: matches 'cue 0x17c, hit off' and the candle shatter (`vt+0x84` = OnDamage). Effect classes `IceSmoke` / `Ice_Effect` / `IceCrash` are not used by the needle. Shipped `CharlotteIceNeedle` agrees; no mismatch.
  - [x] c. Names: `ShotFreeze` / `ShotFreezeChild` (the Frozen Shade soul class too, `Soul::CreateIceNeedle`); read as code: SE 0x17c in both contact bodies, the frost-crystal drop's two `RandRange` calls (-100..100, 0..7) and effect size. New observation: `ShotFreeze::Update` stores `Item::Manager::GetSerialIDByTypeAndTypeID(8, 7)` into each needle (`+0x118`) and copies the spawner's flags (`+0xb0`) and type byte (`+0x9e`); no data table or shader.
  - [x] d. Nothing marked CONFIRMED [PS3] (code reads only). Left open, with reason: (1) the frost crystals' no-cull life (IN-T2) is an effect-manager behaviour (`Effect::Manager::Register`), not settled by the class names; (2) the needle's power source: the doc says damage `(0, 0x28)` = soul row 40 (6 / 24) while the PS3 spawner hands the child item (8, 7); if `Item::Type` 8 = the learning set, row 7 (6 / 24) is the same numbers, so the shipped 6 / 24 stands either way, and only a soul-level vs category-8 mastery formula difference could matter (shipped uses the cast's learning formula); the `Item::Type` enum was not read. CH-F1 / CH-R9 stay Godot build items.

## Exe read 2026-12-28 (Opus): the crystal's on-load routine (CONFIRMED code + raw listing), IN-T3 built
- Vtable `0x821ec0c0` slot +0x40 = `0x824d10a8`, the effect family's on-load slot (base `0x82233ba0`), runs once when the effect list takes the crystal. It sets: k (`+0x7c`) = frand(100, 600) x 0.1; **fade (`+0x84`) = rand(4000, 9000) x 0.1 = 400..900 per second**; layer 5; additive; turn (`+0x88`) = frand(0, 2 pi); spin (`+0x8c`) = rand(-80, 80) x 0.1 rad/s; heading (`+0x74`) = unit(minus the needle's velocity), position += frand(-3, 3) across it.
- From the ring (flag `+0x98` = 0): heading = unit(ring centre - 20 s - crystal), k = k x distance x 0.06 (`0x821c4cc8`); the update brakes k by 80 / s down to 0.1. From the flight: k stays, heading y += 5 / s.
- So a crystal lives **0.28 to 0.64 s**, turning, drawn into the ring's centre or trailing behind the needle. The question to V ("do the crystals stay?") is answered: no.
- Found by the picture sheets of order 37 (crystals piling up around the caster). Test: `characters/charlotte_test` IN-T3; the three soul free tests and `charlotte_spells_free_test` count the crystals as leftovers again.
