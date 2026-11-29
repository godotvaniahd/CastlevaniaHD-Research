# HarmonyRecomp as a code cross-check

[HarmonyRecomp](https://github.com/Wrexxial/HarmonyRecomp) (public, BSD-3, built on the ReXGlue SDK, Xenia-derived) translates `default.xex` and the character DLLs to C++ at build time. Its generated C++ keeps every PowerPC instruction as a comment, including VMX128 ops, so it is a second, independent reading of the same code as our Ghidra decompile.

## Which build it translates
- It builds from the **base XBLA package only** (`game/` holds one `LIVE` file), no title update. Its `default.xex` is byte-identical to our `default.xex.base` (SHA-256 `0d625b81...6dd8`, launch build 0.0.1.4).
- Our docs use the **patched 0.0.2.4** addresses. Recomp function names (`sub_8247BF30`) are launch addresses. Map between them with `tools/addrmap.mjs` (below) before comparing. GHIDRA.md "Exe address map" lists more launch/patched pairs.

## Address mapping (CONFIRMED, 2026-10-27)
`node tools/xex_extract.mjs _scratch/rebuild/extracted/default.xex.base launch.pe`, same for `default.xex` -> `patched.pe`, then `node tools/addrmap.mjs launch.pe patched.pe <patched addr>...`. Match = same `.pdata` length + masked instruction words (branch targets and addi/addis/ori/oris immediates masked; field offsets kept).

| what | patched | launch | score |
|---|---|---|---|
| Sniper arrow ctor | 0x82497a20 | 0x8247b9e0 | 47/69, next best 7 |
| Sniper arrow init slot | 0x82497c10 | 0x8247bbd0 | 71/85, next best 13 |
| Sniper arrow update (fly state) | 0x82497f68 | 0x8247bf30 | 508/600 |
| Sniper driver (state machine) | 0x822ed590 | 0x822da408 | 762/784 |
| Merman shot ctor | 0x824f7098 | 0x824db1c0 | 122/134 |
| Star-burst arrow spawn (called 16x from the driver loop) | - | 0x822dde38 | read in the recomp |

Offsets inside a function line up 1:1 (same instruction count): launch driver `0x822da408 + 0xa90 = 0x822dae98` is patched `0x822ed590 + 0xa90 = 0x822ee020`, the single-arrow spawn. Field offsets in the shot class are shifted by the title update (arrow direction `+0x120/+0x124` and `+0x128/+0x12c` in launch, `+0x174/+0x178` in patched); the velocity field `+0x44` is the same.

## Finding: Sniper single arrow is not aimed (cross-check passes)
Read in the launch build via the recomp C++ (sub_822DA408 around the call `bl 0x8247b9e0`, sub_8247BF30):
- Spawn: position = part position + (facing * 30, 8) (consts `30`, vector `8,8,8,8` at 0x821F7EB0); `dir` = (f31, lane 0 of vector 0x821F7FB0 = 1.0) where f31 = -1.0 / +1.0 chosen by facing (0x821030B8 / 0x82102FCC). Passed to the ctor in r6; the ctor stores it at `+0x128/+0x12c`. The init slot and the fly state contain no stores to those fields (checked in those two functions only, not the whole class).
- Fly state: `dir` x vector (60,60,60,60) at 0x821F7ED0 x vector (10,10,10,10) at 0x821F7EF0 = (+-600, +600) px/s.
- No player position is read anywhere between the target lookup and the ctor call. Result: fixed 45 deg down-forward, not aimed. Same as FACTS.md (Sniper single arrow) and V's Xenia observation. The 16-arrow star burst (sub_822DDE38) builds `dir` from sin/cos of a per-arrow angle, also without the player.
- Note: pdata length of the ctor is 276 B (69 words); amala.md says 424 B. Not important, not resolved.

## Setup used (build tools, all removable)
Needs Clang 20+, CMake, Ninja (Scoop: `scoop install llvm cmake ninja`), Visual Studio with the C++ workload + Windows SDK (Clang links against kernel32.lib etc.), Python, git. Clone to `tools_ext/HarmonyRecomp` (git-ignored), put the single `LIVE` file (the zip's one entry) into its `game/`, run `python scripts/build.py` (it also clones and builds the SDK next to the project, here `tools_ext/rexglue-sdk`; the build runs for a long time). Output: `generated/default/harmonyrecomp_recomp.N.cpp`, `out/build/win-amd64-release/harmonyrecomp.exe` (+ `.map`). **Generated code and assets derive from the game: never commit, never share** (they stay under `tools_ext/`). This is not part of `tools/rebuild_assets.mjs`.

## How to look something up
1. Map the patched address with `addrmap.mjs`.
2. `grep -n "DEFINE_REX_FUNC(sub_<LAUNCH>)" tools_ext/HarmonyRecomp/generated/default/*.cpp`.
3. Print the comment lines only (`grep "^\s*// "`), index them: instruction i is at launch address + 4*i. A function that is not a `.pdata` start in the recomp (e.g. a vtable slot) sits inside the previous recomp function.
4. Constants: read floats from `launch.pe` at (VA - 0x82000000).
