# Title flow (logos, PRESS START)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. **Opus RE pass 1: 2026-11-22** (exe 0.0.2.4, decompile + PE tables; values below CONFIRMED unless tagged).

| Field | Value |
|---|---|
| Page id(s) | none (scene classes of the root switcher `0x8247f3d8` / factory `0x8247f528`, scene 1) |
| Classes (exe) | logo scene: ctor `0x8247db40`, vtable `0x821e9e88`; PRESS START scene: ctor `0x8247fe00`, vtable `0x821e9fe4` |
| Godot today | `godot/ui/screens/logo_scene.gd`, `title_screen.gd`, `main/scene_flow.gd` |
| Test | `godot/tests/ui/title_flow_test.gd` |
| M3 task file | M3/02 |
| Built from guesswork | logo order (reversed), PRESS START OPD + flash, all title positions, no title music, no "Loading..." box |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| Logo ctor | `0x8247db40` | state 0, timer 0, res -1; fader 2 colour black + fade-out time 0 (screen starts black); `+0x5c` = (game region == 1, North America) | `LogoScene._ready` | NOT BUILT (region gate) |
| Logo load (vt+0x10) | `0x8247dd08` | loads `data/arc/seq_logo.arc`, sprites `logo1080_dxt1` (+0x54), `ESRB` (+0x58) | `LOGOS` | FAITHFUL (files) |
| Logo update (vt+0x18) | `0x8247ddb8` | 7-state timeline below | `LogoScene.phase` | INFERRED (order reversed, fades wrong) |
| Logo draw (vt+0x1c) | `0x8247e250` | `logo1080_dxt1` always (depth 0.0); `ESRB` on top (depth 1.0) only while `+0x5c` and state < 4 | `_apply` | INFERRED |
| Logo unload (vt+0x14) | `0x8247dd70` | frees the arc | (free) | FAITHFUL |
| Title ctor | `0x8247fe00` | state 0; music flag `+0x78` = 1; `+0x79` = (region == 0, Japan); fader 2 black at once; creates the PRESS START widget + 4 box corner widgets (`0x824815a0`) | `TitleScreen._ready` | INFERRED |
| Title load (vt+0x10) | `0x82480100` | arcs `title_base.arc` (`titlewall` +0x64, `hd_copyright` +0x6c) and `title_logo_e.arc` / `title_logo_j.arc` (Japan) (`castlelogo_e` / `_j` +0x68); measures "Loading..." (16/411) for the box size | `_pic` | FAITHFUL (files) |
| Title update (vt+0x18) | `0x824802f8` | 20-state flow below; music; box grow / shrink | `press`, `advance` | INFERRED |
| Title draw (vt+0x1c) | `0x82480f70` | 3 sprites, PRESS START (state 2 only), box `0x824816d0` | `_ready` | INFERRED (by-eye positions) |
| Box open | `0x82481cd0(text)` | SE `0xe0` SE_SYS_POPUP if the box was closed; text id -> `+0xa8`; box state 1 (grow) | none | NOT BUILT |
| Box draw | `0x824816d0` | panel + corners + centred text (see Layout) | none | NOT BUILT |
| Start load | `0x824811c8` | state 12, box "Loading..." | `SaveData.boot()` | INFERRED |

