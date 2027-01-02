# RMN-01mesh-p

LoRa mesh node PCB: Pro Micro nRF52840 (nice!nano clone) + Ai-Thinker **Ra-01SCH-P** (LLCC68 + KCT8102L PA, +29 dBm, 803–930 MHz), powered from a single **18650 Li-ion cell** (1S). The radio has its own low-noise 3.3 V / 2 A LDO (LD39200). Targeted at [MeshCore](https://github.com/meshcore-dev/MeshCore) firmware.

> **This is a fork of [EbyMeshCore](https://github.com/120m4n/EbyMeshCore)** (Ebyte E22 version). That board is itself a KiCad 10 port of [Ebytastic](https://github.com/Sobollion/Ebytastic) by [Sobollion](https://github.com/Sobollion), derived from [faketec v4](https://github.com/gargomoma/fakeTec_pcb). Here the E22 is replaced by the Ra-01SCH-P and the supply by a battery input with a dedicated LDO for the radio.

> **WARNINGS**
> - **v0.2: J2 is a battery input (3.0–4.2 V), not 5 V.** Use an 18650 with a protection circuit (PCM).
> - Never insert the cell reversed while USB is connected. Without USB, Q4 protects the board.
> - v0.2 has not been fabricated or tested yet.
> - **Never set the LLCC68 above +3 dBm.** The module's PA burns out with more than +15 dBm at its input; Ai-Thinker recommends 0–3 dBm (→ up to +29 dBm out).
> - Always connect the antenna before transmitting. At +29 dBm check your country's EIRP limit.

## Ra-01SCH-P vs E22

| | E22-900M30S/33S | Ra-01SCH-P |
|---|---|---|
| Chip | SX1262 | **LLCC68** |
| Supply | 5 V (VCC) | **3.0–3.6 V, > 1 A** (750 mA TX at +29 dBm) |
| Oscillator | TCXO on DIO3 | 32 MHz crystal, **no TCXO** |
| RF switch | RXEN (P0.17) / TXEN (DIO2) | DIO2 inside the module; RF_EN (PA enable) has an internal 10k pull-up |
| LoRa | BW 7.8–500 kHz, SF5–12 | **BW 125/250/500 kHz only**; SF5–9 @125, SF5–10 @250, SF5–11 @500 |

LLCC68 limits: presets with BW 62.5 kHz (e.g. Australia Narrow) or SF11+ at BW 250 do not work. Wide presets (e.g. 915.8 MHz, BW250, SF10) do.

Datasheet: [Ra-01SCH-P Specification V1.0.0](https://en.ai-thinker.com/Uploads/file/20240815/20240815153718_25045.pdf).

## Firmware

MeshCore variant `variants/rmn01meshp/` in [120m4n/MeshCore-HJ7RMN, branch `feature/rmn01meshp`](https://github.com/120m4n/MeshCore-HJ7RMN/tree/feature/rmn01meshp). Spec: [`Docs/firmware_spec.md`](Docs/firmware_spec.md).

| Env | Use |
|---|---|
| `RMN01MeshP_repeater` | Repeater (advert name "HJ7-RMN Repeater") |
| `RMN01MeshP_companion_radio_usb` | Companion over USB serial |
| `RMN01MeshP_companion_radio_ble` | Companion over BLE (PIN 123456) |

```
pio run -e RMN01MeshP_repeater -t upload
```

What the variant does on top of the faketec/ProMicro pinout:
- LLCC68 radio class (`CustomLLCC68`), no TCXO (`SX126X_DIO3_TCXO_VOLTAGE=0`), no `SX126X_RXEN`; DIO2 switches TX/RX.
- TX power clamped to 3 dBm on every `setTxPower()` (`LORA_TX_POWER=2`, `MAX_LORA_TX_POWER=3`): more than +15 dBm into the PA burns it.
- Invalid BW/SF combinations fall back to the default preset: **915.8 MHz, BW 250, SF 10, CR 5** (provisional). The LLCC68 accepts only BW 125/250/500, so MeshCore presets with BW 62.5 (e.g. the US default) do not work.

### Pinout (nRF52840 ↔ Ra-01SCH-P)

| Function | nRF52840 | Module pin |
|---|---|---|
| SCK | P1.11 | 12 |
| MOSI | P1.15 | 14 |
| MISO | P0.02 | 13 |
| NSS (CS) | P1.13 | 15 |
| DIO1 | P0.10 | 6 |
| BUSY | P0.29 | 10 |
| RESET | P0.09 | 4 |
| RF_EN | not connected (internal pull-up) | 11 |
| DIO2 / DIO3 / VCCPA | not connected | 7 / 8 / 5 |

## Power

```
J2 18650 ─► Q4 (reverse polarity) ─► +B ─┬─► Pro Micro B+ ─► +3.3v (its own regulator) ─► I2C, SW_OUT, U3 enable
                                         ├─► 1M/1M divider ─► P0.31 (battery level)
                                         └─► FB1 (ferrite) ─► U3 LDO 3.3 V 2 A ─► +3V3_RF ─► Ra-01SCH-P only
```

- **Pro Micro:** powered through B+, as the board is designed for. With USB connected it charges the cell.
- **Ra-01SCH-P:** 3.0–3.6 V, 750 mA in TX, > 1 A peak. The LDO gives 2 A.
- **Low battery (calculated, not measured):** the radio keeps 3.3 V down to about 3.4–3.5 V at the cell and stays above its 3.0 V minimum down to about 3.2 V. Stop transmitting below ~3.3 V.
- **RF noise:** no switching converter on the board; the radio rail is separate and filtered by FB1, the LDO and 100 µF + 22 µF + 0.1 µF + 47 pF at the module pin; GND planes are stitched every ~4 mm.
- **USB only, no cell:** flash and configure; do not transmit.

## Repository layout

| Path | Contents |
|---|---|
| `RMN-01mesh-p.kicad_pro` / `.kicad_pcb` | KiCad 10 project; the PCB is the source of truth |
| `RMN-01mesh-p.kicad_sch` | Schematic (PDF: `Docs/RMN-01mesh-p_schematic.pdf`) |
| `EbyMeshCore.kicad_sym`, `EbyMeshCore.pretty/` | Project-local symbol and footprint libraries (nickname kept from the parent project) |
| `production/` | JLCPCB outputs (Fabrication Toolkit): Gerbers, BOM, positions; `*_top.csv` = top side only |
| `Docs/` | Pro Micro nRF52840 schematic, recycled-capacitor notes, E22 datasheets (parent project) |

## BOM

- Pro Micro nRF52840 (nice!nano clone)
- Ai-Thinker Ra-01SCH-P (hand-soldered, not in the JLC BOM)
- LD39200PU33R LDO (C222192), AO3401A reverse-polarity MOSFET (C15127), BLM18KG121TN1D ferrite (C85831)
- 18650 cell with PCM and holder; J2 1x2 2.54 mm header (C492401)
- Ceramic caps: 3× 22 µF 0805 (C45783), 100 µF 1206 (C15008), 2× 0.1 µF 0603 (C14663), 47 pF C0G 0603 (C1671), plus C4–C5 from the parent board
- Resistors 0603: 2× 1 MΩ (C22935)
- Electrolytic cap 220 µF 16 V, SMD D6.3×7.7 mm (C59928)
- Push buttons, SMA-F edge connector
- Optional: MOSFETs (SOT-23) for peripherals, 10 kΩ I2C pull-ups

Full BOM with JLCPCB parts: `production/bom.csv`.

## Credits

- [Sobollion](https://github.com/Sobollion) for [Ebytastic](https://github.com/Sobollion/Ebytastic) — [support the original author](https://pay.cloudtips.ru/p/c197b86d)
- [gargomoma](https://github.com/gargomoma) for [faketec](https://github.com/gargomoma/fakeTec_pcb)
- [lupusworax](https://github.com/lupusworax) for the [faketec v4](https://github.com/gargomoma/fakeTec_pcb/issues/16) sources

## License

See [LICENSE](LICENSE).
