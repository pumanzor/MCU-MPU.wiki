# Intel Legacy: 8085 y x86

## Contexto Histórico

Estudiar las arquitecturas Intel clásicas nos ayuda a entender la evolución de los procesadores y por qué existen ciertas decisiones de diseño en arquitecturas modernas.

---

## Intel 8085 (1976)

Sucesor del 8080, uno de los microprocesadores más influyentes.

```
┌─────────────────────────────────────────────────────────────────┐
│                    INTEL 8085                                   │
│                                                                 │
│  Especificaciones:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • 8-bit data bus                                       │   │
│  │  • 16-bit address bus (64KB direccionables)            │   │
│  │  • 3-5 MHz clock                                       │   │
│  │  • 6,500 transistores                                  │   │
│  │  • 40 pines DIP                                        │   │
│  │  • +5V single supply                                   │   │
│  │  • NMOS technology                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Diagrama de bloques:                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │    ┌─────────┐   ┌─────────────────────────────────┐   │   │
│  │    │ Timing  │   │         REGISTROS               │   │   │
│  │    │ Control │   │  A (Acumulador)    F (Flags)   │   │   │
│  │    └────┬────┘   │  B         C                    │   │   │
│  │         │        │  D         E                    │   │   │
│  │         │        │  H         L                    │   │   │
│  │         │        │  SP (Stack Pointer)             │   │   │
│  │         │        │  PC (Program Counter)           │   │   │
│  │    ┌────┴────┐   └───────────────┬─────────────────┘   │   │
│  │    │  ALU    │◄──────────────────┘                     │   │
│  │    │ (8-bit) │                                         │   │
│  │    └────┬────┘                                         │   │
│  │         │                                               │   │
│  │    ┌────┴──────────────────────────────────────────┐   │   │
│  │    │           Internal Bus (8-bit)                │   │   │
│  │    └──────────────────────┬────────────────────────┘   │   │
│  │                           │                             │   │
│  │    ┌──────────────────────┴────────────────────────┐   │   │
│  │    │    Address/Data Bus (multiplexed AD0-AD7)     │   │   │
│  │    │    Address Bus High (A8-A15)                  │   │   │
│  │    └───────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Registros del 8085

```
┌─────────────────────────────────────────────────────────────────┐
│                    REGISTROS 8085                               │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │           8-bit                    8-bit               │   │
│  │  ┌─────────────────┐  ┌─────────────────┐              │   │
│  │  │  A (Acumulador) │  │    F (Flags)    │              │   │
│  │  │  Principal op   │  │  S Z - AC - P - C              │   │
│  │  └─────────────────┘  └─────────────────┘              │   │
│  │                                                         │   │
│  │  Pares de registros (16-bit combinados):               │   │
│  │  ┌─────────┬─────────┐                                 │   │
│  │  │    B    │    C    │  BC                             │   │
│  │  └─────────┴─────────┘                                 │   │
│  │  ┌─────────┬─────────┐                                 │   │
│  │  │    D    │    E    │  DE                             │   │
│  │  └─────────┴─────────┘                                 │   │
│  │  ┌─────────┬─────────┐                                 │   │
│  │  │    H    │    L    │  HL (puntero a memoria)        │   │
│  │  └─────────┴─────────┘                                 │   │
│  │                                                         │   │
│  │  Registros especiales (16-bit):                        │   │
│  │  ┌─────────────────────────────┐                       │   │
│  │  │        SP (Stack Pointer)    │                       │   │
│  │  └─────────────────────────────┘                       │   │
│  │  ┌─────────────────────────────┐                       │   │
│  │  │        PC (Program Counter)  │                       │   │
│  │  └─────────────────────────────┘                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Flags (F register):                                           │
│  S = Sign, Z = Zero, AC = Auxiliary Carry                     │
│  P = Parity, C = Carry                                        │
└─────────────────────────────────────────────────────────────────┘
```

### Ejemplo de Código 8085

```asm
; Sumar dos números de 8-bit
        MVI A, 30H      ; A = 0x30
        MVI B, 20H      ; B = 0x20
        ADD B           ; A = A + B = 0x50
        STA 2000H       ; Guardar en dirección 0x2000
        HLT             ; Halt

