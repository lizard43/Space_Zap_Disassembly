# DNA Design Reference — Space Zap

Reusable design techniques recovered from the original implementation. Original locations identify the mechanism; reuse notes describe applications for new development. Detailed implementation remains in the linked reference.

| ID | Pattern | Original implementation | Reuse | Reference |
| --- | --- | --- | --- | --- |
| SZ-D01 | Byte-token dispatch | `$0035`, BC cursor, `$3DEA` address table, IX control stack | Compact one-byte execution tokens and a stable native continuation. | [Source / reference](../docs/TERSE-ARCHITECTURE.md#confirmed-execution-model) |
| SZ-D02 | Packed bitmap records | Sprite record header and `MAGIC_DRAW_BITMAP` | Shared hotspot and geometry interface feeding native hardware bitmap transfers. | [Source / reference](../Space_Zap_Disassembly.asm) |

See the [DNA Design Reference index](https://github.com/astrocadester/astrocadester/blob/main/dna-design-reference.md) for related implementations. Add established discoveries here with stable IDs, source locations, reusable applications and hardware or runtime preconditions.
