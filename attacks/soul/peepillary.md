# Peepillary (soulset DLC package 7 row 7, local 0x54)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 7 id 7: MP o2a 12, ATK o22 9 .. o24 72, cap o34 9, re-hit o2e 20 f, element o12 4 (bit 2), knock o10 +100. Game text: "Summon a Peepillary.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-36**.

## Source: `dllshotSoulFumaKetsugan` (registry (0, 0x54))
Registry (0, 0x54) = `dllshotSoulFumaKetsugan` (base `0x85100000`, decompile `re/dllshotSoulFumaKetsugan_decompiled.c`, vtable `0x85101db0`; descriptor 0x4000010a, 10.0, 0.0), sprite lists 0 `data/enemy/DLL_ketsugan/p_ketsugan.opd`, 1 `data/enemy/DLL_fumacom/p_fumacom.opd`. Cast object = host shell with the soul row: flags **0x80000082** (element bit 2 -> 0x80, knock +100), knock 100, power 9 .. 72, re-hit 20 f; rank = level - 1 and the links carry the row values (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Second base-library layout ([killer-fish.md](killer-fish.md)).

**Room callback**: DLL `+0x24c` is set by the shell through vt+0x454 with `0x823c2148` (shell setup `re/xe_decompiled.c` line 385089) = `0x823c3150(stage, x, y)` = the **room index** at a point (as used by the shell's region builder `0x82484180`).

## A chain of eye pillars (init `0x85111ad8`, post-init `0x85111c48`, update `0x85111ca0`)
- **Init** (every link): dir = +1 for facing flag 0, else -1 (`+0x320`); part 0 = **p_ketsugan anim 1**, not looped, layer 5, depth 25000 (`0x8513144c`), flip 0 when dir > 0, else 2, palette row 1; the first link (child index 0) at cast point + (**20 dir, -48**); **hit on**; vt+0x17c(1). The link is the chain's last when its index >= table `0x85101d00`[rank] = **0, 1, 1, 1, 2, 2, 2, 2, 3** (byte `+0x326`): **1 link at level 1, 2 at levels 2..4, 3 at 5..8, 4 at level 9**.
- **Post-init** `0x85111c48` (listing re-read 2026-11-21, gap pass 2, CONFIRMED): all four probe bytes `+0x230..+0x233` on; offsets by slot (DLC_ENEMIES.md "Shot terrain probes": `+0x84` floor, `+0x8c` ceiling, `+0x94` left wall, `+0x9c` right wall; y offsets stay 0): **floor (32 dir, 0), ceiling (8 dir, 0), left wall (16 dir, 0), right wall (24 dir, 0)** (8 dir x 4 / 1 / 2 / 3, `0x85101d40..4c`). The build took them in the order floor / ceiling / left / right = 8 / 16 / 24 / 32: SO-G11. **Built 2026-11-21 (SO-G11, `soma_souls_g7_test`).**
- **Update**:
  - Not the last link: after **0.2 s** (`+0x31c`) it becomes the last and pushes the next link at (x + **32 dir**, y) (id (0, 0x54), child index + 1, facing word, the row power / flags / re-hit, depth = part depth, life word 5), **unless** a probe found terrain and the next point lies in another room than this one (room callback).
  - Blink in: for **0.2 s** (`+0x328`) the shown byte toggles every update, then shown.
  - **State 0**: when the part's frame counter (`+8`) reaches **5**: anim **3** restarted (not looped), anim speed 0 for that update, **state 1**.
  - **State 1**: anim speed 1; at the anim end (part `+0x28`): one OPD anim effect **p_fumacom anim 5** at the link (vt+0x4ac, depth 25000, layer 5), **state 2** -> removed.
- **Hit slots**: all stubs: pierces enemies, no tile / guard reaction.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x54) -> shell + DLL init `0x85111ad8`, post-init `0x85111c48`, update `0x85111ca0`; room callback `0x823c2148` (built 2026-11-21: SO-B2-36, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: first pillar at cast point + (20 dir, -48); one more every 0.2 s, 32 px further, up to 1 / 2 / 3 / 4 pillars by level.
- [x] 5. Object state machine: blink in 0.2 s, anim 1 to frame 5, anim 3 once, puff, removed.
- [x] 6. Boxes: p_ketsugan anim 1 / 3 frame boxes, flags 0x80000082, knock 100; pierces.
- [x] 7. Damage: soul formula on package 7 row 7 (9 .. 72), re-hit 20 f.
- [x] 8. Effects and draw: palette row 1, depth 25000 layer 5, blink in, p_fumacom anim 5 puff.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: a chain stops at a room boundary only when terrain lies on the stretch; links are independent of Soma.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-36.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-36): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep of the doc: none; init / post-init / update read from the DLL listing, CONFIRMED)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (structure by vtable map + symbol sizes, no Ghidra; name-level matches stay INFERRED): PS3 `Shot_Dll_SoulFumaKetsugan` (sibling enemy `DLL_FuKetsugan`, enemies/DLL_FuKetsugan.md b: agrees, no fix). Own overrides vs Xenon `dllshotSoulFumaKetsugan`: `Initialize` 488 B = init `0x85111ad8` (chain link, cast point + (20 dir, -48)), `PostInitLoading` 84 B = post-init `0x85111c48` (probe bytes), `UpdateParallel` 1172 B = update `0x85111ca0` (the whole chain / state step: no separate `Update`, `Shot_DllBase::Update` is inherited), `GetOpdPath` = p_ketsugan, `GetResourceNum` / `GetResourcePath` = the sprite lists. No `OnDamage` / `OnHit*` override (base defaults) = pierces and unbreakable (rule 9 agrees). [name-only pairing, no value depends; closed for C.3]
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names for the shot DLL; no data / shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item here; the pillar count by rank and probe offsets stay Xenon-CONFIRMED.
