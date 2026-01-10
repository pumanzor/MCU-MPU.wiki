# Arquitectura de Buses

## Introducción

Los buses son las "autopistas de datos" que conectan los componentes de un sistema computacional. Entender su funcionamiento es esencial para programar sistemas embebidos de bajo nivel.

---

## Estructura del Bus del Sistema

```
┌─────────────────────────────────────────────────────────────────┐
│              ARQUITECTURA DE BUSES                              │
│                                                                 │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐  │
│  │   CPU   │     │  RAM    │     │  ROM    │     │   I/O   │  │
│  │         │     │         │     │         │     │         │  │
│  └────┬────┘     └────┬────┘     └────┬────┘     └────┬────┘  │
│       │              │              │              │          │
│  ═════╪══════════════╪══════════════╪══════════════╪═════════ │
│       │         BUS DE DIRECCIONES (Address Bus)    │          │
│  ═════╪══════════════╪══════════════╪══════════════╪═════════ │
│       │              │              │              │          │
│  ═════╪══════════════╪══════════════╪══════════════╪═════════ │
│       │           BUS DE DATOS (Data Bus)          │          │
│  ═════╪══════════════╪══════════════╪══════════════╪═════════ │
│       │              │              │              │          │
│  ═════╪══════════════╪══════════════╪══════════════╪═════════ │
│       │         BUS DE CONTROL (Control Bus)        │          │
│  ═════╪══════════════╪══════════════╪══════════════╪═════════ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Los Tres Buses Principales

### 1. Bus de Direcciones (Address Bus)

```
┌─────────────────────────────────────────────────────────────────┐
│                  BUS DE DIRECCIONES                             │
│                                                                 │
│  Características:                                               │
│  • Unidireccional: CPU → Memoria/Periféricos                   │
│  • Selecciona la ubicación de memoria o dispositivo            │
│  • Ancho determina memoria direccionable                       │
│                                                                 │
│  CPU ════════════════════════════════════════════► Memoria     │
│       A0 A1 A2 A3 A4 A5 ... An                                 │
│                                                                 │
│  Capacidad de direccionamiento:                                 │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  Memoria = 2^n bytes                                    │    │
│  │                                                         │    │
│  │  Ejemplos:                                              │    │
│  │  • 8 bits  → 2^8  = 256 bytes                          │    │
│  │  • 16 bits → 2^16 = 64 KB (8085)                       │    │
│  │  • 20 bits → 2^20 = 1 MB (8086)                        │    │
│  │  • 24 bits → 2^24 = 16 MB (80286)                      │    │
│  │  • 32 bits → 2^32 = 4 GB (80386, ARM32)                │    │
│  │  • 64 bits → 2^64 = 16 EB (teórico)                    │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Bus de Datos (Data Bus)

```
┌─────────────────────────────────────────────────────────────────┐
│                    BUS DE DATOS                                 │
│                                                                 │
│  Características:                                               │
│  • Bidireccional: CPU ↔ Memoria/Periféricos                    │
│  • Transporta datos e instrucciones                            │
│  • Ancho determina cuántos bits por transferencia              │
│                                                                 │
│  CPU ◄════════════════════════════════════════════► Memoria    │
│       D0 D1 D2 D3 D4 D5 D6 D7 ... Dn                          │
│                                                                 │
│  Ancho del bus de datos:                                        │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  Procesador    │  Bus Datos  │  Bits por ciclo        │    │
│  │────────────────│─────────────│────────────────────────│    │
│  │  8085          │   8 bits    │  1 byte                │    │
│  │  8086          │  16 bits    │  2 bytes (word)        │    │
│  │  8088          │   8 bits *  │  1 byte (externo)      │    │
│  │  80386         │  32 bits    │  4 bytes (dword)       │    │
│  │  Pentium       │  64 bits    │  8 bytes (qword)       │    │
│  │  ARM Cortex-M  │  32 bits    │  4 bytes               │    │
│  │  ESP32         │  32 bits    │  4 bytes               │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                 │
│  * 8088: bus interno 16 bits, externo 8 bits (IBM PC original) │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Bus de Control (Control Bus)

```
┌─────────────────────────────────────────────────────────────────┐
│                    BUS DE CONTROL                               │
│                                                                 │
│  Características:                                               │
│  • Múltiples señales individuales                              │
│  • Algunas unidireccionales, otras bidireccionales             │
│  • Coordina todas las operaciones del sistema                  │
│                                                                 │
│  Señales típicas:                                               │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  Señal      │  Dirección  │  Función                   │    │
│  │─────────────│─────────────│────────────────────────────│    │
│  │  RD / OE    │  CPU→       │  Read (lectura de memoria) │    │
│  │  WR / WE    │  CPU→       │  Write (escritura)         │    │
│  │  MREQ       │  CPU→       │  Memory Request            │    │
│  │  IOREQ      │  CPU→       │  I/O Request               │    │
│  │  CLK        │  Externo→   │  Señal de reloj            │    │
│  │  RESET      │  Externo→   │  Reiniciar sistema         │    │
│  │  IRQ / INT  │  →CPU       │  Solicitud interrupción    │    │
│  │  NMI        │  →CPU       │  Int. no enmascarable      │    │
│  │  INTA       │  CPU→       │  Int. acknowledged         │    │
│  │  BUSREQ     │  →CPU       │  Solicitud de bus (DMA)    │    │
│  │  BUSACK     │  CPU→       │  Bus concedido             │    │
│  │  WAIT       │  →CPU       │  Esperar (mem. lenta)      │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Ciclo de Bus

