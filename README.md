# v31 asset extraction

Source directory:

`/var/www/html/dcr/r31_20090312_0433_13751_b40895fb6101dbe96dc7b9d6477eeeb4/`

LibreShockwave extraction outputs are grouped by input file name. Each valid
file folder contains decoded assets and metadata:

- `bitmaps/` decoded PNG bitmap members
- `text/` STXT and XMED text payloads
- `sounds/` WAV/MP3 sound exports
- `palettes/` palette TSV files
- `raw_chunks/` member-owned raw resource chunks
- `manifest.tsv` asset/member mapping
- `file_info.tsv` parsed file metadata

ProjectorRays Lingo/source dumps are in:

`projectorrays_lingo/<file>/casts/**/*.ls`

Summary:

- Director/Shockwave files scanned: 222
- LibreShockwave clean parses: 200
- Placeholder/parse failures: 22
- Decoded PNGs: 18,979
- Text exports: 1,347
- Sound exports: 28
- Palette exports: 1,222
- Raw chunk exports: 20,411
- ProjectorRays `.ls` files: 799

Batch logs:

- `libreshockwave_summary.tsv`
- `projectorrays_lingo/projectorrays_batch.log`
