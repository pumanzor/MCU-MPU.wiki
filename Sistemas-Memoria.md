# Sistemas de Memoria

## Jerarquía y Organización de Memoria

La memoria es fundamental para el funcionamiento de cualquier procesador. Este módulo cubre desde los elementos básicos hasta la organización en sistemas embebidos.

---

## Jerarquía de Memoria

```
┌─────────────────────────────────────────────────────────────────┐
│                 JERARQUÍA DE MEMORIA                            │
│                                                                 │
│                    ┌───────────┐                               │
│                    │ Registros │  ← Más rápido, más caro       │
│                    │  (~1 ns)  │    Bytes                      │
│                    └─────┬─────┘                               │
│                          │                                      │
│              ┌───────────┴───────────┐                         │
│              │      Cache L1         │                         │
│              │      (~2-4 ns)        │  KB                     │
│              └───────────┬───────────┘                         │
│                          │                                      │
│          ┌───────────────┴───────────────┐                     │
│          │          Cache L2             │                     │
│          │          (~10 ns)             │  KB-MB              │
│          └───────────────┬───────────────┘                     │
│                          │                                      │
│      ┌───────────────────┴───────────────────┐                 │
│      │              Cache L3                 │                 │
│      │              (~20-40 ns)              │  MB             │
│      └───────────────────┬───────────────────┘                 │
│                          │                                      │
│  ┌───────────────────────┴───────────────────────┐             │
│  │                RAM Principal                   │             │
│  │                (~100 ns)                       │  GB         │
│  └───────────────────────┬───────────────────────┘             │
│                          │                                      │
│  ┌───────────────────────┴───────────────────────┐             │
│  │           Almacenamiento (SSD/HDD)            │             │
│  │           (~μs - ms)                          │  TB         │
│  └───────────────────────────────────────────────┘             │
│                                                                 │
│  ← Más lento, más barato                                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## Elementos de Almacenamiento Básico

### Flip-Flop

Elemento básico que almacena 1 bit.

```
┌─────────────────────────────────────────────────────────────────┐
│                    FLIP-FLOP D                                  │
│                                                                 │
│  Símbolo:            Tabla de verdad:                          │
│  ┌─────────┐         ┌───────────────────────────┐            │
│  │         │         │  CLK  │  D  │ Q(next)    │            │
│  │  D ───►│Q        │  ─────┼─────┼────────────│            │
│  │         │         │   ↑   │  0  │    0       │            │
│  │ CLK ──►│         │   ↑   │  1  │    1       │            │
│  │         │Q̄        │  otro │  X  │ Q(actual)  │            │
│  └─────────┘         └───────────────────────────┘            │
│                                                                 │
│  • Captura D en flanco de subida de CLK                       │
│  • Mantiene valor hasta próximo flanco                        │
│  • Base de todos los registros                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Latch

Similar al flip-flop pero sensible a nivel, no a flanco.

```
┌─────────────────────────────────────────────────────────────────┐
│                    LATCH D                                      │
│                                                                 │
│  ┌─────────┐         Comportamiento:                           │
│  │         │         ┌──────────────────────────────────┐     │
│  │  D ───►│Q        │  Enable=1: Q sigue a D           │     │
│  │         │         │  Enable=0: Q mantiene valor      │     │
│  │  E ───►│         └──────────────────────────────────┘     │
│  │         │Q̄                                                  │
│  └─────────┘         Problema: Transparente mientras E=1      │
│                      (cambios en D pasan directamente)         │
│                                                                 │
│  Uso: Cuando se necesita transparencia temporal                │
│  En registros de CPU se prefieren flip-flops                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Registro

Conjunto de flip-flops para almacenar múltiples bits.

```
┌─────────────────────────────────────────────────────────────────┐
│                    REGISTRO DE 8 BITS                           │
│                                                                 │
│  D[7:0] ─────────────────────────────────────────────────┐     │
│           ↓     ↓     ↓     ↓     ↓     ↓     ↓     ↓    │     │
│         ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ │     │
│  CLK ──►│D7 │ │D6 │ │D5 │ │D4 │ │D3 │ │D2 │ │D1 │ │D0 │ │     │
│         │ FF│ │ FF│ │ FF│ │ FF│ │ FF│ │ FF│ │ FF│ │ FF│ │     │
│         └─┬─┘ └─┬─┘ └─┬─┘ └─┬─┘ └─┬─┘ └─┬─┘ └─┬─┘ └─┬─┘ │     │
│           ↓     ↓     ↓     ↓     ↓     ↓     ↓     ↓    │     │
│  Q[7:0] ─────────────────────────────────────────────────┘     │
│                                                                 │
│  ARM Cortex-M: Registros de 32-bit (32 flip-flops cada uno)   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tipos de Memoria