### Ciclo de Lectura

```
┌─────────────────────────────────────────────────────────────────┐
│              CICLO DE LECTURA DE MEMORIA                        │
│                                                                 │
│  CLK    ─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─                                 │
│          └─┘ └─┘ └─┘ └─┘ └─┘                                   │
│           T1  T2  T3  T4                                        │
│                                                                 │
│  ADDR   ════╔═══════════════════╗════                          │
│             ║  Dirección válida ║                              │
│         ════╚═══════════════════╝════                          │
│                                                                 │
│  RD     ────────┐           ┌────────                          │
│                 └───────────┘                                  │
│                     Activo                                      │
│                                                                 │
│  DATA   ════════════╔═══════╗════════                          │
│                     ║ Datos ║                                  │
│         ════════════╚═══════╝════════                          │
│                       ↑                                         │
│                  CPU lee aquí                                   │
│                                                                 │
│  Secuencia:                                                     │
│  1. T1: CPU coloca dirección en bus                            │
│  2. T2: CPU activa RD (Read)                                   │
│  3. T3: Memoria coloca datos en bus                            │
│  4. T4: CPU lee datos, desactiva RD                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Ciclo de Escritura

```
┌─────────────────────────────────────────────────────────────────┐
│              CICLO DE ESCRITURA EN MEMORIA                      │
│                                                                 │
│  CLK    ─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─                                 │
│          └─┘ └─┘ └─┘ └─┘ └─┘                                   │
│           T1  T2  T3  T4                                        │
│                                                                 │
│  ADDR   ════╔═══════════════════╗════                          │
│             ║  Dirección válida ║                              │
│         ════╚═══════════════════╝════                          │
│                                                                 │
│  DATA   ════════╔═══════════════╗════                          │
│                 ║  Datos a      ║                              │
│                 ║  escribir     ║                              │
│         ════════╚═══════════════╝════                          │
│                                                                 │
│  WR     ────────────┐       ┌────────                          │
│                     └───────┘                                  │
│                       ↑                                         │
│              Memoria escribe aquí                               │
│                                                                 │
│  Secuencia:                                                     │
│  1. T1: CPU coloca dirección en bus                            │
│  2. T2: CPU coloca datos en bus                                │
│  3. T3: CPU activa WR (Write)                                  │
│  4. T4: Memoria escribe, CPU desactiva WR                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Decodificación de Direcciones

### Mapa de Memoria

