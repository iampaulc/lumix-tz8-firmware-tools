# Panasonic Lumix DMC-TZ8 / DMC-ZS5 - Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-TZ8 / DMC-ZS5
- **SoC / CPU**: Venus Engine HD II (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: uITRON
- **Firmware**: `TZ8__V11.bin` (v1.10, `16057856` bytes / `0xf50600`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `5737e21ac3a1d4326488528484e8219d` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `ff2b9617c40f4b11ba41a02a59dd6ca632c772c23f6fb3a71d298956865c372e`
- **SDRAM Load Address (VMA)**: `0x77900000`
- **Ghidra 12.2 C Decompilation**: **9 117 functions** (**99.98% clean**, 377 778 lines, 9.15 MB) in `decompiled/tz8_program_all.c`

---

## 2. Partition Table (15 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x458000` (4448 KB) | `0x00010000` |
| `02` | `storage` | `0x45c600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x45c600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x45e600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x460600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x463600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x468600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x478600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x4a0600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x6e0600` | `0x280000` (2560 KB) | `0x00888000` |
| `11` | `packfile` | `0x960600` | `0x580000` (5632 KB) | `0x00b24000` |
| `12` | `ninsho_fc1` | `0xee0600` | `0x4000` (16 KB) | `0x01234000` |
| `13` | `ninsho_fc2` | `0xee4600` | `0x1c000` (112 KB) | `0x01238000` |
| `14` | `frame_pack` | `0xf00600` | `0x50000` (320 KB) | `0x01254000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: TZ8 v1.10 ===
Partitions: 15
Program VMA (detected): 0x77900000
Free Code Cave (0xFF) : 0x42a13c..0x457fff (183.7 KB)
  DMC-          -> 0xff10:"DMC-TZ8", 0x2812c4:"DMC-GF1"
  .upd          -> 0x2b890f:"A:\\TZ8e.upd", 0x2b891a:"A:\\TZ8.upd"
  .AHX          -> 0x2b8923:"\\TZ8.AHX", 0x2b892d:"\\TZ8E.AHX"
  FIRMWARE.BIN  -> 0x291739:"B:\\FIRMWARE.BIN", 0x291749:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x29171b:"wB:\\ROMDATA.BIN", 0x29172a:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x265bdf:"wB:\\SETUP.ADJ", 0x265bed:"A:\\SETUP.ADJ"
  .RW2          -> 0x295352:".RW2", 0x2b8a30:".RW2"
  .RAW          -> 0x295358:".RAW", 0x2b8a2a:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xf6c38
```
