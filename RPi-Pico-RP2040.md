# Raspberry Pi Pico y RP2040

## RP2040: Microcontrolador ARM de Raspberry Pi

El RP2040 es el primer microcontrolador diseñado por Raspberry Pi, usando núcleos ARM Cortex-M0+.

---

## Arquitectura RP2040

```
┌─────────────────────────────────────────────────────────────────┐
│                         RP2040                                  │
│                                                                 │
│  ┌─────────────┐   ┌─────────────┐                            │
│  │ Cortex-M0+  │   │ Cortex-M0+  │   Dual Core @ 133MHz       │
│  │   Core 0    │   │   Core 1    │   (overclock hasta 250MHz) │
│  └──────┬──────┘   └──────┬──────┘                            │
│         │                 │                                     │
│         └────────┬────────┘                                     │
│                  │                                              │
│         ┌────────┴────────┐                                    │
│         │    AHB-Lite     │   Bus Matrix                       │
│         │   Bus Fabric    │                                    │
│         └────────┬────────┘                                    │
│    ┌─────────────┼─────────────────────────┐                   │
│    │             │                         │                   │
│  ┌─┴───┐   ┌─────┴─────┐   ┌───────────────┴───────────────┐  │
│  │SRAM │   │  Flash    │   │        Periféricos            │  │
│  │264KB│   │  XIP      │   │                               │  │
│  │     │   │(2-16MB)   │   │  GPIO, PIO, PWM, ADC, UART   │  │
│  │6 banks│  │          │   │  SPI, I2C, USB, Timer, RTC   │  │
│  └──────┘   └──────────┘   └───────────────────────────────┘  │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    PIO (x2)                              │   │
│  │        Programmable I/O State Machines                   │   │
│  │        4 state machines cada uno                         │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cortex-M0+ en Detalle

El núcleo más eficiente de la familia Cortex-M:

```
┌─────────────────────────────────────────────────────────────────┐
│                    CORTEX-M0+ CORE                              │
│                                                                 │
│  Características:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • ARMv6-M architecture                                 │   │
│  │  • 2-stage pipeline (Fetch + Execute)                  │   │
│  │  • Thumb/Thumb-2 subset                                 │   │
│  │  • 0.9 DMIPS/MHz                                       │   │
│  │  • 12 cycle interrupt latency                          │   │
│  │  • Single-cycle I/O port (GPIO fast)                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Pipeline de 2 etapas:                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  Ciclo 1    Ciclo 2    Ciclo 3    Ciclo 4               │   │
│  │  ┌──────┐  ┌──────┐                                     │   │
│  │  │Fetch │  │Exec  │                    ← Instr 1        │   │
│  │  └──────┘  └──────┘                                     │   │
│  │           ┌──────┐  ┌──────┐                            │   │
│  │           │Fetch │  │Exec  │           ← Instr 2        │   │
│  │           └──────┘  └──────┘                            │   │
│  │                    ┌──────┐  ┌──────┐                   │   │
│  │                    │Fetch │  │Exec  │  ← Instr 3        │   │
│  │                    └──────┘  └──────┘                   │   │
│  │                                                          │   │
│  │  Ventaja: Mínima latencia de interrupción               │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Organización de Memoria

```
┌─────────────────────────────────────────────────────────────────┐
│                  MAPA DE MEMORIA RP2040                         │
│                                                                 │
│  0xFFFFFFFF ┌───────────────────────────────┐                  │
│             │     Cortex-M0+ internals      │                  │
│  0xE0000000 ├───────────────────────────────┤                  │
│             │     (Sin usar)                │                  │
│  0x50000000 ├───────────────────────────────┤                  │
│             │    Periféricos SIO            │ Single-cycle IO  │
│  0x40000000 ├───────────────────────────────┤                  │
│             │    APB Peripherals            │ GPIO, UART, etc  │
│  0x20000000 ├───────────────────────────────┤                  │
│             │         SRAM                  │                  │
│             │    Bank 0: 64KB (0x20000000)  │                  │
│             │    Bank 1: 64KB (0x20010000)  │                  │
│             │    Bank 2: 64KB (0x20020000)  │                  │
│             │    Bank 3: 64KB (0x20030000)  │                  │
│             │    Bank 4: 4KB  (striped)     │                  │
│             │    Bank 5: 4KB  (striped)     │                  │
│  0x10000000 ├───────────────────────────────┤                  │
│             │    XIP (Flash mapped)         │ Execute-in-place │
│  0x00000000 ├───────────────────────────────┤                  │
│             │    ROM (16KB)                 │ Bootloader       │
│             └───────────────────────────────┘                  │
│                                                                 │
│  SRAM striped: acceso paralelo desde ambos cores              │
│  Sin colisiones si cada core usa banco diferente              │
└─────────────────────────────────────────────────────────────────┘
```

