# Extraction (reproducible)

Tool: `tools/stfs_extract.mjs` (Node >=18, no deps; Python on this PC is only a Store stub).

```
# 1. unzip the XBLA zip into a scratch dir OUTSIDE the repo
# 2. list:     node tools/stfs_extract.mjs <pkgfile>
# 3. extract:  node tools/stfs_extract.mjs <pkgfile> <outdir>
```
- Verified: lists 2161 files, extracts 353 MB. STFS layout: header 0xAD0E -> data base 0xB000, read-only format (blockSeparation=1, 1 hash block per table), file table at block 0 (37 blocks), all files consecutive.
- Block->offset: `b = n + ((n/0xAA)+1<<shift)`, plus `(n/0x70E4)+1<<shift` if n>=0xAA, plus `1<<shift` if n>=0x70E4; offset = 0xB000 + b*0x1000 (shift = 0 for read-only format).
- Non-consecutive files are skipped with a warning (none seen so far).
- Hashes/signatures are not verified.

## Title update (Dec 2011, target version)
- File: `TU_1C422JQ_000010G000000.00000000000G4` (STFS LIVE, title 58410a7a, content type 0x000B0000), in `game/update/`, git-ignored, supplied by V. Same STFS reader. 55 files: 49 full replacement data files (10 `data/player/*set.dat`, 6 `textres_*.txrc`, opd/csr/col of `common`, `skl_pl`, `movef00`, 4 `gimmick/icon/*.dds`, `ArcadeInfo.xml`) and 7 XEX2 delta patches: `default.xexp`, `data/player_dll/dll{Alucard,AxeArmor,Charlotte,Jonathan,Shanoa,Soma}.dllp`.
- `rebuild_assets.mjs` step 1b overlays the full files on the base extraction and patches the 7 binaries in place (originals kept as `*.base`; marker `extracted/.title_update` holds the TU sha256).

## XEX2 delta patches (`tools/xexpatch.mjs`) - CONFIRMED
Port of Xenia `XexModule::ApplyPatch` / `lzxdelta_apply_patch` (src/xenia/cpu/xex_module.cc, lzx.cc).
- Patch = XEX2 with module flags 0x50 (patch bits), header key 0x3FF compression type **3 (delta)**, window 0x8000, and key **0x5FF delta patch descriptor**: +0 size, +4 target version, +8 source version (major:4 minor:4 build:16 qfe:8), +0xC SHA1 of the base RSA signature, +0x20 image_key_source, +0x30 size_of_target_headers, +0x34/0x38/0x3C header copy (src off, size, dst off), +0x40/0x44/0x48 image copy (src off, size, dst off), +0x4C first header delta record.
- Delta record: `u32 old_addr, u32 new_addr, u16 uncompressed_len, u16 compressed_len, data`; compressed_len 0 = zero fill, 1 = copy old->new, else an LZX stream decoded with the old bytes placed at the end of the 32 KiB window (record size 12 + compressed_len). All-zero record ends a list.
- Order: patch the base header (records at +0x4C) -> new base session key = AES-ECB(retail key, patched header aes_key) -> patch key = AES-ECB(new base key, patch aes_key); check AES-ECB(new base key, image_key_source) == old base key -> AES-CBC-decrypt the patch body -> walk compressed blocks (24-byte next-block info + SHA1-checked) applying delta records to the decompressed base image.
- Verification: the patched image is checked against the **signed page hash chain** in the patched header (digest in descriptor i-1, or section_digest for i=0, = SHA1(region i + descriptor i)); all 7 binaries pass, so the output is byte-exact with what the console loads. Base 0.0.1.4 -> 0.0.2.4; default.xex image 0x960000 -> 0x980000, DLL sizes unchanged.
- Output XEX: patched header, file format info rewritten to unencrypted + basic compression (one block), patch flags cleared, image appended. Signature is not valid. `xex_extract.mjs` reads it (round trip == patched PE). Ghidra XEXLoaderWV loads it (CONFIRMED, GHIDRA.md).
- `lzx.mjs` gained continuous multi-frame streams (`stream()`, 16-bit realign per frame like libmspack) and uncompressed blocks (type 3); both were needed for the delta records.
