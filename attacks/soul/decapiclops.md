# Decapiclops (soulset DLC package 7 row 9, local 0x56)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 7 id 9: MP o2a 12, ATK o22 12 .. o24 96, cap o34 9, re-hit o2e 20 f, element o12 136 (bits 3, 7), knock o10 +200. Game text: "Summon a Decapiclops.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-38**.

## Source: `dllshotSoulFumaDokugan` (registry (0, 0x56))
Registry (0, 0x56) = `dllshotSoulFumaDokugan` (base `0x85200000`, decompile `re/dllshotSoulFumaDokugan_decompiled.c`, vtable `0x85201e08`; descriptor 0x40000102, 10.0, 0.0), sprite lists 0 `DLL_dokugan/p_dokugan.opd`, 1 `DLL_fumacom/p_fumacom.opd`, 2 `DLL_hibashira/p_hibashira.opd`: the shot DLL of DLL_FuDokugan / DLL_Ryukotsu ([DLC_ENEMIES.md](../../DLC_ENEMIES.md) "Shot (0, 0x56)", [DLL_FuDokugan.md](../../enemies/DLL_FuDokugan.md) "Shots"; enemy side built as `DllShotFumaDokugan`, its header = the full mode description). Cast object = host shell with the soul row: flags **0x80001102** (element bits 3, 7 -> 0x100 | 0x1000, knock +200), knock 200, power 12 .. 96, re-hit 20 f; rank = level - 1 and the children carry the row values (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Mode = child index `+0x284` & 0xf (bits 4..7 = sub): a cast has index 0 = **mode 0, the head**.

## Player cast (init `0x85211af8`, post-init `0x85212198`, update `0x85212270` for mode 0)
- **Head** (mode 0): no spec velocity -> dir from the facing flag; player owner: y -= **56**; v = 0, **hit off**; part = **p_dokugan anim 2** ("head open") looped, flip 2 when dir > 0; post-init: palette row 1, shot timer `+0x31c` = 0 (an enemy owner starts at 1.0 s). Update: life 3 s (self hit -> 7 -> 8); the part's shown byte toggles every update (the head flickers); **state 0**: timer -= dt; at <= 0 (the first update for a player): timer += 1, **one ball** spec at (x + **10 dir**, y + **16**), id (0, 0x56), velocity **(dir, 0.5)** (unit later: 26.6 deg below the facing), facing word, the row power / flags / re-hit, life word 5, mode **1 (levels 1..4), 0x11 (levels 5..8), 0x21 (level 9)** (an enemy head sends 0x21 along its own direction, twice); then **state 1**: **1.0 s**, then 7 -> 8 -> removed.
- **Ball** (mode 1, sub 0 / 1 / 2; enemy-side code, `DllShotFumaDokugan` header): v = unit x **170**, hit on, p_fumacom anim 3 at anim speed 2.0, palette cycle; a tile contact -> explosion (fumacom anim 4 once at speed 0.5, rotated to the contact normal); **sub >= 1 (level 5+)** adds four mode-2 fragments at +-36 / +-72 deg around the normal (200 px/s, gravity 460, flags |= 8); **sub 2 (level 9)** adds one mode-3 fire pillar (p_hibashira) along the normal. All carry the row values.
- **Rule 9 (reverse)**: the ball and pillar have no hurt bit (row flags 0x80001102): enemy attacks cannot break them; the fragments OR bit 3 (8) into their flags (Init, as for the enemy) but the attack slot `0x85212bb8` reacts only to a hurt hit from a region that passes the team test (co-op partners; the caster's own regions share its owner handle).

- **Candle contact (2026-11-23, CONFIRMED)**: only a rain skull (mode 4) stops, once (DLL vt+0x44 `0x85212cf8`); modes 1 / 2 / 3 fly on. Godot: CC-SO-2; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x56) -> shell + DLL init `0x85211af8`, post-init `0x85212198`, update `0x85212230` -> head `0x85212270` (the ball / fragment / pillar modes as the enemy side, built in `DllShotFumaDokugan`; player head built 2026-11-21: SO-B2-38, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: head at cast point - (0, 56); one ball at once from (10 dir, 16) of the head toward (dir, 0.5).
- [x] 5. Object state machine: head flickers 1 s then removed; ball 170 px/s until a tile, explosion (+ fragments at level 5+, + pillar at level 9).
- [x] 6. Boxes: ball / fragment / pillar frame boxes with the row flags 0x80001102 (fragments | 8), knock 200; the head has none.
- [x] 7. Damage: soul formula on package 7 row 9 (12 .. 96), re-hit 20 f.
- [x] 8. Effects and draw: head flicker, palette row 1, fumacom ball / explosion, fragments, hibashira pillar (enemy-side draw).
- [x] 9. Sounds: as the enemy-side modes (DllShotFumaDokugan).
- [x] 10. Edge cases: independent of Soma; the ball's mode scales with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-38.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-38): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (CLEAN, 2026-12-12: shot = `Shot_Dll_SoulFumaDokugan` (Xenon `dllshotSoulFumaDokugan`), audited in enemies/DLL_FuDokugan.md)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. Head / ball / fragment / pillar modes (init `0x85211af8`, update `0x85212270`): shipped as read from the DLL, CONFIRMED from the exe / DLL.
    2. Ball y offset +16, head y -56, ball velocity (dir, 0.5), fragments +-36 / +-72 deg 200 px/s gravity 460, pillar at level 9: shipped, CONFIRMED.
    3. Rule 9 (ball and pillar unbreakable, fragments breakable): shipped, from the DLL flags. No INFERRED / INFERRED value left in the doc text.
  - [x] b. **CLEAN**: class `Shot_Dll_SoulFumaDokugan` audited in enemies/DLL_FuDokugan.md (overrides OnHitObject / OnHitShild / OnHitVictim / OnDamage = the Xenon contact + attack slots; modes 2 / 4 OR flags with 8, matching breakable fragments + rain skull, ball + pillar not breakable). Soul form = the same shot DLL with a player owner and the soul row (ATK 12 .. 96, MP 12, re-hit 20 f, element 136), head hit off, y -56.
  - [x] c. names: `updateDokugan` / `updateDokuro` / `updatePillar` / `updatePart` / `updateFire` / `updatePaletteAnime` / `broken` name the five modes of the shot; already used in the enemy doc, nothing new here.
  - [x] d. nothing newly CONFIRMED: values stay Xenon-CONFIRMED; no FACTS.md change.