---

## PIO: Programmable I/O

La característica más innovadora del RP2040:

```
┌─────────────────────────────────────────────────────────────────┐
│                    PIO (Programmable I/O)                       │
│                                                                 │
│  2 bloques PIO, cada uno con:                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • 4 State Machines independientes                      │   │
│  │  • 32 instrucciones de memoria compartida              │   │
│  │  • 2 registros de 32-bit por SM (X, Y)                │   │
│  │  • FIFO TX/RX (4 words cada uno)                       │   │
│  │  • Clock divider fraccional                            │   │
│  │  • Acceso directo a GPIOs                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Instrucciones PIO (solo 9):                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  JMP   - Salto condicional/incondicional                │  │
│  │  WAIT  - Esperar condición en GPIO/IRQ                  │  │
│  │  IN    - Shift datos hacia ISR                          │  │
│  │  OUT   - Shift datos desde OSR                          │  │
│  │  PUSH  - Enviar ISR a FIFO RX                           │  │
│  │  PULL  - Recibir de FIFO TX a OSR                       │  │
│  │  MOV   - Mover datos entre registros                    │  │
│  │  IRQ   - Set/clear/wait en IRQ flags                    │  │
│  │  SET   - Escribir valor inmediato                       │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Casos de uso:                                                  │
│  • Protocolos no estándar (WS2812B, DMX512)                   │
│  • Interfaces de alta velocidad                                │
│  • Emulación de periféricos (VGA, audio I2S)                  │
│  • Protocolos de sensores específicos                          │
└─────────────────────────────────────────────────────────────────┘
```

### Ejemplo PIO: WS2812B (NeoPixel)

```c
// Programa PIO para WS2812B
.program ws2812
.side_set 1

.wrap_target
bitloop:
    out x, 1       side 0 [T3 - 1]  ; Shift 1 bit, keep low T3 cycles
    jmp !x do_zero side 1 [T1 - 1]  ; If 0, jump to do_zero, set high T1
do_one:
    jmp  bitloop   side 1 [T2 - 1]  ; Stay high T2 more, loop back
do_zero:
    nop            side 0 [T2 - 1]  ; Low T2 cycles, fall through to loop
.wrap
```

---

## GPIO y Single-Cycle IO

```
┌─────────────────────────────────────────────────────────────────┐
│                    RP2040 GPIO                                  │
│                                                                 │
│  30 GPIOs (GPIO0-GPIO29), cada uno puede ser:                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • SIO (Software IO) - control directo                  │   │
│  │  • PIO0 o PIO1                                          │   │
│  │  • SPI, UART, I2C, PWM                                  │   │
│  │  • USB                                                   │   │
│  │  • Clock input/output                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Single-Cycle IO (SIO):                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Registros en 0xD0000000:                               │   │
│  │  • GPIO_OUT: Valor de salida                            │   │
│  │  • GPIO_OUT_SET: Set bits                               │   │
│  │  • GPIO_OUT_CLR: Clear bits                             │   │
│  │  • GPIO_OUT_XOR: Toggle bits                            │   │
│  │  • GPIO_OE: Output enable                               │   │
│  │  • GPIO_IN: Valor de entrada                            │   │
│  │                                                          │   │
│  │  Acceso en UN CICLO - ideal para bit-banging            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Corriente máxima: 12mA por GPIO (configurable 2,4,8,12mA)    │
│  Slew rate: configurable                                       │
│  Pull-up/down: interno disponible                              │
└─────────────────────────────────────────────────────────────────┘
```

---

## Dual Core Operation

