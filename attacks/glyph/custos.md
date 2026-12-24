# Dextro Custos / Sinestro Custos (weaponset DLC rows 0x89 / 0x8a, global ids 188 / 189)

Kind: glyph (weapon type 19, X / Y hand; DLC shot DLL). Used by: [Shanoa](../../characters/shanoa.md). Opus pass 2026-12-24: every class routine read from the listing of both DLL images (no Ghidra run). **Built 2026-12-24** (`ShanoaCustos`, `tests/characters/shanoa_custos_test.gd`). The rendered sprite is a **wolf's head** (Dextro black with fire, Sinestro white with ice), not an arm as this page first said.

This corrects the older text "rows 0x89 / 0x8a have no host object and Shanoa cannot equip them" (weapon-type/glyphs.md, FACTS "Shanoa weapon cast argument"): the exe factory has no case for them, but the caller then asks the DLC shot DLL registry.

## Sources (CONFIRMED)
- **Equip**: DLC pack 04 rows, `o36` = 32 = bit 5 = char id 6 = Shanoa only (equip gate `0x823c98b0`). They drop from chapter 10 chests (loot/chests.md, Normal and Hard).
- **Path**: dllShanoa's weapon Enters (`0x83251680` stand, `0x832518d8` crouch, `0x83251ba0` air) push `0x8325ac90(row, type 1, a, 0)` for rows 0x85, 0x86, 0x89, 0x8a. Queue type 1 -> `0x82487ef8` case 10 -> `0x8248a0e0`, which returns 0 for 0x89 / 0x8a; then `0x82487ef8` looks up `0x82486ab0(10, row)` and builds the shell `0x8248e1c8`. The two DLLs report exactly (10, 0x89) and (10, 0x8a) (`0x84c919d0`; DLC_ENEMIES.md "Shot DLL registry").
- **DLLs**: `dllshotGlyphDextroCustos` (base `0x84c80000`) and `dllshotGlyphSinestroCustos` (base `0x84d00000`), images in `_scratch/dllshot/all/`. Their class code (`+0x118e0..+0x12300`) is word for word the same except the row, the sprite path and data addresses. Addresses below are the Dextro ones.
- **Data** (`weaponset_dlc_named.json`): ATK `o1c` 9 .. `o1e` 54 (weapon ATK with the glyph mastery, as Lapiste), MP 0, re-hit `o28` = 0x18ff -> byte 0 = 24 frames = 0.4004 s, element word 0xd (Dextro: slash, pierce, fire) / 0x15 (Sinestro: slash, pierce, bit 4), blow -300 -> strong knock 0x20000. Hit flags (builder `0x82533088`, category 10, player owner): **Dextro 0x800201a2, Sinestro 0x800202a2** (attacks/player-contacts.csv has the same element, strong bit and 24 frames).
- **Sprite**: `data/skill/ram0C/p_ram0C.opd` (Dextro) / `ram0D/p_ram0D.opd` (Sinestro), DLC package dir 02: one anim `o`, 12 frames x 3 ticks (36 t). Every frame spans about (-45, -24) .. (38, 20), pivot (0, 0). **Box (-24, -22) 62 x 40 on frames 0..7** (0.4 s), none on 8..11. The two sets have different sheets and palettes.

