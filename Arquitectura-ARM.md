# Arquitectura ARM

## ARM: De Acorn a Dominación Global

ARM (originalmente Acorn RISC Machine, luego Advanced RISC Machines) es la arquitectura de procesadores más desplegada en el mundo.

---

## Historia y Evolución

```
Timeline ARM:
────────────────────────────────────────────────────────────────────

1985  ARM1         Acorn, primer procesador ARM
      │
1987  ARM2         BBC Master, 8 MHz
      │
1991  ARM6         Primer licenciable
      │
1995  ARM7TDMI     Punto de inflexión - Nokia, GameBoy Advance
      │
2004  ARM11        Smartphones tempranos
      │
2005  Cortex-A8    ARMv7, primer "Cortex"
      │
2011  Cortex-A15   Big cores, alta performance
      │
2012  Cortex-A53   ARMv8, 64-bit, eficiencia
      │            └── Orange Pi Zero 2 usa este
      │
2016  Cortex-A73   Mobile high-performance
      │
2020  Cortex-X1    Custom, máximo rendimiento
      │
2023+ ARMv9        SVE2, seguridad mejorada

────────────────────────────────────────────────────────────────────
```

---

## Familias Cortex

ARM divide sus procesadores en tres familias según aplicación:

```
┌─────────────────────────────────────────────────────────────────┐
│                    FAMILIAS ARM CORTEX                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────┐                                           │
│  │   CORTEX-A      │  Application Processors                   │
│  │   (Application) │  ─────────────────────                    │
│  │                 │  • Linux, Android, iOS                    │
│  │  A5, A7, A53    │  • MMU completa                          │
│  │  A72, A76, A78  │  • Cache L1/L2/L3                        │
│  │  X1, X2, X3     │  • Virtualización                        │
│  └────────┬────────┘  • GHz+ frecuencias                       │
│           │           Ejemplo: Orange Pi Zero 2                │
│           │                                                     │
│  ┌────────▼────────┐                                           │
│  │   CORTEX-R      │  Real-time Processors                     │
│  │   (Real-time)   │  ──────────────────                       │
│  │                 │  • Determinismo                           │
│  │  R4, R5, R7     │  • Baja latencia                         │
│  │  R8, R52        │  • Safety critical                       │
│  └────────┬────────┘  • Automotriz, industrial                 │
│           │                                                     │
│  ┌────────▼────────┐                                           │
│  │   CORTEX-M      │  Microcontroller Processors               │
│  │   (Microcontr.) │  ────────────────────────                 │
│  │                 │  • Bajo consumo                           │
│  │  M0, M0+, M1    │  • Respuesta rápida IRQ                  │
│  │  M3, M4, M7     │  • Sin MMU (MPU opcional)                │
│  │  M23, M33, M55  │  • kHz a cientos MHz                     │
│  └─────────────────┘  Ejemplo: RP2040 (Pico)                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cortex-M: Microcontroladores

La familia más relevante para sistemas embebidos de bajo nivel.

### Comparación de Núcleos Cortex-M

| Núcleo | Arquitectura | Pipeline | Features | Uso típico |
|--------|--------------|----------|----------|------------|
| M0 | ARMv6-M | 3 etapas | Mínimo, bajo consumo | Sensores, IoT simple |
| **M0+** | ARMv6-M | 2 etapas | Más eficiente que M0 | **RP2040**, wearables |
| M3 | ARMv7-M | 3 etapas | Divisor HW, bit-banding | General purpose |
| M4 | ARMv7E-M | 3 etapas | DSP, FPU opcional | Audio, motor control |
| M7 | ARMv7E-M | 6 etapas | Cache, FPU DP | High performance |
| M33 | ARMv8-M | 3 etapas | TrustZone | Seguridad IoT |

### Pipeline Cortex-M0+

```
┌─────────────────────────────────────────────────────────────┐
│               PIPELINE CORTEX-M0+ (2 etapas)                │
│                                                             │
│   Ciclo 1    Ciclo 2    Ciclo 3    Ciclo 4                 │
│  ┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐               │
│  │Fetch 1│  │Exec 1 │  │       │  │       │  Instr 1      │
│  └───────┘  └───────┘  └───────┘  └───────┘               │
│             ┌───────┐  ┌───────┐  ┌───────┐               │
│             │Fetch 2│  │Exec 2 │  │       │  Instr 2      │
│             └───────┘  └───────┘  └───────┘               │
│                        ┌───────┐  ┌───────┐               │
│                        │Fetch 3│  │Exec 3 │  Instr 3      │
│                        └───────┘  └───────┘               │
│                                                             │
│  Pipeline corto = menor latencia de interrupción           │
│  Ideal para sistemas embebidos reactivos                   │
└─────────────────────────────────────────────────────────────┘
```

### Registros Cortex-M

```
┌─────────────────────────────────────────────────────────────┐
│              BANCO DE REGISTROS CORTEX-M                    │
│                                                             │
│  ┌─────────┐                                               │
│  │   R0    │  ─┐                                           │
│  ├─────────┤   │                                           │
│  │   R1    │   │  Propósito general                       │
│  ├─────────┤   │  Argumentos de función (R0-R3)           │
│  │   R2    │   │                                           │
│  ├─────────┤   │                                           │
│  │   R3    │  ─┘                                           │
│  ├─────────┤                                               │
│  │   R4    │  ─┐                                           │
│  ├─────────┤   │  Variables locales                       │
│  │   ...   │   │  Callee-saved                            │
│  ├─────────┤   │                                           │
│  │   R11   │  ─┘                                           │
│  ├─────────┤                                               │
│  │   R12   │     IP (Intra-procedure scratch)             │
│  ├─────────┤                                               │
│  │ R13/SP  │     Stack Pointer                            │
│  ├─────────┤                                               │
│  │ R14/LR  │     Link Register (return address)           │
│  ├─────────┤                                               │
│  │ R15/PC  │     Program Counter                          │
│  └─────────┘                                               │
│                                                             │
│  Especiales:                                               │
│  ┌─────────┐                                               │
│  │  xPSR   │     Program Status Register                  │
│  ├─────────┤                                               │
│  │ PRIMASK │     Interrupt mask                           │
│  ├─────────┤                                               │
│  │ CONTROL │     Stack/privilege control                  │
│  └─────────┘                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## Cortex-A: Procesadores de Aplicación

