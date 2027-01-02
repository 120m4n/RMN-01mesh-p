# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

RMN-01mesh-p: a MeshCore LoRa node PCB — Pro Micro nRF52840 (nice!nano clone) + Ai-Thinker Ra-01SCH-P (LLCC68 + KCT8102L PA, 32 MHz crystal, no TCXO, +29 dBm) — v0.2 is powered from a 1S 18650 cell, with a dedicated LD39200 LDO (3.3 V, 2 A) for the radio; v0.1 used an external 5 V supply through a TPS563201 buck. It is a fork of https://github.com/120m4n/EbyMeshCore (Ebyte E22 version, itself a KiCad port of https://github.com/Sobollion/Ebytastic / faketec v4). README.md holds the description, pinout and BOM.

Hardware constraints worth remembering:
- J2 is a 1S Li-ion input (3.0–4.2 V), NOT 5 V. USB and battery may be connected together: the Pro Micro charges the cell through its B+ pin.
- Never insert the cell reversed while USB is plugged in: Q4 protects against a reversed cell only when `+B` is not already powered.
- Ra-01SCH-P: 3V3 pin 3.0–3.6 V, peak > 1 A (750 mA TX). Never connect it to `+B`. VCCPA (pin 5) and RF_EN (pin 11, internal 10k pull-up) are left unconnected by design.
- LLCC68 TX power must stay <= +3 dBm: the PA burns out above +15 dBm input (datasheet §6.6). LLCC68 supports only BW 125/250/500 kHz (SF5–9 @125, SF5–10 @250, SF5–11 @500).

Power topology, v0.2 (from PCB nets): J2 (`BAT`, `+BATT`) -> Q4 (AO3401A, reverse-polarity protection) -> `+B`. `+B` feeds the Pro Micro B+ pins (U1 25/26), the R6/R7 1M/1M divider to P0.31 (C3 filter) and FB1. FB1 (ferrite) -> `+B_RF` -> U3 (LD39200PU33R) -> `+3V3_RF`, which feeds ONLY the module 3V3 pin (C7 at the LDO; C10 100 µF, C11 22 µF, C12 0.1 µF, C9 47 pF C0G at the pin). `+3.3v` is an OUTPUT of the Pro Micro (U1 pin 22, onboard ME6217, gated by P0.13); never drive it from outside. It feeds J3, J4, R1/R2 and U3 EN, so P0.13 low also cuts the radio.

Why an LDO and not a boost like EbyMeshCore: the E22 needs 5 V, the Ra-01SCH-P needs 3.0–3.6 V. An LDO needs no switching node next to the RF section. Calculated, not measured: at 750 mA the rail stays at 3.3 V down to about 3.4–3.5 V at J2 and above the module's 3.0 V minimum down to about 3.2 V. The firmware should stop transmitting below ~3.3 V. Worst-case U3 dissipation is ~0.7 W (4.2 V in, 750 mA).

EMI rules: keep switching converters off this board, keep `+3V3_RF` exclusive to U2, and keep the bottom GND plane under U2 free of new traces. GND is stitched with vias every ~4 mm.

v0.2 is not fabricated or tested yet.

## Layout

- `RMN-01mesh-p.kicad_pcb` / `.kicad_pro` — the KiCad 10 project. The PCB is the source of truth.
- `RMN-01mesh-p.kicad_sch` — schematic (exported as `Docs/RMN-01mesh-p_schematic.pdf`). Net names match the PCB with `_` instead of space (`CS_113` vs `CS 113`), and PCB footprints carry no valid schematic `path` links, so do NOT run "Update PCB from Schematic" blindly. When changing a footprint, update both the PCB and the symbol's `Footprint` field. Pad 1 of every new 2-pin part matches schematic pin 1.
- `EbyMeshCore.kicad_sym`, `EbyMeshCore.pretty/` — project-local libraries (nickname kept from the parent project; registered via `${KIPRJMOD}`). Identical parts must share one footprint name, otherwise the BOM splits them and JLCPCB warns "Multiple lines in the BOM have been matched to the same part". `Ai-Thinker_Ra-01SCH-P` was drawn from datasheet fig. 4/9 (2.0 mm pitch, 1.0×1.6 mm pads, EP 1.8 mm + 0.6 mm PTH); verify against a real module. `LD39200_DFN-6-1EP_3x3mm` is the KiCad 3x3 mm P0.95 footprint with the exposed pad narrowed to 1.6 mm for 0.2 mm clearance.
- `production/` — Fabrication Toolkit output for JLCPCB (Gerber zip, `bom.csv`, `positions.csv`, `designators.csv`, `netlist.ipc`) plus `bom_top.csv` / `positions_top.csv` (top-side subset, filtered from the full files); regenerate after PCB changes.
- `.history/` — KiCad automatic local-history snapshots, not source.
- `Docs/` — Pro Micro nRF52840 schematic (pin-mapping reference), recycled-capacitor notes and E22 datasheets from the parent project. Ra-01SCH-P datasheet: https://en.ai-thinker.com/Uploads/file/20240815/20240815153718_25045.pdf

