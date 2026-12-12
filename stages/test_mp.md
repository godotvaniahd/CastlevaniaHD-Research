# Stage test_mp (level 999, Multiplayer Test Level)

Debug level, not an original stage: built in code by `godot/stage/test_level.gd` (a plain 96 x 30 tile rectangle room, a respawning zombie zone, gold / item / boss chests), always listed last in the lobby (`godot/stage/levels/level_999.tres`, no High Score / Best Time / clear flag). Start: `-- --stage test_mp`, co-op use in [COOP.md](../COOP.md). It has no set.dat, hit2, background, music or map picture, so most checklist steps do not apply; they are listed so the index is complete and are filled in only if the level grows into something that mirrors the original. Test: `godot/tests/stage/test_level_test.gd`. Index: [INDEX.md](INDEX.md).

## Stage checklist
Steps from METHOD.md "Stage checklist" (V 2026-11-01, roadmap M4/09); ticked only when read and replicated. Run 2026-11-15 (Opus): this is a debug level with no original data, so "read" = the whole level is described here from `godot/stage/test_level.gd` and runs on the shared, exe-checked code (zones, chests, session, co-op); nothing in it may contradict an original rule.

- [x] 1. Data inventory: every file of the stage (`.hit2`, set.dat, rooms, backgrounds, music), what each holds, extraction status
  - 2026-11-15: no game files at all (no `.hit2`, set.dat, far / bg / fg arc, map picture, BGM cue); the level record is `godot/stage/levels/level_999.tres` (number 999, title "Multiplayer Test Level", unlock 1, records false). `StageObjects.setup` finds no set.dat for `test_mp` and starts with empty lists.
- [x] 2. Collision grid: every tile type used (incl. unread bits such as 0x80), slopes, one-way floors, water, dynamic cells (cellController rooms)
  - 2026-11-15: `TestLevel.make_hit`: 96 x 30 tiles, room id 1 everywhere, tile type 3 (solid) for rows >= 26 (floor surface y 416), rows < 2 (ceiling) and the 2 outer columns each side, 0 elsewhere. No one-way, slope, water or dynamic cells.
- [x] 3. Rooms and camera: room ids, camera limits and transitions, scroll locks, warps
  - 2026-11-15: one room (id 1); `PlayerCamera.setup(1536, 480)` on the local player (stage-wide limits, CAMERA.md); no scroll locks, no warps.
- [x] 4. Start points and warps: player start slots, respawn, warp mirrors, checkpoint rules
  - 2026-11-15: slot i at (200 + 32 i, 416) on the floor, default facing; no start file, no respawn points beyond the shared death / skeleton rules (COOP.md), no warps.
- [x] 5. Objects: every placed object class listed with its count and a link to its gimmick doc; none skipped or stubbed without a roadmap line
  - 2026-11-15: 3 [treasureBox](../gimmicks/treasureBox.md) chests built in code: gold chest (type 0) at (480, 416) with the pair category 1 index 4 = item id 5 = 500 gold, weight 1000 (always); item chest (type 2) at (560, 416), category 14 index 0 = id 7321, always; boss chest (type 4) at (640, 416), awake from the start (no boss: `set_dormant(false)`). Co-op flag = 2+ players (blue-chest rule). No other objects.
- [x] 6. Enemies and zones: every set.dat enemy and zone, spawn rules, limits, difficulty (N / H / S) variants, first-frame placement checked on the real data
  - 2026-11-15: one zone `zombi` x 760..1000 at the floor y 416, pool 1, spawn limit 0, byte 10 = 1 (drop rule, stages/00_00.md), enemy param 0: the shared zone code respawns its member 3..5 s after removal (ENEMY_AI.md); placement checked by `test_level_test` (respawn inside the zone). No static enemies; Hard uses the same code with statScale only.
- [x] 7. Boss and chests: boss room gating, arena mechanics, chests and their contents, results trigger
  - 2026-11-15: no boss; the boss chest ends the level through `StageSession.end(1)` (the original results trigger is the boss chest, 00_00 step 7); the two other chests give their fixed item (`test_level_test`: 500 gold, id 7321 into the opener's save).
- [x] 8. Background: layers, parallax, palette and lighting effects, water
  - 2026-11-15: placeholder rectangles (`_draw_bg`, z `DrawOrder.STAGE_BG`, behind every object band); no far / bg / fg layers, no effects, no water (debug art by design, not an original look).
- [x] 9. Audio: music, ambience, stage SEs
  - 2026-11-15: no BGM cue and no stage SE (no stage record); object and enemy sounds come from their own classes.
- [x] 10. Chapter rules: statScale, time limit, results, N-player scaling, Hard and Survival data
  - 2026-11-15: no chapter record: no time limit, no High Score / Best Time / clear flag, last-stage byte not written (`records = false`); N-player scaling = the shared co-op rules (StageSession); listed in Normal and Hard, not in Survival.
- [x] 11. Lobby and map: map picture, level list entry, boss-room marker
  - 2026-11-15: always listed last in the lobby (`LevelRegistry`, level 999, unlock 1); no map picture, no boss-room marker.
- [x] 12. Render + playthrough test: a render of every room and a headless walk through the stage (spawn, objects, enemies placed on the floor, exit reached)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped -- **PS3 audit 2026-12-12: none (no INFERRED / INFERRED / GAP / by-eye text; the level is debug code by design).**
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix -- **NO-TWIN: `TestLevel` / `test_mp` / `Multiplayer Test` searched in the PS3 symbol index (all_symbols.tsv): no match; no shipped PS3 chapter class. Our own debug level, built on shared exe-checked code (zones, chests, co-op) already audited in 00_00 and the enemies / gimmicks areas.**
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why -- **none, no PS3 class: searched `TestLevel|test_mp|MultiTest|Multiplayer Test|MpTest|StageTest` in game/ps3demo/index/all_symbols.tsv.**
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason -- **no INFERRED items (a debug level with no original data); nothing for the demo to settle.**
  - 2026-11-15: `godot/tests/stage/test_level_test.gd` = the playthrough (2 players in one co-op session, zombie dies / respawns 3..5 s in the zone, 3 chests open, boss chest ends the level: 15 PASS, 0 fails, run 2026-11-15). Render 2026-11-15 (Sonnet): `godot/tests/tools/test_level_render.gd` (windowed; `-- <out_prefix>` writes `_0.png` the start with both players and `_1.png` player 1 beside the gold chest with the "Open chest" prompt and the zombie in the zone): the plain rectangle room, 2 players, 3 chests and the zombie all draw as described; no walk-test row (no set.dat, no start / footSwitch route: `test_level_test` is the walk). Nothing missing.

### Sonnet fix list
1. ~~Render `godot/tests/tools/test_level_render.gd`: the room with both players, the 3 chests and the zombie (one PNG in the scratchpad); then tick step 12.~~ Done 2026-11-15 (Sonnet); the DebugEndChest (boss chest) is kept.
