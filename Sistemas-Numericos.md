# Sistemas Numéricos

## Introducción

Para programar microcontroladores necesitamos dominar los sistemas numéricos que usan las computadoras internamente. El sistema binario es el lenguaje nativo del hardware, pero hexadecimal nos facilita trabajar con él.

---

## Sistema Binario (Base 2)

### Fundamentos

```
┌─────────────────────────────────────────────────────────────────┐
│              SISTEMA BINARIO                                    │
│                                                                 │
│  Solo dos dígitos: 0 y 1                                       │
│                                                                 │
│  ¿Por qué binario?                                              │
│  • Fácil de implementar en electrónica (ON/OFF)                │
│  • Solo dos estados: voltaje alto / voltaje bajo               │
│  • Inmune al ruido (fácil distinguir 0V de 3.3V)              │
│                                                                 │
│  Terminología:                                                  │
│  • bit (binary digit): un dígito binario (0 o 1)              │
│  • nibble: 4 bits                                              │
│  • byte: 8 bits                                                │
│  • word: depende de la arquitectura (16, 32, 64 bits)         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Conversión Decimal a Binario

```
┌─────────────────────────────────────────────────────────────────┐
│              DECIMAL → BINARIO                                  │
│                                                                 │
│  Método: Divisiones sucesivas por 2                            │
│                                                                 │
│  Ejemplo: Convertir 25 a binario                               │
│                                                                 │
│  25 ÷ 2 = 12, resto 1  ↑                                       │
│  12 ÷ 2 = 6,  resto 0  │                                       │
│   6 ÷ 2 = 3,  resto 0  │ Leer de abajo hacia arriba           │
│   3 ÷ 2 = 1,  resto 1  │                                       │
│   1 ÷ 2 = 0,  resto 1  ↓                                       │
│                                                                 │
│  Resultado: 25₁₀ = 11001₂                                      │
│                                                                 │
│  Verificación: 1×16 + 1×8 + 0×4 + 0×2 + 1×1 = 25 ✓            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Conversión Binario a Decimal

```
┌─────────────────────────────────────────────────────────────────┐
│              BINARIO → DECIMAL                                  │
│                                                                 │
│  Método: Suma de potencias de 2                                │
│                                                                 │
│  Ejemplo: Convertir 11001₂ a decimal                           │
│                                                                 │
│  Posición:   4    3    2    1    0                             │
│  Valor:     2⁴   2³   2²   2¹   2⁰                             │
│             16    8    4    2    1                              │
│                                                                 │
│  Binario:    1    1    0    0    1                             │
│                                                                 │
│  Cálculo:   16 +  8 +  0 +  0 +  1 = 25                        │
│                                                                 │
│  Resultado: 11001₂ = 25₁₀                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Potencias de 2 (Memorizar)

| 2ⁿ | Valor | Uso común |
|----|-------|-----------|
| 2⁰ | 1 | |
| 2¹ | 2 | |
| 2² | 4 | |
| 2³ | 8 | 1 byte = 8 bits |
| 2⁴ | 16 | 1 nibble |
| 2⁵ | 32 | |
| 2⁶ | 64 | |
| 2⁷ | 128 | |
| 2⁸ | 256 | Valores de 1 byte (0-255) |
| 2¹⁰ | 1,024 | 1 KB (Kilobyte) |
| 2¹⁶ | 65,536 | 64 KB |
| 2²⁰ | 1,048,576 | 1 MB (Megabyte) |
| 2³⁰ | ~1 billón | 1 GB (Gigabyte) |
| 2³² | ~4 billones | Límite 32-bit (4 GB) |

---

## Notación Hexadecimal (Base 16)

### ¿Por qué Hexadecimal?

```
┌─────────────────────────────────────────────────────────────────┐
│              ¿POR QUÉ USAR HEXADECIMAL?                        │
│                                                                 │
│  Problema: El binario es tedioso y propenso a errores          │
│                                                                 │
│  Comparación:                                                   │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  Binario:      1010 1111 0011 1100                        │ │
│  │  Hexadecimal:  A    F    3    C    = 0xAF3C               │ │
│  │  Decimal:      44,860                                      │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  Ventajas del hexadecimal:                                     │
│  • Cada dígito hex = exactamente 4 bits (1 nibble)            │
│  • Conversión trivial a/desde binario                         │
│  • Compacto: 8 dígitos hex = 32 bits                          │
│  • Estándar en programación de bajo nivel                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Dígitos Hexadecimales

