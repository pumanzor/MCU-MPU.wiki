# Álgebra de Boole y Puertas Lógicas

## Introducción

El Álgebra de Boole es el fundamento matemático de todos los circuitos digitales. Antes de programar microcontroladores, debemos entender cómo funcionan internamente las operaciones lógicas.

---

## Fundamentos Matemáticos

### Definición del Álgebra de Boole

Un álgebra se define por un conjunto de elementos con operaciones. En el caso del Álgebra de Boole:

```
┌─────────────────────────────────────────────────────────────────┐
│              ÁLGEBRA DE BOOLE                                   │
│                                                                 │
│  Conjunto:    B = {0, 1}                                       │
│                                                                 │
│  Operaciones: Φ = {+, •}                                       │
│               + : OR (suma lógica)                             │
│               • : AND (producto lógico)                        │
│                                                                 │
│  Solo existen DOS valores posibles: 0 y 1                      │
│  (Falso y Verdadero, LOW y HIGH, Apagado y Encendido)         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Postulados del Álgebra de Boole

### 1. Ley de Composición Interna

```
∀ a, b ∈ B ⇒ a + b ∈ B, a • b ∈ B

El resultado de cualquier operación siempre es 0 o 1
```

### 2. Elementos Neutros

```
┌─────────────────────────────────────────────────────────────────┐
│              ELEMENTOS NEUTROS                                  │
│                                                                 │
│  Para la suma (OR):     a + 0 = a                              │
│  Para el producto (AND): a • 1 = a                              │
│                                                                 │
│  Ejemplos:                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1 + 0 = 1     0 + 0 = 0                                │   │
│  │  1 • 1 = 1     0 • 1 = 0                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  El 0 es neutro para OR, el 1 es neutro para AND               │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Propiedad Conmutativa

```
∀ a, b ∈ B ⇒

    a + b = b + a
    a • b = b • a

El orden de los operandos no afecta el resultado
```

### 4. Propiedad Distributiva

```
∀ a, b, c ∈ B ⇒

    a + (b • c) = (a + b) • (a + c)
    a • (b + c) = (a • b) + (a • c)

NOTA: La primera forma es diferente al álgebra tradicional
```

### 5. Elemento Inverso (Complemento)

```
┌─────────────────────────────────────────────────────────────────┐
│              COMPLEMENTO                                        │
│                                                                 │
│  ∀ a ∈ B ⇒ ∃ ā ∈ B (existe el complemento de a)               │
│                                                                 │
│  a + ā = 1     (OR con su complemento siempre es 1)           │
│  a • ā = 0     (AND con su complemento siempre es 0)          │
│                                                                 │
│  Ejemplos:                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Si a = 0, entonces ā = 1                               │   │
│  │  Si a = 1, entonces ā = 0                               │   │
│  │                                                          │   │
│  │  0 + 1 = 1  ✓       1 + 0 = 1  ✓                       │   │
│  │  0 • 1 = 0  ✓       1 • 0 = 0  ✓                       │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 6. Dualidad

```
Toda ley válida tiene una DUAL que se obtiene cambiando:
    0 ↔ 1
    + ↔ •

Ejemplo:
    Original: a + 0 = a
    Dual:     a • 1 = a
```

### 7. Idempotencia

```
∀ a ∈ B ⇒

    a + a = a      (0+0=0, 1+1=1)
    a • a = a      (0•0=0, 1•1=1)
```

### 8. Absorción

```
∀ a ∈ B ⇒

    a + 1 = 1      (cualquier cosa OR 1 es 1)
    a • 0 = 0      (cualquier cosa AND 0 es 0)
```

---

## Operaciones Básicas - Tablas de Verdad

### Operación OR (Suma Lógica: +)

```
┌─────────────────────────────────────────────────────────────────┐
│                    OPERACIÓN OR                                 │
│                                                                 │
│  "Al menos uno debe ser 1 para que el resultado sea 1"        │
│                                                                 │
│  Tabla de verdad:                                               │
│  ┌─────┬─────┬───────┐                                         │
│  │  a  │  b  │ a + b │                                         │
│  ├─────┼─────┼───────┤                                         │
│  │  0  │  0  │   0   │                                         │
│  │  0  │  1  │   1   │                                         │
│  │  1  │  0  │   1   │                                         │
│  │  1  │  1  │   1   │                                         │
│  └─────┴─────┴───────┘                                         │
│                                                                 │
│  Analogía: Interruptores en PARALELO                           │
│  Si cualquiera está cerrado, la luz enciende                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Operación AND (Producto Lógico: •)

