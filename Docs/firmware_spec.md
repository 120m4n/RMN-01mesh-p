# Firmware MeshCore para RMN-01mesh-p: especificación

## 1. Objetivo
Crear la variante MeshCore `variants/rmn01meshp/` en el repo `120m4n/MeshCore-HJ7RMN`, partiendo de la variante existente `variants/ebytemesh/` de la rama `feature/ebytemesh`. La placa es la misma que ebytemesh (Pro Micro nRF52840, pinout faketec). Lo único que cambia es la radio: **Ai-Thinker Ra-01SCH-P = LLCC68 + amplificador externo KCT8102L, cristal de 32 MHz, sin TCXO.**

Hardware de referencia: https://github.com/120m4n/RMN-01mesh-p (README, `Docs/RMN-01mesh-p_schematic.pdf`).
## 2. Pines (idénticos a `variants/promicro/variant.h`, no los cambies)

| Señal | nRF52840 | Arduino # | Macro existente |
|---|---|---|---|
| NSS | P1.13 | 13 | `P_LORA_NSS` |
| DIO1 | P0.10 | 11 | `P_LORA_DIO_1` |
| RESET | P0.09 | 10 | `P_LORA_RESET` |
| BUSY | P0.29 | 16 | `P_LORA_BUSY` |
| SCK | P1.11 | 12 | `P_LORA_SCLK` |
| MISO | P0.02 | 15 | `P_LORA_MISO` |
| MOSI | P1.15 | 14 | `P_LORA_MOSI` |

Del módulo quedan sin conectar RF_EN (lleva pull-up interno, el amplificador está siempre activo), VCCPA, DIO2 y DIO3. P0.17 queda libre.

## 3. Cambios obligatorios frente a ebytemesh

1. **Radio:** `-D USE_LLCC68`, `-D RADIO_CLASS=CustomLLCC68`, y un wrapper basado en `CustomLLCC68Wrapper` (no en `CustomSX1262Wrapper`). En `target.h` incluye `helpers/radiolib/CustomLLCC68Wrapper.h`.
2. **Sin TCXO.** `variant.h` de promicro define `SX126X_DIO3_TCXO_VOLTAGE (1.8f)`. En `target.h` de la variante, **antes** de incluir RadioLib o los wrappers:
   ```cpp
   #undef  SX126X_DIO3_TCXO_VOLTAGE
   #define SX126X_DIO3_TCXO_VOLTAGE 0.0f
   #undef  SX126X_RXEN
   #undef  SX126X_TXEN
   ```
   - `SX126X_DIO2_AS_RF_SWITCH true` se mantiene, porque DIO2 conmuta TX/RX dentro del módulo.
   - Quitar RXEN no es crítico (P0.17 no está conectado), pero así RadioLib no lo maneja.
   - Si el compilador avisa de que la macro se redefine en otro punto de inclusión, haz el override en el `platformio.ini` de la variante.
3. **Parámetros LoRa por defecto.** Los globales de `platformio.ini` son `869.618 / BW 62.5 / SF8`, **inválidos en el LLCC68**, y con ellos `begin()` falla. Defínelos en la variante:
   `-D LORA_FREQ=915.8 -D LORA_BW=250 -D LORA_SF=10 -D LORA_CR=5`
   Este valor es provisional: el usuario confirmará el preset de su red.
4. **Límite de potencia (seguridad de hardware).** Con más de +15 dBm a la entrada del amplificador, el amplificador se quema; el fabricante recomienda de 0 a 3 dBm.
   `-D LORA_TX_POWER=2 -D MAX_LORA_TX_POWER=3`
   El wrapper debe recortar **toda** llamada a `setTxPower()`, venga del CLI `set tx`, de la app o de las preferencias guardadas en flash por un firmware anterior (que pueden valer 22):
   ```cpp
   class RMN01MeshPRadioWrapper : public CustomLLCC68Wrapper {
   public:
     using CustomLLCC68Wrapper::CustomLLCC68Wrapper;
     void setTxPower(int8_t dbm) { CustomLLCC68Wrapper::setTxPower(dbm > MAX_LORA_TX_POWER ? MAX_LORA_TX_POWER : dbm); }
     void setParams(float freq, float bw, uint8_t sf, uint8_t cr) override;  // ver 5
   };
   ```
