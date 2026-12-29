# Alimentación solar para nodo repetidor MeshCore (5 V estables)

Diseño solo con módulos comerciales, conectores Wago 221 y bornes: sin PCB y sin soldar.
Sirve para RMN-01mesh-p y EbyMeshCore (ambas aceptan 5 V en J2, máximo 5.5 V; E22P: 5.25 V).

Cálculo de escritorio, no probado en banco.

## Material

- 6–7 paneles solares de 5 V, 2 W.
- 1 o 2 módulos cargadores **CN3065**.
- 3 celdas 18650 **con protección (PCM)**, en una caja portapilas en paralelo (1S3P).
- 1 elevador **XL3608** de 5 V, 2 A.
- 1 condensador de 1000 µF, 10 V o más, low-ESR (2200 µF si la placa se reinicia al transmitir).
- 1 portafusible en línea con fusible de 3 A.
- Conectores Wago 221 y cable AWG 20 o más grueso.
- Solo si las celdas **no** son protegidas: un BMS 1S de 3 A (DW01 + 8205A).

## Esquema de conexión

```
 PANELES 5 V 2 W (x6-7, en PARALELO)
 P1 P2 P3 P4 P5 P6 P7
 +──+──+──+──+──+──+──► Wago "+SOL" ─┬─► CN3065 #1  IN+
 -──-──-──-──-──-──-──► Wago "-SOL" ─┼─► CN3065 #1  IN-
                                     ├─► CN3065 #2  IN+   (2.º cargador en paralelo, opcional)
                                     └─► CN3065 #2  IN-
                         CN3065 #1/#2  BAT+ ──┐      BAT- ──┐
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

## Por qué cada pieza

| Bloque | Elección | Motivo |
|---|---|---|
| Paneles | Paralelo, no serie | El CN3065 acepta 4.4–6 V de entrada, y un panel de "5 V" da unos 6 V en vacío. En serie (10–12 V) lo quemarías. |
| Cargador | **CN3065**, uno o dos en paralelo | Acepta paneles de 5 V directamente y no necesita ajustes. Cada módulo carga como máximo 1 A (algunos módulos vienen configurados más bajo: mira la resistencia de PROG). Dos módulos en la misma batería funcionan bien, porque cada uno hace su propio CC/CV. |
| CN3791 | **No usarlo con paneles de 5 V** | Es un buck: necesita bastante más tensión que la batería. Solo tendría sentido con los paneles de dos en dos en serie (~10 V) y la versión "9 V" del módulo. Revisar la etiqueta del punto MPPT antes de intentarlo. |
| Batería | 3× 18650 **con protección (PCM)**, en paralelo | El XL3608 no tiene corte por tensión baja: sin protección vacía las celdas hasta destruirlas. Con celdas sin protección, añadir un BMS 1S de 3 A (DW01 + 8205A) entre la caja portapilas y los Wago. |
| Fusible | 3 A, portafusible en línea | Cerca de 10 Ah de litio en paralelo pueden entregar decenas de amperios en un cortocircuito. |
| Elevador | XL3608 a **5.0 V** (si es ajustable, medir con carga) | La placa admite 5.5 V como máximo (E22P: 5.25 V). Con 650 mA de TX en la salida, consume unos 1.1 A de la batería (1.9 A con la E22-M33S). Está dentro de los 2 A del módulo. |
| Condensador | 1000 µF low-ESR **en el borne J2**, no en el elevador | Absorbe los picos de TX y evita que la tensión caiga por la resistencia del cable. Es lo que elimina las fluctuaciones. Sumado a C1 (220 µF) de la placa da más de 1200 µF. |
| Cables | AWG 20 o más grueso, menos de 20 cm de batería a elevador a placa | Con 2 A, 0.1 Ω de cable ya son 0.2 V de caída. |

## Balance energético (repetidor MeshCore con mucho tráfico)

| Concepto | Valor |
|---|---|
| Recepción continua (nRF + radio + reposo del elevador) | ~0.12 W |
| Transmisión a 30 dBm (3.3 W) con 10 % del tiempo transmitiendo | ~0.33 W |
| **Media** (incluye ~88 % de eficiencia del elevador) | **~0.5 W, unos 12 Wh/día** |
| Batería 3× 3000 mAh, 80 % utilizable | ~26 Wh, **2 días sin sol** (5 días con 3 % de TX) |
| Carga con 1× CN3065 (1 A, ~5 h de sol útiles) | ~18 Wh/día |
| Carga con 2× CN3065 | ~30 Wh/día, **recomendado** con mucho tráfico o nublado |

Más de 4–5 paneles no aporta nada con un solo CN3065, porque el cargador limita a 1 A. Con siete paneles en paralelo y dos cargadores sí se aprovechan, y además se cubren las horas de poco sol.

## Reglas para que no falle

1. **Nunca conectar USB a la placa mientras esté alimentada por J2.**
2. La caja debe estar a la sombra y ventilada. El CN3065 es lineal: disipa ~1.3 W a 1 A y reduce la corriente cuando se calienta. Las 18650 no deben cargarse por encima de 45 °C.
3. Ajustar el XL3608 **con la placa conectada y transmitiendo**, no en vacío. Si al transmitir cae por debajo de 4.6 V, el problema son los cables o la batería, no el elevador.
4. Poner un borne de prueba en J2 para medir. Si la placa sigue reiniciándose al transmitir, subir el condensador a 2200 µF.