```
┌─────────────────────────────────────────────────────────────────┐
│                    OPERACIÓN AND                                │
│                                                                 │
│  "Ambos deben ser 1 para que el resultado sea 1"              │
│                                                                 │
│  Tabla de verdad:                                               │
│  ┌─────┬─────┬───────┐                                         │
│  │  a  │  b  │ a • b │                                         │
│  ├─────┼─────┼───────┤                                         │
│  │  0  │  0  │   0   │                                         │
│  │  0  │  1  │   0   │                                         │
│  │  1  │  0  │   0   │                                         │
│  │  1  │  1  │   1   │                                         │
│  └─────┴─────┴───────┘                                         │
│                                                                 │
│  Analogía: Interruptores en SERIE                              │
│  Ambos deben estar cerrados para que la luz encienda           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Operación NOT (Complemento: ā)

```
┌─────────────────────────────────────────────────────────────────┐
│                    OPERACIÓN NOT                                │
│                                                                 │
│  "Invierte el valor"                                           │
│                                                                 │
│  Tabla de verdad:                                               │
│  ┌─────┬─────┐                                                 │
│  │  a  │  ā  │                                                 │
│  ├─────┼─────┤                                                 │
│  │  0  │  1  │                                                 │
│  │  1  │  0  │                                                 │
│  └─────┴─────┘                                                 │
│                                                                 │
│  También se escribe como: NOT a, !a, ~a, a'                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Leyes de De Morgan

Las leyes más importantes para simplificar expresiones lógicas:

```
┌─────────────────────────────────────────────────────────────────┐
│              LEYES DE DE MORGAN                                 │
│                                                                 │
│  ∀ a, b ∈ B ⇒                                                  │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  Primera Ley:   (a + b)' = a' • b'                      │   │
│  │                                                          │   │
│  │  "El complemento de una suma es el producto de los      │   │
│  │   complementos"                                          │   │
│  │                                                          │   │
│  │  Segunda Ley:   (a • b)' = a' + b'                      │   │
│  │                                                          │   │
│  │  "El complemento de un producto es la suma de los       │   │
│  │   complementos"                                          │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Aplicación práctica:                                           │
│  - Convertir AND en OR y viceversa                             │
│  - Simplificar circuitos usando solo NAND o solo NOR           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Demostración por Tabla de Verdad

```
Primera Ley: (a + b)' = a' • b'

