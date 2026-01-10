# Orange Pi Zero 2 y Cortex-A53

## Orange Pi Zero 2: Microprocesador con Linux

A diferencia de ESP32 y RP2040 (microcontroladores), el Orange Pi Zero 2 es un **microprocesador** que ejecuta Linux completo.

---

## Allwinner H616 SoC

```
┌─────────────────────────────────────────────────────────────────┐
│                    ALLWINNER H616 SoC                           │
│                                                                 │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌───────────┐ │
│  │ Cortex-A53  │ │ Cortex-A53  │ │ Cortex-A53  │ │Cortex-A53 │ │
│  │   Core 0    │ │   Core 1    │ │   Core 2    │ │  Core 3   │ │
│  │  1.5 GHz    │ │  1.5 GHz    │ │  1.5 GHz    │ │ 1.5 GHz   │ │
│  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ └─────┬─────┘ │
│         └───────────────┴───────────────┴───────────────┘       │
│                              │                                   │
│                    ┌─────────┴─────────┐                        │
│                    │    L2 Cache       │  512KB compartida      │
│                    │    (Shared)       │                        │
│                    └─────────┬─────────┘                        │
│                              │                                   │
│         ┌────────────────────┼────────────────────┐             │
│         │                    │                    │             │
│  ┌──────┴──────┐    ┌────────┴────────┐   ┌──────┴──────┐      │
│  │    Mali     │    │   Memory        │   │   Video     │      │
│  │   G31 MP2   │    │  Controller     │   │  Engine     │      │
│  │   (GPU)     │    │  DDR3/DDR4      │   │  4K H.265   │      │
│  └─────────────┘    └─────────────────┘   └─────────────┘      │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Periféricos                            │   │
│  │  HDMI 2.0 | Ethernet | USB 2.0 | GPIO | UART | I2C     │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cortex-A53 en Detalle

```
┌─────────────────────────────────────────────────────────────────┐
│                    CORTEX-A53 CORE                              │
│                    (ARMv8-A 64-bit)                            │
│                                                                 │
│  Pipeline de 8 etapas:                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Fetch 1     │  5. Decode/Rename                     │   │
│  │  2. Fetch 2     │  6. Issue                             │   │
│  │  3. Fetch 3     │  7. Execute/Memory                    │   │
│  │  4. Fetch 4     │  8. Writeback                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Características:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • In-order dual-issue (hasta 2 instr/ciclo)           │   │
│  │  • 64-bit registers (X0-X30)                           │   │
│  │  • NEON SIMD 128-bit                                   │   │
│  │  • Crypto extensions (AES, SHA)                        │   │
│  │  • VFPv4 floating point                                │   │
│  │  • Virtualización (EL2)                                │   │
│  │  • TrustZone security                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Modos de ejecución (Exception Levels):                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  EL0: User applications                                 │   │
│  │  EL1: OS kernel (Linux)                                │   │
│  │  EL2: Hypervisor (virtualización)                      │   │
│  │  EL3: Secure monitor (TrustZone)                       │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## MCU vs MPU: Diferencia Práctica

```
┌─────────────────────────────────────────────────────────────────┐
│              MICROCONTROLADOR (ESP32, RP2040)                   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Tu código                                              │   │
│  │     │                                                   │   │
│  │     ▼                                                   │   │
│  │  [Tu programa en Flash]                                 │   │
│  │     │                                                   │   │
│  │     ▼                                                   │   │
│  │  Hardware (GPIO, ADC, etc.) ← Acceso DIRECTO           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  • Bare-metal o RTOS simple                                    │
│  • Arranque en microsegundos                                   │
│  • Control total del hardware                                  │
│  • Sin protección de memoria entre tareas                      │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│              MICROPROCESADOR (Orange Pi)                        │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Tu código (espacio usuario)                            │   │
│  │     │                                                   │   │
│  │     ▼ syscall                                          │   │
│  │  [Linux Kernel] ← Abstracción                          │   │
│  │     │                                                   │   │
│  │     ▼ drivers                                          │   │
│  │  Hardware (GPIO, etc.) ← Acceso INDIRECTO              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  • Linux completo                                              │
│  • Arranque en segundos                                        │
│  • Memoria virtual, protección                                 │
│  • Multitarea real, aislamiento de procesos                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Orange Pi Zero 2: Especificaciones

| Componente | Especificación |
|------------|----------------|
| **SoC** | Allwinner H616 |
| **CPU** | Quad-core Cortex-A53 @ 1.5GHz |
| **GPU** | Mali G31 MP2 |
| **RAM** | 512MB / 1GB DDR3 |
| **Almacenamiento** | MicroSD, 16MB SPI Flash |
| **WiFi** | 802.11 a/b/g/n/ac |
| **Bluetooth** | 5.0 |
| **Ethernet** | Gigabit |
| **Video** | HDMI 2.0a (4K@60fps) |
| **USB** | 3x USB 2.0, 1x USB-C (power) |
| **GPIO** | 26 pines (compatible RPi) |

---

## GPIO en Linux

A diferencia de MCUs, el acceso a GPIO en Linux es mediante el sistema de archivos o librerías:

### Método 1: sysfs (deprecado pero simple)

```bash
# Exportar GPIO (ej: GPIO 17)
echo 17 > /sys/class/gpio/export

