# Fujifilm FinePix F200EXR / F47fd — Firmware & Service-Mode Notes

Reverse-engineering notes on two old-generation Fujifilm FinePix compacts, focused
on the firmware update container, the model/region-code check, the hidden
service/debug menus, and the USB "jig" service mode.

> **Status legend**
> - ✅ **Verified** — confirmed on real hardware over USB.
> - 🔎 **Static** — derived from disassembly / the DAT files only, **not** hardware-verified. Treat as a lead, not fact.
> - ⚠️ **Risk** — can brick the camera; do not do this without a full backup.

Nothing here modifies a camera. All hardware steps performed were **read-only**
(`ff80 info` and read probes).

---

## 1. Cameras & firmware

| | SoC gen | DAT type | Payload | Model code | Update accepts |
|---|---|---|---|---|---|
| **FinePix F200EXR** | RP (pre–EXR-processor, 2009) | Type 3 | XOR `0xFF`, offset `0x240` | `Y-2541` | `2542–2548`, `2552–2558` |
| **FinePix F47fd** | 2007 | Type 2 | XOR `0xFF`, offset `0x240` | `Y-1651` | `1651–1657` |

- 🔎 Both payloads are a single ARM (`ARM:LE:32:v5t`) image, bit-inverted after the header.
- ✅ F200EXR `FPUPDATE.DAT` v1.20 SHA-256 matches Fujifilm's official file
  (`fc910d895f2a565a5c77aeba7ec41c821047a602491efa18b109316fae8115ed`).

### Ghidra load-base note (important for analysis)
🔎 In both images the **code** sits at VMA `0x0`, but the **string/data region is
shifted**: a pointer in code equals its file offset **plus a constant delta**:

- F200EXR: delta **`0xDFE4`**
- F47fd: delta **`0xE17C`**

If you import the raw payload at base `0x0`, every string xref lands in a blank
`0xFF` area. Load the data region at `file_offset + delta` (or add the delta when
resolving literals) and the string references line up. Any decompilation that
ignores this produces unreferenced strings and a half-dead listing.

---

## 2. The "FIRMWARE IS NOT FOR THIS MODEL" check

Each `FPUPDATE.DAT` header carries an ASCII, hex-encoded **list of accepted model
codes**. The updater compares the camera's stored code against this list.

🔎 Decoded header lists:
- **F47fd** → `1651 1652 1653 1654 1655 1656 1657`
- **F200EXR** → `2542 2543 2544 2545 2546 2547 2548` and `2552 … 2558`

These `Y-NNNN` codes are region/market variants. ✅ Over jig mode the camera reports
its own code in the **`info` tag `0x20` ("Serial Number")** — which is actually the
**model/region code**, not a serial:

```
$ ff80 info
04 Product Name:  FinePix F47fd
08 FW Version?:   1.09
20 Serial Number: 592D31363531...   → ASCII "Y-1651"
```

`Y-1651` is in the F47fd list (`1651–1657`), so it accepts its own update.

**Practical consequence:** cross-flashing (F200EXR's DAT into an F47fd, or vice
versa) fails with exactly "firmware is not for this model", because the stored code
is outside the other file's list. If a genuine body rejects its own matching
firmware, its stored model code is outside the expected set (region variant,
prior board swap, or altered NVRAM).

---

## 3. Hidden service / debug menus (static analysis)

🔎 Strings and the surrounding code reveal debug screens, **gated by NVRAM/EEPROM
bytes**. Addresses/values below are from disassembly and are **not** hardware-verified.

