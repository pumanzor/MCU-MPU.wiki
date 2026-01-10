# Organización del Computador

## Componentes Fundamentales de un Procesador

Todo procesador, sea MCU o MPU, comparte los mismos bloques funcionales básicos.

---

## Diagrama General

```
┌─────────────────────────────────────────────────────────────────┐
│                    ORGANIZACIÓN DEL COMPUTADOR                  │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                         CPU                                │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │              UNIDAD DE CONTROL                       │  │ │
│  │  │   ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │  │ │
│  │  │   │   Decoder   │  │  Sequencer  │  │   Control  │  │  │ │
│  │  │   │ Instrucción │  │   (FSM)     │  │  Signals   │  │  │ │
│  │  │   └─────────────┘  └─────────────┘  └────────────┘  │  │ │
│  │  └───────────────────────────┬─────────────────────────┘  │ │
│  │                              │                             │ │
│  │  ┌───────────────────────────┴─────────────────────────┐  │ │
│  │  │                   DATAPATH                           │  │ │
│  │  │  ┌─────────┐   ┌─────────┐   ┌─────────────────┐   │  │ │
│  │  │  │Registros│◄─►│   ALU   │◄─►│ Shifter/Barrel  │   │  │ │
│  │  │  └────┬────┘   └────┬────┘   └─────────────────┘   │  │ │
│  │  │       │             │                               │  │ │
│  │  │  ┌────┴─────────────┴────────────────────────────┐ │  │ │
│  │  │  │              Bus Interno                       │ │  │ │
│  │  │  └────────────────────┬──────────────────────────┘ │  │ │
│  │  └───────────────────────┼─────────────────────────────┘  │ │
│  └──────────────────────────┼────────────────────────────────┘ │
│                             │                                   │
│  ┌──────────────────────────┼────────────────────────────────┐ │
│  │                    BUS EXTERNO                             │ │
│  │  ┌─────────────────┐  ┌──┴───────────┐  ┌──────────────┐ │ │
│  │  │ Bus de          │  │ Bus de       │  │ Bus de       │ │ │
│  │  │ Direcciones     │  │ Datos        │  │ Control      │ │ │
│  │  └────────┬────────┘  └──────┬───────┘  └──────┬───────┘ │ │
│  └───────────┼──────────────────┼─────────────────┼─────────┘ │
│              │                  │                 │            │
│         ┌────┴───┐         ┌────┴───┐        ┌────┴───┐       │
│         │MEMORIA │         │  I/O   │        │Periféri│       │
│         └────────┘         └────────┘        │  cos   │       │
│                                              └────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

---

## Unidad de Control

La "mente" del procesador que orquesta todas las operaciones.

```
┌─────────────────────────────────────────────────────────────────┐
│                    UNIDAD DE CONTROL                            │
│                                                                 │
│  Funciones:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Fetch     - Buscar instrucción de memoria          │   │
│  │  2. Decode    - Interpretar el opcode                   │   │
│  │  3. Execute   - Generar señales de control              │   │
│  │  4. Writeback - Almacenar resultados                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Implementaciones:                                              │
│  ┌────────────────────┐     ┌────────────────────┐            │
│  │   Hardwired        │     │   Microprogrammed  │            │
│  │   (Cableada)       │     │   (Microcódigo)    │            │
│  ├────────────────────┤     ├────────────────────┤            │
│  │ • Lógica discreta  │     │ • ROM de control   │            │
│  │ • Muy rápida       │     │ • Más flexible     │            │
│  │ • Difícil modificar│     │ • Más lenta        │            │
│  │ • RISC típico      │     │ • CISC típico      │            │
│  └────────────────────┘     └────────────────────┘            │
│                                                                 │
│  ARM Cortex-M: Hardwired (simple, rápido)                      │
│  Intel x86: Microprogrammed (instrucciones complejas)          │
└─────────────────────────────────────────────────────────────────┘
```

---

## ALU (Arithmetic Logic Unit)

El componente que realiza todas las operaciones matemáticas y lógicas.

```
┌─────────────────────────────────────────────────────────────────┐
│                         ALU                                     │
│                                                                 │
│              ┌───────────┐   ┌───────────┐                     │
│              │ Operando A│   │ Operando B│                     │
│              └─────┬─────┘   └─────┬─────┘                     │
│                    │               │                            │
│                    ▼               ▼                            │
│              ┌─────────────────────────┐                       │
│              │                         │                       │
│    Opcode ──►│          ALU            │                       │
│              │                         │                       │
│              └────────────┬────────────┘                       │
│                           │                                     │
│              ┌────────────┼────────────┐                       │
│              ▼            ▼            ▼                       │
│         ┌────────┐   ┌────────┐   ┌────────┐                  │
│         │Resultado│   │ Flags  │   │ Carry  │                  │
│         └────────┘   │Z N V C │   │  Out   │                  │
│                      └────────┘   └────────┘                  │
│                                                                 │
│  Operaciones típicas:                                          │
│  ┌────────────────────────────────────────────────────────┐   │
│  │  Aritméticas:    ADD, SUB, MUL, DIV, INC, DEC         │   │
│  │  Lógicas:        AND, OR, XOR, NOT, NAND, NOR         │   │
│  │  Comparación:    CMP (resta sin guardar resultado)     │   │
│  │  Shift/Rotate:   LSL, LSR, ASR, ROR, ROL              │   │
│  └────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Flags de Estado

