# Hymn (Maria beast row 4)

Kind: spell. Used by: [Maria](../../characters/maria.md).
Migrated 2026-11-01 from `docs/MARIA.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Beast (global id) | MP o24 | ATK L1 o1c | Max o1e | Re-hit o28 (f) | o08 | o0a | o0c | o26 | Item id |
|---|---|---|---|---|---|---|---|---|---|---|
| 4 | Hymn (143) | 10 | 8 | 64 | 1 | 50 | 20 | 66 | 5 | 2215 |

## Facts (verbatim)
- **Hymn (row 4)**: stand Enter plays **0xde -> OPD 37 `SING`** (frames 76, 77 alternating, 5 x 8 t + a **50 t** hold = **90 t, 1.5 s**, anim mode 2 = loop flag), pushes
  `(4, type 8, 0, flag 1)` and sets the voice slot `obj+0x320 = 0x1e` (the singing voice; only when not busy, `0x8349b530`). **Hymn cannot be cast in the air**: the air Enter
  `0x834917f8` with row 4 calls `vt+0x10` (state exit) instead of pushing. The DLL has no Hymn-specific update (no hold-to-sing loop): the song is the host object's.
- **Hymn (CONFIRMED code; `0x82529510`, `0x82529718`, `0x82529978`, `0x82529c98`, `0x82529db8`, `0x82529df0`)**: the main object has no hit box. It follows the caster (cast point = **feet + (0, 5.5)**, MEASURED 3c, then 16 px up) and releases **seven notes**: the table at
  `0x821c3320` (float time, int frame): **0, 0.358, 1.684, 1.977, 2.26, 2.655, 3.102 s** with the `es00` frames **8, 9, 8, 8, 7, 7, 8**; the first note on the first update, each next timer = the difference of the times, notes spawn at the caster's
  current position. A note drifts **60 px/s** along the cast facing and waves: vy = sin(angle) x speed, angle +pi per second from 0, speed 30 + 5 per second. A touched tile, a solid object **or an enemy** ends it (hit off, speed 0,
  alpha -2 per second, removed at 0). Lifetime cap 60 s; **no off-screen cull** (CONFIRMED, see "No off-screen cull" below and subweapon-shot.md 2: the map border reads as a wall; the old Godot 1000 px cull was removed, HY-C1; a logged note flew 492 px, 3c). Damage category 7 id 4, re-hit 1 f (a note hits once because it vanishes). The DLL's Hymn
  **state lasts 4.727 s (MEASURED: `maria_hymn` main-object timer +0x174 reaches 4.729 s on the last frame of player state 0x17, 283 frames)** (`0x83482150`, update `0x834915d0`: ends when the state time reaches it unless a state change request is pending, which also cancels the voice): she keeps singing after the last note (3.1 s). There is **no heal or
  buff in the object code**; the singing is notes that hurt.
- **Hymn notes (7 notes)**: **angle = pi x life and speed = 30 + 5 x life exactly** (+0x178 / +0x188), vx = -60 (facing left; 60 x dir), vy = sin(angle) x speed (to 0.1 px/s). Spawn x = the caster's x, **y = feet - 10.6**. The cast state starts at tick 74.1; the notes come out at 75.0 / 97.2 / 177.4 / 195.4 / 212.8 / 236.8 / 263.5:
  the gaps 22.2 / 80.2 / 18.0 / 17.4 / 24.0 / 26.7 t equal the table differences (21.5 / 79.4 / 17.6 / 17.0 / 23.7 / 26.8) plus about half a tick each (an overshooting timer is not carried), so the **table 0 / 0.358 / 1.684 / 1.977 / 2.26 / 2.655 / 3.102 s is MEASURED**, first note 1 tick after the state starts.
  The state ended at tick 358.9 (4.747 s; 4.727 s decoded). **Wall**: two notes hit the same wall: the position stays on the unclamped step (x 279.7 -> 278.649, no push-out) in the tick the probe 7 px ahead enters the wall tile (wall edge x 272), velocity 0,
  then **alpha -2 / s (1.0 -> 0.6 in 12 ticks) and scale +0.5 / s (1.0 -> 1.1 in 12 ticks)**, the object is freed 30 ticks (0.5 s) after the hit. The other five notes lived to the end of the log (up to 8.7 s): **no enemy hit and no off-screen cull was seen**; one note flew 492 px (the old 480 / 1000 px cull guesses were wrong: there is no cull, CONFIRMED below).

## Routines table (checklist step 1, Opus 2026-11-15)
Singer object `0x82529510` (vtable `0x821ef030`, no hit box: pre-step `0x82529718`, update `0x825298f8`), note class vtable `0x821ef0c8` (category 7 id 4).
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| DLL Hymn Enter / Update | `0x834914d8` (row 4) / `0x834915d0` | anim 0xde 90 t loop, push `(4, type 8, 0, 1)`, voice 0x1e `VX_MAR_WAZA11`, refused in the air, state ends at 4.727 s | FAITHFUL | `MariaSpells` |
| singer update | `0x825298f8` | note table `0x821c3320` (times 0 / 0.358 / 1.684 / 1.977 / 2.26 / 2.655 / 3.102 s, es00 frames 8 9 8 8 7 7 8) | FAITHFUL (MEASURED) | `MariaHymn` |
| note +0x08 / +0x60 | `0x82529b60` / `0x82529c00` | sprite / activation | FAITHFUL | `MariaHymnNote._start` |
| note +0x14 | `0x82529c50` | **60 s cap** | FAITHFUL | - |
| note +0x68 | `0x82529c98` | 60 px/s along the facing, vy = sin(pi t) x (30 + 5 t) | FAITHFUL (MEASURED) | `_update` |
| note +0x6c tile | `0x82529db8` | probe 7 px ahead (MEASURED): stop, alpha -2 / s, scale +0.5 / s, freed after 0.5 s | FAITHFUL | `_on_tile` |
| note +0x90 = +0x94 | `0x82529df0` | **the same stop on a guard region, an enemy and a breakable shot** | FAITHFUL | `_on_enemy` |

- **No off-screen cull (closes the 2026-10-29 question)**: shots have no room / camera cull (shared subweapon doc 2: `0x824823a0` read whole) and the tile read is solid outside the map, so a note ends at the first wall or the map border, else at the 60 s cap. Godot's former 1000 px cull goes (HY-C1).

**Hit flags (shared builder `0x82533088`, read 2026-11-15)**: element word and knock value per damage category: category 0 (souls) element `+0x12`, knock `+0x10`; category 1 (subweapons) element u32 `+4`, knock `+8`; categories 2..9 (Charlotte / Yoko / Maria / Shanoa ... records) element u16 `+0x0c` (o0c), knock `+8` (o08); category 10 (weapon table) element u32 `rec+8`, knock `rec+0x0c`. Element bits 0..7 -> 0x20 << i, 9 / 10 / 11 / 12 -> 0x2000 / 0x4000 / 0x8000 / 0x800000; a negative knock ORs 0x20000 and |knock| goes to the shot `+0x18`; owner part 0x80000002 for a player. **Hymn notes (category 7 row 4)**: o0c 66 = bits 1 + 6 -> **0x40 | 0x800**, o08 +50: flags **0x80000842**. Godot: flags 0x80000842 built (M-F1 done, see item 6 / fix list 2).

- **Candle contact (2026-11-23, CONFIRMED)**: a note **ends** (`0x821ef0c8` `+0x94` `0x82529df0` -> `vt+0x6c(0)` `0x82529db8`); the main object has no box. Godot: CC-MA-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-15).
- [x] 2. Costs and gates: MP 10 at the press, refused in the air (no MP paid); built.
- [x] 3. Cast state: 0xde 90 t, 4.727 s state, voice 0x1e; built.
- [x] 4. Spawn: notes at the caster's current position, y feet - 10.6 (MEASURED); built.
- [x] 5. Object state machine: drift / wave / stop rules; no cull (2026-11-15). Built (closing pass 2026-11-21): HY-C1 cull removed (`maria_fix_test` "HY-C1 no 1000 px cull").
- [x] 6. Boxes: es00 frame boxes (pivot (0, 0): M-P1 does not apply); one hit (stops on enemies, guards and breakable shots); flags 0x80000842. Built (closing pass 2026-11-21): M-F1 (`maria_fix_test`), breakable shots through `CharacterSpells.hit_bones` (BelmontShot -> `_on_enemy` = the note's stop), guard -> `MariaHymnNote._on_solid`.
- [x] 7. Damage: formula as the beasts, re-hit 1 f; built.
- [x] 8. Effects and draw: note fade / scale after a stop (MEASURED); built.
- [x] 9. Sounds: the singing voice 0x1e; no note SE; built.
- [x] 10. Edge cases: a state change request ends the song and cancels the voice; notes outlive it.
- [x] 11. Docs: FACTS Hymn line updated 2026-11-15.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/maria_yoko_attacks_render.gd -- maria` (Doves, the four beasts, Hymn, Xuan Wu: level 5, both facings, a hit dummy, snapshots 0.1 s .. 3 s, leftover nodes after 8 s = 0, looked at) + `maria_yoko_attacks_free_test.gd` (level 1 / 9 / air, both facings, caster removed mid-flight: nothing left; Xuan Wu = state, no object; its half damage / no flinch stay in `maria_fix_test`). Fixes: Zhu Que afterimage trail never freed (now stops with the bird and frees itself), Hymn notes called a freed spell host after the caster was removed (bound method).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included. **CLEAN: the one open slot (singer `IsBusy`) is read and is a generic lifecycle query, no gameplay gap (2026-12-12).**
  - [x] a. INFERRED / INFERRED / GAP items, each with what we shipped:
    - no INFERRED / INFERRED / GAP item left open in the body; no clearly-INFERRED reading found
    - stale line fixed 2026-12-12: the 'Hit flags' line now reads "Godot: flags 0x80000842 built (M-F1 done)" to match item 6 / fix list 2.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map + symbol sizes); the one open slot now **read from Xenon** (2026-12-12). Notes `CShot_Onpu` agree slot by slot (Xenon N = PS3 N + 1): 3 Initialize 148 B (= sprite +0x08), 6 UpdateSerial 72 B (= +0x14 the 60 s cap), 25 PostInitLoading 96 B (= activation +0x60), 27 UpdateParallel 348 B (= move +0x68), 28 OnHitObject 60 B (= tile stop +0x6c), 37 OnShieldHitCallback and 38 OnNoneShieldHitCallback, **both 108 B** (= Xenon +0x90 / +0x94, the doc's `0x82529df0`: guard / enemy / shot all stop the note). Singer `CShot_HolySong` own: Initialize / PostInitLoading stubs, UpdateSerial 536 B (= pre-step `0x82529718`), UpdateParallel 796 B (= update `0x825298f8`), no hit slot (= "no hit box"). **Resolved: PS3 slot 19 `CShot_HolySong::IsBusy()` = Xenon slot 18 / `vt+0x48` of `0x821ef030` = `0x825298c8`** (read from `_scratch/rebuild/default.pe`). Xenon `0x825298c8` returns `Function_824835C8(this) != 0`; `0x824835C8` is the generic GameObject "are my attached child objects still busy" helper — it checks the `+0xc8/+0xd8` child-object arrays (calls each child `vt+0x28`), clears the `+0x149` flag and returns false once none are busy. HolySong **overrides** IsBusy to this (a plain `Shot` uses the base, e.g. `ShotImp` slot 19 = `Shot::IsBusy`). **It is a generic shot / child busy query** (the same `0x824835C8` is also folded into the player-level busy aggregator `0x82492f20`), **not a Hymn-specific gate**. It checks the attached-child arrays, *not* the 7 note handles at `+0x188`, so the independent note shots are not held by it (matches "notes outlive the singer"). The Hymn cast **state** is ended purely by the DLL's 4.727 s timer (`0x83482150`, MEASURED) — IsBusy does not keep the cast alive, and the singer object is freed at the timer regardless of the flying notes. **Agrees: no observable gap.** Godot manages object lifetime directly and ends the cast by the same 4.727 s timer, so IsBusy needs no Godot counterpart. (Pinning the exact *virtual* caller that would gate a re-cast was not completed — the busy query is generic and does not change observable behaviour within the cast state; left as a minor open note, M8/04 backlog.)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `CShot_HolySong` (singer; `Create(owner, Point2&, PLAYER::DIR, int, uint)`) and `CShot_Onpu` (onpu = note; `Create(owner, Point2&, bool, int, int, uint)`). **The PS3 `CShot_Onpu::Create` args are now settled from Xenon (2026-12-13), correcting the old "presumably flip, frame, delay" guess** — see "CShot_Onpu::Create args (settled)" below. The note table (0 / 0.358 / 1.684 / 1.977 / 2.26 / 2.655 / 3.102 s, frames 8 9 8 8 7 7 8) stays MEASURED; a Ghidra read of `CShot_HolySong::UpdateParallel` (796 B) would only cross-check it. No shader / compiled data, no child effect class (the notes are the only children, as in the doc).
  - [x] d. INFERRED items the demo settles marked CONFIRMED: the `CShot_Onpu::Create` argument meanings (were a guessed INFERRED parenthetical, now CONFIRMED from the Xenon ctor `0x82529978` and its singer caller `0x82529718` / `0x82529510` / factory `0x82488560`). The IsBusy slot is documented (Xenon-read); it carries no value and no faithfulness gap. No FACTS.md line changes (the cast / hit-flag lines were already correct); nothing left open beyond the minor caller note in b.

### CShot_Onpu::Create args (settled, CONFIRMED Xenon 2026-12-13)
`CShot_Onpu::Create(owner, Point2& pos, bool, int, int, uint)` — Xenon note ctor `0x82529978(this, owner, pos, p4, p5, p6, p7)`, called from the singer's UpdateSerial `0x82529718`. The old doc guess "flip, frame, delay" was wrong: there is **no delay arg** (the stagger is the singer's own spawn timer `+0x17c`, reset each note to the table time-difference). Real meanings:
- **owner** = the singer's owner handle (`singer+0xa4` = Maria).
- **pos** (`Point2&`) = the singer's current tracked position (`singer+0x2c/+0x30`, which follows the caster's feet), so each note spawns at the caster's live position.
- **bool** = **flip / facing**, from `singer+0x178` (= `PLAYER::DIR != 0`, set in the singer ctor `0x82529510`); the ctor turns it into the note's x-velocity sign (`note+0x34 = (flip ? -1 : +1) * base`), i.e. the 60 px/s drift direction.
- **int (first)** = the **attack rank / level**, forwarded unchanged from `CShot_HolySong::Create`'s `int` arg via `singer+0x9e`; the factory `0x82487ef8` fills it with `max(level-1, 0)`. It feeds the category-7 power (`0x82533878`) and re-hit (`0x82533c60`), so every one of the 7 notes carries the same damage level.
- **int (second)** = the **es00 start frame**, the per-note table value {8, 9, 8, 8, 7, 7, 8} indexed by note order (`0x821c3320` region), stored at `note+0x180` and used as the sprite frame.
- **uint** = a forwarded slot-kind byte (`singer+0x9f`, from `CShot_HolySong::Create`'s `uint` arg / factory `param_8`); set but not gameplay-load-bearing for the note motion.

Correct-as-shipped: Godot already spawns the notes staggered by the singer with the measured frames, facing and category-7 damage; this only upgrades the doc text, no fix needed.

## Sonnet fix list (Hymn)
1. [x] **HY-C1** remove the 1000 px cull from `MariaHymnNote` (exe: map border = wall, 60 s cap).
2. [x] M-F1 flags 0x80000842; breakable shots end a note (`_on_enemy`).