### F200EXR
| Screen | Entry | Gate (EEPROM) |
|---|---|---|
| Firmware / update version screen | hold **DISP/BACK** on power-on | byte `0x22E` bit set (usually on) |
| `RawDebug Mode` | still mode, hold **DOWN** + half-press shutter | `0xD023 == 1` |
| `EEPROMSetting Mode` | same combo | `0xD023 == 3` |
| error/info screen | (internal) | `0x265 == 1` |
| `OSD DEBUG MODE SCREEN SELECT` | entry condition not isolated | — |
| `AUTO_ACT.SCR` (SD-card script, `A:\DCAA\`) | run at power-on | `0xA2 == 2` |

On a retail body all of these read 0 by default, so key combos alone do nothing —
the gate byte is the real lock.

⚠️ In `EEPROMSetting`/`RawDebug`, `MENU/OK` **writes** the on-screen value to NVRAM.
Do not press it. Leave via DISP/BACK or power-off.

### F47fd
🔎 Same debug architecture: `OSD DEBUG MODE SCREEN SELECT` present, plus
`AUTO_ACT`/`DCAA` scripting and `CCD-RAW` strings (the latter almost certainly
shared code, not a usable RAW path on a Bayer compact). EEPROM read routine at a
small leaf (`ldr base; ldrb r0,[base,idx]; ret`). The debug-enable byte address was
not isolated in this pass.

The `AUTO_ACT.SCR` / DCAA scripting language is documented by the FujiHack project.

---

## 4. USB "jig" service mode (`04cb:ff80`)

### Entry (✅ verified on F47fd)
1. Camera **off**, USB connected.
2. **Open the battery-compartment cover** (a door switch is part of the trigger).
3. Hold **Shutter (full) + UP** and switch the camera on.
4. It enumerates as:

```
ID 04cb:ff80 Fuji Photo Film Co., Ltd
```

Normal power-on instead enumerates PTP (`04cb:01d5` on the F47fd). The mode dial
position does not appear to matter; the held buttons + open battery door are the
trigger. Tool: [`tiredboffin/fffw`](https://github.com/tiredboffin/fffw) `ff80`.

### Command surface on F47fd (✅ verified on hardware)

| fffw cmd | opcode | Result | Notes |
|---|---|---|---|
| `info` | device-info | ✅ works | returns model code via tag `0x20` |
| `ping` | ctrl | ✅ works | `ping e81d / nop 0` |
| `dummy` | `0x550001` | ✅ works | 64 KiB test pattern, SHA-1 OK |
| `echo`  | `0x550001` | ✅ expected | same channel as dummy |
| `diagdata <id>` | `0x450006` | ⚠️ recognized, **no valid id 0–31** | every id → `err1=0x1` (invalid id); valid ids / precondition not yet found |
| `cfgdata` r/w/dump | `0x1a0002` | ❌ **opcode absent in firmware** | config/NVRAM interface not implemented on this gen |
| `ram` r/w/dump | `0x200001` | ❌ gated | present, but needs a debug-enable that routes through the absent config op; every addr → `err1=0xffff` |
| `rtc` | (app80 → `0x1a0002`) | ❌ | app80 mailbox is config-backed → blocked |
| `bootrom` / `xe2` | — | ❌ | model-gated to X-E2/X-A2/X-T1/X-M1/X-T10 |

🔎 **Firmware jig command table** (at payload `0x4cf58`, `code, timeout_ms`):
`0x550001` (1000), `0x760001` (1000), `0x450006` (1000), `0x660002` (60000).
`0x760001` is **not implemented by fffw** — purpose unknown, worth probing.

**Takeaway:** on pre–EXR-processor bodies the jig interface gives identification and
the bulk test/diag/fw-download channels, but **not** NVRAM/RAM access through fffw
as-is (config opcode absent; RAM gated). Matches fffw's documented support range
(EXR-processor, ~2012, and newer). The open leads are the `diagdata` valid-id set
and the `0x760001` command.

---

## 5. Open questions / next steps

- 🔎 Reverse the F47fd jig USB command dispatcher to find the **debug-enable
  sequence for this generation** (locate the `0x200001` handler and the flag that
  returns `0xffff` when unset). If a non-config enable path exists, RAM read — and
  thus the live EEPROM mirror — opens up.
- Read the on-board **serial EEPROM directly** (SOIC clip + CH341A / MCU). This
  bypasses the jig protocol entirely and gives raw NVRAM to map against the
  firmware address table (`0x265`, `0xD023`, `0xA2`, …). Most reliable route to both
  read and (carefully, with backup) write the gate bytes.
- Isolate the F47fd debug-menu gate byte (the F200EXR `0xD023` equivalent).
- Confirm the F200EXR's own stored model code to explain its update rejection
  (needs the correct — different — F200EXR USB cable).

## References / tools
- `tiredboffin/fffw` — Fujifilm firmware research tools (`ff80` jig client).
- `iampaulc/open-camera-firmware` — multi-brand DAT unpack/repack + Ghidra export.
- FujiHack — `AUTO_ACT.SCR` / DCAA scripting documentation.
