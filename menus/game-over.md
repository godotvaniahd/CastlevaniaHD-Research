# Game Over / Failed splash (stage end)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 11: read and written); [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. **Opus RE pass 1: 2026-11-22** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3 (`0x821db770`).

| Field | Value |
|---|---|
| Page id(s) | none: a stage-end task object, not in the page factory |
| Class (exe) | ctor `0x825a2a60(kind)` (alloc 100 bytes, base `0x825a83c8`), vtable `0x821f4294`: dtor `0x825a2bc0`, update `0x825a4368`, draw `0x825a44c8`, ready `0x825a4528` (returns `+0x11`) |
| Caller | stage task `0x82479998` at `0x8247b2f8`, once, when the result is set (kind < 0 = no splash); the handle (task list `0x825a6818`) is kept in stage task `+0xc0` and only tested for "still alive" (`0x825a6a08`) |
| Godot today | `godot/stage/result_splash.gd` (`ResultSplash`: ghost zoom / melt strip, exe timings) started by `StageSession._show_splash` on the result frame; jingle `StageSession._start_jingle` (built 2026-11-22, MN-game-over-1..5) |
| Test | `godot/tests/stage/result_splash_test.gd` (rows, state lengths, ghost / melt values, jingles, flow), `session_test`; render `godot/tests/tools/result_splash_render.gd` |
| M3 task file | M3/04; flow in [RESULTS.md](../RESULTS.md) "Flow in the exe" |
| Built from guesswork | (was: the whole look, delay / length, no jingle: all replaced from the exe 2026-11-22). Left: texture language fixed to English (no language setting); DLC stages have no jingle words (MN-game-over-6; the word source is CONFIRMED since 2026-12-04) |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| ctor | `0x825a2a60` | kind `+0xc`; timing state `+0x1c` = **0 for kind 0 (Success), 1 for every other kind**; clock `+0x14` = 0; alive `+0x12` = 1; vertex list `+0x24..+0x2c`, random list `+0x34..+0x3c`, packet `+0x40`, texture handle `+0x48` = -1 | `_show_splash` | INFERRED |
| update (vt+4) | `0x825a4368` | first call: texture load by language (`0x825a3920`) + shader `dchd_default` (`[0x8291cf6c]`, kept in `+0x50`), `+0x10` = 1; then waits until the texture entry's load state is 0 / 5 / 7, builds the mesh once (`0x825a2c80`, `+0x11` = 1); afterwards, **only while dt > 0**, runs the timing routine of its kind; returns `+0x12` (0 = remove) | `_process` | INFERRED |
| texture | `0x825a3920` | `[0x82931b84]` language 0 `gameover_j`, 2 `_d`, 3 `_f`, 4 `_s`, 5 `_i`, else (1 English) `gameover_e`: `data/opd/surface/gameover/gameover_<l>.dds`; a failed load clears `+0x12` | none | NOT BUILT |
| build | `0x825a2c80` | kinds 0 / 2 / 4: one quad `0x825a3a68` + a 60-vertex packet `0x825a3e98`; kinds 1 / 3: a 70-column strip `0x825a3be0` + a 1656-vertex packet `0x825a4100` | none | NOT BUILT |
| timing, Success / You Win / Draw | `0x825a2d38` | states 0 wait 1.8 s (`0x82103bc4`), 1 appear 0.7 s (`0x82103bc8`), 2 hold 2.0 s (`0x821d8f38`, sets `+0x13`), 3 out 0.2 s (`0x82103d38`), 4 alive = 0 | `SPLASH_DELAY` / `SPLASH_TIME` | INFERRED (1.0 / 2.0) |
| timing + vertex update, Failed / You Lose | `0x825a2e30` | states 1 fade-in 1.5 s (`0x821c67c8`), 2 hold 2.0 s, 3 melt 2.0 s, 4 alive = 0 (below) | same | INFERRED |
| draw (vt+8) | `0x825a44c8` | nothing until `+0x11` and while `+0x12`; kinds 0 / 2 / 4 `0x825a31f8`, kinds 1 / 3 `0x825a3690`; both submit the packet on layer 7 (`0x82472dc8(packet, 7, 0)`) | `Label` | INFERRED |
| vertex copy | `0x825a3890(sx, sy, out, in, colour)` | out = (in.x sx, in.y sy (sy < 0 -> sx), z 0, w 1, colour, u, v) | none | NOT BUILT |

