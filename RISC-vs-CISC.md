# RISC vs CISC

## Dos Filosofías de Diseño de Procesadores

La distinción entre RISC y CISC representa una de las decisiones arquitectónicas más fundamentales en el diseño de procesadores.

---

## CISC - Complex Instruction Set Computer

### Filosofía
"Hacer más en cada instrucción" - Instrucciones complejas que realizan múltiples operaciones.

### Características

```
┌─────────────────────────────────────────────────────────────┐
│                    ARQUITECTURA CISC                        │
│                                                             │
│  Instrucción Compleja:                                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  ADD  [mem1], [mem2]                                │   │
│  │                                                      │   │
│  │  Internamente hace:                                  │   │
│  │  1. Fetch instrucción (variable length)              │   │
│  │  2. Decodificar (microcódigo)                       │   │
│  │  3. Calcular dirección mem1                         │   │
│  │  4. Leer mem1                                       │   │
│  │  5. Calcular dirección mem2                         │   │
│  │  6. Leer mem2                                       │   │
│  │  7. Sumar                                           │   │
│  │  8. Escribir resultado en mem1                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Múltiples ciclos por instrucción                          │
│  Instrucciones de longitud variable (1-15 bytes en x86)    │
└─────────────────────────────────────────────────────────────┘
```

### Tabla de Características CISC

| Característica | Descripción |
|----------------|-------------|
| Instrucciones | Complejas, múltiples operaciones |
| Longitud | Variable (1-15+ bytes) |
| Registros | Pocos, especializados |
| Modos direccionamiento | Muchos y complejos |
| Memoria-Memoria | Operaciones directas permitidas |
| Microcódigo | Sí, decodifica instrucciones |
| Ciclos/instrucción | Variable, múltiples |

### Ejemplo: Intel x86

```asm
; CISC: Una instrucción hace todo
MOVSB           ; Copia byte de [SI] a [DI], incrementa ambos
REP MOVSB       ; Repite hasta CX = 0

; Multiplicación con resultado en memoria
IMUL DWORD PTR [resultado], [operando], 10

; String comparison automática
REPE CMPSB      ; Compara strings hasta diferencia o CX=0
```

---

## RISC - Reduced Instruction Set Computer

### Filosofía
"Hacer menos, pero hacerlo rápido" - Instrucciones simples que ejecutan en un ciclo.

### Características

```
┌─────────────────────────────────────────────────────────────┐
│                    ARQUITECTURA RISC                        │
│                                                             │
│  Misma operación, múltiples instrucciones simples:          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  LDR  R0, [addr1]     ; Cargar mem1 a registro      │   │
│  │  LDR  R1, [addr2]     ; Cargar mem2 a registro      │   │
│  │  ADD  R0, R0, R1      ; Sumar registros             │   │
│  │  STR  R0, [addr1]     ; Guardar resultado           │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Pipeline eficiente:                                        │
│  ┌─────┬─────┬─────┬─────┬─────┐                          │
│  │ F1  │ D1  │ E1  │ M1  │ W1  │  ← Instrucción 1        │
│  └─────┴─────┴─────┴─────┴─────┘                          │
│        ┌─────┬─────┬─────┬─────┬─────┐                    │
│        │ F2  │ D2  │ E2  │ M2  │ W2  │  ← Instrucción 2   │
│        └─────┴─────┴─────┴─────┴─────┘                    │
│              ┌─────┬─────┬─────┬─────┬─────┐              │
│              │ F3  │ D3  │ E3  │ M3  │ W3  │  ← Instr 3   │
│              └─────┴─────┴─────┴─────┴─────┘              │
│                                                             │
│  1 instrucción completa por ciclo (throughput)             │
└─────────────────────────────────────────────────────────────┘
```

### Tabla de Características RISC

| Característica | Descripción |
|----------------|-------------|
| Instrucciones | Simples, operación única |
| Longitud | Fija (32 bits típico) |
| Registros | Muchos, propósito general |
| Modos direccionamiento | Pocos, simples |
| Memoria-Memoria | No, load/store architecture |
| Microcódigo | No, ejecución directa |
| Ciclos/instrucción | 1 (pipeline ideal) |

### Ejemplo: ARM

```asm
; RISC: Operaciones explícitas load/store
LDR   R0, [R1]        ; Cargar de memoria a registro
LDR   R2, [R3]        ; Cargar segundo operando
ADD   R0, R0, R2      ; Operar solo con registros
STR   R0, [R1]        ; Guardar resultado

; No hay instrucciones memoria-a-memoria
; Toda aritmética es registro-a-registro
```

---

## Comparación Directa

