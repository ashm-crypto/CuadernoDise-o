[Regresar al índice](Unidad2.md)
# Selección y codificación de datos
 
**Diseño de Circuitos · Unidad 2 · Semana 5**
Decodificador, codificador, MUX, DEMUX y display de 7 segmentos
 
---
 
Cuatro bloques funcionales, en dos parejas donde uno hace lo contrario del otro:
 
| Convertir representaciones | Encaminar datos |
|---|---|
| **Decodificador:** número → línea | **MUX:** varias entradas → una |
| **Codificador:** línea → número | **DEMUX:** una entrada → varias |
 
La ventaja de usarlos: se cambia "pensar el circuito con compuertas" por "conectar la tabla de verdad".
 
---
 
## 1. Decodificador
 
- `n` entradas → `2ⁿ` salidas, y **siempre hay una sola salida activa**.
- Cada salida es un **minitérmino** (`Y0 = B'A'`, `Y1 = B'A`, `Y2 = BA'`, `Y3 = BA`).
- Por eso: **decodificador + OR = cualquier función lógica** (solo se unen con OR los minitérminos que se necesitan).
Ejemplo: entra `BA = 10` (el 2) → solo `Y2 = 1`.
 
### 74LS138 (3 a 8)
 
- Entradas `A, B, C`; salidas `Y0'…Y7'` **activas en bajo** (la elegida vale 0, las demás 1).
- Con `CBA = 010` → `Y2' = 0` y el resto en 1.
- Habilitaciones: funciona solo si **`G1 = 1`, `G2A' = 0`, `G2B' = 0`** (internamente es una AND de las tres). Si no se cumple, todas las salidas quedan en 1.
> ⚠️ En TTL una entrada flotante se lee como 1, así que una `G2A'` sin conectar deshabilita el chip.
 
---
 
## 2. Codificador
 
Inverso del decodificador: indica en binario qué línea está activa.
 
- El codificador simple falla si se presionan dos entradas a la vez (da un código sin sentido).
- **Codificador con prioridad (74LS148):** gana la entrada de **mayor número**.
  - Entradas y salidas activas en bajo: la tecla pone su entrada en 0 y el número sale **invertido**.
  - `GS' = 0` indica que hay al menos una tecla presionada.
Ejemplo: se presionan las teclas 3 y 6 → gana la 6 (`110`) → sale `A2'A1'A0' = 001`.
 
---
 
## 3. Multiplexor (MUX)
 
Selecciona **una de varias entradas** y la lleva a la salida; las selecciones `S1S0` dicen cuál.
 
| S1 S0 | Y |
|:-:|:-:|
| 00 | I0 |
| 01 | I1 |
| 10 | I2 |
| 11 | I3 |
 
Ejemplo: `S1S0 = 10`, `I3I2I1I0 = 0110` → `Y = I2 = 1`.
 
CI: `74LS153` (dos MUX 4:1) y `74LS151` (MUX 8:1).
 
---
 
## 4. Demultiplexor (DEMUX)
 
Hace lo contrario: el dato `D` sale por **una** de las salidas, la que elija `S1S0`. Las demás quedan fijas en 0.
 
Ejemplo: `S1S0 = 10` → `Y2` copia a `D`; `Y0, Y1, Y3 = 0`.
 
### Un decodificador con habilitación es un DEMUX
 
Si en el decodificador se fija la selección y se usa la habilitación `E` como dato, la tabla es idéntica a la del DEMUX:
 
- **Dato `D` → habilitación**
- **Selección → entradas A, B, C**
En el 74LS138: el dato entra por `G1`. Con la selección en 2, `Y2'` sigue a `G1` y las demás no cambian. Si `G1` recibe una señal de 1 Hz, solo parpadea el LED de la salida elegida (LED con ánodo a 5 V y 330 Ω; enciende cuando la salida vale 0).
 
---
 
## 5. Decodificador BCD a 7 segmentos
 
Recibe un número BCD de 4 bits (`DCBA`) y enciende los segmentos `a–g` que dibujan el dígito.
 
```
   ─ a ─
  f     b
   ─ g ─
  e     c
   ─ d ─
```
 
Ejemplo (cátodo común, 1 = enciende): `0` → `abcdef = 1, g = 0`; `1` → solo `b` y `c`.
 
| | Ánodo común | Cátodo común |
|---|---|---|
| Común a | +5 V | GND |
| Segmento enciende con | 0 | 1 |
| Decodificador | 74LS47 | 74LS48 / CD4511 |
 