```
┌─────────────────────────────────────────────────────────────────┐
│              RP2040 MULTICORE                                   │
│                                                                 │
│  Arranque:                                                      │
│  1. Core 0 arranca primero                                     │
│  2. Core 1 en sleep hasta que Core 0 lo despierte              │
│                                                                 │
│  Sincronización:                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Spinlocks (32 disponibles):                            │   │
│  │  spin_lock_t *lock = spin_lock_init(SPINLOCK_ID);       │   │
│  │  spin_lock_blocking(lock);                              │   │
│  │  // ... sección crítica ...                             │   │
│  │  spin_unlock(lock);                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  FIFOs Inter-core (hardware):                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // Core 0 envía                                        │   │
│  │  multicore_fifo_push_blocking(data);                    │   │
│  │                                                          │   │
│  │  // Core 1 recibe                                       │   │
│  │  uint32_t data = multicore_fifo_pop_blocking();         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Cada FIFO: 8 words de profundidad                            │
└─────────────────────────────────────────────────────────────────┘
```

### Ejemplo Multicore

```c
#include "pico/stdlib.h"
#include "pico/multicore.h"

// Función que ejecuta Core 1
void core1_entry() {
    while (1) {
        // Esperar mensaje de Core 0
        uint32_t cmd = multicore_fifo_pop_blocking();

        // Procesar y responder
        uint32_t result = cmd * 2;
        multicore_fifo_push_blocking(result);
    }
}

int main() {
    stdio_init_all();

    // Lanzar Core 1
    multicore_launch_core1(core1_entry);

    while (1) {
        // Enviar trabajo a Core 1
        multicore_fifo_push_blocking(42);

        // Esperar resultado
        uint32_t result = multicore_fifo_pop_blocking();
        printf("Result: %d\n", result);

        sleep_ms(1000);
    }
}
```

---

## PWM

```
┌─────────────────────────────────────────────────────────────────┐
│                    RP2040 PWM                                   │
│                                                                 │
│  8 slices, cada uno con 2 canales (A y B)                      │
│  = 16 canales PWM total                                         │
│                                                                 │
│  Asignación GPIO → Slice:                                      │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  GPIO 0, 1   → Slice 0 (A, B)                         │    │
│  │  GPIO 2, 3   → Slice 1 (A, B)                         │    │
│  │  GPIO 4, 5   → Slice 2 (A, B)                         │    │
│  │  ...                                                   │    │
│  │  GPIO 14, 15 → Slice 7 (A, B)                         │    │
│  │  GPIO 16-29  → repite patrón                          │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                 │
│  Fórmula: PWM freq = sysclk / (divider * (wrap + 1))          │
│                                                                 │
│  Ejemplo 1kHz @ 125MHz sysclk:                                 │
│  wrap = 124, divider = 1000 → 125MHz / (1000 * 125) = 1kHz    │
└─────────────────────────────────────────────────────────────────┘
```

---

## SDK y Herramientas

| Aspecto | Pico SDK | MicroPython |
|---------|----------|-------------|
| **Lenguaje** | C/C++ | Python |
| **Performance** | Máxima | ~100x más lento |
| **Control HW** | Completo | Abstraído |
| **PIO** | Programable | Wrappers |
| **Debug** | SWD/JTAG | Print |
| **Uso** | Producción | Prototipo |

Para el curso usaremos **Pico SDK** (C) para entender la arquitectura.

---

## Comparación con ESP32

| Aspecto | RP2040 | ESP32 |
|---------|--------|-------|
| **Núcleo** | ARM Cortex-M0+ | Xtensa LX6 |
| **Cores** | 2 @ 133MHz | 2 @ 240MHz |
| **RAM** | 264KB | 520KB |
| **Flash** | Externa 2-16MB | Externa 4-16MB |
| **WiFi/BT** | No | Sí |
| **Unique** | PIO | WiFi integrado |
| **ADC** | 12-bit, 4 chan | 12-bit, 18 chan |
| **USB** | Host/Device | OTG |
| **Precio** | ~$1 USD | ~$3 USD |
| **Documentación** | Excelente | Buena |

---

## Raspberry Pi Pico W / Pico 2

| Modelo | Núcleo | WiFi/BT | Notas |
|--------|--------|---------|-------|
| Pico | RP2040 (M0+) | No | Original |
| **Pico W** | RP2040 (M0+) | CYW43439 | WiFi 4 + BLE |
| **Pico 2** | RP2350 (M33) | No | Nuevo, ARMv8-M |
| Pico 2 W | RP2350 (M33) | Sí | Coming soon |

El Pico 2 usa **Cortex-M33** con TrustZone - más potente y seguro.

---

[← ESP32](ESP32-Xtensa) | [Home](Home) | [Orange Pi Zero 2 →](Orange-Pi-Zero2)