; Ciclo de delay
DELAY:  MVI C, FFH      ; C = 255
LOOP:   DCR C           ; C = C - 1
        JNZ LOOP        ; Si C != 0, saltar a LOOP
        RET             ; Retornar
```

---

## Intel 8086/8088 (1978-1979)

El inicio de la arquitectura x86 que domina PCs hasta hoy.

```
┌─────────────────────────────────────────────────────────────────┐
│                    INTEL 8086                                   │
│                                                                 │
│  Especificaciones:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • 16-bit data bus (8088: 8-bit externo)               │   │
│  │  • 20-bit address bus (1MB direccionable)              │   │
│  │  • 5-10 MHz                                            │   │
│  │  • 29,000 transistores                                 │   │
│  │  • Arquitectura segmentada                             │   │
│  │  • Compatibilidad hacia adelante (base de x86)        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Innovaciones:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Prefetch queue (pipeline básico)                    │   │
│  │  • Memoria segmentada                                  │   │
│  │  • Multiplicación/división en hardware                 │   │
│  │  • Instrucciones de string                             │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Registros x86 (16-bit original)

```
┌─────────────────────────────────────────────────────────────────┐
│                    REGISTROS 8086                               │
│                                                                 │
│  Registros de propósito general:                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  16-bit    8-bit High   8-bit Low                      │   │
│  │  ┌──────────────────────────────┐                      │   │
│  │  │    AX    │    AH    │   AL   │  Acumulador         │   │
│  │  ├──────────────────────────────┤                      │   │
│  │  │    BX    │    BH    │   BL   │  Base               │   │
│  │  ├──────────────────────────────┤                      │   │
│  │  │    CX    │    CH    │   CL   │  Counter            │   │
│  │  ├──────────────────────────────┤                      │   │
│  │  │    DX    │    DH    │   DL   │  Data               │   │
│  │  └──────────────────────────────┘                      │   │
│  │                                                         │   │
│  │  Registros índice y puntero:                           │   │
│  │  ┌─────────────────┐                                   │   │
│  │  │       SI        │  Source Index                     │   │
│  │  ├─────────────────┤                                   │   │
│  │  │       DI        │  Destination Index                │   │
│  │  ├─────────────────┤                                   │   │
│  │  │       BP        │  Base Pointer                     │   │
│  │  ├─────────────────┤                                   │   │
│  │  │       SP        │  Stack Pointer                    │   │
│  │  └─────────────────┘                                   │   │
│  │                                                         │   │
│  │  Registros de segmento:                                │   │
│  │  ┌─────────────────┐                                   │   │
│  │  │       CS        │  Code Segment                     │   │
│  │  ├─────────────────┤                                   │   │
│  │  │       DS        │  Data Segment                     │   │
│  │  ├─────────────────┤                                   │   │
│  │  │       SS        │  Stack Segment                    │   │
│  │  ├─────────────────┤                                   │   │
│  │  │       ES        │  Extra Segment                    │   │
│  │  └─────────────────┘                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Direccionamiento Segmentado

```
┌─────────────────────────────────────────────────────────────────┐
│             MEMORIA SEGMENTADA 8086                             │
│                                                                 │
│  Problema: 16-bit registros, pero 20-bit direcciones (1MB)     │
│                                                                 │
│  Solución: Segment:Offset                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  Dirección física = (Segment × 16) + Offset             │   │
│  │                                                          │   │
│  │  Ejemplo: CS=0x1000, IP=0x0100                          │   │
│  │  Física = 0x1000 × 16 + 0x0100                          │   │
│  │         = 0x10000 + 0x0100                               │   │
│  │         = 0x10100                                        │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Visualización:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1MB de memoria:                                        │   │
│  │  0x00000 ┌─────────────────────────────────────┐       │   │
│  │          │                                      │       │   │
│  │  0x10000 │◄─── Segment 0x1000 empieza aquí     │       │   │
│  │          │     (16 bytes entre segmentos)      │       │   │
│  │  0x10100 │     ◄─── Offset 0x0100 dentro       │       │   │
│  │          │                                      │       │   │
│  │  0xFFFFF └─────────────────────────────────────┘       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Esta arquitectura influyó en "real mode" de x86 moderno      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Evolución x86