```
┌─────────────────────────────────────────────────────────────────┐
│              MAPA DE MEMORIA TÍPICO (MCU)                       │
│                                                                 │
│  Dirección                                                      │
│  0xFFFFFFFF ┌─────────────────────────────────┐                │
│             │                                  │                │
│             │    Periféricos Mapeados         │                │
│             │    (GPIO, UART, SPI, I2C...)    │                │
│             │                                  │                │
│  0x40000000 ├─────────────────────────────────┤                │
│             │                                  │                │
│             │    SRAM (RAM)                   │                │
│             │    Variables, Stack, Heap       │                │
│             │                                  │                │
│  0x20000000 ├─────────────────────────────────┤                │
│             │                                  │                │
│             │    Flash (ROM)                  │                │
│             │    Código del programa          │                │
│             │    Constantes                   │                │
│             │                                  │                │
│  0x00000000 └─────────────────────────────────┘                │
│                                                                 │
│  Este es el mapa típico de ARM Cortex-M                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Decodificador de Direcciones

```
┌─────────────────────────────────────────────────────────────────┐
│              DECODIFICACIÓN DE DIRECCIONES                      │
│                                                                 │
│  En sistemas simples (8085), se usan los bits altos:           │
│                                                                 │
│  A15 A14 ──┬──► Decodificador                                  │
│            │    ┌─────────┐                                    │
│            └───►│  74138  │                                    │
│                 │  3→8    │                                    │
│                 └────┬────┘                                    │
│                      │                                          │
│          ┌───┬───┬───┼───┬───┬───┬───┬───┐                    │
│          Y0  Y1  Y2  Y3  Y4  Y5  Y6  Y7                        │
│          │   │   │   │   │   │   │   │                         │
│          ▼   ▼   ▼   ▼   ▼   ▼   ▼   ▼                         │
│         ROM RAM  -   -  I/O  -   -   -                          │
│                                                                 │
│  Mapa resultante (64KB):                                        │
│  0x0000-0x1FFF : ROM (8KB)                                     │
│  0x2000-0x3FFF : RAM (8KB)                                     │
│  0x8000-0x9FFF : I/O                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Buses en Microcontroladores Modernos

### AHB y APB (ARM)

```
┌─────────────────────────────────────────────────────────────────┐
│              ARQUITECTURA AMBA (ARM)                            │
│                                                                 │
│  ARM usa buses internos jerárquicos:                           │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      AHB (Advanced High-performance Bus) │   │
│  │                      Bus de alta velocidad               │   │
│  │                                                          │   │
│  │  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────────┐               │   │
│  │  │ CPU │  │ DMA │  │Flash│  │  SRAM   │               │   │
│  │  └──┬──┘  └──┬──┘  └──┬──┘  └────┬────┘               │   │
│  │     │        │        │          │                     │   │
│  │  ═══╪════════╪════════╪══════════╪═══════════════════ │   │
│  │     │                 AHB Bus                          │   │
│  │  ═══╪════════════════════════════════════════════════ │   │
│  │     │                                                  │   │
│  │     │        ┌───────────────────┐                    │   │
│  │     └───────►│   AHB-APB Bridge  │                    │   │
│  │              └─────────┬─────────┘                    │   │
│  │                        │                               │   │
│  │  ══════════════════════╪═══════════════════════════   │   │
│  │                   APB Bus (más lento)                  │   │
│  │  ══════════════════════╪═══════════════════════════   │   │
│  │              ┌─────────┼─────────┐                    │   │
│  │              │         │         │                     │   │
│  │           ┌──┴──┐   ┌──┴──┐   ┌──┴──┐                │   │
│  │           │GPIO │   │UART │   │Timer│                │   │
│  │           └─────┘   └─────┘   └─────┘                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  AHB: Alta velocidad (CPU, memoria)                            │
│  APB: Baja velocidad (periféricos)                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Buses Externos de Comunicación

```
┌─────────────────────────────────────────────────────────────────┐
│           BUSES DE COMUNICACIÓN EXTERNOS                        │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Bus       │ Cables │ Velocidad  │ Distancia │ Uso     │   │
│  │────────────│────────│────────────│───────────│─────────│   │
│  │  I2C       │   2    │ 100k-3.4M  │ ~1m       │ Sensores│   │
│  │  SPI       │   4+   │ Hasta 50M  │ ~10cm     │ Flash   │   │
│  │  UART      │   2    │ 115200-1M  │ ~15m      │ Debug   │   │
│  │  1-Wire    │   1    │ ~16k       │ ~100m     │ Temp    │   │
│  │  CAN       │   2    │ 1M         │ ~1km      │ Autos   │   │
│  │  USB       │   4    │ 480M-20G   │ ~5m       │ PC      │   │
│  │  Ethernet  │   4/8  │ 100M-10G   │ ~100m     │ Red     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  I2C (Inter-Integrated Circuit):                               │
│  ────────────────────────────────────────────────────────────  │
│       MCU ─────┬───────┬───────┬─────── VCC                   │
│                │       │       │        │                      │
│              [R]     [R]     [R]       │                      │
│                │       │       │        │                      │
│  SDA ──────────┼───────┼───────┼────────                      │
│  SCL ──────────┼───────┼───────┼────────                      │
│                │       │       │                               │
│            ┌───┴───┐ ┌─┴─┐ ┌───┴───┐                         │
│            │Sensor1│ │RTC│ │EEPROM │                         │
│            └───────┘ └───┘ └───────┘                         │
│                                                                 │
│  SPI (Serial Peripheral Interface):                            │
│  ────────────────────────────────────────────────────────────  │
│            MCU                   Esclavo                       │
│        ┌────────┐              ┌────────┐                     │
│        │  MOSI ─┼──────────────┼► MOSI  │                     │
│        │  MISO ◄┼──────────────┼─ MISO  │                     │
│        │  SCLK ─┼──────────────┼► SCLK  │                     │
│        │  CS0  ─┼──────────────┼► CS    │                     │
│        └────────┘              └────────┘                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Arbitraje del Bus