┌───┬───┬───────┬─────────┬─────┬─────┬─────────┐
│ a │ b │ a + b │ (a+b)'  │ a'  │ b'  │ a'• b'  │
├───┼───┼───────┼─────────┼─────┼─────┼─────────┤
│ 0 │ 0 │   0   │    1    │  1  │  1  │    1    │ ✓
│ 0 │ 1 │   1   │    0    │  1  │  0  │    0    │ ✓
│ 1 │ 0 │   1   │    0    │  0  │  1  │    0    │ ✓
│ 1 │ 1 │   1   │    0    │  0  │  0  │    0    │ ✓
└───┴───┴───────┴─────────┴─────┴─────┴─────────┘
```

---

## Puertas Lógicas

Las puertas lógicas son circuitos electrónicos que implementan las operaciones del Álgebra de Boole.

### Puerta NOT (Inversor)

```
┌─────────────────────────────────────────────────────────────────┐
│                    PUERTA NOT                                   │
│                                                                 │
│  Símbolo:                    Función: z = ā                    │
│                                                                 │
│       a ──────►◯────── z     Tabla:                            │
│                              ┌───┬───┐                         │
│                              │ a │ z │                         │
│  El círculo (◯) indica       ├───┼───┤                         │
│  inversión/negación          │ 0 │ 1 │                         │
│                              │ 1 │ 0 │                         │
│                              └───┴───┘                         │
└─────────────────────────────────────────────────────────────────┘
```

### Puerta AND

```
┌─────────────────────────────────────────────────────────────────┐
│                    PUERTA AND                                   │
│                                                                 │
│  Símbolo:                    Función: z = a • b                │
│                                                                 │
│       a ──────┐              Tabla:                            │
│               │              ┌───┬───┬───┐                     │
│              ─┤ D────── z    │ a │ b │ z │                     │
│               │              ├───┼───┼───┤                     │
│       b ──────┘              │ 0 │ 0 │ 0 │                     │
│                              │ 0 │ 1 │ 0 │                     │
│                              │ 1 │ 0 │ 0 │                     │
│                              │ 1 │ 1 │ 1 │                     │
│                              └───┴───┴───┘                     │
│                                                                 │
│  Solo es 1 cuando AMBAS entradas son 1                         │
└─────────────────────────────────────────────────────────────────┘
```

### Puerta OR

```
┌─────────────────────────────────────────────────────────────────┐
│                    PUERTA OR                                    │
│                                                                 │
│  Símbolo:                    Función: z = a + b                │
│                                                                 │
│       a ──────┐              Tabla:                            │
│               │              ┌───┬───┬───┐                     │
│              ─┤ )────── z    │ a │ b │ z │                     │
│               │              ├───┼───┼───┤                     │
│       b ──────┘              │ 0 │ 0 │ 0 │                     │
│                              │ 0 │ 1 │ 1 │                     │
│                              │ 1 │ 0 │ 1 │                     │
│                              │ 1 │ 1 │ 1 │                     │
│                              └───┴───┴───┘                     │
│                                                                 │
│  Es 1 cuando AL MENOS UNA entrada es 1                         │
└─────────────────────────────────────────────────────────────────┘
```

### Puerta NAND (NOT-AND)

```
┌─────────────────────────────────────────────────────────────────┐
│                    PUERTA NAND                                  │
│                                                                 │
│  Símbolo:                    Función: z = (a • b)' = a' + b'   │
│                                                                 │
│       a ──────┐              Tabla:                            │
│               │              ┌───┬───┬───┐                     │
│              ─┤ D◯───── z    │ a │ b │ z │                     │
│               │              ├───┼───┼───┤                     │
│       b ──────┘              │ 0 │ 0 │ 1 │                     │
│                              │ 0 │ 1 │ 1 │                     │
│  El círculo indica           │ 1 │ 0 │ 1 │                     │
│  inversión de AND            │ 1 │ 1 │ 0 │                     │
│                              └───┴───┴───┘                     │
│                                                                 │
│  IMPORTANTE: NAND es una puerta UNIVERSAL                      │
│  (puede implementar cualquier función lógica)                  │
└─────────────────────────────────────────────────────────────────┘
```

### Puerta NOR (NOT-OR)

```
┌─────────────────────────────────────────────────────────────────┐
│                    PUERTA NOR                                   │
│                                                                 │
│  Símbolo:                    Función: z = (a + b)' = a' • b'   │
│                                                                 │
│       a ──────┐              Tabla:                            │
│               │              ┌───┬───┬───┐                     │
│              ─┤ )◯───── z    │ a │ b │ z │                     │
│               │              ├───┼───┼───┤                     │
│       b ──────┘              │ 0 │ 0 │ 1 │                     │
│                              │ 0 │ 1 │ 0 │                     │
│  El círculo indica           │ 1 │ 0 │ 0 │                     │
│  inversión de OR             │ 1 │ 1 │ 0 │                     │
│                              └───┴───┴───┘                     │
│                                                                 │
│  IMPORTANTE: NOR también es puerta UNIVERSAL                   │
└─────────────────────────────────────────────────────────────────┘
```

### Puerta XOR (OR Exclusiva)

```
┌─────────────────────────────────────────────────────────────────┐
│                    PUERTA XOR                                   │
│                                                                 │
│  Símbolo:                    Función: z = a ⊕ b = a'b + ab'    │
│                                                                 │
│       a ──────┐              Tabla:                            │
│               │              ┌───┬───┬───┐                     │
│              ─┤))────── z    │ a │ b │ z │                     │
│               │              ├───┼───┼───┤                     │
│       b ──────┘              │ 0 │ 0 │ 0 │                     │
│                              │ 0 │ 1 │ 1 │                     │
│                              │ 1 │ 0 │ 1 │                     │
│                              │ 1 │ 1 │ 0 │                     │
│                              └───┴───┴───┘                     │
│                                                                 │
│  Es 1 cuando las entradas son DIFERENTES                       │
│  Útil para: comparadores, sumadores, paridad                   │
└─────────────────────────────────────────────────────────────────┘
```

### Puerta XNOR (NOR Exclusiva)

```
┌─────────────────────────────────────────────────────────────────┐
│                    PUERTA XNOR                                  │
│                                                                 │
│  Símbolo:                    Función: z = (a ⊕ b)' = ab + a'b' │
│                                                                 │
│       a ──────┐              Tabla:                            │
│               │              ┌───┬───┬───┐                     │
│              ─┤))◯──── z     │ a │ b │ z │                     │
│               │              ├───┼───┼───┤                     │
│       b ──────┘              │ 0 │ 0 │ 1 │                     │
│                              │ 0 │ 1 │ 0 │                     │
│                              │ 1 │ 0 │ 0 │                     │
│                              │ 1 │ 1 │ 1 │                     │
│                              └───┴───┴───┘                     │
│                                                                 │
│  Es 1 cuando las entradas son IGUALES                          │
│  También llamada "coincidencia"                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tecnologías Digitales