## Checklist
- [x] 1. Page and class: both scene classes, vtables and every routine read (table above).
- [~] 2. Layout: wall, logo, copyright and PRESS START at the exe positions x 2/3 (MN-title-flow-3); the "Loading..." `NoticeBox` (`ui/widgets/notice_box.gd`) at the exe size / centre with the `p_ui_menu0` corners (MN-title-flow-5). Open: the panel colour index 10 is not read (black alpha 192 stand-in), the four `ui_guid00` corner widgets are not drawn, the text shows only while the box is fully open (INFERRED). Our "Build" label stays (ours, DECISIONS 2026-11-22).
- [x] 3. Texts and fonts: PRESS START = `p_p_start` anim 0 (MN-title-flow-4); box text 16/411 "Loading..." mlscv (style 3) at draw scale 1.25 x 2/3 (MN-title-flow-5). 11/21 "Saving…" waits for the save-popups batch (`NoticeBox.open` takes any text).
- [x] 4. Cursor and input: Start (button 5) or A (button 13) in state 2 only (after the 0.5 s fade-in, MN-title-flow-2 built); logos read no input.
- [~] 5. Transitions and timings: title fade-in 0.5 s and the press -> box (1/12 s) -> 1.0 s hold -> box close + music fade 1.0 s + black fade 0.5 s -> `started` -> main menu fade-in 0.5 s chain built (MN-title-flow-2, -5); the logo timeline (MN-title-flow-1) is DEFERRED by V and not reached at boot.
- [x] 6. Sounds: press SE = SE_SYS_OK1 (0xdd), box open SE 0xe0, box close SE 0xd8 (from fully open), BGM_001 looped from the title's entry and faded out over 1.0 s (MN-title-flow-5, -6).
- [x] 7. Data shown and source: none besides the save load (SAVE.md 3; `SaveData.boot()` on the press = the exe's load job).
- [~] 8. Actions, popups and sub-pages: the "Loading..." box chain is built (MN-title-flow-5); storage / sign-in popups (16/389..391, 16/404, 16/534, 16/585, 16/601, 16/616, 16/633) are console-only (DECISIONS: no Xbox UI).
- [~] 9. Online, co-op, DLC and trial variants: region variants read (ESRB logo only in North America, `castlelogo_j` in Japan); trial: no save load, 1 s box only (`+0x4b50`); trial not in scope (DECISIONS: no trial). Region gate not built (MN-title-flow-1).
- [x] 10. Glyphs and help bar: none on these scenes (no legend drawn; read draw `0x82480f70`).
- [x] 11. Docs: this file, FACTS.md title lines corrected 2026-11-22, MENU_REFERENCE "Flow from the code" corrected.
- [x] 12. Render + test: `title_flow_test` covers MN-title-flow-1..6 (both region timelines, fade-in gate, PRESS START source / pivot, layout, SE order 0xdd / 0xe0 / 0xd8, box geometry, BGM_001, hand-over timing: `started` only after 1.0 s + 1.0 s); no render image, no Xenia compare.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (2026-12-12: CLEAN)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: (1) Logo scene rows (ctor / update `0x8247ddb8` / draw `0x8247e250`): INFERRED, logo order reversed and fades wrong in the table; shipped: the logo timeline (MN-title-flow-1) is DEFERRED by V and not reached at boot, region gate (ESRB only in North America) not built. (2) Title ctor / update / draw (`0x8247fe00` / `0x824802f8` / `0x82480f70`): INFERRED rows; shipped: 20-state flow built (MN-title-flow-2), wall / logo / copyright / PRESS START at the exe positions x 2/3 (-3, -4), fade 0.5 s, press -> box -> 1.0 s hold -> music fade chain, BGM_001. (3) Start load `0x824811c8` INFERRED; shipped: `SaveData.boot()` on the press. (4) Box open / draw `0x82481cd0` / `0x824816d0` listed NOT BUILT in the table, built since as `NoticeBox` (MN-title-flow-5); open: panel colour index 10 (black alpha 192 stand-in) and the four `ui_guid00` corner widgets. The "Built from guesswork" field is stale history (logo order, PRESS START, positions, music, box all replaced).
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **CLEAN.** Twins (INFERRED by name + role, both `GameSequence`-based scene classes, not book pages): logo = `LogoSequence` (ctor `0x0056d050`, `onInitialize` `0x0056cff0` = load `0x8247dd08`, `onUpdate` `0x0056d408` 752 B = the 7-state timeline `0x8247ddb8`, `onDraw` `0x0056cf5c` + `drawTexture` `0x0056cb4c` = draw `0x8247e250`, `onTerminate` `0x0056e6fc` + `releaseResource` `0x0056cb04` = unload `0x8247dd70`); title = `TitleSequence` (ctor `0x002341d4`, `onInitialize` `0x0023402c` = load `0x82480100`, `createOpd` / `waitOpd` / `drawOpd` / `destroyOpd` = the `title_base` / logo arcs and the PRESS START widget, `drawTexture` `0x00234794`, `setFadeOut` `0x00233f8c` = the black fader, `openDialog(uint)` `0x00233ac0` / `updateDialog(float)` `0x002339d4` / `closeDialog` `0x00233a50` = the "Loading..." box open `0x82481cd0(text)` / update / close, `CreateListJob::main` `0x00234504` = the save-list load job behind state 12 `0x824811c8`, `onTerminate` `0x00234ba0`). The main menu after it is `TitleMenu_Root` (already audited in main-menu.md). Methods the doc lacks: `TitleSequence::isBusyOpd` (OPD load wait), `CreateListJob` as a named async job; neither contradicts the flow. No PS3 `PressStart` / `Logo` page class exists (searched all_symbols for PressStart, Logo, Splash: only `LogoSequence`, `MatchingCard_Member::SetPressStart`).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: More from the demo: class + method names for all 11 routine rows (in b), the async list job `CreateListJob::main` `0x00234504` (PS3 name for the load job behind "Start load"; Xenon equivalent still to be read in M8/03 if the storage load order matters), and `openDialog(uint textId)` confirming the box takes a text id (as `0x82481cd0(text)`). Optional Ghidra cross-check (M8/03): `LogoSequence::onUpdate` `0x0056d408` for the logo state timings / region gate, `TitleSequence::onInitialize` for the region-dependent logo file (`castlelogo_e` / `_j`). No shader / compiled data on these screens.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: INFERRED items left open (the demo gives names, not values): logo timeline order and fades and the region gate (read `LogoSequence::onUpdate` in Ghidra, M8/03; MN-title-flow-1 is deferred by V anyway); title panel colour index 10 and the four corner widgets (a Xenon draw read, not a demo question); by-eye positions are M3/14 Xenon-ctor reads, not a PS3 mismatch.

## Exe data (CONFIRMED, 2026-11-22)
### Fader
The scene fader is entry 2 of the fader list `[[0x8291d9ac]+4][2]`: vt+0x1c = colour (`0x82470770(r, g, b, 2)`, 0..1 x 255, alpha 255), vt+0x14(t) + vt+0x08 = fade **in** (from the colour to the picture) over t, vt+0x18(t) + vt+0x0c = fade **out** (to the colour), vt+0x10 = busy (`0x82470828`). The second fader (`0x825a2398(t)` = fade to black task, `0x825a24b8(t)` = clear it over t, `0x825a2540` = busy) is used by the title for the hand-over to the main menu.

### Logo scene timeline (`0x8247ddb8`, timer `+0x4c` += frame dt)
0. Wait until `seq_logo.arc` is loaded; fade in 0.5 s (`0x82103838`) -> 1.
1. Wait for the fade; -> 2 if `+0x5c` (North America) else -> 5.
2. ESRB on top: hold until timer >= **4.0 s** (`0x821c070c`, counted from the end of the fade-in); fade out to black 0.5 s; timer 0 -> 3.
3. Wait; fade in 0.5 s (ESRB no longer drawn from state 4 on, so `logo1080_dxt1` fades in) -> 4.
4. Wait -> 5.
5. `logo1080_dxt1`: hold until timer >= **3.0 s** (`0x821be748`); fade out 0.5 s -> 6.
6. Wait; post message 0x201 (scene done) -> the switcher opens the title scene.
Total: North America 0.5 + 4.0 + 0.5 + 0.5 + 3.0 + 0.5 = **9.0 s**; every other region 0.5 + 3.0 + 0.5 = **4.0 s**, logo1080 only.
Region (`0x825b3a80`, `XGetGameRegion`): 0x00ff -> 1 (North America), 0x0101 -> 0 (Japan), 0x02ff -> 2, 0x01ff / 0x0102 / 0x0201 / 0x02fe / 0x03ff / 0x01fc -> -1. Xenia derives the region from the console country setting (`xam_locale.cc` table: e.g. US 0x00ff, most European countries 0x02fe), so a European Xenia shows the logo1080 picture only.

### Title scene flow (`0x824802f8`, state `+0x48`)
- Every frame: if `+0x78` and no music handle and none playing, play **BGM_001** (sound id 0x1682) -> handle `+0x74`.
- 0: wait until the arcs / widgets are loaded; clear the black task at once (`0x825a24b8(0)`), fade in 0.5 s -> 1. 1: wait -> 2.
- 2 (PRESS START shown): pads 0..3, Start (5) or A (13) pressed -> **SE 0xdd SE_SYS_OK1**; console: sign-in (state 5/6), storage + load (7..11), popups; then `0x824811c8` -> state 12 + the box with "Loading..." (16/411). Trial (`+0x4b50`): no load, a dummy job, state 14 directly.
- 12: wait for the load; 13: error popup 16/633 if the content is damaged; then a job `0x8245c948` is queued, timer 0 -> 14.
- 14: when the job is done **and** timer >= **1.0 s** (`0x82102fdc`): box close (state 3, SE **0xd8 SE_SYS_CANSEL** if it was fully open), music stop with a **1.0 s** fade (`0x825ccde0`, command 0xd, time 1.0), fade to black **0.5 s** (`0x825a2398`), fixes the save's last-player byte (`+0xfc1` = first local pad if 0 or > 16) -> 15.
- 15: wait until the music stopped -> 16. 16: wait for the black fade; clear it over 0.5 s (the main menu fades in), lobby object `+0x395` = 1, `+0x398` = **0x27** (first page = main menu), player cards `0x823fffe0` created, message 0x201 -> scene 2.
- Box: state 1 grows `+0x98` += dt x **12** (1/12 s to full), 2 = open, 3 shrinks at 12 / s, 0 = closed.

### Layout (1080p; Godot 720p = x 2/3)
| Element | Exe | 1080p | 720p |
|---|---|---|---|
| titlewall (1920 x 1080) | draw loop i 0 | (0, 0) | (0, 0), 1280 x 720 |
| castlelogo_e (890 x 336) | i 1: x `0x821e02b8` 1014, y `0x821e02c0` 519 (Japan 936 / 420); x shifted left by (x + w - 1920) when that is >= 0 (`+0x80`; 0 for the English logo) | top-left (1014, 519) | (676, 346), 593.3 x 224 |
| hd_copyright (646 x 40) | i 2: x `0x821e02b0` 1139, y `0x820f4e74` 1000 | (1139, 1000) | (759.3, 666.7), 430.7 x 26.7 |
| PRESS START | `p_p_start.opd` anim = language (`[0x82931b84]` 2 -> 2, 3 -> 1, 4 -> 4, 5 -> 3, else 0: English anim 0 "j_e"), drawn at (1139 - `+0x80` + 646 x 0.5, 984) = **(1462, 984)**, frame pivot bottom-centre (ox -288, oy -48) | pivot (1462, 984) | (974.7, 656) |
| "Loading..." box | centre (960, 540) `0x821038a0 / a4`; width = max(text width + 64, **760**), height = max(text height + 160, **284**) (text measured at scale 1.5, `0x821c67c8`); vertical size x `+0x98` (grows from the centre line); panel `0x82474098` colour index 10 alpha 0xc0; corners `p_ui_menu0.opd` anim 0 (top-left) / 2 (bottom-right) + `ui_guid00.opd` widgets at the four corners; text centred, font scale 1.25 (1.0 when `[0x8291d94e]`), style 3 for "Loading..." else 0 | | x 2/3 |
Draw order: wall, logo, copyright (loop order, depth = index 0 / 1 / 2), PRESS START, box.

### Texts
- "PRESS START" is the OPD picture, not text 16/272 (that id is never drawn by this class).
- Box texts: 16/411 (0x10019b) "Loading..."; 11/21 (0xb0015) "Saving…" (new-save path, state 9).
- Console popups (system message box, not built): 16/534 0x100216 (trial join), 16/585 0x100249, 16/601 0x100259, 16/389..391 0x100185..7, 16/404 0x100194 "Create save data now?", 16/616 0x100268, 16/633 0x100279.

## Fix list (Sonnet; CONFIRMED values from the sections above). **Built 2026-11-22: MN-title-flow-2..7 (-1 DEFERRED by V, code exists with `REGION := -1`). -5: `NoticeBox` + hand-over chain in `title_screen.gd`, main menu fade-in via SceneFlow arg `fade_in`; -6: BGM_001 through `BgmPlayer.play_named`; -7: asserts for 5 / 6.**
- **MN-title-flow-1 (logo order, fades, region): DEFERRED (V 2026-11-22: logos skipped, maybe one day). Code exists in `logo_scene.gd` (`REGION := -1`, tested) but is not reached at boot (DECISIONS 2026-10-24).** `logo_scene.gd`: add `const REGION := -1` (Europe; set 1 for the North America sequence) and rewrite `phase(time)` as the exe timeline: NA: fade in 0.5 (black alpha 1 -> 0), ESRB 4.0, fade out 0.5, fade in 0.5 onto `logo1080_dxt1`, hold 3.0, fade out 0.5, done at 9.0; other regions: fade in 0.5, `logo1080_dxt1` 3.0, fade out 0.5, done at 4.0. `LOGOS[0]` = logo1080 (always drawn), ESRB drawn on top only before the NA second fade-in. Keep "no input". Keep `SceneFlow` booting to "title" (DECISIONS 2026-10-24: logos skipped for now) but make `go("logos")` correct. Question for V in the report: which region to imitate (decides ESRB). Test: phase at 0 / 0.5 / 4.49 / 4.5 / 5.0 / 5.5 / 8.5 / 9.0 (NA) and 0 / 0.5 / 3.5 / 4.0 (EU).
- **MN-title-flow-2 (title fade-in):** `title_screen.gd`: start black and fade in over 0.5 s; presses are ignored until the fade-in has ended (exe state 2). Test: a press at t = 0.3 is ignored, at 0.6 accepted.
- **MN-title-flow-3 (layout):** wall (0, 0) 1280 x 720; castlelogo_e top-left (676, 346.0) size (593.33, 224); hd_copyright (759.33, 666.67) size (430.67, 26.67); draw order wall, logo, copyright, PRESS START, box. Drop the build label from the exe layout or move it into a debug-only overlay (it is ours; DECISIONS line if kept). Test: node positions / sizes.
- **MN-title-flow-4 (PRESS START sprite):** load `res://assets/ui/opd_menu/p_p_start` (exe `data/opd/menu/p_p_start.opd`) instead of `assets/ui/title` (p_presstart0, unused by the exe); play anim 0 `j_e` looping (74-tick hold, glint, 48-tick hold), drawn with its pivot at (974.67, 656) at 2/3 scale; shown only while waiting for the press (hidden the frame the press is accepted: no flash anim in the exe). Test: sprite source path, anim name, visible before / hidden after the press.
- **MN-title-flow-5 (after the press):** replace `FLASH_TIME` by the exe chain: press -> SE 0xdd -> `SaveData.boot()` -> box opens with "Loading..." (SE 0xe0, grows 1/12 s) -> when loaded and >= 1.0 s since the box opened: box shrinks (SE 0xd8), music fades out 1.0 s, screen fades to black 0.5 s -> when both done emit `started`; the main menu fades in 0.5 s from black. Box geometry from the Layout table (720p: min 506.7 x 189.3 at centre (640, 360), corners p_ui_menu0 anim 0 / 2, text "Loading..." style 3). Put the box in a reusable `ui/widgets/notice_box.gd` (the same box shows "Saving…"; save-popups batch will reuse it). Test: `started` not before 1.0 s + 0.5 s; SE order [0xdd, 0xe0, 0xd8].
- **MN-title-flow-6 (sounds and music):** title plays BGM_001 (sound id 0x1682) on entry through `BgmPlayer` (loop) and stops it with a 1.0 s fade after the box closes; press SE = cue `SE_SYS_OK1` (id 0xdd), not menu kind 4. Test: the music player plays BGM_001 while in state "waiting", stops after hand-over.
- **MN-title-flow-7 (test rewrite):** `godot/tests/ui/title_flow_test.gd`: replace the old 4.0 / 0.5 / 3.0 asserts by MN-title-flow-1..6 checks.

- **Widget table switch-over (2026-12-04):** No flat widget table for the title scenes (PRESS START and the box widgets are built in code; checked 2026-12-04): nothing to switch.
