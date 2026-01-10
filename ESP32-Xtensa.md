# ESP32 y Arquitectura Xtensa

## Espressif ESP32: El Microcontrolador WiFi

El ESP32 de Espressif usa núcleos Xtensa LX6, una arquitectura propietaria de Cadence diferente a ARM.

---

## Arquitectura Xtensa

```
┌─────────────────────────────────────────────────────────────────┐
│                    XTENSA LX6 ARCHITECTURE                      │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                     Características                      │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │  • RISC de 32-bit configurable                          │   │
│  │  • Pipeline de 5 etapas                                 │   │
│  │  • 64 registros de propósito general (AR0-AR63)         │   │
│  │  • Ventanas de registros rotativas                      │   │
│  │  • Licenciable y configurable por Espressif             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Pipeline:                                                      │
│  ┌─────┬─────┬─────┬─────┬─────┐                              │
│  │Fetch│Decode│ Reg │ Exec│Write│                              │
│  │     │      │ Read│     │Back │                              │
│  └─────┴─────┴─────┴─────┴─────┘                              │
│                                                                 │
│  Diferencias con ARM:                                          │
│  • Windowed registers (no push/pop explícito)                  │
│  • DSP instructions integradas                                 │
│  • MAC de 32x32 → 64 bit                                      │
│  • SIMD 128-bit opcional                                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## Familia ESP32

| Variante | Núcleo | WiFi | BLE | Flash | RAM | Notas |
|----------|--------|------|-----|-------|-----|-------|
| **ESP32** | Xtensa LX6 Dual | 802.11 b/g/n | 4.2 | Externa | 520KB | Original |
| ESP32-S2 | Xtensa LX7 Single | 802.11 b/g/n | No | Ext/Int | 320KB | USB OTG |
| **ESP32-S3** | Xtensa LX7 Dual | 802.11 b/g/n | 5.0 | Ext/Int | 512KB | AI accel |
| ESP32-C3 | **RISC-V** | 802.11 b/g/n | 5.0 | Int | 400KB | Sin Xtensa |
| ESP32-C6 | **RISC-V** | WiFi 6 | 5.0 | Int | 512KB | Thread/Zigbee |

**Nota**: ESP32-C3 y C6 usan RISC-V en lugar de Xtensa.

---

## ESP32 Block Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         ESP32                                   │
│                                                                 │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────────────┐   │
│  │  Xtensa     │   │  Xtensa     │   │                     │   │
│  │  LX6 CPU 0  │   │  LX6 CPU 1  │   │    WiFi + BT        │   │
│  │  240 MHz    │   │  240 MHz    │   │    Subsystem        │   │
│  └──────┬──────┘   └──────┬──────┘   └─────────┬───────────┘   │
│         │                 │                     │               │
│         └─────────────────┼─────────────────────┘               │
│                           │                                     │
│                    ┌──────┴──────┐                             │
│                    │ Crossbar    │                             │
│                    │ (AHB Bus)   │                             │
│                    └──────┬──────┘                             │
│         ┌─────────────────┼─────────────────────┐              │
│         │                 │                     │              │
│  ┌──────┴──────┐   ┌──────┴──────┐   ┌─────────┴─────────┐   │
│  │   SRAM      │   │    ROM      │   │   Periféricos     │   │
│  │   520 KB    │   │   448 KB    │   │                   │   │
│  │             │   │   (boot)    │   │  GPIO, SPI, I2C   │   │
│  │  IRAM: 128K │   │             │   │  UART, PWM, ADC   │   │
│  │  DRAM: 328K │   │             │   │  DAC, Touch, RMT  │   │
│  └─────────────┘   └─────────────┘   └───────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Flash Externa                         │   │
│  │                    (4-16 MB SPI)                         │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Organización de Memoria

```
┌─────────────────────────────────────────────────────────────────┐
│               MAPA DE MEMORIA ESP32                             │
│                                                                 │
│  0x3FF00000 ┌───────────────────────────────┐                  │
│             │    Peripheral Registers       │                  │
│  0x3F800000 ├───────────────────────────────┤                  │
│             │    External SRAM (PSRAM)      │ Si equipado      │
│  0x3F400000 ├───────────────────────────────┤                  │
│             │    External Flash (data)      │ Memory-mapped    │
│  0x3F000000 ├───────────────────────────────┤                  │
│             │         ...                   │                  │
│  0x3FFE0000 ├───────────────────────────────┤                  │
│             │    Internal DRAM              │ 328 KB           │
│  0x3FF80000 ├───────────────────────────────┤                  │
│             │    Internal DROM (data ROM)   │ 4 KB             │
│             ├───────────────────────────────┤                  │
│  0x40000000 │    Internal IROM (boot)       │ 448 KB           │
│  0x40070000 ├───────────────────────────────┤                  │
│             │    Internal IRAM              │ 128 KB           │
│  0x400C0000 ├───────────────────────────────┤                  │
│             │    External Flash (code)      │ Memory-mapped    │
│             └───────────────────────────────┘                  │
│                                                                 │
│  Harvard Modificada:                                           │
│  • Buses separados para instrucciones (I) y datos (D)          │
│  • Flash mapeada tanto en espacio I como D                    │
│  • Cache de 32KB para Flash                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Pinout y GPIO