### RAM (Random Access Memory)

```
┌─────────────────────────────────────────────────────────────────┐
│                    TIPOS DE RAM                                 │
│                                                                 │
│  ┌─────────────────────────┐  ┌─────────────────────────────┐  │
│  │         SRAM            │  │           DRAM              │  │
│  │   (Static RAM)          │  │       (Dynamic RAM)         │  │
│  ├─────────────────────────┤  ├─────────────────────────────┤  │
│  │ • 6 transistores/bit    │  │ • 1 transistor + capacitor  │  │
│  │ • No requiere refresh   │  │ • Requiere refresh (~64ms)  │  │
│  │ • Más rápida           │  │ • Más lenta                 │  │
│  │ • Más cara             │  │ • Más barata                │  │
│  │ • Menor densidad       │  │ • Mayor densidad            │  │
│  ├─────────────────────────┤  ├─────────────────────────────┤  │
│  │ Uso: Cache, MCU RAM    │  │ Uso: RAM principal (DDR)   │  │
│  │ ESP32: 520KB SRAM      │  │ PC típico: 8-16GB DDR4     │  │
│  │ RP2040: 264KB SRAM     │  │                             │  │
│  └─────────────────────────┘  └─────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### ROM (Read Only Memory)

```
┌─────────────────────────────────────────────────────────────────┐
│                    TIPOS DE ROM                                 │
│                                                                 │
│  Tipo        │ Escritura           │ Borrado        │ Uso      │
│  ────────────┼─────────────────────┼────────────────┼────────  │
│  ROM         │ Fábrica (máscara)   │ No posible     │ Legacy   │
│  PROM        │ Una vez (fusibles)  │ No posible     │ Legacy   │
│  EPROM       │ Eléctrica           │ UV (minutos)   │ Prototipo│
│  EEPROM      │ Eléctrica (byte)    │ Eléctrico      │ Config   │
│  Flash       │ Eléctrica (sector)  │ Eléctrico      │ Código   │
│                                                                 │
│  Flash en MCUs:                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • NOR Flash: Execute-in-place (XIP), lectura rápida   │   │
│  │  • NAND Flash: Almacenamiento masivo, escritura rápida │   │
│  │                                                          │   │
│  │  ESP32: 4-16MB SPI NOR Flash externo                   │   │
│  │  RP2040: 2-16MB QSPI Flash externo                     │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Organización de Memoria en MCUs

### ESP32

```
┌─────────────────────────────────────────────────────────────────┐
│                 ESP32 MEMORY MAP                                │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                    SRAM (520KB)                           │ │
│  │  ┌─────────────────────────────────────────────────────┐ │ │
│  │  │  IRAM (128KB) - Instrucciones, código crítico      │ │ │
│  │  │  • Acceso en 1 ciclo                                │ │ │
│  │  │  • ISR handlers                                     │ │ │
│  │  ├─────────────────────────────────────────────────────┤ │ │
│  │  │  DRAM (328KB) - Datos                               │ │ │
│  │  │  • Variables globales                               │ │ │
│  │  │  • Heap (malloc)                                    │ │ │
│  │  │  • Stack de tareas                                  │ │ │
│  │  └─────────────────────────────────────────────────────┘ │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                  Flash Externa (4-16MB)                   │ │
│  │  ┌─────────────────────────────────────────────────────┐ │ │
│  │  │  Bootloader (0x1000)                               │ │ │
│  │  ├─────────────────────────────────────────────────────┤ │ │
│  │  │  Partition Table (0x8000)                          │ │ │
│  │  ├─────────────────────────────────────────────────────┤ │ │
│  │  │  Application (0x10000+)                            │ │ │
│  │  ├─────────────────────────────────────────────────────┤ │ │
│  │  │  OTA data, NVS, SPIFFS/LittleFS                   │ │ │
│  │  └─────────────────────────────────────────────────────┘ │ │
│  └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### RP2040

```
┌─────────────────────────────────────────────────────────────────┐
│                 RP2040 MEMORY MAP                               │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                    SRAM (264KB)                           │ │
│  │  ┌─────────────────────────────────────────────────────┐ │ │
│  │  │  Bank 0-3: 4x 64KB                                  │ │ │
│  │  │  • Striped para acceso paralelo dual-core          │ │ │
│  │  ├─────────────────────────────────────────────────────┤ │ │
│  │  │  Bank 4-5: 2x 4KB                                   │ │ │
│  │  │  • USB/Core scratch                                │ │ │
│  │  └─────────────────────────────────────────────────────┘ │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                Flash Externa XIP (2-16MB)                 │ │
│  │  ┌─────────────────────────────────────────────────────┐ │ │
│  │  │  0x10000000: Start of flash                        │ │ │
│  │  │  • Execute-in-place (XIP)                          │ │ │
│  │  │  • Cache de 16KB                                   │ │ │
│  │  │  • QSPI 4-bit a hasta 133MHz                       │ │ │
│  │  └─────────────────────────────────────────────────────┘ │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                    ROM Interna (16KB)                     │ │
│  │  • Bootloader USB                                        │ │
│  │  • Funciones de bajo nivel (popcount, sqrt, etc)        │ │
│  └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## Stack y Heap

