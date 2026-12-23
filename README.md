# Fujifilm FinePix F200EXR / F47fd — Firmware & Service-Mode Notes

Reverse-engineering notes on two old-generation Fujifilm FinePix compacts, focused
on the firmware update container, the hidden service/debug menus, and the
USB "jig" service mode.

> **Status legend**
> - ✅ **Verified** — confirmed on real hardware over USB.
> - 🔎 **Static** — derived from disassembly / the DAT files only, **not** hardware-verified. Treat as a lead, not fact.
> - ⚠️ **Risk** — can brick the camera; do not do this without a full backup.

Nothing here modifies a camera. All hardware steps performed were **read-only**
(`ff80 info` and read probes).

---

## 1. Cameras & firmware

| | SoC gen | DAT type | Payload | Model code |
|---|---|---|---|---|
| **FinePix F200EXR** | RP (pre–EXR-processor, 2009) | Type 3 | XOR `0xFF`, offset `0x240` | `Y-2541` |
| **FinePix F47fd** | 2007 | Type 2 | XOR `0xFF`, offset `0x240` | `Y-1651` |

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

## 2. Hidden service / debug menus (static analysis)

🔎 Strings and the surrounding code reveal debug screens, **gated by NVRAM/EEPROM
bytes**. Addresses/values below are from disassembly and are **not** hardware-verified.

### F200EXR
| Item | How it appears | Gate (EEPROM) |
|---|---|---|
| Firmware / update version screen | hold **DISP/BACK** on power-on | byte `0x22E` bit (usually on) |
| `RawDebug Mode` screen | shown once the camera is in debug mode | `0xD023 == 1` |
| `EEPROMSetting Mode` screen | shown once the camera is in debug mode | `0xD023 == 3` |
| debug info/log **overlay** — task list, `KEY_LOG`, transition log | **auto-drawn** over the live view; **no key combo** | `0x265 != 0` |
| `OSD DEBUG MODE SCREEN SELECT` menu + its info screens (`Software Version:`, `KEY_LOG:`, `API_INFO:`, `STM Transition Log`, `EEP Adjust Date`) | selected with Up/Down once in debug mode | via `0xD023` |
| `AUTO_ACT.SCR` (SD-card script, `A:\DCAA\`) | run at power-on | `0xA2 == 2` |

Two different things are easy to confuse:
- **`0x265`** is an *overlay* the draw loop paints automatically whenever the byte
  is non-zero (config → RAM `state+0x6c`, checked in the task-list draw routine). It
  is **not** a screen you open with buttons — set the byte and it just appears.
- The **version / log info screens** are entries in the debug-screen system; you
  reach them by being in **debug mode** (same `0xD023` gate as RawDebug) and then
  picking a screen from the `OSD DEBUG MODE SCREEN SELECT` menu.

On a retail body these bytes read 0 by default, so nothing shows until the gate
byte is set — the byte is the real lock, not a key combo.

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

## 3. USB "jig" service mode (`04cb:ff80`)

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

## 4. Open questions / next steps

- 🔎 Reverse the F47fd jig USB command dispatcher to find the **debug-enable
  sequence for this generation** (locate the `0x200001` handler and the flag that
  returns `0xffff` when unset). If a non-config enable path exists, RAM read — and
  thus the live EEPROM mirror — opens up.
- Probe the undocumented `0x760001` jig command (present in the command table, not
  implemented by fffw).
- Find the `diagdata` (`0x450006`) valid-id set / precondition.
- Isolate the F47fd debug-menu gate byte (the F200EXR `0xD023` equivalent).

## References / tools
- `tiredboffin/fffw` — Fujifilm firmware research tools (`ff80` jig client).
- `iampaulc/open-camera-firmware` — multi-brand DAT unpack/repack + Ghidra export.
- FujiHack — `AUTO_ACT.SCR` / DCAA scripting documentation.
