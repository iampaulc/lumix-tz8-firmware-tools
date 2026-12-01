# Panasonic Lumix DMC-TZ8 / DMC-ZS5 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (9 117 functions / 377 778 lines of C)** for the **Panasonic Lumix DMC-TZ8 / DMC-ZS5** (Venus Engine HD II (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key across 18 verified Lumix models).
  - MD5 verified (`@0x040`): `5737e21ac3a1d4326488528484e8219d`.
  - Roundtrip verified: `SHA-256 = ff2b9617c40f4b11ba41a02a59dd6ca632c772c23f6fb3a71d298956865c372e`.
- **Full C Decompilation Included (`decompiled/tz8_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x77900000`** (`mn10300:LE:32:default`).
  - **9 117 functions** decompiled (**99.98% clean**, **377 778 lines of C**, ~9.15 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 15 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/tz8_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77900000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 15 extracted partitions + `partitions.json` |
| `TZ8__V11.bin` / `TZ8__V11_DECRYPTED.bin` | Official & decrypted v1.10 firmware images |
| `TZ8_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info TZ8__V11.bin
node lumix_fw_tool.mjs decrypt TZ8__V11.bin TZ8__V11_DECRYPTED.bin
node lumix_fw_tool.mjs scan TZ8__V11_DECRYPTED.bin
node lumix_fw_tool.mjs unpack TZ8__V11_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack TZ8__V11_DECRYPTED.bin decrypted_partitions TZ8_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt TZ8_MOD_DEC.bin TZ8_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin tz8_program.elf auto
```