```
┌─────────────────────────────────────────────────────────────────┐
│                ORGANIZACIÓN STACK/HEAP                          │
│                                                                 │
│  RAM:                                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Dirección alta                                         │   │
│  │  ┌───────────────────────────────────────────────────┐ │   │
│  │  │              STACK                                │ │   │
│  │  │  ← Crece hacia abajo                             │ │   │
│  │  │  • Variables locales                             │ │   │
│  │  │  • Direcciones de retorno                        │ │   │
│  │  │  • Registros salvados                            │ │   │
│  │  │                    ↓                             │ │   │
│  │  │  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─  │ │   │
│  │  │              (espacio libre)                     │ │   │
│  │  │  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─  │ │   │
│  │  │                    ↑                             │ │   │
│  │  │  ← Crece hacia arriba                           │ │   │
│  │  │              HEAP                                │ │   │
│  │  │  • Memoria dinámica (malloc)                    │ │   │
│  │  ├───────────────────────────────────────────────────┤ │   │
│  │  │              .bss (variables no inicializadas)   │ │   │
│  │  ├───────────────────────────────────────────────────┤ │   │
│  │  │              .data (variables inicializadas)     │ │   │
│  │  └───────────────────────────────────────────────────┘ │   │
│  │  Dirección baja                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ¡Peligro! Si stack y heap colisionan → crash                 │
│  En MCUs: Tamaño de stack fijo por tarea (FreeRTOS)           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cache

Solo en procesadores más potentes (Cortex-A, no en Cortex-M0+).

```
┌─────────────────────────────────────────────────────────────────┐
│                    CACHE BÁSICA                                 │
│                                                                 │
│  CPU ─────► Cache ─────► RAM                                   │
│             │                                                   │
│        ┌────┴────┐                                             │
│        │Hit/Miss │                                             │
│        └────┬────┘                                             │
│             │                                                   │
│   Hit: Dato en cache → Rápido (~2-4 ciclos)                   │
│   Miss: Ir a RAM → Lento (~100+ ciclos)                       │
│                                                                 │
│  Cortex-M3 (STM32F103):                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Sin cache interna                                      │   │
│  │  Flash con prefetch buffer (64-bit)                    │   │
│  │  Acceso zero-wait-state hasta 24MHz                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Cortex-M0+ (RP2040):                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Sin cache interna                                      │   │
│  │  XIP cache de 16KB para Flash                          │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Endianness

Orden de bytes en memoria.

```
┌─────────────────────────────────────────────────────────────────┐
│                    ENDIANNESS                                   │
│                                                                 │
│  Valor: 0x12345678 (32-bit)                                    │
│                                                                 │
│  Little-Endian (ARM, x86):                                     │
│  ┌────────────────────────────────────────────────┐            │
│  │  Dirección:  0x00   0x01   0x02   0x03        │            │
│  │  Contenido:  0x78   0x56   0x34   0x12        │            │
│  │              (LSB)                    (MSB)    │            │
│  └────────────────────────────────────────────────┘            │
│  Byte menos significativo primero                              │
│                                                                 │
│  Big-Endian (Network, algunos MCUs antiguos):                  │
│  ┌────────────────────────────────────────────────┐            │
│  │  Dirección:  0x00   0x01   0x02   0x03        │            │
│  │  Contenido:  0x12   0x34   0x56   0x78        │            │
│  │              (MSB)                    (LSB)    │            │
│  └────────────────────────────────────────────────┘            │
│  Byte más significativo primero                                │
│                                                                 │
│  ARM Cortex-M: Little-endian (por defecto)                    │
│  ESP32 (Xtensa): Little-endian                                 │
│  Network protocols (TCP/IP): Big-endian                        │
└─────────────────────────────────────────────────────────────────┘
```

---

[← Organización del Computador](Organizacion-Computador) | [Home](Home) | [Arquitectura de Buses →](Arquitectura-Buses)