```
┌─────────────────────────────────────────────────────────────────┐
│                    ESP32 GPIO MAP                               │
│                                                                 │
│  GPIO 0-39 (no todos expuestos en módulos)                     │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Input Only (34-39):                                     │  │
│  │  GPIO 34, 35, 36 (VP), 39 (VN)                          │  │
│  │  - Solo entrada, sin pull-up/down interno               │  │
│  │  - ADC1 channels                                         │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Strapping Pins (cuidado en boot):                       │  │
│  │  GPIO 0  - Boot mode (HIGH=normal, LOW=download)        │  │
│  │  GPIO 2  - Must be LOW or floating for download         │  │
│  │  GPIO 12 - Flash voltage (default 3.3V)                 │  │
│  │  GPIO 15 - Silences boot messages if LOW                │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Funciones especiales:                                   │  │
│  │  GPIO 1, 3   - UART0 TX/RX (USB-Serial)                 │  │
│  │  GPIO 6-11   - Flash SPI (NO USAR)                      │  │
│  │  GPIO 16, 17 - PSRAM (si está equipado)                 │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Corriente máxima por GPIO: 40mA (recomendado 20mA)           │
│  Corriente total chip: 1200mA                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Periféricos

### ADC (Analog to Digital Converter)

| Canal | GPIO | Notas |
|-------|------|-------|
| ADC1_CH0 | GPIO 36 | SVP |
| ADC1_CH3 | GPIO 39 | SVN |
| ADC1_CH4 | GPIO 32 | |
| ADC1_CH5 | GPIO 33 | |
| ADC1_CH6 | GPIO 34 | Input only |
| ADC1_CH7 | GPIO 35 | Input only |
| ADC2_* | Varios | No usar con WiFi activo |

**Resolución**: 12-bit (0-4095)
**Atenuación configurable**: 0dB, 2.5dB, 6dB, 11dB

### PWM (LEDC)

```
┌─────────────────────────────────────────────────────────────────┐
│                    ESP32 LEDC (PWM)                             │
│                                                                 │
│  16 canales independientes (8 high-speed, 8 low-speed)         │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Configuración:                                          │   │
│  │  • Timer: 0-3 (cada grupo)                              │   │
│  │  • Frecuencia: 1 Hz - 40 MHz                           │   │
│  │  • Resolución: 1-16 bits                               │   │
│  │  • Fade automático (hardware)                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Resolución vs Frecuencia:                                     │
│  • 80 MHz / 2^bits = frecuencia máxima                        │
│  • 16-bit → 1.2 kHz máx                                       │
│  • 10-bit → 78 kHz máx                                        │
│  • 8-bit  → 312 kHz máx                                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## Dual Core y FreeRTOS