## Firmware

MeshCore variant `variants/rmn01meshp/` in https://github.com/120m4n/MeshCore-HJ7RMN, branch `feature/rmn01meshp` (spec: `Docs/firmware_spec.md`). Reuses `variants/promicro` (faketec pinout = this PCB: SCK P1.11, MOSI P1.15, MISO P0.02, CS P1.13, DIO1 P0.10, BUSY P0.29, RESET P0.09) plus `RMN01MeshPBoard` and an LLCC68 wrapper: no TCXO, no RXEN, DIO2 as RF switch, TX clamped to 3 dBm (`LORA_TX_POWER=2 MAX_LORA_TX_POWER=3`), invalid BW/SF fall back to 915.8 MHz / BW 250 / SF 10 / CR 5. Envs: `RMN01MeshP_repeater`, `RMN01MeshP_companion_radio_usb`, `RMN01MeshP_companion_radio_ble`.

## JLCPCB assembly: target is ECONOMIC PCBA (every rule below must hold)

JLCPCB has repeatedly flagged orders for non-compliance; check this list before every order and after every PCB change. Sources (read 2026-11-21): https://jlcpcb.com/capabilities/pcb-assembly-capabilities, https://jlcpcb.com/help/article/Panelizing-your-PCB-for-Assembly, https://jlcpcb.com/help/article/how-to-add-edge-rails-fiducials-for-pcb-assembly-order, https://jlcpcb.com/help/article/How-to-add-tooling-holes-for-PCB-assembly-order.

Economic limits (Standard in parentheses):
- **Single-sided placement only** (Standard: both sides). All JLC-assembled SMD parts must be on ONE side; THT/mixed SMD+THT is allowed on Economic.
- Board size: single 10×10 – 470×500 mm; panel 10×10 – 250×250 mm (Standard min 70×70 — this 56.6×42.9 mm board would need rails/panel there).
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

State of this PCB (2026-12-26):
- SMD parts on both sides by design: top C1, C3–C7, C9–C12, FB1, J1, Q4, R6, R7, U3; bottom Q1–Q3, R1–R5. U2 (Ra-01SCH-P, half-hole module) is hand-soldered and excluded from BOM/pos. **Do not move the bottom parts.** When ordering Economic, assemble the top side (`bom_top.csv` / `positions_top.csv`) and hand-solder the bottom.
- U2 sits where the E22 was (center 134.5, 110.0, rotated 90°), ANT pin 1 ~4 mm from J1 pad 1 (straight 1.0 mm trace). The power block (J2, Q4, FB1, C6, U3, C7) is below it at y 119–126, next to the module 3V3 pin; C1 is between the module and the Pro Micro. SPI runs on top at y 96–100.5, SCK/NRST/DIO1 on bottom.
- Fiducials: FID1–3 on top at (158.5, 98.0), (168.5, 94.5), (162.0, 120.0). They sit under the Pro Micro, which is mounted on headers and not assembled by JLC. FID4–6 on bottom at (125.5, 117.0), (172.0, 91.5), (168.5, 120.0). Footprint `Fiducial_1mm_Mask2mm_JLC`: pad clearance 0.75 mm so the GND pour stays outside the mask opening.
- Tooling holes: TH1–3 at (175.5, 89.0), (124.0, 110.0), (153.0, 125.0). Footprint `ToolingHole_1.152mm_JLC`.
- FID* and TH* are board-only, excluded from BOM and pos files. Keep them clear of courtyards and silkscreen; DRC flags violations of either.
- Board thickness is set to 1.6 mm in Board Setup. All JLC parts carry an LCSC #: Q1–Q3 C20917, Q4 C15127 (AO3401A), U3 C222192 (LD39200PU33R), FB1 C85831, J2 C492401. Check the U3 (DFN-6), Q4 and J2 rotation in the JLC placement preview.
- Production files are regenerated headless with Fabrication Toolkit. Copy `%USERPROFILE%/Documents/KiCad/10.0/3rdparty/plugins/com_github_bennymeg_JLC-Plugin-for-KiCad` to a scratch dir as package `ftk`, then run it with KiCad's python: `python -c "import sys,runpy; sys.path.insert(0, sys.argv[1]); sys.argv=['ftk.cli']+sys.argv[2:]; runpy.run_module('ftk.cli', run_name='__main__')" <scratch_dir> -p RMN-01mesh-p.kicad_pcb -nB -nI` (PYTHONPATH is ignored by KiCad's python). Delete the `production/backups/` it creates.
- JLC panelizes the order ("Panel by JLC", mouse bites only for Economic); this repo holds no customer panel. If Economic is greyed out, order "Single PCB" first.