```
┌─────────────────────────────────────────────────────────────────┐
│              TABLA HEXADECIMAL                                  │
│                                                                 │
│  ┌──────────────┬────────────────┬──────────────┬────────────┐ │
│  │ Hex │ Binario│ Hex │ Binario  │ Decimal      │            │ │
│  ├─────┼────────┼─────┼──────────┼──────────────┤            │ │
│  │  0  │  0000  │  8  │  1000    │  0=0, 8=8    │            │ │
│  │  1  │  0001  │  9  │  1001    │  1=1, 9=9    │            │ │
│  │  2  │  0010  │  A  │  1010    │  2=2, A=10   │            │ │
│  │  3  │  0011  │  B  │  1011    │  3=3, B=11   │            │ │
│  │  4  │  0100  │  C  │  1100    │  4=4, C=12   │            │ │
│  │  5  │  0101  │  D  │  1101    │  5=5, D=13   │            │ │
│  │  6  │  0110  │  E  │  1110    │  6=6, E=14   │            │ │
│  │  7  │  0111  │  F  │  1111    │  7=7, F=15   │            │ │
│  └─────┴────────┴─────┴──────────┴──────────────┘            │ │
│                                                                 │
│  MEMORIZAR: A=10, B=11, C=12, D=13, E=14, F=15                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Notaciones en Código

```c
// Diferentes formas de escribir el mismo número

// Decimal (sin prefijo)
int x = 255;

// Binario (prefijo 0b)
int x = 0b11111111;

// Hexadecimal (prefijo 0x)
int x = 0xFF;

// Octal (prefijo 0) - menos común
int x = 0377;

// Todos representan el valor 255
```

### Conversión Hexadecimal ↔ Binario

```
┌─────────────────────────────────────────────────────────────────┐
│              CONVERSIÓN HEX ↔ BINARIO                          │
│                                                                 │
│  Hex → Binario: Reemplazar cada dígito por 4 bits              │
│  ────────────────────────────────────────────────────────────  │
│                                                                 │
│  0x3F7A → 3    F    7    A                                     │
│           ↓    ↓    ↓    ↓                                     │
│          0011 1111 0111 1010                                   │
│                                                                 │
│  Binario → Hex: Agrupar de 4 en 4 desde la derecha            │
│  ────────────────────────────────────────────────────────────  │
│                                                                 │
│  1011 0110 1100 0001 → B    6    C    1 = 0xB6C1              │
│                                                                 │
│  Si no son múltiplo de 4, agregar ceros a la izquierda:       │
│  10111 → 0001 0111 = 0x17                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Aritmética Binaria

### Suma Binaria

```
┌─────────────────────────────────────────────────────────────────┐
│              REGLAS DE SUMA BINARIA                             │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  0 + 0 = 0                                               │   │
│  │  0 + 1 = 1                                               │   │
│  │  1 + 0 = 1                                               │   │
│  │  1 + 1 = 0, y llevo 1   (carry)                         │   │
│  │  1 + 1 + 1 = 1, y llevo 1                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Es igual que sumar en decimal, pero "llevo" cuando paso de 1 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Ejemplo de Suma Binaria

```
┌─────────────────────────────────────────────────────────────────┐
│              EJEMPLO: 011 + 001 (3 + 1 = 4)                    │
│                                                                 │
│       acarreo  acarreo                                          │
│          1←    1←                                               │
│                                                                 │
│            0   1   1        (3 en decimal)                     │
│        +   0   0   1        (1 en decimal)                     │
│        ─────────────                                            │
│            1   0   0        (4 en decimal) ✓                   │
│                                                                 │
│  Paso a paso:                                                   │
│  • Columna derecha: 1 + 1 = 0, llevo 1                         │
│  • Columna central: 1 + 0 + 1(acarreo) = 0, llevo 1           │
│  • Columna izquierda: 0 + 0 + 1(acarreo) = 1                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Más Ejemplos de Suma

