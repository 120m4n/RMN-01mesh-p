# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

EbyMeshCore: a MeshCore LoRa node PCB — Pro Micro nRF52840 (nice!nano clone) + Ebyte E22-900M30S or E22-900M33S (SX1262) LoRa module, fed from an external 5 V (max 5.5 V) supply through an AMS1117-3.3 LDO. It is a variant of https://github.com/Sobollion/Ebytastic (itself derived from faketec v4); upstream holds the original photos, Altium sources, Meshtastic firmware and Russian README. README.md holds the description and BOM.

Hardware constraint worth remembering: the board must not be powered from USB and the external 5 V input at the same time — doing so damages the LDO.

Power topology (from PCB nets): `+5v` is fed only by J2 (`5V_IN`) and supplies the E22 VCC (U2 pins 9/10) and the AMS1117 (U3) input. The Pro Micro's 3V3 pin (U1 pin 22) is tied directly to the AMS1117 output (`+3.3v`); no Pro Micro pin reaches `+5v`, and VBUS is not on the header. Consequences:
- USB only: the nRF52840 and the `+3.3v` loads (I2C J3, SW_OUT J4, pull-ups) run from the Pro Micro's regulator, but the E22 is unpowered → radio init fails. Good for flashing/config only. The AMS1117 is back-fed from its output (input at 0 V) — the same path that damages it when USB and 5 V are both connected.
- USB power can't drive LoRa without a hardware change (e.g. a Schottky from VBUS to `+5v`), and USB's 500 mA is below the E22's 600–670 mA TX current at 30 dBm (more at 33 dBm).

## Layout

- `EbyMeshCore.kicad_pcb` / `.kicad_pro` — the KiCad 10 project. The board was imported from Altium; the PCB is the source of truth.
- `EbyMeshCore.kicad_sch` — schematic reconstructed in KiCad 10 after the import (also exported as `Docs/EbyMeshCore_schematic.pdf`). Only 11 of 22 PCB footprints carry a schematic `path` link, so check the sync before running "Update PCB from Schematic". When changing a footprint, update both the PCB and the symbol's `Footprint` field.
- `EbyMeshCore.kicad_sym`, `EbyMeshCore.pretty/` — project-local symbol and footprint libraries (registered in `sym-lib-table` / `fp-lib-table` via `${KIPRJMOD}`). Identical parts must share one footprint name, otherwise the BOM splits them and JLCPCB warns "Multiple lines in the BOM have been matched to the same part".
- `production/` — Fabrication Toolkit output for JLCPCB (Gerber zip, `bom.csv`, `positions.csv`, `designators.csv`, `netlist.ipc`); regenerate after PCB changes.
- `.history/` — KiCad automatic local-history snapshots, not source.
- `Docs/` — E22 module datasheets and the Pro Micro nRF52840 schematic (the reference for pin mapping).

## MeshCore firmware (EbyteMesh)

MeshCore variant `variants/ebytemesh/` lives in https://github.com/120m4n/MeshCore-HJ7RMN, branch `feature/ebytemesh` (firmware only, no PCB files). It reuses `variants/promicro` (faketec pinout = this PCB) and adds `EbyteMeshBoard` (battery reports 0 mV: P0.31 floats) and `EbyteMeshRadioWrapper` (clamps every `setTxPower()` to `MAX_LORA_TX_POWER`). Module is chosen in `[ebytemesh_module]`: M30S `LORA_TX_POWER=22`; M33S `LORA_TX_POWER=8 MAX_LORA_TX_POWER=8` (33S PA input must stay <= 9 dBm). Envs: `EbyteMesh_repeater`, `EbyteMesh_companion_radio_usb`, `EbyteMesh_companion_radio_ble`.

## JLCPCB assembly: target is ECONOMIC PCBA (every rule below must hold)

JLCPCB has repeatedly flagged orders for non-compliance; check this list before every order and after every PCB change. Sources (read 2026-11-21): https://jlcpcb.com/capabilities/pcb-assembly-capabilities, https://jlcpcb.com/help/article/Panelizing-your-PCB-for-Assembly, https://jlcpcb.com/help/article/how-to-add-edge-rails-fiducials-for-pcb-assembly-order, https://jlcpcb.com/help/article/How-to-add-tooling-holes-for-PCB-assembly-order.

Economic limits (Standard in parentheses):
- **Single-sided placement only** (Standard: both sides). All JLC-assembled SMD parts must be on ONE side; THT/mixed SMD+THT is allowed on Economic.
- Board size: single 10×10 – 470×500 mm; panel 10×10 – 250×250 mm (Standard min 70×70 — this 57.5×52.1 mm board would need rails/panel there).
- 2, 4 or 6 layers, standard stack-up only. Thickness 0.8 / 1.0 / 1.2 / 1.6 mm — order 1.6 mm.
- Smallest package 0402; min IC pitch 0.4 mm; min BGA pitch 0.5 mm.
- Not supported: gold fingers, castellated holes, edge plating. No V-cut panels: delivery is single PCB or panel with **mouse bites** only.
- Qty 2–50 pcs. Fixed reflow 255 ±5 °C, no SPI. Build time 1–3 days.
- Edge rails and fiducials: "not necessary" for Economic (required for Standard).

Order-form PCB options allowed with Economic. If JLC shows "The PCB specs you chose are not supported for Economic PCBA", one of these order-form options is wrong; the Gerbers are not the cause.
- Thickness, colour, finish and qty must be one of these combinations:
  - 0.8 mm: green, HASL, 2–30 pcs.
  - 1.0 / 1.2 mm: green or black, HASL, 2–30 pcs (1.2 mm green: 2–50).
  - 1.6 mm green: HASL or ENIG, 2–50 pcs.
  - 1.6 mm black: HASL, 2–50 pcs.
  - 1.6 mm blue or purple: HASL, 5–30 pcs.
  - 1.6 mm red or white: leaded HASL, 5–30 pcs.
