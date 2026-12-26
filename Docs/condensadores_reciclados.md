# EbyMeshCore: condensadores reciclados

Lista para buscar en chatarra y soldar a mano. Orden de izquierda a derecha en la vista superior de la PCB.

```
              borde superior de la placa
   GND      GND      GND            GND      GND
  [ C3 ]   [ C2 ]   [ C1 ]  ( U3 ) [ C4 ]   [ C5 ]
   +5V      +5V      +5V           +3.3V    +3.3V
              interior de la placa
```

**En los cinco, GND mira al borde superior y el + al interior.**

## 1. Qué buscar

| OK | Ref. | Línea | Original | Valor ideal | También sirve | Tensión mínima |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| ☐ | **C3** | 5 V | 0.1 µF | 0.1 µF | 0.047 a 1 µF | 10 V (mejor 16 V) |
| ☐ | **C2** | 5 V | 4.7 µF | 4.7 o 10 µF | 2.2 a 22 µF | 10 V (mejor 16 V) |
| ☐ | **C1** | 5 V | 220 µF | 220 µF | 100 a 470 µF | 10 V (mejor 16 V) |
| ☐ | **C4** | 3.3 V | 1 µF | **22 µF tantalio** | 10 a 47 µF | 10 V |
| ☐ | **C5** | 3.3 V | 0.1 µF | 0.1 µF | 0.047 a 1 µF | 6.3 V (mejor 10 V) |

| Ref. | Tipo y tamaño | Dónde buscar |
|:--:|---|---|
| C3, C5 | Cerámico 1206 | Junto a los chips de cualquier placa |
| C2 | Cerámico 1206 | Entrada de reguladores: routers, placas base, discos duros |
| C1 | Electrolítico SMD de 6.3 mm, o de patas acostado | Placas base, TV, routers, fuentes |
| C4 | Tantalio caja A (3.2 × 1.6 mm) | Discos duros, portátiles, móviles viejos |

- **C4 es el más importante:** estabiliza el regulador U3 (AMS1117-3.3). Sin tantalio, usar un electrolítico de 22 a 47 µF, 10 V o más, con patas cortas.
- **Mínimo para probar:** C1, C2 y C4. Añadir C3 y C5 en cuanto se pueda.

## 2. Polaridad (C1 y C4)

| Tipo | La franja marca | Si se invierte |
|---|:--:|---|
| Tantalio SMD | **+** | Puede arder |
| Electrolítico | **−** | Se hincha o revienta |

Los cerámicos no tienen polaridad.

## 3. Antes de soldar

- ☐ Medir cada cerámico fuera de la placa: no llevan el valor impreso.
- ☐ Deducir la tensión por su origen: para C2 y C3, sacarlos de una línea de 12 V, no de 3.3 V.
- ☐ Descartar electrolíticos hinchados o con fugas, y cerámicos agrietados o en corto.
- ☐ Tamaño: 1206 es el correcto. Un 0805 llega muy justo y necesita más estaño. Evitar 0603 y 0402.

## 4. Después de soldar

Sin E22, sin Pro Micro y sin USB:

- ☐ Sin alimentación: no hay corto entre 5 V y GND (un pitido breve es la carga de C1).
- ☐ Sin alimentación: no hay corto entre 3.3 V y GND.
- ☐ Con 5 V en J2 (pin 1 = GND, pin 2 = +5 V): medir de 3.2 a 3.4 V en el pin 2 de J3.

> **Nunca conectar USB y los 5 V externos a la vez: daña el regulador U3.**

## 5. Piezas montadas

| Ref. | Valor medido | Tensión | Sacado de |
|:--:|:--:|:--:|---|
| C3 | | | |
| C2 | | | |
| C1 | | | |
| C4 | | | |
| C5 | | | |

Medida de 3.3 V: __________ V      Fecha: ______________