**Resistencias:** `R = (5 V − 2 V) / 10 mA ≈ 300 Ω → 330 Ω`, **una por segmento** (nunca una sola en el común).
 
---
 
## Una misma función, cuatro implementaciones
 
Función de ejemplo: **F(A,B,C) = Σm(1, 2, 6, 7)**
 
| Fila | A B C | F |
|:-:|:-:|:-:|
| 0 | 000 | 0 |
| 1 | 001 | 1 |
| 2 | 010 | 1 |
| 3 | 011 | 0 |
| 4 | 100 | 0 |
| 5 | 101 | 0 |
| 6 | 110 | 1 |
| 7 | 111 | 1 |
 
### Forma 1: compuertas
Hay que simplificar primero con mapa K: `AB` (filas 6, 7) + `BC'` (filas 2, 6) + `A'B'C` (fila 1).
 
```
F = AB + BC' + A'B'C
```
Requiere ANDs, OR e inversores: varios integrados y mucho cableado.
 
### Forma 2: MUX 8:1 (lector de tablas)
`A, B, C` van a las selecciones (eligen la fila) y cada entrada recibe el valor de F de esa fila:
 
```
I0=0  I1=1  I2=1  I3=0  I4=0  I5=0  I6=1  I7=1
```
Sin simplificar. Comprobación: `ABC = 110` → fila 6 → `I6 = 1` → `F = 1` ✓
 
### Forma 3: MUX 4:1 con variable residual
Hay 3 variables pero solo 2 selecciones: `A, B` eligen una pareja de filas y `C` entra por los datos. Cada entrada solo puede ser `0`, `1`, `C` o `C'`.
 
| AB | Filas | F respecto a C | Entrada |
|:-:|:-:|---|:-:|
| 00 | 0 y 1 | igual a C | `I0 = C` |
| 01 | 2 y 3 | contraria a C | `I1 = C'` |
| 10 | 4 y 5 | siempre 0 | `I2 = 0` |
| 11 | 6 y 7 | siempre 1 | `I3 = 1` |
 
Solo hace falta un inversor. Comprobación: `ABC = 011` → `I1 = C' = 0` → `F = 0` ✓
 
### Forma 4: 74LS138 + NAND
El 138 entrega los minitérminos (en bajo). Se toman `Y1', Y2', Y6', Y7'`; como F = 1 cuando **alguna** vale 0, eso es una NAND:
 
```
F = NAND(Y1', Y2', Y6', Y7')
```
 
### ¿Cuál conviene?
 
| Forma | ¿Simplificar? | Integrados | Si la función cambia |
|---|:-:|:-:|---|
| Compuertas | Sí | 3 o más | Rediseñar todo |
| MUX 8:1 | No | 1 | Cambiar cables de datos |
| MUX 4:1 | No | 1 + inversor | Cambiar cables de datos |
| 138 + NAND | No | 2 | Cambiar qué salidas entran a la NAND |
 
---
 
## Ejemplo integrador: la tecla 5 a través del circuito
 
```
Tecla 5 → 74LS148 (sale 010, GS'=0) → 74LS04 (invierte → 101) → 74LS47 → display muestra 5
                                                          └→ 74LS138 elige Y5' → LED 5
```
 
Una señal de 1 Hz en `G1` del 138 hace parpadear el LED, y `GS'` conectado a `G2A'` evita que parpadee alguno si no hay tecla.
 
---
 
## Errores típicos
 
- **Entradas flotantes:** en TTL valen 1; conectar todas o usar pull-up de 10 kΩ.
- **Habilitaciones:** 138 → `G1=1`, `G2A'=G2B'=0`; 153 y 148 → enable en 0.
- **Activo en bajo:** 148, 138 y 47 invierten; predecir la salida antes de medir.
- **Alimentación:** pin 16 a 5 V, pin 8 a GND, con 0,1 µF por integrado.
- 
## Errores típicos al conectar
 
- **Entradas flotantes:** en TTL se leen como 1 → conectar todas las entradas; usar pull-up de 10 kΩ.
- **Habilitaciones:** 138 → `G1 = 1`, `G2A' = G2B' = 0`; 153 y 148 → enable en 0.
- **Activo en bajo:** el 148, el 138 y el 47 invierten → predecir la salida antes de medir.
- **Alimentación:** pin 16 a 5 V, pin 8 a GND; un capacitor de 0,1 µF por integrado.
