# R. Fire Bomb (DLC subweaponset local 14, id 1565)

Kind: subweapon (DLC shot DLL). Used by: Jonathan, Julius, Richter, Simon (equip mask `o20` = 0x21c, char ids 3 / 4 / 5 / 10). Data row: `assets/json/subweaponset_dlc_named.json` local 14 (global id 1565), game text: "A "fire bomb" used by an ancient vampire hunter.". Shared notes (records, sprites, fan cross-check): [RETRO_SUBWEAPONS.md](../../RETRO_SUBWEAPONS.md). Opus RE pass 2026-11-17: DLL image `_scratch/rebuild/dlcpk/02/dll/shot/dllshotSubFCholywater.dll` (`tools/xex_extract.mjs`, base `0x84600000`), decompile `re/dllSubFCholywater_decompiled.c`; host shell slots from [DLC_ENEMIES.md](../../DLC_ENEMIES.md) "Shot hit slots" (`vt+0x38` tile, `vt+0x40` flag-0x10 guard region, `vt+0x44` the shot's attack touched a body (bit 8: enemy or breakable shot), `vt+0x48` the shot was hit by an attack, `vt+0x4c` hit past the budget). CONFIRMED unless tagged.

## Routines table
Class vtable `0x84601da8` (slots read from the image 2026-11-17; `0x84610010` = `blr`).
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| init (+0x10) | `0x84611ae8` | bomb k = 0: part 0 = anim 1 `holy w` of UY0a looped (`vt+0x2cc(1, 1, 0)`), cast + (0, -8), vx = 100 c, gravity 640, 30 s cap; pillar k = 1: part 0 = **p_FCcommon anim 5 `holy water`** once (`vt+0x2cc(5, 0, 1)`: sprite list 1); both: part 1 = **p_FCcommon anim 2 `fire small`** once, hidden (`+0xad` = 0), flip 2 when rand(0, 1000) < 500, layer 5 (read 2026-11-22) | FAITHFUL (pillar sprite + bomb pop built 2026-11-22, AT-P1-3) | `BelmontRetroFirebomb`, `BelmontRetroPillar` |
| update (+0x24) | `0x84611de8` (bomb), `0x846120b8` (pillar) | bomb: state 1 spawns pillar k = 1 at its position (+ ground distance `+0x8d`) and is removed; state 2 (end flag `+0x32c` from the guard slot or the 30 s cap): part 0 hidden, part 1 (the FCcommon pop) shown, state 3 waits for its anim end (`+0xac`), then state 4 removes it; pillar: after 0.5 s age spawns the next 14 c forward while generation < table[level] (`0x84601d0c` 0,0,1,1,1,2,2,2,3), with the parent power / flags / re-hit (`vt+0x1cc / 0x1c4 / 0x1d0`) and flags word 0x80000042 as the request default; **removed when its anim 5 ends** (part `+0x28` -> state 4 -> `vt+0x158`): p_FCcommon anim 5 = frames 12..16 twice, 9 ticks each, the last 7 + frame 12 for 2 = **90 ticks (1.5 s)** | FAITHFUL (life = anim 5, 90 ticks, built 2026-11-22) | same |
| tile (+0x38) | `0x846123c8` | first time only (`+0x318` == 0): state 1 (= light the pillar), timer `+0x320` = 0, velocity 0 | FAITHFUL (`_on_tile` lights) | same |
| guard (+0x40) | `0x84612388` | **end** (`+0x32c` / `+0x32d`, velocity 0, hit off): a guard region puts the bomb out, **no pillar**; the update then shows the FCcommon anim 2 pop (16 ticks) before removing it | built (RF-G1 + the pop, AT-P1-3) | same |
| contact (+0x44) / hit (+0x48) | stub | none: the flying bomb pierces enemies and breakable shots; +0x48 is anyway **Never called for a player owner** (the shot's region has no hurt bit 8: RETRO_SUBWEAPONS.md "Hurt region of a player shot", 2026-11-22) | FAITHFUL | same |
| +0x3c / +0x4c | stub | none | - | - |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-17).
- [x] 2. Costs and gates: MP o10 = 12, shared request.
- [x] 3. Cast state: shared throw state.
- [x] 4. Spawn: cast + (0, -8); pillars on the ground, 14 px apart.
- [x] 5. Object state machine: bomb arc, pillar chain by the level table; a guard region ends the bomb without a pillar (RF-G1) built (`retro_subweapons_test`); pillar life = its anim 5 = p_FCcommon `holy water`, 90 ticks (read 2026-11-22; built 2026-11-22, AT-P1-3).
- [x] 6. Boxes: UY0a holy w box (-4, -4, 8, 8) on the bomb; pillar boxes = its anim 5 frames (p_FCcommon frames 12..16: (-4, -16, 7, 17), (-5, -14, 10, 15), (-5, -17, 10, 18), (-10, -15, 20, 16), (-9, -17, 18, 18); built 2026-11-22); flags 0x80000902 (o06 72 -> 0x100 | 0x800, o08 +150); pierces.
- [x] 7. Damage: shared formula o0a 12 .. o0c 72; re-hit 20 f; pillars carry the parent power.
- [x] 8. Effects and draw (**built 2026-11-22, AT-P1-3**): bomb UY0a anim 1; **read 2026-11-22**: sprite list 1 of the DLL (name slot `0x84611a30`: 0 = `data/skill/UY0a/p_uy0a.opd`, 1 = `data/enemy/DLL_FCcommon/p_FCcommon.opd`) = the shared FC effect set (`godot/assets/enemies_dlc/02/dll_fccommon`), so the pillar is **p_FCcommon anim 5 `holy water`** (frames 12..16, 90 ticks, played once, flip 2 when c < 0 (thrown left) like the bomb, layer 5) and the bomb's end (guard / 30 s cap) shows **anim 2 `fire small`** (frames 2..5, 4 / 4 / 5 / 3 ticks, random flip) before removal. Built: `BelmontRetroPillar` plays FCcommon anim 5 (layer 5), `BelmontRetroFireBomb._pop` plays anim 2 once with a random flip; tests in `retro_subweapons_test`.
- [x] 9. Sounds: none in the DLL (no vt+0x404 / 0x408 / 0x40c call). Godot's `BelmontRetroPillar._start` no longer plays SE 0xab (removed 2026-11-22, AT-P1-3).
- [x] 10. Edge cases: one pillar chain per bomb; Lv 5 = 2 pillars by the table (wiki says 3: V check stays).
- [x] 11. Docs: FACTS retro line updated 2026-11-17.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/subweapon_render.gd` (ids 1563..1567, levels 1 / 5 / 9, both facings, 0.2 / 0.8 / 1.6 s snapshots, thrower released, leftover count 5 s after the end = 0; run for Jonathan and with the last arg `simon` through Simon's kit, looked at: arcs, facings and counts match the table) + `subweapon_free_test.gd` (every shot frees itself when the thrower is removed mid-flight, levels 1 / 9, both facings; `-- simon 1563 1567` for Simon) + `retro_subweapons_test` (flight, copies, pillars). Gaps stay as named in step 5 / 8.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **CLEAN**: none open.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **CLEAN (names only, no Ghidra body)**: agrees: PS3 `Shot_Dll_SubFCholywater` (DLC sub shot DLL (our dllshotSubFCholywater, vtable 0x84601da8)); values Xenon-CONFIRMED in this doc, no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why Names only: the class name and its vtable slot names (no new values; the PS3 symbol index carries no data tables). None further.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason No INFERRED item settled by the demo; nothing to mark CONFIRMED. none open.

## Sonnet fix list (R. Fire Bomb, 2026-11-17)
1. [x] (built 2026-11-17) **RF-G1** `BelmontRetroFirebomb._on_solid` (guard region): end the bomb (vel 0, box off, remove next frame) without lighting a pillar; `_on_tile` keeps lighting it.