### Niveles Lógicos

```
┌─────────────────────────────────────────────────────────────────┐
│              NIVELES DE TENSIÓN                                 │
│                                                                 │
│  Lógica positiva (la más común):                               │
│  • Tensión alta (5V, 3.3V, 2.5V) → 1 (HIGH)                   │
│  • Tensión baja (0V)             → 0 (LOW)                     │
│                                                                 │
│  Ejemplo para lógica 3.3V:                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  3.3V ─────────────────── HIGH (1)                      │   │
│  │                                                          │   │
│  │  2.0V ─────────────────── Zona indefinida               │   │
│  │                                                          │   │
│  │  0.8V ─────────────────── LOW (0)                       │   │
│  │  0V ───────────────────── GND                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Familias Lógicas - Serie 74

```
┌─────────────────────────────────────────────────────────────────┐
│              FAMILIA 74 (TTL/CMOS)                              │
│                                                                 │
│  Nomenclatura: <Serie><Subfamilia><Componente>                 │
│                                                                 │
│  Ejemplo: 74HC00                                                │
│  ├── 74: Serie comercial (0°C a 70°C)                          │
│  ├── HC: High-speed CMOS                                       │
│  └── 00: 4 puertas NAND de 2 entradas                         │
│                                                                 │
│  Subfamilias comunes:                                           │
│  ┌──────────┬────────────────────────────────────────────┐     │
│  │ Subfam.  │ Descripción                                │     │
│  ├──────────┼────────────────────────────────────────────┤     │
│  │ LS       │ Low-power Schottky (TTL)                   │     │
│  │ ALS      │ Advanced Low-power Schottky                │     │
│  │ F        │ Fast (TTL rápido)                          │     │
│  │ HC       │ High-speed CMOS (recomendada)              │     │
│  │ HCT      │ HC compatible con TTL                      │     │
│  │ AHC      │ Advanced High-speed CMOS                   │     │
│  │ LVC      │ Low Voltage CMOS (1.65V-3.6V)             │     │
│  └──────────┴────────────────────────────────────────────┘     │
│                                                                 │
│  IMPORTANTE: No mezclar subfamilias en el mismo circuito       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Componentes Comunes Serie 74

| Número | Función |
|--------|---------|
| 7400 | 4 NAND de 2 entradas |
| 7402 | 4 NOR de 2 entradas |
| 7404 | 6 inversores (NOT) |
| 7408 | 4 AND de 2 entradas |
| 7432 | 4 OR de 2 entradas |
| 7486 | 4 XOR de 2 entradas |
| 74138 | Decodificador 3 a 8 |
| 74373 | Latch de 8 bits |
| 74574 | Flip-Flop D de 8 bits |

### Tecnología CMOS

```
┌─────────────────────────────────────────────────────────────────┐
│              TECNOLOGÍA CMOS                                    │
│                                                                 │
│  CMOS = Complementary Metal-Oxide Semiconductor                │
│                                                                 │
│  Es la tecnología más utilizada actualmente                    │
│                                                                 │
│  Características:                                               │
│  • Transistores MOS como interruptores controlados por voltaje │
│  • Cada transistor tiene su complementario                     │
│  • Muy bajo consumo estático (casi cero)                       │
│  • Consumo dinámico proporcional a frecuencia                  │
│                                                                 │
│  Inversor CMOS:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │       VDD                                                │   │
│  │        │                                                 │   │
│  │       ─┴─                                                │   │
│  │      │   │ PMOS (cierra con 0)                          │   │
│  │       ─┬─                                                │   │
│  │        ├─────────► Salida                               │   │
│  │       ─┴─                                                │   │
│  │      │   │ NMOS (cierra con 1)                          │   │
│  │       ─┬─                                                │   │
│  │        │                                                 │   │
│  │       GND                                                │   │
│  │                                                          │   │
│  │  Entrada = 0: PMOS ON, NMOS OFF → Salida = VDD (1)      │   │
│  │  Entrada = 1: PMOS OFF, NMOS ON → Salida = GND (0)      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Retardos y Consumo

### Retardo de Propagación

```
┌─────────────────────────────────────────────────────────────────┐
│              RETARDO DE PROPAGACIÓN                             │
│                                                                 │
│  Las puertas lógicas NO conmutan instantáneamente              │
│                                                                 │
│  Inversor ideal:           Inversor real:                      │
│  Entrada ───┐ ┌───         Entrada ───┐ ┌───                   │
│             └─┘                        └─┘                      │
│                                                                 │
│  Salida  ┌───┐             Salida     ╭───╮                    │
│          │   │                       ╱     ╲                   │
│        ──┘   └──                   ──╯       ╲──                │
│                                    ◄─►                          │
│                                    tp (retardo)                 │
│                                                                 │
│  tp típico: 5-20 ns para CMOS moderno                          │
│                                                                 │
│  El retardo limita la frecuencia máxima de operación           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Consumo de Energía