### DMA (Direct Memory Access)

```
┌─────────────────────────────────────────────────────────────────┐
│              DMA - ACCESO DIRECTO A MEMORIA                     │
│                                                                 │
│  Sin DMA:                                                       │
│  ┌─────┐      ┌─────┐      ┌─────┐                            │
│  │ I/O │──1──►│ CPU │──2──►│ RAM │                            │
│  └─────┘      └─────┘      └─────┘                            │
│  CPU debe leer de I/O y escribir en RAM (ocupa CPU)            │
│                                                                 │
│  Con DMA:                                                       │
│  ┌─────┐                   ┌─────┐                            │
│  │ I/O │───────────────────│ RAM │                            │
│  └─────┘                   └─────┘                            │
│      │         ┌─────┐         │                               │
│      └─────────│ DMA │─────────┘                               │
│                └─────┘                                         │
│  DMA transfiere directamente (CPU libre)                       │
│                                                                 │
│  Secuencia DMA:                                                 │
│  1. CPU configura DMA (origen, destino, cantidad)              │
│  2. DMA solicita bus (BUSREQ)                                  │
│  3. CPU concede bus (BUSACK)                                   │
│  4. DMA realiza transferencias                                 │
│  5. DMA interrumpe CPU al terminar                             │
│  6. CPU retoma control del bus                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Multiplexado de Bus

### Bus Multiplexado (8085)

```
┌─────────────────────────────────────────────────────────────────┐
│              BUS MULTIPLEXADO (8085)                            │
│                                                                 │
│  El 8085 multiplica dirección/datos en los mismos pines:       │
│                                                                 │
│  8085                                                           │
│  ┌────────────┐        ┌─────────┐                             │
│  │            │        │  Latch  │                             │
│  │  AD0-AD7  ─┼───────►│  74373  ├──► A0-A7 (bus direcciones) │
│  │  (mult.)   │   │    └────┬────┘         │                   │
│  │            │   │         │              │                   │
│  │  A8-A15   ─┼───┼─────────┼──────────────┤  A8-A15          │
│  │            │   │         │              │                   │
│  │  ALE      ─┼───┼─────────┘              │                   │
│  │            │   │    Latch Enable        │                   │
│  │            │   │                        │                   │
│  │            │   └────────────────────────┼──► D0-D7 (datos)  │
│  └────────────┘                                                │
│                                                                 │
│  Timing:                                                        │
│  1. 8085 coloca A0-A7 en AD0-AD7                               │
│  2. 8085 pulsa ALE (Address Latch Enable)                      │
│  3. Latch 74373 captura A0-A7                                  │
│  4. AD0-AD7 ahora transporta datos D0-D7                       │
│                                                                 │
│  Ventaja: Menos pines (40 vs ~50)                              │
│  Desventaja: Necesita latch externo, más lento                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Comparación de Buses por Arquitectura

| Característica | 8085 | 8086 | ARM Cortex-M |
|----------------|------|------|--------------|
| **Bus datos** | 8 bits | 16 bits | 32 bits |
| **Bus direcciones** | 16 bits | 20 bits | 32 bits |
| **Memoria máx** | 64 KB | 1 MB | 4 GB |
| **Multiplexado** | Sí (AD0-7) | Sí (AD0-15) | No |
| **Bus interno** | Simple | Simple | AHB/APB |
| **DMA** | Externo (8257) | Externo (8237) | Integrado |

---

## Resumen

| Bus | Función | Dirección | Determina |
|-----|---------|-----------|-----------|
| **Direcciones** | Seleccionar ubicación | CPU → Memoria | Tamaño memoria |
| **Datos** | Transferir información | CPU ↔ Memoria | Ancho de palabra |
| **Control** | Coordinar operaciones | Varios | Tipo de operación |

---

[← Sistemas de Memoria](Sistemas-Memoria) | [Home](Home) | [Intel Legacy →](Intel-Legacy)