## Checklist
- [x] 1. Page and class: class, all four vtable slots, ctor, build, timing and draw routines read (table above); no page id, no input routine.
- [x] 2. Layout: one 704 x 128 band (720p) centred at (640, 360) on a `CanvasLayer`, ghost copies / 70-column strip as read (MN-game-over-2, `result_splash.gd`).
- [~] 3. Texts and fonts: there is no text: the banner is the texture `gameover_<lang>.dds` (5 rows); all six language files are extracted (`godot/assets/ui/gameover/`) and rows picked per result; Godot always uses `gameover_e` because the game has no language setting yet (the exe picks by the language, `0x825a3920`).
- [x] 4. Cursor and input: none: the class reads no pad and nothing else ends or skips it (the stage task only tests that it is alive); Godot has no input either.
- [x] 5. Transitions and timings: ghost zoom, hold, out, melt with the exe lengths; the splash starts on the result frame; the Results start after splash + jingle, then 0.5 s fade + 1.0 s (MN-game-over-2, -3; tests).
- [~] 6. Sounds: the splash plays no SE; the stage music is cut at once and the one-shot jingle plays (Success `BGM_005` / `BGM_006`, Failed `BGM_008`..`BGM_012`), banks exported, Results wait for its end (MN-game-over-4). The selector words `fail_jingle` / `success_alt` = stage record words 4 / 5, CONFIRMED 2026-12-04 (record builder `0x82593eb0`, below); open: DLC stages lack the two words in `stage_bgm.json` (MN-game-over-6).
- [x] 7. Data shown and source: the banner row = kind from the result (stage task `0x8247b1xx`: 1 -> 0 Success, -1 / -2 -> 1 Failed, 2 -> 2 You Win, 3 -> 4 Draw, else -> 3 You Lose; -3 Exit Game -> none); Godot picks the same word per result (`RESULT_WIN` 2 / `RESULT_DRAW` 3 / `RESULT_LOSE` 4).
- [x] 8. Actions, popups and sub-pages: none in the exe, none in Godot.
- [x] 9. Online, co-op, DLC and trial variants: co-op uses the same splash; Survival kinds 2 / 3 / 4: You Win and Draw skip the 1.8 s wait (state 1 at once) and Survival plays no jingle (built, tested).
- [x] 10. Glyphs and help bar: none in the exe, none in Godot.
- [x] 11. Docs: this file; FACTS.md lines 2026-11-22; RESULTS.md "Flow in the exe" corrected (Win / Draw have no 1.8 s wait; the texture exists).
- [x] 12. Render + test: `result_splash_test` (all green), `result_splash_render.gd` looked at (Success hold, Failed melt).
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason

## Exe data (CONFIRMED 2026-11-22)
### Texture (`gameover_e.dds`)
- 1056 x 960, 32-bit, **stored A R G B per pixel (big-endian) although the DDS header masks say BGRA**: a converter must read byte 0 as alpha. Five 192 px rows, the row = kind (`0x82103bf0` = {0, 1, 2, 3, 4} x 192 / 960): 0 "Success" (gold), 1 "Failed" (red), 2 "You Win" (gold), 3 "You Lose" (red), 4 "Draw" (green). Same layout in all six language files.
- `tools/rebuild_assets.mjs` extracts it (step 5b, `dds2png` already reads A R G B) to `godot/assets/ui/gameover/gameover_<l>.png`.

