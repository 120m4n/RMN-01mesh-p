# RMN-01mesh-p: condensadores reciclados

> **Solo para la placa v0.1.** En la v0.2 cambian las posiciones y los valores: C2 y C8 no existen, C1 va en la línea de batería (+B), C3 y C9 son 0603 nuevos. Solo C1, C4 y C5 admiten piezas recicladas. Ver `production/bom.csv`.

Lista para buscar en chatarra y soldar a mano. Sólo C1–C5 admiten piezas recicladas; C6–C12 son del regulador y del módulo y deben ser nuevos (ver §2).

Orden de izquierda a derecha en la vista superior de la PCB, junto al borde superior:

```
              borde superior de la placa
   GND      GND      GND                GND      GND
  [ C3 ]   [ C2 ]   [ C1 ]  (vacío)    [ C4 ]   [ C5 ]
   +5V      +5V      +5V               +3.3V    +3.3V
              interior de la placa
```

**En los cinco, GND mira al borde superior y el + al interior.** El hueco donde estaba el AMS1117 queda vacío: el regulador ahora es U3 (TPS563201), encima del módulo.

## 1. Qué buscar (C1–C5)

| OK | Ref. | Línea | Original | Valor ideal | También sirve | Tensión mínima |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| ☐ | **C3** | 5 V | 0.1 µF | 0.1 µF | 0.047 a 1 µF | 10 V (mejor 16 V) |
| ☐ | **C2** | 5 V | 4.7 µF | 4.7 o 10 µF | 2.2 a 22 µF | 10 V (mejor 16 V) |
| ☐ | **C1** | 5 V | 220 µF | 220 µF | 100 a 470 µF | 10 V (mejor 16 V) |
| ☐ | **C4** | 3.3 V | 1 µF | 1 µF | 0.47 a 10 µF | 6.3 V (mejor 10 V) |
| ☐ | **C5** | 3.3 V | 0.1 µF | 0.1 µF | 0.047 a 1 µF | 6.3 V (mejor 10 V) |

| Ref. | Tipo y tamaño | Dónde buscar |
|:--:|---|---|
| C3, C4, C5 | Cerámico 1206 | Junto a los chips de cualquier placa |
| C2 | Cerámico 1206 | Entrada de reguladores: routers, placas base, discos duros |
| C1 | Electrolítico SMD de 6.3 mm, o de patas acostado | Placas base, TV, routers, fuentes |

- **C1 es el más importante:** reserva de 5 V para los picos de TX (el módulo pide 750 mA a 3.3 V, con picos de más de 1 A: unos 0.6–0.8 A a 5 V).
- C4 y C5 ya no estabilizan ningún regulador: sólo desacoplan el 3.3 V cerca del Pro Micro y del conector I2C. Pueden faltar para una primera prueba.
- **Mínimo para probar:** C1 y C2.

## 2. No reciclar: C6–C12

| Ref. | Valor | Tamaño | LCSC | Función |
|:--:|:--:|:--:|:--:|---|
| C6 | 10 µF 25 V | 0805 | C15850 | Entrada del TPS563201 |
| C7, C8 | 22 µF 25 V | 0805 | C45783 | Salida del TPS563201 |
| C9 | 0.1 µF | 0603 | C14663 | Bootstrap (VBST–SW) |
| C10 | 100 µF 6.3 V | 1206 | C15008 | Reserva junto al pin 3V3 del módulo |
| C11 | 22 µF 25 V | 0805 | C45783 | Junto al pin 3V3 del módulo |
| C12 | 0.1 µF | 0603 | C14663 | Junto al pin 3V3 del módulo |

- **C7 y C8 tienen que ser cerámicos (X5R/X7R), 20 a 68 µF en total.** El TPS563201 está compensado para cerámicos de baja ESR: con tantalio o electrolítico la salida puede oscilar.
- Los cerámicos pierden capacidad con la tensión: un 22 µF de 6.3 V a 3.3 V se queda en la mitad. Usar 25 V (o al menos 10 V).

## 3. Polaridad (C1)

| Tipo | La franja marca | Si se invierte |
|---|:--:|---|
| Electrolítico | **−** | Se hincha o revienta |
| Tantalio SMD (si se usa en C1) | **+** | Puede arder |

Los cerámicos no tienen polaridad.

## 4. Antes de soldar

- ☐ Medir cada cerámico fuera de la placa: no llevan el valor impreso.
- ☐ Deducir la tensión por su origen: para C2 y C3, sacarlos de una línea de 12 V, no de 3.3 V.
- ☐ Descartar electrolíticos hinchados o con fugas, y cerámicos agrietados o en corto.
- ☐ Tamaño: 1206 es el correcto. Un 0805 llega muy justo y necesita más estaño. Evitar 0603 y 0402.

## 5. Después de soldar

Con U3, L1 y C6–C9, R6, R7 montados; sin Ra-01SCH-P, sin Pro Micro y sin USB:

- ☐ Sin alimentación: no hay corto entre 5 V y GND (un pitido breve es la carga de C1).
- ☐ Sin alimentación: no hay corto entre 3.3 V y GND.
- ☐ Con 5 V en J2 (pin 1 = GND, pin 2 = +5 V): medir de 3.2 a 3.4 V en el pin 2 de J3.
- ☐ Sólo entonces soldar el Ra-01SCH-P y montar el Pro Micro.

> **Nunca conectar USB y los 5 V externos a la vez.**
> **Con USB solo, no transmitir:** el regulador del Pro Micro no da la corriente de TX del módulo.

## 6. Piezas montadas

| Ref. | Valor medido | Tensión | Sacado de |
|:--:|:--:|:--:|---|
| C3 | | | |
| C2 | | | |
| C1 | | | |
| C4 | | | |
| C5 | | | |

Medida de 3.3 V: __________ V      Fecha: ______________