| Aspecto | CISC | RISC |
|---------|------|------|
| **Ejemplo principal** | Intel x86, x86-64 | ARM, RISC-V, MIPS |
| **Instrucciones** | ~500-1000+ | ~50-150 |
| **Tamaño código** | Compacto | Mayor |
| **Complejidad HW** | Alta (microcódigo) | Baja |
| **Consumo energía** | Mayor | Menor |
| **Pipeline** | Complejo | Simple y eficiente |
| **Compilador** | Más simple | Más complejo |

---

## Load/Store Architecture (RISC)

Principio fundamental de RISC: la memoria solo se accede con LOAD y STORE.

```
┌─────────────────────────────────────────────────────────────┐
│              LOAD/STORE ARCHITECTURE                        │
│                                                             │
│    MEMORIA                      REGISTROS                   │
│   ┌───────┐                    ┌───────┐                   │
│   │       │ ──── LOAD ────►    │  R0   │                   │
│   │       │                    ├───────┤                   │
│   │       │ ◄─── STORE ───     │  R1   │                   │
│   │       │                    ├───────┤                   │
│   └───────┘                    │  R2   │    ┌─────────┐   │
│                                ├───────┤◄──►│   ALU   │   │
│   Solo LOAD/STORE              │  ...  │    └─────────┘   │
│   tocan memoria                ├───────┤                   │
│                                │  R15  │    Aritmética    │
│   ALU solo opera               └───────┘    solo entre    │
│   con registros                             registros      │
└─────────────────────────────────────────────────────────────┘
```

### Por qué esto importa:

1. **Acceso a memoria es lento** - Separarlo permite optimizar
2. **Pipeline predecible** - Sabemos cuándo hay acceso a memoria
3. **Más registros** - Reduce accesos a memoria
4. **Compilador optimiza** - Mantiene variables en registros

---

## Evolución y Convergencia

### CISC adoptando ideas RISC
Los procesadores x86 modernos internamente:

```
┌─────────────────────────────────────────────────────────────┐
│            Intel Core / AMD Zen (Modernos)                  │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Instrucción CISC x86                               │   │
│  │  ADD [mem], EAX                                      │   │
│  └─────────────────────┬───────────────────────────────┘   │
│                        │                                    │
│                   Decodificador                            │
│                        │                                    │
│  ┌─────────────────────▼───────────────────────────────┐   │
│  │  Micro-ops (similares a RISC):                      │   │
│  │  μop1: LOAD temp, [mem]                             │   │
│  │  μop2: ADD temp, EAX                                │   │
│  │  μop3: STORE [mem], temp                            │   │
│  └─────────────────────────────────────────────────────┘   │
│                        │                                    │
│               Ejecución Out-of-Order                       │
│               (Core RISC interno)                          │
└─────────────────────────────────────────────────────────────┘
```

### RISC adoptando extensiones
ARM moderno tiene instrucciones más complejas cuando beneficia:
- SIMD/NEON para vectores
- Crypto extensions
- Instrucciones condicionales

---

## Relevancia para Sistemas Embebidos

### Por qué ARM domina embebidos:

| Factor | Impacto |
|--------|---------|
| **Consumo** | Menor = más batería |
| **Calor** | Menos = sin ventilador |
| **Silicio** | Menos área = más barato |
| **Licenciamiento** | ARM licencia diseños |
| **Ecosistema** | Herramientas maduras |

### Comparación en contexto del curso

| Plataforma | ISA | Tipo | Notas |
|------------|-----|------|-------|
| ESP32 | Xtensa LX6 | RISC-like | Propietario Cadence, 2-way VLIW |
| RP2040 | ARM Thumb-2 | RISC | Cortex-M0+, instrucciones 16/32-bit |
| STM32F103 | ARM Thumb-2 | RISC | Cortex-M3, ARMv7-M |
| (Intel ref) | x86-64 | CISC | Comparación histórica |

---

## RISC-V: El Futuro Abierto

ISA open-source que está ganando tracción:

```
┌─────────────────────────────────────────────────────────────┐
│                       RISC-V                                │
│                                                             │
│  Base: RV32I (47 instrucciones)                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Extensiones modulares:                              │   │
│  │  M - Multiplicación/División                        │   │
│  │  A - Atómicas                                       │   │
│  │  F - Float punto flotante simple                    │   │
│  │  D - Float doble precisión                          │   │
│  │  C - Comprimido (16-bit)                            │   │
│  │  V - Vector                                         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Ventajas:                                                  │
│  - Sin royalties                                           │
│  - Diseño moderno (2010+)                                  │
│  - Aprendido de errores de otros                           │
│  - Extensible                                              │
└─────────────────────────────────────────────────────────────┘
```

ESP32-C3 y ESP32-C6 usan núcleos RISC-V en lugar de Xtensa.

---

[← Arquitecturas CPU](Arquitecturas-CPU) | [Home](Home) | [Intel Legacy →](Intel-Legacy)