# Configurar como salida
echo out > /sys/class/gpio/gpio17/direction

# Escribir valor
echo 1 > /sys/class/gpio/gpio17/value
echo 0 > /sys/class/gpio/gpio17/value

# Leer valor (si es entrada)
cat /sys/class/gpio/gpio17/value
```

### Método 2: libgpiod (recomendado)

```c
#include <gpiod.h>

int main(void) {
    struct gpiod_chip *chip;
    struct gpiod_line *line;

    // Abrir chip GPIO
    chip = gpiod_chip_open("/dev/gpiochip0");

    // Obtener línea (GPIO 17)
    line = gpiod_chip_get_line(chip, 17);

    // Configurar como salida
    gpiod_line_request_output(line, "my-app", 0);

    // Toggle LED
    for (int i = 0; i < 10; i++) {
        gpiod_line_set_value(line, 1);
        usleep(500000);
        gpiod_line_set_value(line, 0);
        usleep(500000);
    }

    // Liberar recursos
    gpiod_line_release(line);
    gpiod_chip_close(chip);

    return 0;
}
```

### Método 3: Python (fácil pero lento)

```python
import OPi.GPIO as GPIO
import time

# Usar numeración BOARD (física)
GPIO.setmode(GPIO.BOARD)

# Configurar pin 11 como salida
GPIO.setup(11, GPIO.OUT)

# Blink
for i in range(10):
    GPIO.output(11, GPIO.HIGH)
    time.sleep(0.5)
    GPIO.output(11, GPIO.LOW)
    time.sleep(0.5)

GPIO.cleanup()
```

---

## Latencia: MCU vs MPU

```
┌─────────────────────────────────────────────────────────────────┐
│              LATENCIA DE RESPUESTA A EVENTOS                    │
│                                                                 │
│  MCU (ESP32, RP2040):                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Evento → IRQ Handler → Acción                          │   │
│  │     │                                                   │   │
│  │     └─── ~1-10 μs ──────────────────────────►          │   │
│  │                                                          │   │
│  │  Determinista, predecible, tiempo real                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  MPU con Linux:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Evento → Kernel IRQ → Scheduler → User process → Acción│   │
│  │     │                                                   │   │
│  │     └─── ~100 μs - 10+ ms ────────────────────────►    │   │
│  │                                                          │   │
│  │  Variable, depende de carga del sistema                 │   │
│  │  (Mejor con PREEMPT-RT kernel)                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Para control en tiempo real → MCU                             │
│  Para procesamiento complejo → MPU                             │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cuándo usar cada uno

| Aplicación | MCU | MPU | Por qué |
|------------|-----|-----|---------|
| Control motor tiempo real | ✓ | ✗ | Latencia determinista |
| Servidor web IoT | ✓ | ✓ | Ambos pueden |
| Procesamiento de imagen | ✗ | ✓ | Requiere RAM y CPU |
| Adquisición ADC rápida | ✓ | ✗ | DMA y timing preciso |
| Machine Learning | ✗ | ✓ | Frameworks complejos |
| Sensor simple | ✓ | ✗ | Overkill usar Linux |
| Gateway IoT | ✗ | ✓ | Networking complejo |
| Interfaz humana básica | ✓ | ✗ | Bajo consumo |
| Interfaz gráfica rica | ✗ | ✓ | GPU y framebuffer |