```
Timeline x86:
────────────────────────────────────────────────────────────────────

1978  8086       16-bit, 1MB memoria
      │
1979  8088       8086 con bus de 8-bit (IBM PC)
      │
1982  80286      Modo protegido, 16MB memoria
      │
1985  80386      32-bit (IA-32), paginación, 4GB
      │          └── Base de Windows 95 - Windows XP 32-bit
      │
1989  80486      Cache integrada, FPU integrada
      │
1993  Pentium    Pipeline superscalar, predicción de saltos
      │
2003  AMD64      64-bit (x86-64), adoptado por Intel como EM64T
      │          └── Base de Windows/Linux modernos
      │
2020+ Core       AVX-512, híbrido P+E cores

────────────────────────────────────────────────────────────────────
```

---

## Comparación 8085 vs ARM Cortex-M

| Aspecto | Intel 8085 | ARM Cortex-M0+ |
|---------|------------|----------------|
| **Año** | 1976 | 2009 |
| **Bits** | 8 | 32 |
| **Registros GPR** | 6 (8-bit) | 13 (32-bit) |
| **Frecuencia** | 3-5 MHz | 50-200 MHz |
| **Memoria** | 64KB | 4GB (teórico) |
| **Pipeline** | No | 2 etapas |
| **Interrupciones** | 5 fijas | NVIC (hasta 32) |
| **Multiplicación** | No (software) | Sí (1 ciclo) |
| **ISA** | CISC | RISC (Thumb-2) |
| **Consumo** | ~100mW | ~10μW/MHz |

---

## Legado en Arquitecturas Modernas

### Por qué estudiamos 8085/8086:

1. **Conceptos fundamentales**: ALU, registros, flags, stack
2. **Evolución CISC→RISC**: Entender por qué ARM es diferente
3. **Compatibilidad x86**: PCs aún ejecutan código 8086 (real mode)
4. **Segmentación**: Base de modelos de memoria modernos
5. **Documentación educativa**: Extensa literatura disponible

### Comparación filosófica:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  8085/x86 (CISC):                                              │
│  "Instrucciones poderosas, pocas líneas de código"             │
│  MOV AX, [BX+SI+5]  ; Modo complejo de direccionamiento        │
│                                                                 │
│  ARM (RISC):                                                    │
│  "Instrucciones simples, compilador optimiza"                  │
│  LDR R0, [R1]       ; Solo base+offset                         │
│  ADD R1, R1, #5     ; Operación separada                       │
│                                                                 │
│  El enfoque RISC ganó en embebidos por:                        │
│  • Menor consumo                                                │
│  • Pipeline más eficiente                                       │
│  • Área de silicio menor                                        │
│  • Compiladores modernos optimizan bien                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Ejemplo Comparativo

```
Tarea: Sumar array de 8 bytes

8085:
        LXI H, 2000H    ; HL = dirección del array
        MVI C, 08H      ; C = contador
        XRA A           ; A = 0
LOOP:   ADD M           ; A = A + [HL]
        INX H           ; HL++
        DCR C           ; C--
        JNZ LOOP        ; Si C != 0, repetir
        STA 3000H       ; Guardar resultado
        HLT

ARM Cortex-M (Thumb-2):
        LDR  R0, =array   ; R0 = dirección
        MOV  R1, #8       ; R1 = contador
        MOV  R2, #0       ; R2 = suma
loop:   LDRB R3, [R0], #1 ; R3 = [R0], R0++
        ADD  R2, R2, R3   ; R2 += R3
        SUBS R1, R1, #1   ; R1--, actualiza flags
        BNE  loop         ; Si != 0, repetir
        STR  R2, [R4]     ; Guardar resultado
```

---

[← RISC vs CISC](RISC-vs-CISC) | [Home](Home) | [Arquitectura ARM →](Arquitectura-ARM)