```
Ejemplo 1: 190 + 141 = 331
  acarreos:   1 0 1 1 1 1 0 0 0
              ─────────────────
                1 0 1 1 1 1 1 0    (190)
            +   1 0 0 0 1 1 0 1    (141)
            ─────────────────────
              1 0 1 0 0 1 0 1 1    (331) ✓

Ejemplo 2: 170 + 85 = 255
  acarreos:   0 0 0 0 0 0 0 0 0
              ─────────────────
                1 0 1 0 1 0 1 0    (170)
            +   0 1 0 1 0 1 0 1    (85)
            ─────────────────────
                1 1 1 1 1 1 1 1    (255) ✓
```

### Resta Binaria

```
┌─────────────────────────────────────────────────────────────────┐
│              REGLAS DE RESTA BINARIA                            │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  0 - 0 = 0                                               │   │
│  │  1 - 0 = 1                                               │   │
│  │  1 - 1 = 0                                               │   │
│  │  0 - 1 = 1, y pido prestado 1  (borrow)                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Cuando restamos 1 de 0, pedimos prestado a la columna        │
│  de la izquierda (igual que en decimal)                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Ejemplo de Resta Binaria

```
┌─────────────────────────────────────────────────────────────────┐
│              EJEMPLO: 101 - 011 (5 - 3 = 2)                    │
│                                                                 │
│  Paso a paso:                                                   │
│                                                                 │
│      0   10                                                     │
│      ↓    ↓                                                     │
│      1   0   1        (5)                                      │
│  -   0   1   1        (3)                                      │
│  ─────────────                                                  │
│      0   1   0        (2) ✓                                    │
│                                                                 │
│  • Columna derecha: 1 - 1 = 0                                  │
│  • Columna central: 0 - 1 no se puede, pido prestado          │
│    - El 1 de la izquierda se convierte en 0                   │
│    - El 0 del centro se convierte en 10 (2 en decimal)        │
│    - 10 - 1 = 1                                                │
│  • Columna izquierda: 0 - 0 = 0                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Ejemplo Detallado: 5 - 3 = 2 (101 - 011)

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Número original:    1   0   1                                 │
│                     ───────────                                 │
│                                                                 │
│  Columna derecha: 1 - 1 = 0                    Resultado: 0    │
│                                                                 │
│  Columna central: 0 - 1 = ?                                    │
│  No se puede, hay que pedir prestado                           │
│                                                                 │
│      "Préstamo"                                                 │
│         ↓                                                       │
│      0  10   1    ← El 1 izquierdo se vuelve 0                │
│                   ← El 0 central se vuelve 10 (=2 decimal)    │
│                                                                 │
│  Ahora: 10 - 1 = 1                             Resultado: 1    │
│                                                                 │
│  Columna izquierda: 0 - 0 = 0                  Resultado: 0    │
│                                                                 │
│  Final:  0   1   0  = 2₁₀  ✓                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Complemento a 2

### Números Negativos en Binario