Para sistemas que ejecutan Linux u otros OS complejos.

### Cortex-A53 (Orange Pi Zero 2)

```
┌─────────────────────────────────────────────────────────────┐
│                     CORTEX-A53                              │
│              (ARMv8-A, 64-bit)                             │
│                                                             │
│  Características:                                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  • In-order, 8-stage pipeline                       │   │
│  │  • Dual-issue (2 instrucciones/ciclo)              │   │
│  │  • NEON SIMD (128-bit)                             │   │
│  │  • VFPv4 floating point                            │   │
│  │  • Crypto extensions                               │   │
│  │  • L1: 8-64KB I$, 8-64KB D$                       │   │
│  │  • L2: hasta 2MB compartida                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Modos de ejecución:                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  AArch64 │ 64-bit, registros X0-X30                │   │
│  │  AArch32 │ Compatibilidad 32-bit                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Ideal para: Linux embebido, multimedia, networking        │
└─────────────────────────────────────────────────────────────┘
```

### Comparación A53 vs M0+

| Aspecto | Cortex-A53 | Cortex-M0+ |
|---------|------------|------------|
| **Arquitectura** | ARMv8-A (64-bit) | ARMv6-M (32-bit) |
| **Pipeline** | 8 etapas | 2 etapas |
| **Frecuencia típica** | 1.0-1.8 GHz | 50-200 MHz |
| **Cache** | L1+L2 | Sin cache |
| **MMU** | Sí (virtual memory) | No (MPU opcional) |
| **OS típico** | Linux, Android | Bare-metal, RTOS |
| **Consumo** | Cientos mW | μW a mW |

---

## Thumb-2: Set de Instrucciones

ARM Cortex-M usa exclusivamente Thumb-2, un ISA de 16/32 bits mixto:

```
┌─────────────────────────────────────────────────────────────┐
│                      THUMB-2 ISA                            │
│                                                             │
│  Instrucciones 16-bit (densidad):                          │
│  ┌────────────────────────────────────────────┐            │
│  │  MOVS  R0, #5       ; 2 bytes             │            │
│  │  ADDS  R1, R0, R2   ; 2 bytes             │            │
│  │  LDR   R0, [R1]     ; 2 bytes             │            │
│  │  BX    LR           ; 2 bytes             │            │
│  └────────────────────────────────────────────┘            │
│                                                             │
│  Instrucciones 32-bit (funcionalidad):                     │
│  ┌────────────────────────────────────────────┐            │
│  │  MOVW  R0, #0x1234  ; 4 bytes             │            │
│  │  MUL   R0, R1, R2   ; 4 bytes             │            │
│  │  LDR.W R0, [R1, #offset] ; 4 bytes        │            │
│  └────────────────────────────────────────────┘            │
│                                                             │
│  Ventajas:                                                  │
│  • ~65% tamaño de código ARM32                             │
│  • Sin penalidad de cambio de modo                         │
│  • Compiladores optimizan automáticamente                  │
└─────────────────────────────────────────────────────────────┘
```

---

## Sistema de Interrupciones NVIC

El Nested Vectored Interrupt Controller es fundamental en Cortex-M:

```
┌─────────────────────────────────────────────────────────────┐
│                         NVIC                                │
│          Nested Vectored Interrupt Controller               │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Vector Table (inicio de Flash):                    │   │
│  │                                                      │   │
│  │  0x0000: Initial SP                                 │   │
│  │  0x0004: Reset Handler                              │   │
│  │  0x0008: NMI Handler                                │   │
│  │  0x000C: HardFault Handler                          │   │
│  │  ...                                                │   │
│  │  0x0040+: IRQ0 Handler                              │   │
│  │  0x0044+: IRQ1 Handler                              │   │
│  │  ...                                                │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Características:                                           │
│  • Prioridades configurables (8-256 niveles)               │
│  • Anidamiento automático                                  │
│  • Tail-chaining (IRQ→IRQ sin overhead)                   │
│  • Late-arrival (prioridad mayor toma control)            │
│  • Latencia determinista (12-16 ciclos típico)            │
└─────────────────────────────────────────────────────────────┘
```

---

## Mapa de Memoria ARM Cortex-M

```
┌─────────────────────────────────────────────────────────────┐
│            MAPA DE MEMORIA CORTEX-M (4GB)                   │
│                                                             │
│  0xFFFFFFFF ┌───────────────────────────────┐              │
│             │      Vendor Specific          │ 0.5GB        │
│  0xE0000000 ├───────────────────────────────┤              │
│             │   Private Peripheral Bus      │              │
│             │   (NVIC, SysTick, Debug)      │ 1MB          │
│  0xE0000000 ├───────────────────────────────┤              │
│             │      External Device          │ 1GB          │
│  0xA0000000 ├───────────────────────────────┤              │
│             │      External RAM             │ 1GB          │
│  0x60000000 ├───────────────────────────────┤              │
│             │      Peripheral               │ 0.5GB        │
│  0x40000000 ├───────────────────────────────┤              │
│             │          SRAM                 │ 0.5GB        │
│  0x20000000 ├───────────────────────────────┤              │
│             │          Code                 │ 0.5GB        │
│             │    (Flash, Boot ROM)          │              │
│  0x00000000 └───────────────────────────────┘              │
│                                                             │
│  El vector table siempre está en 0x00000000                │
│  (puede remapearse en algunos MCUs)                        │
└─────────────────────────────────────────────────────────────┘
```

---

## ARM en el Contexto del Curso

| Plataforma | Núcleo | Familia | Características |
|------------|--------|---------|-----------------|
| [RP2040](RPi-Pico-RP2040) | Cortex-M0+ | M | Dual-core, PIO |
| [Orange Pi Zero 2](Orange-Pi-Zero2) | Cortex-A53 | A | Quad-core, Linux |
| STM32F4 (ref) | Cortex-M4 | M | FPU, DSP |
| nRF52 (ref) | Cortex-M4 | M | BLE integrado |

---

[← RISC vs CISC](RISC-vs-CISC) | [Home](Home) | [ESP32 Xtensa →](ESP32-Xtensa)
