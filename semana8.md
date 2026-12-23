[Regresar al índice](Unidad2.md)

# Flip-flops disparados por flanco: D, JK y T

Diseño de Circuitos · Semana 8


## 1. Conceptos básicos

Un **flip-flop** es un circuito secuencial que almacena **1 bit**. Tiene dos salidas complementarias, `Q` y `Q'`.

- `Q`: **estado actual**, antes del flanco de reloj.
- `Q+`: **estado siguiente**, después del flanco.

### Latch vs. flip-flop

| Elemento | Cuándo cambia la salida |
|---|---|
| Latch | Mientras la habilitación está activa (**por nivel**) |
| Flip-flop | Solo en la transición del reloj (**por flanco**) |

### Tipos de flanco

| Flanco | Transición | Símbolo en la entrada CLK |
|---|---|---|
| Positivo (subida ↑) | 0 → 1 | Triángulo `>` |
| Negativo (bajada ↓) | 1 → 0 | Burbuja y triángulo `o>` |

### Tiempos que se deben respetar

- **Tiempo de establecimiento (setup):** la entrada debe estar estable **antes** del flanco.
- **Tiempo de retención (hold):** la entrada debe seguir estable **después** del flanco.

Si no se cumplen, la salida puede quedar en un estado impredecible (**metaestabilidad**).

---

## 2. Flip-flop D

**D** de *Data*. En cada flanco, `Q` copia el valor de `D`. Se usa en registros y memorias.

| CLK | D | Q+ | Acción |
|:---:|:---:|:---:|---|
| ↑ | 0 | 0 | Reset |
| ↑ | 1 | 1 | Set |
| Sin flanco | X | Q | Memoria |

**Ecuación característica:**

$$Q^+ = D$$

CI de ejemplo: **74LS74** (dos flip-flops D, flanco positivo).

---

## 3. Flip-flop JK

Es el más versátil: `J` funciona como *set* y `K` como *reset*. La combinación `J = K = 1` está permitida e **invierte** la salida.

| CLK | J | K | Q+ | Acción |
|:---:|:---:|:---:|:---:|---|
| ↓ | 0 | 0 | Q | Memoria |
| ↓ | 0 | 1 | 0 | Reset |
| ↓ | 1 | 0 | 1 | Set |
| ↓ | 1 | 1 | Q' | Conmutación (*toggle*) |

**Ecuación característica:**

$$Q^+ = J\overline{Q} + \overline{K}Q$$

CI de ejemplo: **74LS76A** (dos flip-flops JK, flanco negativo).

---

## 4. Flip-flop T

**T** de *Toggle*. Se obtiene uniendo las entradas `J` y `K` de un flip-flop JK. Se usa en contadores y divisores de frecuencia.

| CLK | T | Q+ | Acción |
|:---:|:---:|:---:|---|
| ↑ | 0 | Q | Memoria |
| ↑ | 1 | Q' | Conmutación |
| Sin flanco | X | Q | Memoria |

**Ecuación característica:**

$$Q^+ = T \oplus Q = T\overline{Q} + \overline{T}Q$$

> **Divisor de frecuencia:** con `T = 1` fijo, la salida tiene la mitad de la frecuencia del reloj: `f_Q = f_CLK / 2`. Al conectar *n* etapas en cascada se divide entre 2ⁿ.

---

## 5. Entradas asíncronas

Actúan **de inmediato, sin esperar al reloj**, y tienen **prioridad** sobre `D`, `J`, `K` o `T`.

- **PRESET (PRE):** fuerza `Q = 1`.
- **CLEAR (CLR):** fuerza `Q = 0`.

Normalmente son **activas en bajo** (se dibujan con una burbuja y se activan con 0).

| PRE' | CLR' | Q | Q' | Funcionamiento |
|:---:|:---:|:---:|:---:|---|
| 0 | 1 | 1 | 0 | Preset |
| 1 | 0 | 0 | 1 | Clear |
| 1 | 1 | Según reloj | Según reloj | Operación normal (síncrona) |
| 0 | 0 | 1* | 1* | **No permitida** |

\* En el 74LS74 ambas salidas se ponen en 1, pero no es un estado estable: al liberar las dos entradas, el resultado es impredecible.

**Uso típico:** dar un estado inicial conocido al circuito al encenderlo o reiniciarlo.

---

## 6. Tablas característica y de excitación

- **Tabla característica:** conocidas las entradas y `Q`, ¿cuál es `Q+`? Sirve para **analizar** circuitos.
- **Tabla de excitación:** conocidos `Q` y `Q+`, ¿qué entradas necesito? Sirve para **diseñar** circuitos.

### Tablas características

**D**

| Q | D | Q+ |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**JK**

| Q | J | K | Q+ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 |

**T**

| Q | T | Q+ |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### Tabla de excitación

`X` significa "no importa": puede ser 0 o 1.

| Q | Q+ | D | J | K | T |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | X | 0 |
| 0 | 1 | 1 | 1 | X | 1 |
| 1 | 0 | 0 | X | 1 | 1 |
| 1 | 1 | 1 | X | 0 | 0 |

> Las `X` del JK ayudan a obtener grupos más grandes en los mapas de Karnaugh, es decir, circuitos más simples.

---

## 7. Conversiones entre flip-flops

| Quiero | Tengo | Conexión |
|:---:|:---:|---|
| D | JK | `J = D`, `K = D'` |
| T | JK | `J = K = T` |
| T | D | `D = T ⊕ Q` |
| JK | D | `D = J·Q' + K'·Q` |

---

## 8. Ejercicio resuelto

Un flip-flop JK parte con `Q = 0` y recibe estos valores en cinco flancos seguidos. ¿Cuál es la secuencia de salida?

| Flanco | J | K |
|:---:|:---:|:---:|
| 1 | 1 | 0 |
| 2 | 0 | 0 |
| 3 | 1 | 1 |
| 4 | 0 | 1 |
| 5 | 1 | 1 |

<details>
<summary>Ver solución</summary>

| Flanco | Q | J | K | Q+ | Acción |
|:---:|:---:|:---:|:---:|:---:|---|
| 1 | 0 | 1 | 0 | 1 | Set |
| 2 | 1 | 0 | 0 | 1 | Memoria |
| 3 | 1 | 1 | 1 | 0 | Conmutación |
| 4 | 0 | 0 | 1 | 0 | Reset |
| 5 | 0 | 1 | 1 | 1 | Conmutación |

</details>

---

## 9. Resumen rápido

| Flip-flop | Ecuación | Idea clave | Aplicación |
|:---:|---|---|---|
| D | `Q+ = D` | Copia la entrada | Registros |
| JK | `Q+ = J·Q' + K'·Q` | Memoria, reset, set y toggle | Uso general, contadores |
| T | `Q+ = T ⊕ Q` | Mantiene o invierte | Contadores, divisores |

**Para recordar:**

- El flip-flop solo lee sus entradas síncronas en el **flanco** activo.
- `PRE` y `CLR` **no dependen del reloj** y mandan sobre las demás entradas.
- Para **analizar** se usa la tabla característica; para **diseñar**, la de excitación.