---

## Sistema Operativo

### Imágenes disponibles para Orange Pi Zero 2

| OS | Descripción | Uso |
|----|-------------|-----|
| **Armbian** | Debian/Ubuntu optimizado | Recomendado |
| Orange Pi OS | Oficial, basado en Arch | Alternativa |
| Debian | Mainline | Producción |
| Ubuntu | Server/Desktop | Desarrollo |
| Android | TV | Multimedia |

### Instalación básica Armbian

```bash
# Descargar imagen desde armbian.com
# Escribir a SD card
dd if=Armbian_*.img of=/dev/sdX bs=1M status=progress

# Primer boot: usuario root, password 1234
# Configuración inicial guiada
```

---

## Comunicación UART

```
┌─────────────────────────────────────────────────────────────────┐
│                 UART EN ORANGE PI                               │
│                                                                 │
│  Device files:                                                  │
│  • /dev/ttyS0 - UART0 (debug console, 115200)                  │
│  • /dev/ttyS1 - UART1 (disponible en GPIO)                     │
│  • /dev/ttyS2 - UART2                                          │
│                                                                 │
│  Ejemplo Python:                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  import serial                                          │   │
│  │                                                          │   │
│  │  ser = serial.Serial('/dev/ttyS1', 9600, timeout=1)     │   │
│  │  ser.write(b'Hello from Orange Pi\n')                   │   │
│  │  data = ser.readline()                                   │   │
│  │  ser.close()                                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Ejemplo con ESP32:                                             │
│  Orange Pi (ttyS1) ←────UART────→ ESP32 (GPIO16/17)           │
│                                                                 │
│  Conexión:                                                      │
│  Orange Pi TX  ──────→  ESP32 RX                              │
│  Orange Pi RX  ◄──────  ESP32 TX                              │
│  GND           ──────── GND                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Arquitectura de Sistema Completo

```
┌─────────────────────────────────────────────────────────────────┐
│              SISTEMA HÍBRIDO (Proyecto Final)                   │
│                                                                 │
│  ┌───────────────────┐                                         │
│  │   Orange Pi       │     ┌──────────────────────────────┐   │
│  │   (Cortex-A53)    │     │         Nube / Internet      │   │
│  │                   │     └────────────┬─────────────────┘   │
│  │  • Dashboard web  │                  │                      │
│  │  • Base de datos  │◄─── WiFi/Eth ────┘                     │
│  │  • ML inference   │                                         │
│  │  • Logging        │                                         │
│  └─────────┬─────────┘                                         │
│            │ UART/I2C/SPI                                      │
│  ┌─────────┴─────────┐                                         │
│  │   ESP32 / Pico    │                                         │
│  │  (Microcontroller)│                                         │
│  │                   │                                         │
│  │  • Sensores       │                                         │
│  │  • Actuadores     │                                         │
│  │  • Control motor  │                                         │
│  │  • Tiempo real    │                                         │
│  └───────────────────┘                                         │
│                                                                 │
│  Cada componente hace lo que mejor sabe:                       │
│  • MPU: procesamiento, networking, UI                          │
│  • MCU: interfaz hardware, tiempo real                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## Comparación Final

| Aspecto | ESP32 | RP2040 | Orange Pi |
|---------|-------|--------|-----------|
| **Tipo** | MCU | MCU | MPU |
| **Núcleo** | Xtensa LX6 | Cortex-M0+ | Cortex-A53 |
| **Bits** | 32 | 32 | 64 |
| **Freq** | 240 MHz | 133 MHz | 1.5 GHz |
| **RAM** | 520 KB | 264 KB | 512MB-1GB |
| **OS** | FreeRTOS/bare | bare/RTOS | Linux |
| **Boot** | ~500 ms | ~10 ms | ~30 s |
| **Latencia** | μs | μs | ms |
| **WiFi** | Sí | Pico W | Sí |
| **Consumo** | mW | mW | W |
| **Costo** | ~$3 | ~$1-4 | ~$15-25 |

---

[← Raspberry Pi Pico](RPi-Pico-RP2040) | [Home](Home) | [Lab 1: GPIO →](Lab-01-GPIO)
