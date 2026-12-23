[Regresar al índice](Unidad2.md)
# Latches y señal de reloj

Diseño de Circuitos · Semana 7

---

## 1. Combinacional vs. secuencial

| Tipo | La salida depende de... |
|------|--------------------------|
| Combinacional | Solo de las entradas actuales: `Y = f(X)` |
| Secuencial | De las entradas y del estado guardado: `Y = f(X, estado)` |

El estado se almacena mediante **realimentación**: la salida de la lógica se devuelve a su propia entrada a través de un elemento de memoria.

---

## 2. Cómo se guarda un bit

- Dos inversores conectados en lazo se refuerzan mutuamente y producen **dos estados estables** (Q = 1 o Q = 0). A esto se le llama **biestable** y almacena **1 bit**.
- Regla del número de inversores en el lazo:
  - **Par** → el valor regresa igual → es estable → **memoria**.
  - **Impar** → el valor regresa invertido → nunca se estabiliza → **oscilador**.

### NOR y NAND como "inversores con interruptor"

| Compuerta | Entrada de control en reposo | Entrada de control activa |
|-----------|------------------------------|---------------------------|
| NOR | `0` → invierte la otra entrada | `1` → fuerza la salida a `0` |
| NAND | `1` → invierte la otra entrada | `0` → fuerza la salida a `1` |

Esta propiedad permite construir lazos de memoria que además se pueden controlar desde fuera.

---

## 3. Latch SR con compuertas NOR

Entradas **activas en alto**; el reposo es `S = R = 0`.

| S | R | Q⁺ | Q'⁺ | Acción |
|---|---|----|-----|--------|
| 0 | 0 | Q | Q' | Memoria |
| 1 | 0 | 1 | 0 | Set |
| 0 | 1 | 0 | 1 | Reset |
| 1 | 1 | 0 | 0 | **Prohibido** |

Ecuación característica: `Q⁺ = S + R'·Q` (con `S·R = 0`)

### ¿Por qué S = R = 1 está prohibido?

- Q y Q' valen 0 al mismo tiempo, así que dejan de ser complementarias.
- Si S y R se liberan a la vez se produce una **carrera** entre compuertas y el estado final es impredecible.
- Regla de diseño: **nunca activar S y R simultáneamente** (`S·R = 0`).

---

## 4. Latch S'R' con compuertas NAND

Entradas **activas en bajo**; el reposo es `S' = R' = 1`.

| S' | R' | Q⁺ | Q'⁺ | Acción |
|----|----|----|-----|--------|
| 1 | 1 | Q | Q' | Memoria |
| 0 | 1 | 1 | 0 | Set |
| 1 | 0 | 0 | 1 | Reset |
| 0 | 0 | 1 | 1 | **Prohibido** |

---

## 5. Latch D

Se agrega una etapa de control con dos NAND delante de un latch S'R' para que S' y R' nunca puedan activarse a la vez. Así **desaparece el estado prohibido**.

| EN | D | Q⁺ | Acción |
|----|---|----|--------|
| 0 | x | Q | Retiene |
| 1 | 0 | 0 | Copia D |
| 1 | 1 | 1 | Copia D |

- `EN = 1` → el latch es **transparente** (Q sigue a D).
- `EN = 0` → **retiene** el último valor.
- Se implementa con 4 compuertas NAND, es decir, un solo circuito integrado **74LS00**.

---

## 6. La señal de reloj

Señal cuadrada periódica que sincroniza el sistema.

- **Período (T):** duración de un ciclo completo.
- **Frecuencia:** `f = 1 / T`
- **Ciclo de trabajo:** `D = (t_H / T) × 100 %`, donde `t_H` es el tiempo en alto.
- **Flanco de subida:** transición de 0 a 1. **Flanco de bajada:** transición de 1 a 0.

---

## 7. Tiempos que limitan a un latch

| Parámetro | Significado |
|-----------|-------------|
| `t_pd` | Retardo de propagación entre la entrada y la salida |
| `t_su` (setup) | Tiempo que D debe estar estable **antes** de que EN baje |
| `t_h` (hold) | Tiempo que D debe seguir estable **después** de que EN baje |

Si no se respetan `t_su` y `t_h`, el latch puede caer en **metaestabilidad** (salida indeterminada por un tiempo).

---

## 8. Generar el reloj con un NE555 (modo astable)

```
t_H = 0,693 · (R1 + R2) · C
t_L = 0,693 · R2 · C
f   = 1,44 / [(R1 + 2·R2) · C]
```

Ejemplo con R1 = 10 kΩ, R2 = 68 kΩ y C = 10 µF:

- **f ≈ 0,99 Hz**
- **D ≈ 53 %**
- Resultado: un LED parpadea aproximadamente una vez por segundo.

---