## Routines table
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x84c918e8` | object 0x33c B, vtable `0x84c81d60`; all motion fields 0; `+0x2fc` = 1 (ask for the owner's feet point), `+0x2f6` = 1 (ask for the owner's DLL state), `+0x20a` = 0 (no tile-hit effect) | CONFIRMED | FAITHFUL |
| init `+0x10` | `0x84c91ac0` | f `+0x320` = +1 facing right (`+0x21c` == 0), else -1. Part: anim 0 once, hidden until the first update, flip 2 when facing left, layer 3, depth by the hand byte `+0x209`: **X (0) 10000 = behind the players, Y (not 0) 25000 = in front** (statics `0x84cb1428` / `0x84cb1434` = 5000 x 2 / x 5, players 15000). v `+0x328` = **188.235 f** px/s, a `+0x324` = v x -2.94118 = **-553.63 f** px/s^2. Hit on | CONFIRMED | FAITHFUL |
| start `+0x14` | `0x84c91c08` | **SE 0x145** (`SE_BS_GEGOS_CHAKUTI`) at the position, once | CONFIRMED | FAITHFUL |
| update `+0x24` | `0x84c91c28` | below | CONFIRMED | FAITHFUL |
| vertex hook `+0x34` | `0x84c91f10` | part 0 is drawn as 2 x 1 quads; sets two corner vertices of the packet to alpha 0 (offsets `+0x1c / +0x94` facing right, `+0xe4 / +0x10c` facing left): the **rear edge of the head fades out** toward Shanoa. Which corner each offset is = INFERRED from the two facing cases | CONFIRMED (writes) | built (`_draw`, rear corners at alpha 0) |
| tile / guard / contact `+0x38..0x4c` | `0x84c99df8` | empty stub: passes walls, guards and enemies (**pierces**); no hurt bit, so nothing can break it (rule 9: no) | CONFIRMED | FAITHFUL |

The hand byte: shell `+0x9f` -> DLL vt+0x1a0 (`0x82491d08`) -> `+0x209`; it is the last argument of the push = the request kind (item `+0x68` in `0x8244ca98`): **X = 0, Y = 1**.

## Update (CONFIRMED, `0x84c91c28`)
1. **Crouch ease** `+0x334`: with the owner's DLL state in {7, 8, 0xa, 0x13, 0x18, 0x1b} (crouch in / crouch / slide / heavy landing / crouch swing / crouch hurt, the list of `Player.beam_feet_state()`): set to 16 at once on the first update, later += 75 dt up to 16. In any other state -= 75 dt down to 0.
2. **State 0** (first update): anim 0 from its first frame, shown; offset (dx, dy) = X hand **(16 f, -32)**, Y hand **(8 f, -24)**; -> state 1.
3. **State 1**, 0.34 s: v += a dt, stopped at 0 (never backward). So the head lunges about **32 px** forward and slows to a stop (33.6 px at 60 Hz: the first update already moves, shared tail `0x84c91eb0`). At 0.34 s: v = 0, **hit off** -> state 2.
4. **State 2**, 0.3 s: alpha = (1 - t / 0.3) x 255, white. -> state 3 = removed.
5. Every update, last: dx += v dt; **position = owner's feet point (`0x82448998`: box centre x, feet y) + (dx, dy + ease)**. The head rides on Shanoa for its whole 0.64 s; the facing is the one at the cast.

So a press shows a wolf's head that starts 16 px (X) or 8 px (Y) in front of her, 32 / 24 px above her feet, lunges 32 px forward in a third of a second and fades. Reach from her centre: box front edge 54 px (X) or 46 px (Y) at the start, 86 / 78 px at the end. One hit per enemy (re-hit 0.4 s is longer than the 0.34 s of hit time).

## Pose and voice (CONFIRMED, dllShanoa)
- Body anims of the "other rows" group, as Lapiste: X 0x49 / 0x4a / 0x4b, Y 0x4f / 0x50 / 0x51 (38 t), no recovery. SE 0x1d at the Enter. Built.
- Voice vt+0x45c(1, row) (`0x832513a8`): **0x1e `VX_SHA_WAZA11`** for 0x85 / 0x89 / 0x8a, 0x1f `WAZA12` for Pneuma, through `0x8325b908` (clears the pending voice, then 30 %), so the normal attack voice never plays with these four weapons. Built (CU-V1).

## Player attack checklist
Steps from METHOD.md; `[~]` = partial.
- [x] 1. Routines table: above, every own slot.
- [x] 2. Costs and gates: MP 0, Shanoa only, weapon type 19; both hands; stand, crouch and air.
- [x] 3. Cast state: weapon states 0x17 / 0x18 / 0x19, pushed at the Enter.
- [x] 4. Spawn: one shell object per press.
- [x] 5. Object state machine: above.
- [x] 6. Boxes: frame box, mirrored, frames 0..7 while hit is on.
- [x] 7. Damage: weapon ATK 9..54 with the glyph mastery, re-hit 24 f, flags above.
- [x] 8. Effects and draw: above; no particles.
- [x] 9. Sounds: SE 0x145 at the start, voice above.
- [x] 10. Edge cases: no removal when the owner is hurt (the shell has no owner cut, DLC_ENEMIES.md "Owner point"); two presses give two heads.
- [ ] 11. Docs: FACTS rows proposed 2026-12-24.
- [x] 12. Render `tests/tools/shanoa_custos_render.gd` (both hands and facings, looked at 2026-12-24) and `shanoa_custos_test` (38 checks; freed with her).
- [~] 13. PS3 demo audit (names only, bodies not read; to finish with the build, when there is shipped behaviour to compare):
  - [x] a. INFERRED: which packet corner each vertex offset of the fade hook is.
  - [~] b. Twin: `Shot_Dll_GlyphDextroCustos` / `Shot_Dll_GlyphSinestroCustos` (`dllshotglyphdextrocustos.ppu.sprx`, `..sinestrocustos..`). Own methods match the Xenon set by role: `Initialize` = init, `PostInitLoading` = start, `UpdateParallel` = update, **`DrawOpdDissolve`** = the vertex hook, `GetOpdPath`, `GetDllInfo`; `Update` is a 4-byte stub; no hit reaction override, as on Xenon.
  - [x] c. More from the demo: the name `DrawOpdDissolve` supports "the rear edge dissolves"; its 140-byte body could settle (a).
  - [ ] d. Nothing settled yet.

## Fix list (built 2026-12-24)
1. [x] **CU-B1 build the Custos heads.** Asset: add `skill/ram0C` and `skill/ram0D` to the DLC sprite loop in `tools/rebuild_assets.mjs` (beside ram13 / RAM12 / ram06) -> `fx/skill/dlc_ram0c`, `dlc_ram0d`. Code: a new `ShanoaCustos` shot, pushed from `ShanoaAttack._on_swing_start` for rows 0x89 / 0x8a (today `_push_weapon_shot` runs only for 0x85 / 0x86, `weapon_dir` is empty and the swing has no box), values above; `beam_feet_point()` / `beam_feet_state()` give the feet point and the crouch list; hits through the weapon shot walk like Lapiste with flags 0x800201a2 / 0x800202a2 and re-hit 0.4004 s. Test (`shanoa_test`): equip id 188 on X and 189 on Y; the shot exists after the press; X starts at feet + (16 f, -32), Y at feet + (8 f, -24); 32 px +-0.5 further at 0.34 s; an enemy is hit once, none after 0.34 s; gone at 0.64 s; a walking Shanoa carries it; crouch cast sits 16 px lower; X draws behind her, Y in front; freed with her. Render both facings.
2. [x] **CU-V1 weapon glyph voices** (`ShanoaAttack._attack_voice`): rows 0x85, 0x89, 0x8a -> variant 0x1e, 0x86 -> 0x1f, each at 30 %, instead of the ATK1..4 roll; Confodere and Bare Knuckles keep the roll. Test: forced roll with Lapiste plays `VX_SHA_WAZA11`, with Pneuma `WAZA12`, never `ATK*`.
