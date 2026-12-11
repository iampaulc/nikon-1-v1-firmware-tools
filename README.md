# Nikon 1 V1 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Nikon 1 container decryption (`0x20` plaintext spaces + 3-table XOR with 512-entry `T3`), module + package CRC-16 (`0x1021`) verification, bit-for-bit repacking, and **Ghidra 12.2 C decompilation (10131 functions)** for the **Nikon 1 V1** (`V1_0140.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL** — bit-for-bit verified `unpack` / `repack` with module + package CRC-16 regeneration
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `V1_0140.bin` (13.46 MB)
- **SHA-256**: `62d6a441432ce000f98147058eec5dfb5698297c695cbc51d7fc054a9b48b290`
- **Modules**: `ax81014004.bin`, `bx81014000.bin`
- **Ghidra 12.2 Decompilation**: **10131 functions** exported (`decompiled/ax81014004.c.gz`).

## Quick Usage

```bash
node open-camera-firmware.mjs info V1_0140.bin
node open-camera-firmware.mjs unpack V1_0140.bin unpacked/
node open-camera-firmware.mjs --brand nikon repack unpacked/ V1_0140_custom.bin
```