```
┌─────────────────────────────────────────────────────────────────┐
│              CONSUMO EN CMOS                                    │
│                                                                 │
│  Consumo Estático:                                              │
│  • Corriente cuando NO hay cambios de estado                   │
│  • En CMOS es muy pequeño (nanoamperes)                        │
│  • Ideal para dispositivos con batería                         │
│                                                                 │
│  Consumo Dinámico:                                              │
│  • Corriente durante las conmutaciones                         │
│  • Proporcional a la frecuencia de operación                   │
│  • P = C × V² × f                                              │
│    C = capacitancia de carga                                   │
│    V = voltaje de alimentación                                 │
│    f = frecuencia de conmutación                               │
│                                                                 │
│  Por esto los procesadores modernos:                           │
│  • Reducen voltaje (de 5V a 1V)                                │
│  • Apagan circuitos no usados                                  │
│  • Reducen frecuencia cuando es posible                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Ejemplo: Construir Tabla de Verdad

Dada la función: f(a,b,c) = a + b̄c

```
Paso 1: Identificar variables (a, b, c) → 2³ = 8 combinaciones

Paso 2: Construir tabla evaluando la expresión

┌───┬───┬───┬─────┬──────┬───────────┐
│ a │ b │ c │ b̄  │ b̄•c │ a + b̄•c  │
├───┼───┼───┼─────┼──────┼───────────┤
│ 0 │ 0 │ 0 │  1  │  0   │     0     │
│ 0 │ 0 │ 1 │  1  │  1   │     1     │
│ 0 │ 1 │ 0 │  0  │  0   │     0     │
│ 0 │ 1 │ 1 │  0  │  0   │     0     │
│ 1 │ 0 │ 0 │  1  │  0   │     1     │
│ 1 │ 0 │ 1 │  1  │  1   │     1     │
│ 1 │ 1 │ 0 │  0  │  0   │     1     │
│ 1 │ 1 │ 1 │  0  │  0   │     1     │
└───┴───┴───┴─────┴──────┴───────────┘
```

---

## Resumen de Puertas

| Puerta | Símbolo | Función | Salida=1 cuando... |
|--------|---------|---------|-------------------|
| **NOT** | ▷○ | z = a' | entrada es 0 |
| **AND** | D | z = a•b | ambas son 1 |
| **OR** | D) | z = a+b | al menos una es 1 |
| **NAND** | D○ | z = (a•b)' | no ambas son 1 |
| **NOR** | D)○ | z = (a+b)' | ambas son 0 |
| **XOR** | D)) | z = a⊕b | son diferentes |
| **XNOR** | D))○ | z = (a⊕b)' | son iguales |

---

## Aplicación en Microcontroladores

En código C/Python, las operaciones booleanas se usan constantemente:

```c
// C - Operaciones a nivel de bits
uint8_t a = 0b10101010;
uint8_t b = 0b11001100;

uint8_t and_result = a & b;   // AND: 0b10001000
uint8_t or_result  = a | b;   // OR:  0b11101110
uint8_t xor_result = a ^ b;   // XOR: 0b01100110
uint8_t not_result = ~a;      // NOT: 0b01010101

// Ejemplo práctico: leer bit 3 de un registro
if (PORTA & (1 << 3)) {
    // El bit 3 está en 1
}

// Ejemplo: encender bit 5 sin afectar otros
PORTB |= (1 << 5);

// Ejemplo: apagar bit 2 sin afectar otros
PORTC &= ~(1 << 2);
```

```python
# MicroPython - Mismo concepto
a = 0b10101010
b = 0b11001100

and_result = a & b   # AND
or_result  = a | b   # OR
xor_result = a ^ b   # XOR
not_result = ~a & 0xFF  # NOT (8 bits)

# Toggle de un pin (XOR con 1)
pin_state ^= 1
```

---

[← Home](Home) | [Sistemas Numéricos →](Sistemas-Numericos)