```
┌─────────────────────────────────────────────────────────────────┐
│                ESP32 DUAL CORE OPERATION                        │
│                                                                 │
│  ┌─────────────────────┐    ┌─────────────────────┐           │
│  │       CPU 0         │    │       CPU 1         │           │
│  │     (PRO_CPU)       │    │     (APP_CPU)       │           │
│  │                     │    │                     │           │
│  │  • WiFi stack       │    │  • Application      │           │
│  │  • BT stack         │    │  • User tasks       │           │
│  │  • System tasks     │    │  • Time-critical    │           │
│  └─────────────────────┘    └─────────────────────┘           │
│                                                                 │
│  FreeRTOS:                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  xTaskCreatePinnedToCore(                               │   │
│  │      task_function,    // Función                       │   │
│  │      "TaskName",       // Nombre                        │   │
│  │      2048,             // Stack size                    │   │
│  │      NULL,             // Parámetros                    │   │
│  │      1,                // Prioridad                     │   │
│  │      &taskHandle,      // Handle                        │   │
│  │      1                 // Core (0 o 1)                  │   │
│  │  );                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  El WiFi y BT pueden saturar CPU0, dejar CPU1 para app        │
└─────────────────────────────────────────────────────────────────┘
```

---

## ESP-IDF vs Arduino

| Aspecto | ESP-IDF | Arduino |
|---------|---------|---------|
| **Nivel** | Bajo nivel, SDK oficial | Abstracción alta |
| **FreeRTOS** | Expuesto completamente | Oculto |
| **Build** | CMake + Ninja | Arduino CLI/IDE |
| **WiFi config** | menuconfig | Código |
| **Partitions** | Control total | Predefinidas |
| **Documentación** | Extensa | Comunidad |
| **Recomendado** | Producción | Prototipo rápido |

Para el curso usaremos **ESP-IDF** para entender la arquitectura real.

---

## Ejemplo: Blink con Arquitectura

```c
// ESP-IDF - Acceso a registros directos
#include "driver/gpio.h"
#include "esp_log.h"

#define LED_GPIO 2

void app_main(void)
{
    // Configuración explícita del GPIO
    gpio_config_t io_conf = {
        .pin_bit_mask = (1ULL << LED_GPIO),
        .mode = GPIO_MODE_OUTPUT,
        .pull_up_en = GPIO_PULLUP_DISABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_DISABLE
    };
    gpio_config(&io_conf);

    // Acceso a nivel de registro (alternativa)
    // GPIO.out_w1ts = (1 << LED_GPIO);  // Set
    // GPIO.out_w1tc = (1 << LED_GPIO);  // Clear

    while (1) {
        gpio_set_level(LED_GPIO, 1);
        vTaskDelay(500 / portTICK_PERIOD_MS);
        gpio_set_level(LED_GPIO, 0);
        vTaskDelay(500 / portTICK_PERIOD_MS);
    }
}
```

---

## Comparación con ARM

| Aspecto | ESP32 (Xtensa) | Cortex-M0+ (RP2040) |
|---------|----------------|---------------------|
| **ISA** | Xtensa (propietario) | ARM Thumb-2 (licenciado) |
| **Registros** | 64 (windowed) | 16 |
| **Pipeline** | 5 etapas | 2 etapas |
| **Frecuencia** | 240 MHz | 133 MHz |
| **WiFi/BT** | Integrado | No |
| **Documentación pública** | Limitada | Completa (ARM) |
| **Toolchain** | GCC Xtensa | ARM GCC |

---

[← Arquitectura ARM](Arquitectura-ARM) | [Home](Home) | [Raspberry Pi Pico →](RPi-Pico-RP2040)
