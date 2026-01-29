# Microcontroladores y Microprocesadores

**Academia Politécnica Militar - Verano 2026**

Curso de arquitectura de computadores enfocado en la comprensión profunda de microprocesadores y microcontroladores, desde los fundamentos teóricos hasta la implementación práctica en plataformas modernas.

---

## Objetivos del Curso

1. **Comprender** la arquitectura interna de microprocesadores y microcontroladores
2. **Analizar** las diferencias entre arquitecturas Von-Neumann y Harvard
3. **Comparar** paradigmas RISC vs CISC y su evolución histórica
4. **Aplicar** conocimientos en plataformas embebidas modernas basadas en ARM

---

## Contenido

### Bases Matemáticas y Digitales

| Módulo | Tema | Descripción |
|--------|------|-------------|
| 1 | [Sistemas Numéricos](Sistemas-Numericos) | Binario, hexadecimal, aritmética binaria, complemento a 2 |
| 2 | [Álgebra de Boole](Algebra-Boole) | Postulados, propiedades, leyes de De Morgan |
| 3 | [Lógica Digital](Logica-Digital) | Compuertas lógicas, familias TTL/CMOS, tiempos |

### Arquitectura del Computador

| Módulo | Tema | Descripción |
|--------|------|-------------|
| 4 | [Arquitecturas CPU](Arquitecturas-CPU) | Von-Neumann vs Harvard, MCU vs MPU |
| 5 | [Organización del Computador](Organizacion-Computador) | CPU, ALU, Registros, Unidad de Control |
| 6 | [Sistemas de Memoria](Sistemas-Memoria) | Flip-flops, latches, memoria de programa y datos |
| 7 | [Arquitectura de Buses](Arquitectura-Buses) | Bus de direcciones, datos y control |

### Arquitecturas de Procesadores

| Módulo | Tema | Descripción |
|--------|------|-------------|
| 8 | [RISC vs CISC](RISC-vs-CISC) | Comparación de paradigmas, evolución histórica |
| 9 | [Intel Legacy](Intel-Legacy) | 8085, 8086/8088, evolución x86 |
| 10 | [Arquitectura ARM](Arquitectura-ARM) | Cortex-M, Cortex-A, ecosistema ARM |

### Plataformas Modernas

| Plataforma | Arquitectura | Núcleo |
|------------|--------------|--------|
| [ESP32](ESP32-Xtensa) | Xtensa LX6/LX7 | Dual-core 240MHz |
| [Raspberry Pi Pico](RPi-Pico-RP2040) | ARM Cortex-M0+ | Dual-core 133MHz |
| [STM32F103C8T6](STM32F103C8T6) | ARM Cortex-M3 | 72MHz, 64KB Flash |

### Laboratorios

| Lab | Tema | Plataforma |
|-----|------|------------|
| [Lab 1](Lab-01-GPIO) | GPIO y control básico | Todas |
| [Lab 2](Lab-02-PWM) | PWM y control de motores | ESP32, Pico |
| [Lab 3](Lab-03-Sensores) | Interfaz con sensores | Todas |
| [Lab 4](Lab-04-Comunicaciones) | UART, I2C, SPI | Todas |
| [Lab 5](Lab-05-Proyecto) | Proyecto integrador | A elección |

---

## MCU vs MPU: Conceptos Fundamentales

### Microcontrolador (MCU)
Sistema completo en un chip que integra:
- **CPU** - Unidad de procesamiento
- **Memoria** - RAM y Flash integradas
- **Periféricos** - GPIO, ADC, PWM, timers, UART, I2C, SPI

```
┌─────────────────────────────────────────┐
│              MICROCONTROLADOR           │
│  ┌─────┐  ┌─────┐  ┌──────────────┐    │
│  │ CPU │  │ RAM │  │    Flash     │    │
│  └──┬──┘  └──┬──┘  └──────┬───────┘    │
│     └────────┴────────────┘            │
│              Bus Interno               │
│     ┌────────┴────────────┐            │
│  ┌──┴──┐ ┌──┴──┐ ┌──┴──┐ ┌──┴──┐      │
│  │GPIO │ │Timer│ │ ADC │ │UART │      │
│  └─────┘ └─────┘ └─────┘ └─────┘      │
└─────────────────────────────────────────┘
```

**Ejemplos**: ESP32, STM32, RP2040, ATmega328

### Microprocesador (MPU)
Solo la unidad de procesamiento, requiere componentes externos:

```
┌─────────────────────────────────────────────────────────────┐
│                    SISTEMA CON MPU                          │
│                                                             │
│  ┌─────────┐    Bus Externo    ┌─────────┐  ┌─────────┐   │
│  │   MPU   │◄──────────────────►│  RAM    │  │  ROM    │   │
│  │  (CPU)  │                    │ Externa │  │ Externa │   │
│  └────┬────┘                    └─────────┘  └─────────┘   │
│       │                                                     │
│       │         ┌──────────────────────────────────┐       │
│       └─────────►│  Chipset / Controladores I/O   │       │
│                 └──────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

**Ejemplos**: Intel Core, AMD Ryzen, ARM Cortex-A (en SoCs como Raspberry Pi 4)

---

## Evaluación

| Componente | Porcentaje |
|------------|------------|
| Examen Parcial 1 | 30% |
| Examen Parcial 2 | 30% |
| Proyecto Final | 40% |

**[Ver Syllabus Completo](Syllabus)** - Calendario, rúbricas y requisitos del proyecto

---

## Recursos

- [Componentes Electrónicos](Componentes)
- [Herramientas de Desarrollo](Herramientas)
- [Referencias y Bibliografía](Referencias)

---

**Instructor**: Academia Politécnica Militar
**Período**: Verano 2026
