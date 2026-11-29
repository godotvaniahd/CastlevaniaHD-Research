# Saving popup, system message box, storage notice
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. The save message and lobby popup had their Opus pass 2026-11-28; the system message box has not.

| Field | Value |
|---|---|
| Page id(s) | 0x2a, 0x29 (generic base, unread); popup classes: system message box 0x822290b8, lobby popup 0x823ddba0 |
| Ctor / vtable (exe) | 0x8241dd60 (0x2a), 0x823db4c0 (0x29) |
| Godot today | godot/godot/ui/widgets/lobby_popup.gd (`LobbyPopup`), godot/godot/ui/widgets/save_message.gd (`SaveMessage`); godot/godot/ui/widgets/menu_popup.gd (system box stand-in; lobby mode wraps a `LobbyPopup`) |
| Test | tests/ui/save_message_test.gd, tests/tools/save_popup_render.gd (render) |
| M3 task file | M3/09 |
| Built from guesswork | unchecked: the build has not been audited against exe data |

## Save message and lobby popup (Opus read 2026-11-28; CONFIRMED unless tagged)
**Lobby popup** (`0x823ddba0` -> object `0x823dcc50`, 0x34 B): `+0` text id (category << 16 | index), `+4` value (float; type 4 only), `+8` shown, `+0x10` / `+0x14` = 256 / 70 (`0x8292479c` / `0x821c4510`, read by the draw), `+0x18` type (default 1), `+0x1c` age (s, += dt in the update `0x823ddc08`), `+0x20..+0x30` five 0xbc text objects (`0x823d2280`). Result `0x823ddc70`: nothing until the age is **0.3 s** (`0x821c1240`); then type 1: A -> 1; **type 2: A -> 1, B -> 2** (Yes / No); type 3: B -> 1 (the OK-style notice closes with B); type 4: no input (no result). Draw `0x823dcd28` (helpers `0x823dd3a8` frame, `0x823dd720` text): button texts 16/287, 16/291, 16/286, 16/294 (`0x10011f`, `0x100123`, `0x10011e`, `0x100126`); **type 4 draws a bar whose width = value x `0x821e02f4`** (a 4-vertex quad) Layout (read 2026-11-28, MN-save-popups-notices-0; 1080p): a parchment card `err_card0` (0, 0)-(1088, 352) at (640, 392) with a black alpha-128 copy at (+32, +64) as its shadow; one `ui_guid00` bat (anim 0) in each corner, 32 px inside (table `0x821d45b0` + panel: (672, 424), (1696, 424), (672, 712), (1696, 712)); the message at text scale 1.5, centred in the box (688, 424) 992 x 224, again at 1.0 when it does not fit (`0x823dd720`). Buttons: the text centred in a box at y 648, 48 high (types 1 / 3: x 640, 1088 wide; type 2: Yes x 640, No x 1002.67, 725.33 wide each), the 48 px glyph 56 px left of the text. Type 4 gauge: track = `ui_guid00` frame 8 rotated -90 deg x 1.2143 (`0x821e02fc`) at (776, 648) (`0x821f9b00`); orange bar (255, 105, 0) from x + 2 to value x 8.16 (`0x821e02f4`), y -10..-1; head = frame 12 at (776 + width, 640). INFERRED: the text colour (dark ink, by eye on parchment), text px 48 at scale 1.0, and the message box flag of `0x823dd720` (caller box vs the 992 x 224 default; we use the default).
**Save message** `0x823dbcc0` (state `+0`, timer `+8`, popup `+0xc`, busy `+0x10`, create flag `+0x11`); returns idle at once while in a stage (`S+0xfc7`) or `S+0x4b50`:
- 0: make the popup, text 11/21 "Saving..." (`0xb0015`), type 4, hidden -> 1 (idle).
- Request `0x823dbc00` (from Results, Shop, Grimoire, settings): only in state 1; save flag `S+0x4b18` = 0 -> state 3 with **"Create save data now?"** (16/404, `0x100194`) type 2 shown; else -> 2. Busy on.
- 2: device present (`0x82931f48`) -> 6, timer 1.0, popup ("Saving...", type 4) shown, `S+0x40` = 1; no device -> 8 with 16/391 type 3.
- 3: Yes (1) -> device pick job (`0x8259e7b8(.., 1, 1)`) -> 9 -> create job 4 (state 4) -> 6; No (2) -> popup hidden, done (state 0xc), **nothing saved**.
- 6: start save job 2 -> 7. **7: while timer > 0: popup value = clamp((1 - timer) x 100, 0, 100), timer -= dt** (the bar fills over 1.0 s); then wait for the job; `S+0x40` = 0; success -> `S+0x4b18` = 1, popup hidden, done (0xc); errors 0x15 / 0x48f -> 16/391, 0x70 -> 16/389 (type 3, state 8), other -> retry (state 6, timer 1.0). Device-pick errors: 16/591 (type 2, state 5: Yes -> back to saving, No -> 16/401 type 2, state 10), 0x4c7 -> 16/601.
- On PC there is no device step: the box can only appear when the save flag is 0, which our boot never leaves (the boot writes the save at once, `0x824802f8`, as the exe), so the "Create save data now?" box is reachable only after a failed write.