- Safe default: **1.6 mm, green, HASL (lead-free), 1 oz, FR-4 standard TG, qty 5–30**.
- Delivery format: "Single PCB", or a panel with mouse bites. No V-cut. If "Panel by JLC" greys out Economic, switch to Single PCB.
- Leave off: gold fingers, castellated holes, edge plating, impedance control, special stack-up, 2 oz copper.
- This board: 2 layers, 56.6 × 42.9 mm, min via 0.3/0.7 mm, min track 0.254 mm, min hole 0.915 mm. All within spec.

Tooling holes: **mandatory for Economic**. 2–3 NPTH, Ø1.152 mm (45.4 mil), solder-mask expansion 0.148 mm, in opposite corners as far apart as practical, in empty space away from traces (copper area allowed if no room). If missing or out of spec, JLC adds its own.

Fiducials (add anyway; required if the order is Standard or panelized with rails): un-drilled round copper pad Ø1 mm, mask opening 2× the pad (Ø2 mm), no solder mask on it, 3–4 along the board edges or on the rails, ≥ 3.35 mm from the board edge including the keep-out.

Edge rails (when panelizing or Standard): ≥ 5 mm wide. They give components clearance from the board edge (relevant for the edge-mount SMA J1). Boards ship with rails attached; removal must be requested at order time and costs extra.

Panelization:
- Methods: V-cut (Standard only), mouse bites, bridge. Economic: mouse bites.
- Suggested panel 150–200 mm per side, 2–6 boards per panel, max 250×250 mm.
- "Panel by JLC" is recommended above 50 pcs (use "Pls help me make the panel" in the order form).
- Minimum assembly charge is $0.46/board; the surcharge only applies from about 100 single boards up. Panelize to avoid it.

State of this PCB (2026-11-21):
- SMD parts on both sides by design: top C1–C5, J1, U3; bottom Q1–Q3, R1–R5. **Do not move them.** When ordering Economic, pick ONE assembly side in the JLC order form and hand-solder the other side.
- Fiducials: FID1–3 on top at (158.5, 98.0), (168.5, 94.5), (162.0, 120.0). They sit under the Pro Micro, which is mounted on headers and not assembled by JLC. FID4–6 on bottom at (125.5, 117.0), (172.0, 91.5), (168.5, 120.0). Footprint `Fiducial_1mm_Mask2mm_JLC`: pad clearance 0.75 mm so the GND pour stays outside the mask opening.
- Tooling holes: TH1–3 at (175.5, 89.0), (124.0, 110.0), (153.0, 125.0). Footprint `ToolingHole_1.152mm_JLC`.
- FID* and TH* are board-only, excluded from BOM and pos files. Keep them clear of courtyards and silkscreen; DRC flags violations of either.
- Board thickness is set to 1.6 mm in Board Setup. All parts carry an LCSC #: Q1–Q3 C20917, U3 C6186.
- Production files are regenerated headless with Fabrication Toolkit. Copy `%USERPROFILE%/Documents/KiCad/10.0/3rdparty/plugins/com_github_bennymeg_JLC-Plugin-for-KiCad` to a scratch dir as package `ftk`, then run `python -m ftk.cli -p EbyMeshCore.kicad_pcb -nB -nI` with KiCad's python.
- JLC panelizes the order ("Panel by JLC", mouse bites only for Economic); this repo holds no customer panel. If Economic is greyed out, order "Single PCB" first.

## TODO: E22P-915M30S support (not implemented)

The E22P-915M30S fits the same footprint and PCB wiring, but pins 6/7 have different semantics (source: Ebyte manual https://www.cdebyte.com/pdf-down.aspx?id=4333):

| Pin | E22-900M30S/33S | E22P-915M30S | PCB net |
|---|---|---|---|
| 6 | RXEN (high only in RX) | EN: RF FEM enable, must be HIGH in **both** TX and RX | P0.17 |
| 7 | TXEN | T/R CTRL: HIGH = TX, LOW = RX | tied to DIO2 |

Truth table (EN, T/R): 1,1 TX · 1,0 RX · 0,X off. Hardware needs no change — this is Ebyte's recommended circuit.

**Problem:** current EbyteMesh firmware sets `SX126X_RXEN = P0.17`, so RadioLib drives P0.17 LOW during TX → module disabled while transmitting (RX still works, which hides the bug).

**Planned fix (EbyteMesh):** add `-D EBYTE_E22P`; in `variants/ebytemesh/target.cpp` after `radio.std_init()` call `radio.setRfSwitchTable(...)` with pin P0.17 (Arduino pin 2): STBY LOW, RX HIGH, TX HIGH (pattern: `variants/rak3x72/target.cpp`). Keep `SX126X_DIO2_AS_RF_SWITCH`.

Other E22P facts:
- TX power: input up to 22 dBm allowed (no 9 dBm limit); 22 dBm in → ~31 dBm out @915 MHz, 10 → ~27.5, 5 → ~22.5. Use `LORA_TX_POWER=22`, no `MAX_LORA_TX_POWER=8`.
- TCXO via DIO3 at 1.8 V (matches current firmware).
- VCC 3.3–5.25 V (lower max than E22's 5.5 V) — feed 5.0 V; README "max 5.5 V" does not hold for E22P. TX current 600–670 mA @30 dBm.
