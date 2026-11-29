# .arc archives and DDS textures (verified)

## .arc (tools/unarc.mjs)
All big-endian. Header: `u32 0x19751120`, `u32 version=1`, `u32 count`, `u32 0`.
Then `count` entries of 16 B: `nameOff, dataOff, rawSize, packedSize`. Names are NUL-terminated paths (e.g. `data/model/sp00/sp00_00.dds`) stored after the table. Data = zlib stream if packed != raw, else stored.
Result: 27 arcs -> 88 files (575 MB): 38 dds, 39 gsp (`GSPX` shader programs), 7 kbf (font metrics, `kbf\0 00`), 2 `.model` (`KTMDL`), 2 `.grp2it` (`B2IT`). The stage arcs contain only dds (stage bg/fg atlases); the character/enemy sprites are NOT in arcs (they are loose `data/**/*.dds` + csr/opd/col).

## DDS
- Headers are PC little-endian (standard DDS), pixel data is Xbox 360 style but **not tiled**:
  - Uncompressed 32bpp: byte order A,R,G,B (despite masks in header claiming BGRA).
  - DXT1/3/5: each 16-bit word byte-swapped; then standard decode. No Xenos tiling observed (verified on 512x512 DXT1 model texture and DXT3).
- Stage textures e.g. `stage00_00_bg.dds` are huge (4320x2432 ARGB32 + 1 mip): a whole-stage atlas of room backgrounds (the castle map as tiles/rooms). Verified visually.
- Tool: `tools/dds2png.mjs in.dds out.png` (mip 0 only).