## Checklist
- [~] 1. Page and class: Saving popup = save message `0x823dbcc0` + lobby popup `0x823ddba0` (read 2026-11-28, above); the system message box 0x822290b8 not walked
- [x] 2. Layout: lobby popup card, shadow, bats, message box, buttons, gauge (above), built in `LobbyPopup`
- [~] 3. Texts and fonts: text ids and scale 1.5 / 1.0 read and built (mlscv); colour and base size INFERRED
- [x] 4. Cursor and input: lobby popup result rules + 0.3 s input delay, built (`LobbyPopup.result_of`)
- [x] 5. Transitions and timings: save message states (no device step on PC) and the 1.0 s bar fill, built (`SaveMessage`)
- [ ] 6. Sounds
- [ ] 7. Data shown and source
- [~] 8. Actions, popups and sub-pages: every save point goes through `SaveMessage` (Results Next, Exit Shop after a trade, Grimoire B on change, Controller Settings on change); the other lobby popups (main menu "Return to the title screen?", team questions / notices, Grimoire and Select Chapter refusals, online notices) go through `MenuPopup` in lobby mode (`lobby_type` 1 / 2 / 3 -> a `LobbyPopup`, 2026-11-28); the system message box callers (pause Exit Game / sign-in, main menu Exit Game) keep the by-eye stand-in (DECISIONS). INFERRED: the word wrap of our own long texts

**Lobby popup types per caller (read 2026-11-28, page helpers `(text, type)` `0x82406f40`, `0x824091d8`, `0x8240b158`, `0x824108e8`, `0x82420b88`; CONFIRMED):** type 2 (Yes / No): 16/83 "Break up this team?", 16/530 "Leave this team?", 16/531 "Remove this member from the team?". Type 3 (B Back): every notice: 16/97 "No chapter has been selected." (`0x824077b8`), 16/70 "Unable to find any teams." (`0x8240fda8`, `0x82410388`), 16/288 "Already taken." (`0x82411980`), the network reason notices (`0x824061e0`, `0x8240a758`: reason text from `0x82442670`, or 16/556). Type 0 (text only, no button, closed by its caller): 16/67 "Searching for teams...", 16/626 sign-in leaderboard note (`0x8241fcf8`); type 4: 16/605 "Transmitting... Please wait." (`0x8241ffc0`). No lobby caller uses type 1 (A / OK).
- [ ] 9. Online, co-op, DLC and trial variants
- [ ] 10. Glyphs and help bar
- [ ] 11. Docs
- [x] 12. Render + test: `save_message_test`, `save_popup_render.gd` (gauge, Yes / No, Back; looked at 2026-11-28)

## Fix list
- [x] **MN-save-popups-notices-0 (Opus, read first; done 2026-11-28, Layout above):** the lobby popup draw `0x823dcd28` (+ `0x823dd3a8` frame, `0x823dd720` text): panel position / size from `+0x10` / `+0x14` (256 / 70) and the `0x821e02xx` / `0x821d45xx` constants, text placement and font, button glyph / text positions per type, the type-4 bar (quad from `0x826151c0`, width = value x `0x821e02f4`, colours, position `0x823d2648` calls (8, 0x308, 0x288) / (0xc, x, 0x280)). Our `MenuPopup` (Yes / No, OK) is a by-eye stand-in until then.
- [x] **MN-save-popups-notices-1 (Sonnet, after -0; built 2026-11-28, `save_message_test`):** `SaveMessage`: the state flow above (no device step on PC: state 2 -> 6); "Saving..." type 4 popup with the bar filling over 1.0 s, then the write (`SaveData.save_point`), hidden on success; "Create save data now?" Yes / No when the save flag is 0 (No = no save); the 0.3 s input delay on every lobby popup; used by every save point (Results Next, Exit Shop after a trade, Grimoire B on change, settings Done on change); never in a stage. Test: state sequence, bar value at 0 / 0.5 / 1.0 s, No skips the write, in-stage request returns at once.