```
┌─────────────────────────────────────────────────────────────────┐
│              COMPLEMENTO A 2                                    │
│                                                                 │
│  Problema: ¿Cómo representamos números negativos?              │
│                                                                 │
│  Solución: Complemento a 2                                     │
│  • El bit más significativo (MSB) indica el signo              │
│  • MSB = 0 → número positivo                                   │
│  • MSB = 1 → número negativo                                   │
│                                                                 │
│  Para 8 bits con signo:                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Rango: -128 a +127                                     │   │
│  │  01111111 = +127 (máximo positivo)                      │   │
│  │  00000001 = +1                                          │   │
│  │  00000000 = 0                                           │   │
│  │  11111111 = -1                                          │   │
│  │  10000000 = -128 (mínimo negativo)                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Cálculo del Complemento a 2

```
┌─────────────────────────────────────────────────────────────────┐
│              OBTENER COMPLEMENTO A 2                            │
│                                                                 │
│  Método: Invertir bits (complemento a 1) y sumar 1             │
│                                                                 │
│  Ejemplo: Representar -93 en 8 bits                            │
│                                                                 │
│  Paso 1: Escribir +93 en binario                               │
│          93 = 01011101₂                                         │
│                                                                 │
│  Paso 2: Invertir todos los bits (complemento a 1)             │
│          01011101 → 10100010                                    │
│                                                                 │
│  Paso 3: Sumar 1                                               │
│          10100010                                               │
│        +        1                                               │
│          ────────                                               │
│          10100011                                               │
│                                                                 │
│  Resultado: -93 = 10100011₂                                    │
│                                                                 │
│  Verificación: MSB=1 (negativo) ✓                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Ejemplo: 70 - 93 = -23

```
┌─────────────────────────────────────────────────────────────────┐
│              RESTA USANDO COMPLEMENTO A 2                       │
│                                                                 │
│  Calcular: 70 - 93                                             │
│                                                                 │
│  Paso 1: Convertir a binario (7 bits)                          │
│          70 = 1000110₂                                          │
│          93 = 1011101₂                                          │
│                                                                 │
│  Paso 2: Calcular complemento a 2 de 93                        │
│          93 = 1011101                                           │
│          Invertir: 0100010                                      │
│          Sumar 1:  0100011  (-93 en complemento a 2)           │
│                                                                 │
│  Paso 3: Sumar 70 + (-93)                                      │
│          1000110                                                │
│        + 0100011                                                │
│          ───────                                                │
│          1101001                                                │
│                                                                 │
│  Paso 4: Interpretar resultado                                 │
│          MSB = 1 → es negativo                                 │
│          Invertir: 0010110                                      │
│          Sumar 1:  0010111 = 23                                │
│                                                                 │
│  Resultado: 1101001₂ = -23₁₀  ✓                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Rangos por Tamaño de Datos

### Enteros sin Signo (Unsigned)

| Bits | Nombre | Rango | Uso típico |
|------|--------|-------|------------|
| 8 | uint8_t | 0 a 255 | GPIO, colores |
| 16 | uint16_t | 0 a 65,535 | ADC, timers |
| 32 | uint32_t | 0 a 4,294,967,295 | Direcciones, counters |

### Enteros con Signo (Signed)

| Bits | Nombre | Rango | Uso típico |
|------|--------|-------|------------|
| 8 | int8_t | -128 a +127 | Temperaturas |
| 16 | int16_t | -32,768 a +32,767 | Sensores |
| 32 | int32_t | ~-2 billones a ~+2 billones | Cálculos |

---

## Operaciones Bit a Bit en C

### Máscaras de Bits

```c
// Definir bits individuales
#define BIT0  (1 << 0)   // 0b00000001
#define BIT1  (1 << 1)   // 0b00000010
#define BIT2  (1 << 2)   // 0b00000100
#define BIT3  (1 << 3)   // 0b00001000
#define BIT7  (1 << 7)   // 0b10000000

// ENCENDER un bit (OR)
registro |= BIT3;     // Enciende bit 3
registro |= (1 << 5); // Enciende bit 5

// APAGAR un bit (AND con NOT)
registro &= ~BIT3;    // Apaga bit 3
registro &= ~(1 << 5); // Apaga bit 5

// ALTERNAR un bit (XOR)
registro ^= BIT3;     // Invierte bit 3

// LEER un bit (AND)
if (registro & BIT3) {
    // Bit 3 está encendido
}

// Leer valor del bit como 0 o 1
int valor = (registro >> 3) & 1;
```

### Ejemplos Prácticos

```c
// Configurar GPIO: bits 4-7 como salida, 0-3 como entrada
DDR_PORTA = 0xF0;  // 0b11110000