### Mesh and position (`0x825a3a68`, `0x825a3be0`, `0x825a3e98`, `0x825a4100`)
- Band half-size 528 x 96 (`0x829029fc`, `0x82902a00`; initialised .data, no writer found), u 0..1, v0 = row x 192 / 960, v1 = (row + 1) x 192 / 960; vertex = (x, y, u, v, colour RGBA), 20 bytes; y down.
- Packet: world matrix = identity with translation (960, 540, 0) (`0x821f9000`: the 1080p screen centre); depth (draw-order key, FACTS "Menu draw helpers") = owner `+8` fields `+0x18` + `+0x1c` + 1000 (`0x829029f8`); texture slot 0 = the gameover texture; blend `+0x170` = `0x82931b4c` normal alpha with `+0x198 |= 4`; flags `|= 0x1c0` (no alpha test, no Z) and, for kinds 0 / 2 / 4 only, `|= 0x400`. Layer 7 (the pause panel's layer).
- **Flag 0x400 = half-pixel offset** (read 2026-12-04, CONFIRMED): `0x8261b310` turns bit 10 into render command 0x11 state 0xb with value = the bit (0 when clear, so every packet sets it); the device interpreter `0x826252b0` case 0xb writes bit 0 of the shadow at device `+0x29c0` and dirty bit 35, flushed by `0x82648f68` as register 0x2300 + 2 = **0x2302 `PA_SU_VTX_CNTL`, bit 0 `pix_center`** (Xenia `register_table.inc` / `registers.h`: 0 = pixel centres at .0 (D3D9), 1 = at .5 (OpenGL)). The device's own 2D quad helper `0x82645418` subtracts 0.5 from its pixel coordinates when the bit is 0 and nothing when it is 1 (`0x82103838` = 0.5, `0x821030c4` = 0.0). So the single Success / You Win / Draw quad is rasterised with pixel centres at .5 (texels land on pixels); the Failed strip is not. A sub-pixel shift (0.5 px at 1080p, 0.33 px at 720p): nothing to build, Godot samples at pixel centres.
- **Owner `+8` depth fields** (read 2026-12-04, CONFIRMED): the task base `0x825a83c8` makes a 0x30-byte record (`0x825a82f0`: `+0` owner, `+0x10` handle -1, `+0x18` = `+0x1c` = 0.0, `+0x2c` / `+0x2d` update / draw enabled). The task list add `0x825a6818` writes **`+0x18` = the list's running counter** (manager `+0x50`, starts 0.0 in `0x825a6c78`, + 0.0001 (`0x821df6c4`) per task added) and returns the handle; **`+0x1c` keeps the ctor's 0.0** (no other writer: every `lwz rA, 8(rB)` -> store `0x1c(rA)` pair in `.text` was checked, all other hits are other objects). So the splash key = 1000 + 0.0001 x (tasks added before it): above the other layer-7 items with smaller keys, later tasks on top. Godot: one `CanvasLayer`, nothing to build.
- 720p: band 704 x 128 centred at (640, 360).

### Success / You Win / Draw (`0x825a2d38` timing, `0x825a31f8` draw)
| State | Length | Draw |
|---|---|---|
| 0 (kind 0 only) | 1.8 s | nothing (the boss-chest loot bubble shows) |
| 1 | 0.7 s | **10 ghost copies** k = 0..9 of the quad, drawn in order k: s_k = clamp((t - 0.04 k) / 0.3, 0, 1) (`0x821d5368`, `0x821df7c8`); scale = 5 - 4 s_k (`0x821d8700`), uniform about the centre; colour white, alpha = 12.75 k s_k (`0x821dfdbc`; copy 0 is invisible, copy 9 reaches 114.75) |
| 2 | 2.0 s | one copy, scale 1, colour 0xffffffff; the other 54 vertices zeroed |
| 3 | 0.2 s | one copy, s = clamp(5 t, 0, 1): scale = 1 + 3 s (to 4x), alpha = (1 - s) x 255 |
| 4 | | removed (`+0x12` = 0) |
Kind 0 starts in state 0; kinds 2 and 4 start in state 1 (ctor). The state clock t restarts at 0 in each state.

### Failed / You Lose (`0x825a2e30` timing + vertices, `0x825a3690` draw)
- Strip: 70 columns i = 0..69, x_i = 15.304348 i - 528 (`0x821dfdb4` = 1056 / 69), u_i = i / 69 (`0x821dfdb8`); three rows of vertices: row 0 (y -96, v0), row 1 (y +96, v1), row 2 (y +96, v1); per column two random numbers r0 = frand(10, 150), r1 = frand(100, 450) (`0x825c0958`, `0x82103b00`, `0x821c4468`, `0x821c4464`, `0x82103c28`), drawn once at build.
- Draw: per column pair two quads, (row 0, row 1) and (row 1, row 2), each vertex with its own colour (gradient).
| State | Length | Vertices |
|---|---|---|
| 1 | 1.5 s | every vertex white, alpha = clamp(t x 2/3, 0, 1) x 255 (row 2 sits on row 1: no area) |
| 2 | 2.0 s | alpha 255 |
| 3 (melt) | 2.0 s | f = clamp(t / 2, 0, 1); alpha (1 - f) x 255 on rows 0 / 1, **0 on row 2**; row 0 y = r0 f - 96; row 1 y = r0 f + 192 (1 - f) - 96 and v = v1 (1 - f) + v0 f; row 2 y = (r0 + r1) f + 96, v = v1 |
| 4 | | removed |
So each column slides down by r0 while its letter band is cropped from the bottom, and a fading tail stretches below it to r0 + r1 + 96: the letters drip and fade. 720p: r0 6.67..100, r1 66.67..300, column step 10.2029, band 128.

### Stage task around the splash (`0x82479998`, `0x825994d0`)
- Success (result 1): music manager `[0x8291d9d0]`: stop message 0xd to the playing cue (instant cut, AUDIO.md), manager state 0xb -> loads the bank and plays **`BGM_005`** (cue 0x1662; **`BGM_006`** when manager `+0x3c` == 1); stage task state 13 waits until the cue has ended (`+0x40`), then state 16 waits until the splash is gone.
- Failed (-1 / -2): the same stop, manager state 7 -> **`BGM_008`** (0x1665) + v, v = manager `+0x38` = 1..4 -> `BGM_009`..`BGM_012`, else `BGM_008`; stage task state 14 waits for the cue end, then state 16.
- Survival results (2 / 3 / 4): straight to state 16 (no music change).
- `+0x38` / `+0x3c` come from the stage's runtime record `+0x1c` / `+0x20`: the stage loader `0x82593440` finds the runtime record of the current chapter (vector `[0x8291d9c8]+0xcc`, record `+0` == chapter) and passes `+0x1c` / `+0x20` in r6 / r7 (`0x82593594` / `0x82593598`) to `0x82599e00`, which stores them in manager `+0x38` (0 when > 4) / `+0x3c`. **CONFIRMED 2026-12-04: they are the stage record u32 words 4 / 5** (+0x30 / +0x34): the record builder `0x82593eb0` (0x78-byte runtime record) copies record `+0x20` chapter -> `+0`, `+0x24` text id -> `+8`, `+0x28` / `+0x2c` marker -> `+0x18` / `+0x1a` (u16), **`+0x30` -> `+0x1c`, `+0x34` -> `+0x20`**, the three cue names `+0x38` / `+0x58` / `+0x78` -> strings `+0x24` / `+0x40` / `+0x5c`; `0x82594168` calls it for the six exe records (`.rdata` `0x821040f8`) and for every 0x98-byte record of each DLC `stageNN_def.dat`. Values: word 4 = 0, 0, 0, 1, 1, 2 for 00_00, 00_01, 00_02, 00_05, 00_07, 00_08 (chapters 4 / 5 fail to `BGM_009`, chapter 6 to `BGM_010`), word 5 = 0 for all six (always `BGM_005`); DLC records read so far: 00_04 = 4 / 1 (`BGM_012`, Success `BGM_006`), 00_03 and 00_09 = 3 / 0 (`BGM_011`) (stages/00_04.md, 00_09.md).
- Then state 17: 0.5 s fade, state 18 bonuses / records, 1.0 s, Results (RESULTS.md).

## Fix list (Sonnet; values above)
- **[built 2026-11-22; assets rebuilt by `tools/rebuild_assets.mjs` step 5b / 6] MN-game-over-1 (asset):** `tools/rebuild_assets.mjs`: convert `data/opd/surface/gameover/gameover_<l>.dds` (all six) to `godot/assets/ui/gameover/gameover_<l>.png`, reading each pixel as A, R, G, B bytes (not the header's BGRA masks); 1056 x 960. Note it in docs/REBUILD.md.
- **[built 2026-11-22] MN-game-over-2 (splash node):** new `godot/stage/result_splash.gd` (not under `godot/ui/`), used by `StageSession._show_splash`: a `Node2D` on a `CanvasLayer` drawing `gameover_e.png` rows by kind (result 1 -> row 0, -1 / -2 -> 1, `RESULT_WIN` -> 2, `RESULT_DRAW` -> 4, else 3), centred at (640, 360), band 704 x 128 (720p), normal alpha blend. Success-type (rows 0 / 2 / 4): states 0 (row 0 only, 1.8 s, draws nothing), 1 (0.7 s, 10 ghost copies, scale 5 - 4 s_k, alpha 12.75 k s_k / 255), 2 (2.0 s, one copy opaque), 3 (0.2 s, scale 1 + 3 s, alpha 1 - s). Failed-type (rows 1 / 3): `draw_polygon` / `ArrayMesh` strip of 70 columns x 3 rows with per-vertex colours, states 1 (1.5 s fade-in), 2 (2.0 s), 3 (2.0 s melt, formulas above x 2/3), r0 = randf_range(10, 150), r1 = randf_range(100, 450) per column at build (scale x 2/3). The clock advances only while the tree is not paused / dt > 0. Signal `done` when state 4 is reached.
- **[built 2026-11-22] MN-game-over-3 (flow):** `stage_session.gd`: drop `SPLASH_DELAY` (the splash starts on the result frame) and `SPLASH_TIME`; the Results start when the splash has sent `done` **and**, for results 1 / -1 / -2, the jingle has ended; then the existing fade / 1.0 s path of RESULTS.md (keep it if already built, else 0.5 s fade + 1.0 s). Exit Game (-3) makes no splash.
- **[built 2026-11-22; word source INFERRED as written] MN-game-over-4 (jingle):** export banks `BGM_005`..`BGM_012` like `BGM_001` (`tools/se2godot.mjs` / the BGM step of rebuild_assets); on result 1 cut the stage music at once and play `BGM_005`; on -1 / -2 cut it and play `BGM_008` + v with v = stage record word 4 (add it to `stage_bgm.json` as `fail_jingle` in `tools/stagebgm.mjs`; values 0..4, > 4 -> 0; INFERRED source, see above) and `BGM_006` when word 5 == 1; Survival results: no music change. One-shot, no loop.
- [x] **MN-game-over-6 (DLC jingle words + comments, read 2026-12-04; BUILT 2026-12-04, `rebuild_assets.mjs` 5d, `result_splash_test`):** `tools/rebuild_assets.mjs` (DLC `stageNN_def.dat` loop, the `sb[id] = { bgm, boss, marker }` line ~250) also writes `fail_jingle: d.readUInt32BE(0x30), success_alt: d.readUInt32BE(0x34)`, as `tools/stagebgm.mjs` does for the exe table (the exe builds every runtime record with the same copy, `0x82593eb0`); today DLC stages fall back to 0 / 0 (00_04 should fail to `BGM_012` and clear to `BGM_006`, 00_03 / 00_09 fail to `BGM_011`). Rebuild assets; check that the DLC jingle banks `BGM_011` / `BGM_012` / `BGM_006` are exported (they are base-game banks). Replace "INFERRED source" by "CONFIRMED, 0x82593eb0" in the comments of `tools/stagebgm.mjs` line 14 and `godot/godot/stage/stage_session.gd` line ~531. Test (`result_splash_test`): `stage_bgm.json` 00_04 has `fail_jingle` 4 and `success_alt` 1 when the DLC is present.
- **[built 2026-11-22] MN-game-over-5 (test):** `godot/tests/stage/result_splash_test.gd`: Success state lengths 1.8 / 0.7 / 2.0 / 0.2 s (done at 4.7 s), Win / Draw done at 2.9 s, Failed 1.5 / 2.0 / 2.0 s (5.5 s); ghost k = 9 at t = 0.45 s of state 1: s = 0.3, scale 3.8, alpha 34.4; melt at t = 1.0 s: row 1 y = r0 x 0.5 + 64 - 96 (1080p values x 2/3); row for each result code; no splash for -3; Results wait for the jingle when it is longer than the splash.

## Build notes (2026-11-22, Sonnet)
- Melt row 1: the fix list line "r0 x 0.5 + 64 - 96" disagrees with the exe formula above (y = r0 f + 192 (1 - f) - 96); built and tested with the exe formula (720p: r0 f + 128 (1 - f) - 64).
- Result -4 is drawn as Failed (row 1): the exe's kind mapping lists only -1 / -2 / -3, so this is INFERRED. In the exe -4 is a replay / film desync code, not a lost host (NETCODE.md 6, corrected 2026-12-06); our build still uses -4 for a lost host (fix NC-5).
- Survival kinds: RESULT_WIN 2 / RESULT_DRAW 3 / RESULT_LOSE 4 map to rows 2 / 4 / 3. The fade after splash + jingle is 0.5 s black, then 1.0 s, then Results (stage task states 17 / 18).