| Flag | Nombre | Significado |
|------|--------|-------------|
| Z | Zero | Resultado es cero |
| N | Negative | Bit más significativo es 1 |
| C | Carry | Acarreo en operación unsigned |
| V | Overflow | Desborde en operación signed |

```
Ejemplo: 0xFF + 0x01 (8-bit unsigned)
  11111111
+ 00000001
──────────
 100000000  → Resultado: 0x00, C=1, Z=1

Ejemplo: 127 + 1 (8-bit signed)
  01111111  (127)
+ 00000001  (1)
──────────
  10000000  (-128) → V=1 (overflow), N=1
```

---

## Registros

Almacenamiento rápido dentro del CPU.

```
┌─────────────────────────────────────────────────────────────────┐
│                    TIPOS DE REGISTROS                           │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  REGISTROS DE PROPÓSITO GENERAL                         │   │
│  │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐      │   │
│  │  │ R0  │ │ R1  │ │ R2  │ │ ... │ │ R14 │ │ R15 │      │   │
│  │  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘      │   │
│  │  Usados para datos, direcciones, operaciones            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  REGISTROS ESPECIALES                                   │   │
│  │  ┌──────────────────────────────────────────────────┐  │   │
│  │  │ PC  │ Program Counter - Dirección próxima instr │  │   │
│  │  ├──────────────────────────────────────────────────┤  │   │
│  │  │ SP  │ Stack Pointer - Tope del stack            │  │   │
│  │  ├──────────────────────────────────────────────────┤  │   │
│  │  │ LR  │ Link Register - Dirección de retorno      │  │   │
│  │  ├──────────────────────────────────────────────────┤  │   │
│  │  │ PSR │ Program Status - Flags (Z,N,C,V) + modo   │  │   │
│  │  └──────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Comparación:                                                   │
│  ┌────────────────────────────────────────────────────────┐   │
│  │  Arquitectura  │ GPR │ Ancho │ Notas                   │   │
│  │────────────────┼─────┼───────┼─────────────────────────│   │
│  │  ARM Cortex-M  │ 16  │ 32-bit│ R13=SP, R14=LR, R15=PC │   │
│  │  ARM Cortex-A  │ 31  │ 64-bit│ X0-X30, SP separado    │   │
│  │  Xtensa (ESP32)│ 64  │ 32-bit│ Ventanas de registros  │   │
│  │  Intel x86     │ 8   │ 32-bit│ EAX, EBX, ECX, EDX...  │   │
│  │  x86-64        │ 16  │ 64-bit│ RAX-R15                │   │
│  └────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Pipeline

Técnica para aumentar throughput ejecutando instrucciones en paralelo.

```
┌─────────────────────────────────────────────────────────────────┐
│                    PIPELINE BÁSICO                              │
│                                                                 │
│  Sin pipeline (secuencial):                                    │
│  ┌────────────────────────────────────────────────────────┐   │
│  │  Instr 1: │FETCH│DECODE│EXECUTE│WRITE│                │   │
│  │  Instr 2:                       │FETCH│DECODE│EXEC│WR││   │
│  │           ────────────────────────────────────────────►│   │
│  │                      Tiempo                            │   │
│  │  8 ciclos para 2 instrucciones                        │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Con pipeline:                                                 │
│  ┌────────────────────────────────────────────────────────┐   │
│  │  Ciclo:    1      2      3      4      5               │   │
│  │  ───────────────────────────────────────────────────── │   │
│  │  Instr 1: │FETCH│DECODE│EXECUTE│WRITE │               │   │
│  │  Instr 2:       │FETCH │DECODE │EXECUTE│WRITE│        │   │
│  │  Instr 3:              │FETCH  │DECODE │EXEC │WRITE│  │   │
│  │  Instr 4:                      │FETCH  │DEC  │EXEC│WR││   │
│  │                                                        │   │
│  │  5 ciclos para 4 instrucciones (vs 16 sin pipeline)   │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Etapas del curso (ARM):                                       │
│  ┌────────────────────────────────────────────────────────┐   │
│  │  Cortex-M0+: 2 etapas (Fetch, Execute)                │   │
│  │  Cortex-A53: 8 etapas                                 │   │
│  │  Intel Core: 14-20+ etapas                            │   │
│  └────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Hazards (Problemas del Pipeline)

