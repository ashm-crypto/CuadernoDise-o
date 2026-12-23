[Regresar al índice](Unidad2)
# Circuitos secuenciales sincrónicos y máquinas de estados finitos

Diseño de Circuitos · Semana 9

---

## 1. Conceptos básicos

En un **circuito secuencial** la salida depende de las entradas y también de la historia del circuito, guardada en su **estado**. Es **sincrónico** cuando todos los flip-flops cambian con el mismo reloj.

Sus tres partes son:

| Bloque | Función |
|---|---|
| Lógica de estado siguiente | Calcula `Q+` a partir de la entrada y el estado actual |
| Memoria (flip-flops) | Guarda el estado y lo actualiza en el flanco |
| Lógica de salida | Genera las salidas |

Una **máquina de estados finitos (FSM)** es el modelo de este comportamiento. Con *n* flip-flops se pueden representar hasta **2ⁿ estados**.

---

## 2. Modelos de Moore y de Mealy

| Característica | Moore | Mealy |
|---|---|---|
| La salida depende de | Solo el estado | Estado **y** entrada |
| En el diagrama, la salida va | Dentro del estado | En la transición (`entrada/salida`) |
| Número de estados | Suele ser mayor | Suele ser menor |
| La salida cambia | Cuando cambia el estado | En cuanto cambia la entrada o el estado |
| Ventaja | Salida más estable | Responde antes |
| Desventaja | Responde un ciclo después que Mealy | Puede propagar pulsos no deseados de la entrada |

---

## 3. Análisis de un circuito secuencial

Analizar es partir del **circuito** y descubrir **qué hace**.

1. Obtener las ecuaciones de entrada de los flip-flops y de la salida.
2. Sustituirlas en la ecuación característica para hallar `Q+`.
3. Construir la tabla de estados.
4. Dibujar el diagrama de estados.

### Ejemplo

Dos flip-flops D (`A` y `B`), una entrada `x` y una salida `y`:

```text
D_A = A·x + B·x
D_B = A'·x
y   = (A + B)·x'
```

Como en el flip-flop D se cumple `Q+ = D`:

| A | B | x | A+ | B+ | y |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 |

La salida depende de `x`, por lo tanto es una máquina de **Mealy**.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> 00
    00 --> 00 : 0/0
    00 --> 01 : 1/0
    01 --> 00 : 0/1
    01 --> 11 : 1/0
    10 --> 00 : 0/1
    10 --> 10 : 1/0
    11 --> 00 : 0/1
    11 --> 10 : 1/0
```

---

## 4. Pasos para el diseño

Diseñar es el camino contrario: partir del **problema** y llegar al **circuito**.

1. Entender el enunciado y definir entradas y salidas.
2. Elegir el modelo (Moore o Mealy) y dibujar el diagrama de estados.
3. Construir la tabla de estados.
4. Reducir estados equivalentes (mismas salidas y mismos estados siguientes).
5. Asignar un código binario a cada estado.
6. Elegir el tipo de flip-flop y usar su **tabla de excitación**.
7. Simplificar las ecuaciones con mapas de Karnaugh.
8. Dibujar el circuito y verificarlo.

---

## 5. Ejemplo de diseño: detector de la secuencia `101`

La salida `z` vale 1 cuando llegan los bits `1`, `0`, `1`. Se permite **solapamiento**: el último `1` puede iniciar la siguiente secuencia. Se usan flip-flops D.

### 5.1 Versión Mealy (3 estados)

`S0`: sin avance · `S1`: llegó `1` · `S2`: llegó `10`

```mermaid
stateDiagram-v2
    direction LR
    [*] --> S0
    S0 --> S0 : 0/0
    S0 --> S1 : 1/0
    S1 --> S2 : 0/0
    S1 --> S1 : 1/0
    S2 --> S0 : 0/0
    S2 --> S1 : 1/1
```

Asignación: `S0 = 00`, `S1 = 01`, `S2 = 10`. El código `11` no se usa (*no importa*).

| Estado | A B | x | A+ B+ | z |
|:---:|:---:|:---:|:---:|:---:|
| S0 | 00 | 0 | 00 | 0 |
| S0 | 00 | 1 | 01 | 0 |
| S1 | 01 | 0 | 10 | 0 |
| S1 | 01 | 1 | 01 | 0 |
| S2 | 10 | 0 | 00 | 0 |
| S2 | 10 | 1 | 01 | 1 |

Ecuaciones simplificadas:

```text
D_A = B·x'
D_B = x
z   = A·x
```

> Si el circuito arranca en el estado no usado `11`, pasa a un estado válido en el siguiente flanco, aunque puede dar un `z = 1` falso. Conviene iniciarlo en `00` con `CLEAR`.

### 5.2 Versión Moore (4 estados)

Se agrega `S3`: se detectó `101`.

```mermaid
stateDiagram-v2
    direction LR
    state "S0 / z=0" as S0
    state "S1 / z=0" as S1
    state "S2 / z=0" as S2
    state "S3 / z=1" as S3
    [*] --> S0
    S0 --> S0 : 0
    S0 --> S1 : 1
    S1 --> S2 : 0
    S1 --> S1 : 1
    S2 --> S0 : 0
    S2 --> S3 : 1
    S3 --> S2 : 0
    S3 --> S1 : 1
```

Asignación: `S0 = 00`, `S1 = 01`, `S2 = 10`, `S3 = 11`.

| Estado | A B | A+ B+ (x=0) | A+ B+ (x=1) | z |
|:---:|:---:|:---:|:---:|:---:|
| S0 | 00 | 00 | 01 | 0 |
| S1 | 01 | 10 | 01 | 0 |
| S2 | 10 | 00 | 11 | 0 |
| S3 | 11 | 10 | 01 | 1 |

Ecuaciones simplificadas:

```text
D_A = B·x' + A·B'·x
D_B = x
z   = A·B
```

### 5.3 Comprobación

Para la entrada `101011`:

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `x` | 1 | 0 | 1 | 0 | 1 | 1 |
| `z` Mealy (antes del flanco) | 0 | 0 | 1 | 0 | 1 | 0 |
| `z` Moore (después del flanco) | 0 | 0 | 1 | 0 | 1 | 0 |

Ambas detectan las mismas dos secuencias, pero Moore muestra el resultado **después del flanco**.

---

## 6. Resumen rápido

- **Análisis:** circuito → ecuaciones → tabla de estados → diagrama.
- **Diseño:** problema → diagrama → tabla de estados → ecuaciones → circuito.
- **Moore:** `salida = f(estado)`.
- **Mealy:** `salida = f(estado, entrada)`.
- Con flip-flops **D**, `D = Q+`, por eso son los más directos para diseñar.
