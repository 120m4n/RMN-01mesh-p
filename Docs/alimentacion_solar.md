# Alimentación solar para nodo repetidor MeshCore (5 V estables)

> **Solo para la placa v0.1 (y EbyMeshCore v0.1).** En la RMN-01mesh-p v0.2, J2 es entrada de batería 1S (3.0–4.2 V): **no conectar 5 V**. Ahí sobran el XL3608 y el condensador de 1000 µF: panel → CN3065 → 18650 con protección → fusible → J2.

Diseño solo con módulos comerciales, conectores Wago 221 y bornes: sin PCB y sin soldar.
Sirve para RMN-01mesh-p y EbyMeshCore (ambas aceptan 5 V en J2, máximo 5.5 V; E22P: 5.25 V).

Cálculo de escritorio, no probado en banco. El orden es: consumo → batería → paneles. No dimensionar por el material disponible.

## 1. Consumo: medir primero

| Escenario | TX a 30 dBm | Consumo diario |
|---|---|---|
| Repetidor normal | 1–3 % del tiempo transmitiendo | **~4–5 Wh/día** |
| Tráfico alto | 5 % | ~7 Wh/día |
| Peor caso | 10 % | ~12 Wh/día |

Recepción continua (nRF + radio + reposo del elevador): ~0.12 W. TX a 30 dBm: ~3.3 W. Incluye ~88 % de eficiencia del elevador.

**Estos valores no están medidos.** Poner un medidor USB comercial en línea entre el elevador y la placa durante una semana; ese número decide el resto.

## 2. Dimensionado (Colombia, peor mes ≈ 3 h de sol pico)

- **Batería** = consumo × 3 días de autonomía ÷ 0.8 utilizable.
  - 5 Wh/día → 19 Wh → 2× 18650.
  - 12 Wh/día → 45 Wh → 4× 18650.
- **Paneles** = consumo ÷ (3 h × 0.6). El 0.6 es la pérdida del CN3065 (lineal, no trabaja en el punto óptimo del panel) más la del elevador.
  - 5 Wh/día → 2.8 W → 2 paneles de 2 W.
  - 12 Wh/día → 6.7 W → 4 paneles de 2 W.
- **Cargador:** un CN3065 entrega como mucho ~1 A × 3.7 V ≈ 3.7 W, unos 15 Wh/día. Basta para todos los escenarios. Un segundo CN3065 en paralelo solo sirve para recuperarse más rápido después de varios días nublados en el peor caso.

## 3. Material (configuración mínima)

- 3 paneles solares de 5 V, 2 W (uno de margen sobre el caso real).
- 1 módulo cargador **CN3065**.
- 3 celdas 18650 **con protección (PCM)**, en una caja portapilas en paralelo (1S3P).
- 1 portafusible en línea con fusible de 3 A.
- 1 elevador **XL3608** de 5 V, 2 A.
- 1 condensador de 1000 µF, 10 V o más, low-ESR (2200 µF si la placa se reinicia al transmitir).
- Conectores Wago 221 y cable AWG 20 o más grueso.
- Solo si las celdas **no** son protegidas: un BMS 1S de 3 A (DW01 + 8205A).

Añadir paneles o un segundo CN3065 solo si la medición lo pide.

## 4. Esquema de conexión

```
 PANELES 5 V 2 W (x3, en PARALELO)
 P1 P2 P3
 +──+──+──► Wago "+SOL" ──► CN3065 IN+
 -──-──-──► Wago "-SOL" ──► CN3065 IN-
                            CN3065 BAT+ ──┐      BAT- ──┐
                                          ▼             ▼
                               Wago "+BAT"         Wago "-BAT"
                                    │                   │
        ┌───────────────────────────┤                   │
        │  3x 18650 PROTEGIDAS en PARALELO (1S3P)       │
        │  caja portapilas 1S3P   +────────┘  -─────────┤
        │                                               │
   portafusible 3 A                                     │
        │                                               │
        ▼                                               ▼
  XL3608  IN+                                     XL3608  IN-
  XL3608 OUT+ (5.0 V) ──┬───────────────────────► Placa J2  +5V
                        ║ 1000 µF 10 V low-ESR
                        ║ (en el borne de J2)
  XL3608 OUT- ──────────┴───────────────────────► Placa J2  GND
```

## 5. Por qué cada pieza

| Bloque | Elección | Si se quita / motivo |
|---|---|---|
| Paneles | Paralelo, no serie | El CN3065 acepta 4.4–6 V de entrada, y un panel de "5 V" da unos 6 V en vacío. En serie (10–12 V) lo quemarías. |
| Cargador | **CN3065** | Acepta paneles de 5 V directamente. Carga como máximo 1 A (algunos módulos vienen configurados más bajo: mira la resistencia de PROG). Sin él, la batería se sobrecarga. |
| CN3791 | **No usarlo con paneles de 5 V** | Es un buck: necesita bastante más tensión que la batería. Solo tendría sentido con los paneles de dos en dos en serie (~10 V) y la versión "9 V" del módulo. |
| Batería | 18650 **con protección**, en paralelo | El XL3608 no tiene corte por tensión baja: sin protección vacía las celdas hasta dejarlas inservibles. |
| Fusible | 3 A en línea | ~10 Ah de litio en paralelo pueden entregar decenas de amperios en un cortocircuito: riesgo de incendio. |
| Elevador | XL3608 a **5.0 V** | Sin él la placa no arranca: el TPS563201 necesita al menos 4.5 V. La placa admite 5.5 V como máximo. Con 650 mA de TX en la salida, consume ~1.1 A de la batería (1.9 A con la E22-M33S). |
| Condensador | 1000 µF low-ESR **en el borne J2** | Absorbe los picos de TX. Sin él la tensión cae en cada transmisión y la placa se reinicia. Sumado a C1 (220 µF) de la placa da más de 1200 µF. |
| Cables | AWG 20 o más grueso, menos de 20 cm de batería a elevador a placa | Con 2 A, 0.1 Ω de cable ya son 0.2 V de caída. |

## 6. Reglas para que no falle

1. **Nunca conectar USB a la placa mientras esté alimentada por J2.**
2. La caja debe estar a la sombra y ventilada. El CN3065 es lineal: disipa ~1.3 W a 1 A y reduce la corriente cuando se calienta. Las 18650 no deben cargarse por encima de 45 °C.
3. Ajustar el XL3608 **con la placa conectada y transmitiendo**, no en vacío. Si al transmitir cae por debajo de 4.6 V, el problema son los cables o la batería, no el elevador.
4. Poner un borne de prueba en J2 para medir. Si la placa sigue reiniciándose al transmitir, subir el condensador a 2200 µF.

## 7. Futuro (no implementado en la v0.2): LiFePO4 directo a 3.3 V

El elevador existe solo porque la placa pide 5 V. El Ra-01SCH-P trabaja a 3.0–3.6 V, y una celda LiFePO4 da 3.2–3.4 V nominales y 3.6 V como máximo en carga, así que puede alimentar el módulo directamente:

```
paneles ─► cargador LiFePO4 (3.6 V) ─► celda LiFePO4 ─► +3.3v de la placa
```

- Elimina dos etapas de conversión, junto con sus pérdidas (~12 %), su ruido y sus fallos posibles.
- Requiere cambiar la PCB: entrar por `+3.3v` saltándose el TPS563201 y resolver la alimentación del Pro Micro.
- Requiere un cargador específico para LiFePO4 y celdas nuevas. No aplica a la placa actual.