```
┌─────────────────────────────────────────────────────────────────┐
│                    PIPELINE HAZARDS                             │
│                                                                 │
│  1. DATA HAZARD - Dependencia de datos                         │
│  ┌────────────────────────────────────────────────────────┐   │
│  │  ADD R1, R2, R3    ; R1 = R2 + R3                     │   │
│  │  SUB R4, R1, R5    ; R4 = R1 - R5  ← Necesita R1!    │   │
│  │                                                        │   │
│  │  Solución: Forwarding (bypass) o stall               │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                                 │
│  2. CONTROL HAZARD - Branches                                  │
│  ┌────────────────────────────────────────────────────────┐   │
│  │  BEQ label         ; ¿Saltar o no?                    │   │
│  │  ADD R1, R2, R3    ; ¿Ejecutar esto?                 │   │
│  │  ...                                                   │   │
│  │  label: SUB R4, R5, R6                                │   │
│  │                                                        │   │
│  │  Solución: Branch prediction, delayed branch         │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                                 │
│  3. STRUCTURAL HAZARD - Recursos compartidos                   │
│  ┌────────────────────────────────────────────────────────┐   │
│  │  Dos instrucciones quieren usar la ALU a la vez       │   │
│  │  Solución: Duplicar recursos o arbitrar               │   │
│  └────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Ciclo de Instrucción

```
┌─────────────────────────────────────────────────────────────────┐
│               CICLO DE INSTRUCCIÓN (Fetch-Decode-Execute)       │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. FETCH                                               │   │
│  │     PC → Bus Direcciones → Memoria                     │   │
│  │     Instrucción → Bus Datos → IR (Instruction Register)│   │
│  │     PC = PC + tamaño_instrucción                       │   │
│  └───────────────────────────┬─────────────────────────────┘   │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  2. DECODE                                              │   │
│  │     IR → Decodificador                                 │   │
│  │     Extraer: opcode, operandos, modo direccionamiento  │   │
│  │     Generar señales de control                         │   │
│  └───────────────────────────┬─────────────────────────────┘   │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  3. EXECUTE                                             │   │
│  │     Leer operandos (registros o memoria)               │   │
│  │     Realizar operación en ALU                          │   │
│  │     Actualizar flags                                   │   │
│  └───────────────────────────┬─────────────────────────────┘   │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  4. WRITEBACK                                           │   │
│  │     Guardar resultado en registro o memoria            │   │
│  │     Volver a paso 1                                    │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Modos de Direccionamiento

Formas de especificar dónde están los operandos.

| Modo | Sintaxis ARM | Ejemplo | Descripción |
|------|--------------|---------|-------------|
| Inmediato | #valor | MOV R0, #5 | Valor en la instrucción |
| Registro | Rn | ADD R0, R1, R2 | Valor en registro |
| Directo | [dirección] | LDR R0, [0x1000] | Dirección absoluta |
| Indirecto | [Rn] | LDR R0, [R1] | Dirección en registro |
| Base+Offset | [Rn, #off] | LDR R0, [R1, #4] | Base + desplazamiento |
| Pre-index | [Rn, #off]! | LDR R0, [R1, #4]! | Actualiza base antes |
| Post-index | [Rn], #off | LDR R0, [R1], #4 | Actualiza base después |

---

[← Arquitecturas CPU](Arquitecturas-CPU) | [Home](Home) | [Sistemas de Memoria →](Sistemas-Memoria)