// Encender LEDs en bits 4 y 6
PORTA |= 0x50;     // 0b01010000

// Apagar LED en bit 5 sin afectar otros
PORTA &= ~0x20;    // ~0b00100000 = 0b11011111

// Leer switch en bit 2
if (PINA & 0x04) {
    // Switch presionado
}

// Extraer nibble alto (bits 4-7)
uint8_t nibble_alto = (valor >> 4) & 0x0F;

// Extraer nibble bajo (bits 0-3)
uint8_t nibble_bajo = valor & 0x0F;
```

---

## Prefijos de Tamaño de Memoria

```
┌─────────────────────────────────────────────────────────────────┐
│              PREFIJOS DE MEMORIA                                │
│                                                                 │
│  ┌────────┬──────────┬──────────────┬─────────────────────────┐│
│  │ Abbr.  │ Prefijo  │ Decimal      │ Binario (exacto)        ││
│  ├────────┼──────────┼──────────────┼─────────────────────────┤│
│  │   K    │ kilo-    │ 10³ = 1,000  │ 2¹⁰ = 1,024             ││
│  │   M    │ mega-    │ 10⁶          │ 2²⁰ = 1,048,576         ││
│  │   G    │ giga-    │ 10⁹          │ 2³⁰ = 1,073,741,824     ││
│  │   T    │ tera-    │ 10¹²         │ 2⁴⁰                     ││
│  │   P    │ peta-    │ 10¹⁵         │ 2⁵⁰                     ││
│  │   E    │ exa-     │ 10¹⁸         │ 2⁶⁰                     ││
│  └────────┴──────────┴──────────────┴─────────────────────────┘│
│                                                                 │
│  NOTA: En almacenamiento, fabricantes usan decimal (10³)       │
│  En memoria RAM, se usa binario (2¹⁰)                          │
│                                                                 │
│  Por eso un "disco de 1TB" tiene ~931 GB reales                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Direccionamiento de Memoria

```
┌─────────────────────────────────────────────────────────────────┐
│              BITS DE DIRECCIÓN VS MEMORIA                       │
│                                                                 │
│  Fórmula: Memoria direccionable = 2^(bits de dirección)        │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ Bits de dirección │ Memoria máxima │ Procesador ejemplo   │ │
│  ├───────────────────┼────────────────┼──────────────────────┤ │
│  │        8          │     256 bytes  │ (muy limitado)       │ │
│  │       16          │      64 KB     │ Intel 8085           │ │
│  │       20          │       1 MB     │ Intel 8086           │ │
│  │       24          │      16 MB     │ Intel 80286          │ │
│  │       32          │       4 GB     │ ARM32, x86           │ │
│  │       64          │      16 EB     │ ARM64, x86-64        │ │
│  └───────────────────┴────────────────┴──────────────────────┘ │
│                                                                 │
│  Ejemplo: RP2040 tiene bus de 32 bits                          │
│  Puede direccionar 2³² = 4,294,967,296 bytes = 4 GB           │
│  (Aunque físicamente tiene mucho menos memoria)                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Ejercicios Propuestos

### Conversiones
1. Convertir 173 a binario
2. Convertir 0b10110011 a decimal
3. Convertir 0xAB5F a binario
4. Convertir 0b1111000011001010 a hexadecimal

### Operaciones
1. Sumar: 0b10110101 + 0b01001011
2. Restar: 0b11001100 - 0b00110011
3. Calcular el complemento a 2 de 45 (8 bits)
4. Calcular -67 + 34 usando complemento a 2

### Máscaras de bits
1. ¿Qué máscara enciende los bits 2, 4 y 6?
2. ¿Qué operación extrae los bits 3-5 de un byte?
3. Escribir código que alterne el bit 7 de un registro

---

[← Álgebra de Boole](Algebra-Boole) | [Home](Home) | [Arquitecturas CPU →](Arquitecturas-CPU)
