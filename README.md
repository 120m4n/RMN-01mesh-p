# RMN-01mesh-p

LoRa mesh node PCB: Pro Micro nRF52840 (nice!nano clone) + Ai-Thinker **Ra-01SCH-P** (LLCC68 + KCT8102L PA, +29 dBm, 803–930 MHz), fed from an external 5 V supply through a TPS563201 buck converter (5 V → 3.3 V, 3 A). Targeted at [MeshCore](https://github.com/meshcore-dev/MeshCore) firmware.

> **This is a fork of [EbyMeshCore](https://github.com/120m4n/EbyMeshCore)** (Ebyte E22 version). That board is itself a KiCad 10 port of [Ebytastic](https://github.com/Sobollion/Ebytastic) by [Sobollion](https://github.com/Sobollion), derived from [faketec v4](https://github.com/gargomoma/fakeTec_pcb). Here the E22 is replaced by the Ra-01SCH-P and the AMS1117 LDO by a buck converter that can supply the module.

> **WARNINGS**
> - Do not power the board from USB and the external 5 V input at the same time.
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

- `+5v` comes only from J2 (`5V_IN`) and feeds the TPS563201 (U3) input (VIN 4.5–17 V).
- U3 output (`+3.3v`) feeds the module 3V3 pin (100 µF + 22 µF + 0.1 µF next to it) and the Pro Micro 3V3 pin; VBUS is not on the header.
- **USB only:** the Pro Micro regulator back-feeds `+3.3v`, so the module powers up and the radio initialises, but that regulator cannot supply the 750 mA TX current. Flash/configure only; do not transmit on USB power.
- Supply: 5 V, ≥ 1 A.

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
- TPS563201DDCR (C116592), 2.2 µH FNR4030S2R2MT (C167869)
- Ceramic caps: 10 µF 0805 (C15850), 3× 22 µF 0805 (C45783), 100 µF 1206 (C15008), 2× 0.1 µF 0603 (C14663), plus C2–C5 from the parent board
- Resistors 0603: 33 kΩ (C4216), 10 kΩ (C25804)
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
