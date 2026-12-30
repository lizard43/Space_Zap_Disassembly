# Space Zap — Development Remnants

v20261209-0001

## Original ROM Scan

All four members of roms/original/spacezap.zip decompressed and independently CRC32 verified: 0662.01 A92DE312, 0663.xx 4836EBF1, 0664.xx D8193A80, 0665.xx 3784228D. 16,384 bytes. All four additive sums modulo 256 are $FE; this establishes a consistent observed sum, not proof of the production checksum algorithm.

ASCII runs >=5 bytes, seven-bit masked compiler/editor signatures, and lexical host headers (3–16 characters, letter-leading) were scanned across the concatenated ROM. No compiler/editor signatures; 28 lexical headers, no descending linked triple under a common relocated base. Three masked text candidates at $3132, $31C1, $3272 are ordinary game messages with adjacent binary bytes. Short headers and isolated threads are not excluded.

## ROM identification

The indexed token table occupies $3DEA–$3FE9. Five cells contain $FFFF (including the four terminal unassigned slots). Five $FF padding bytes follow at $3FEA–$3FEE. Existing assembly already identifies $3FEF–$3FFF as SPACE ZAP, NUL, DNA, NUL, 08 19 80 (packed decimal, consistent with August 19 1980). Rediscovery, not newly recovered metadata. Literal 16-bit scan for addresses $3FEF–$3FFF found one occurrence at $2F7F; instruction at $2F7E is LD BC,$3FFF in the screen RAM LDIR fill, a count rather than pointer. Indirect references not excluded.

## Original Gorf archive comparison

Read WB research/gorf-recovery/gorf-original.dnaimg (316416 bytes). Indexed every 16-byte ROM window with >=5 distinct byte values, scanned every disk offset, extended matching runs, suppressed equal-predecessor matches. Physical block is zero-based disk offset / 1024, not host address.

| ROM | Disk offset | Block | Bytes |
|---|---|---:|---:|
| $1B92 | $437C5 | 269 | 140 |
| $0B57 | $4812A | 288 | 62 |
| $081D | $42746 | 265 | 28 |
| $016D | $0E23 | 3 | 25 |
| $0727 | $42746 | 265 | 25 |
| $023E | $2A5D | 10 | 19 |
| $023E | $41E5D | 263 | 19 |
| $125B | $424E7 | 265 | 19 |
| $1279 | $42513 | 265 | 18 |
| $06CE | $42813 | 266 | 17 |

The 140-byte match is the 06 17 pattern header and 138 bitmap bytes immediately following the original Gorf FBEXP3 dictionary entry (neighboring NULPAT and FBEXP4). It establishes a shared named asset. 6 bytes per row, 23 rows; the 2bpp rendering is illustrative, not a recovered palette. The 62-byte match lies in the original sin-table data (neighboring sin). Space Zap has preceding 01 01 01, Gorf table has additional FF bytes; only the exact shared span is asserted. The 28-byte match lies within the native correl body. The $016D match shares the original disk location $0E23 with Extra Bases DO at $0176 (25 bytes). Remaining shorter matches are not individually classified.

## Shared font

Matching font sequences at Sea Wolf II / Extra Bases / Space Zap: $119F/$02DB/$13C4, $11B7/$02F3/$13DC, $11D8/$0314/$13FD, $124A/$0340/$1433, $12A9/$039F/$1492, $12CB/$03C1/$14B4, $1311/$0407/$14FA, $1335/$042B/$151E. EB/SZ displacement $10E9. Full glyph inventory comparison remains open.

## Conclusion

Positive evidence of shared original named graphics, mathematical tables, native loop and correlation machinery, and ROM identification metadata. No validated orphan host dictionary chain in this heuristic scan. No original ROM, assembly or build changes; no emulator/build run.

Original archive: https://github.com/lizard43/dnaTERSE-WB/blob/main/research/gorf-recovery/gorf-original.dnaimg