5. **Validar BW y SF en `setParams()`.** Hay que sobrescribirlo porque:
   - El LLCC68 solo admite **BW 125, 250 y 500 kHz**, con **SF 5–9 en BW 125, SF 5–10 en BW 250 y SF 5–11 en BW 500**. RadioLib devuelve error si no se cumple, pero `CustomLLCC68Wrapper::setParams` ignora los códigos de retorno.
   - El orden también importa: `setSpreadingFactor()` valida contra el BW **actual**, así que primero `setBandwidth()` y después `setSpreadingFactor()`. El wrapper base lo hace al revés.
   - Si la combinación pedida no es válida (por ejemplo BW 62.5 guardado por un firmware anterior), registra el error y aplica los valores `LORA_FREQ/BW/SF/CR` por defecto. La radio nunca debe quedar a medio configurar.
   - Después llama a `updatePreamble()`, `calcMaxPacketMillis()`, `setPreambleMillis()` y `setMaxPayloadMillis()` igual que el wrapper base.

## 4. Lo que se reutiliza sin cambios
- `variants/promicro/variant.h` y `variant.cpp`, y `PromicroBoard`.
- La clase de placa: copia `EbyteMeshBoard` como `RMN01MeshPBoard`, con fabricante `"RMN-01mesh-p"` y nombre OTA `"RMN01MeshP_OTA"`. En la placa v0.1 `getBattMilliVolts()` devuelve 0, porque no hay batería y P0.31 queda al aire. **En la v0.2 hay que quitar ese override** (pendiente): P0.31 lee la 18650 con un divisor 1M/1M, como en `PromicroBoard`. Conviene no transmitir por debajo de ~3.3 V.
- `target.cpp`: igual que el de ebytemesh, cambiando solo la clase de placa y el wrapper. `RADIO_CLASS radio = new Module(P_LORA_NSS, P_LORA_DIO_1, P_LORA_RESET, P_LORA_BUSY, SPI);`
- Los flags de ebytemesh: `SX126X_CURRENT_LIMIT=140`, `SX126X_RX_BOOSTED_GAIN=1`, I2C, botón, GPS, sensores y SSD1306.

## 5. Entornos de compilación
`RMN01MeshP_repeater`, `RMN01MeshP_companion_radio_usb`, `RMN01MeshP_companion_radio_ble`, copiando la estructura de los entornos `EbyteMesh_*`. Nombre de anuncio por defecto: `"HJ7-RMN Repeater"`.

## 6. Criterios de aceptación
1. Los tres entornos compilan sin warnings nuevos.
2. Al arrancar, `radio_init()` devuelve true. No debe salir el mensaje `ERROR: radio init failed`, y en particular ningún -706/-707: eso indicaría que sigue activo el modo TCXO.
3. `set tx 22` en el CLI del repetidor deja la potencia en 3, y `get tx` lo confirma.
4. Configurar BW 62.5, o SF 11 con BW 250, desde la app o el CLI no deja la radio rota: se aplica la configuración por defecto y queda un aviso en el log.
5. Hay TX/RX entre dos nodos con preset BW 250 / SF 10.

## 7. Restricciones que el agente NO debe violar
- Nunca más de 3 dBm en el LLCC68, ni siquiera "para probar".
- No uses los valores BW/SF globales de `platformio.ini`.
- No transmitas alimentando la placa solo por USB: el regulador del Pro Micro no da los 750 mA de TX. Para flashear y configurar sí sirve.
- No toques `variants/promicro/` ni `variants/ebytemesh/`. Todo va en `variants/rmn01meshp/`.

## 8. Nota sobre la red
El preset de EE. UU. de MeshCore (910.525 MHz, BW 62.5, SF7) **no funciona con el LLCC68**. Si la red local usa BW 62.5, esta placa no podrá unirse sin que toda la red cambie a un preset con BW 250 o más.
