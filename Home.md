<![CDATA[<div align="center">

# 🖥️ Microcontroladores y Microprocesadores

![MCU-MPU Banner](https://img.shields.io/badge/Academia_Politécnica_Militar-Verano_2026-blue?style=for-the-badge&logo=academia&logoColor=white)

[![ARM](https://img.shields.io/badge/ARM-Cortex_M/A-0091BD?style=flat-square&logo=arm&logoColor=white)](Arquitectura-ARM)
[![ESP32](https://img.shields.io/badge/ESP32-Xtensa-E7352C?style=flat-square&logo=espressif&logoColor=white)](ESP32-Xtensa)
[![Raspberry Pi](https://img.shields.io/badge/RPi_Pico-RP2040-A22846?style=flat-square&logo=raspberrypi&logoColor=white)](RPi-Pico-RP2040)

---

*Curso de arquitectura de computadores enfocado en la comprensión profunda de microprocesadores y microcontroladores, desde los fundamentos teóricos hasta la implementación práctica en plataformas modernas.*

</div>

---

## 🎯 Objetivos del Curso

| | Objetivo |
|:---:|:---|
| 🧠 | **Comprender** la arquitectura interna de microprocesadores y microcontroladores |
| 🔍 | **Analizar** las diferencias entre arquitecturas Von-Neumann y Harvard |
| ⚖️ | **Comparar** paradigmas RISC vs CISC y su evolución histórica |
| 🛠️ | **Aplicar** conocimientos en plataformas embebidas modernas basadas en ARM |

---

## 📚 Contenido del Curso

### 🔢 Bases Matemáticas y Digitales

| Módulo | Tema | Descripción |
|:------:|------|-------------|
| 1️⃣ | [📊 Sistemas Numéricos](Sistemas-Numericos) | Binario, hexadecimal, aritmética binaria, complemento a 2 |
| 2️⃣ | [🔣 Álgebra de Boole](Algebra-Boole) | Postulados, propiedades, leyes de De Morgan |
| 3️⃣ | [⚡ Lógica Digital](Logica-Digital) | Compuertas lógicas, familias TTL/CMOS, tiempos |

### 🏗️ Arquitectura del Computador

| Módulo | Tema | Descripción |
|:------:|------|-------------|
| 4️⃣ | [🧠 Arquitecturas CPU](Arquitecturas-CPU) | Von-Neumann vs Harvard, MCU vs MPU |
| 5️⃣ | [⚙️ Organización del Computador](Organizacion-Computador) | CPU, ALU, Registros, Unidad de Control |
| 6️⃣ | [💾 Sistemas de Memoria](Sistemas-Memoria) | Flip-flops, latches, memoria de programa y datos |
| 7️⃣ | [🚌 Arquitectura de Buses](Arquitectura-Buses) | Bus de direcciones, datos y control |

### 🔬 Arquitecturas de Procesadores

| Módulo | Tema | Descripción |
|:------:|------|-------------|
| 8️⃣ | [⚖️ RISC vs CISC](RISC-vs-CISC) | Comparación de paradigmas, evolución histórica |
| 9️⃣ | [🏛️ Intel Legacy](Intel-Legacy) | 8085, 8086/8088, evolución x86 |
| 🔟 | [💪 Arquitectura ARM](Arquitectura-ARM) | Cortex-M, Cortex-A, ecosistema ARM |

---

## 🛠️ Plataformas de Desarrollo

<table>
<tr>
<td align="center" width="33%">

### 📡 ESP32
[![ESP32](https://img.shields.io/badge/Xtensa_LX6/LX7-Dual_Core_240MHz-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](ESP32-Xtensa)

WiFi + Bluetooth integrado

</td>
<td align="center" width="33%">

### 🍓 RPi Pico
[![Pico](https://img.shields.io/badge/ARM_Cortex_M0+-Dual_Core_133MHz-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)](RPi-Pico-RP2040)

PIO programable

</td>
<td align="center" width="33%">

### 🍊 Orange Pi
[![OPi](https://img.shields.io/badge/ARM_Cortex_A53-Quad_Core_1.5GHz-FF6600?style=for-the-badge&logo=linux&logoColor=white)](Orange-Pi-Zero2)

Linux embebido

</td>
</tr>
</table>

---

## 🧪 Laboratorios Prácticos

| Lab | Tema | Plataforma | Estado |
|:---:|------|:----------:|:------:|
| [🔌 Lab 1](Lab-01-GPIO) | GPIO y control básico | Todas | 🟢 |
| [🌊 Lab 2](Lab-02-PWM) | PWM y control de motores | ESP32, Pico | 🟢 |
| [🌡️ Lab 3](Lab-03-Sensores) | Interfaz con sensores | Todas | 🟡 |
| [📨 Lab 4](Lab-04-Comunicaciones) | UART, I2C, SPI | Todas | 🟡 |
| [🚀 Lab 5](Lab-05-Proyecto) | Proyecto integrador | A elección | 🔴 |

> 🟢 Disponible | 🟡 En desarrollo | 🔴 Próximamente

---

## 🔄 MCU vs MPU: Conceptos Fundamentales

<table>
<tr>
<td width="50%">

### 🎛️ Microcontrolador (MCU)

Sistema **completo en un chip** que integra:
- 🧠 **CPU** - Unidad de procesamiento
- 💾 **Memoria** - RAM y Flash integradas
- 🔌 **Periféricos** - GPIO, ADC, PWM, timers

```
┌─────────────────────────────────┐
│       MICROCONTROLADOR          │
│  ┌─────┐ ┌─────┐ ┌────────┐    │
│  │ CPU │ │ RAM │ │ Flash  │    │
│  └──┬──┘ └──┬──┘ └────┬───┘    │
│     └───────┴─────────┘        │
│          Bus Interno           │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐  │
│  │GPIO│ │PWM │ │ADC │ │UART│  │
│  └────┘ └────┘ └────┘ └────┘  │
└─────────────────────────────────┘
```

**Ejemplos**: ESP32, STM32, RP2040

</td>
<td width="50%">

### 🖥️ Microprocesador (MPU)

Solo la **unidad de procesamiento**, requiere componentes externos:

```
┌─────────────────────────────────┐
│        SISTEMA CON MPU          │
│                                 │
│  ┌─────┐     ┌─────┐ ┌─────┐  │
│  │ MPU │◄───►│ RAM │ │ ROM │  │
│  │(CPU)│     │ Ext │ │ Ext │  │
│  └──┬──┘     └─────┘ └─────┘  │
│     │                          │
│     ▼                          │
│  ┌────────────────────────┐   │
│  │ Chipset / I/O Control  │   │
│  └────────────────────────┘   │
└─────────────────────────────────┘
```

**Ejemplos**: Intel Core, AMD Ryzen, Cortex-A

</td>
</tr>
</table>

---

## 📊 Evaluación

| Componente | Porcentaje | Fecha |
|:-----------|:----------:|:-----:|
| 📝 Examen Parcial 1 | 20% | Semana 3 |
| 📝 Examen Parcial 2 | 20% | Semana 6 |
| 🚀 Proyecto Final | 60% | Semana 8 |

---

## 📚 Recursos Adicionales

| | Recurso | Descripción |
|:---:|:--------|:------------|
| 🔧 | [Componentes](Componentes) | Lista de componentes electrónicos |
| 🛠️ | [Herramientas](Herramientas) | Software y herramientas de desarrollo |
| 📖 | [Referencias](Referencias) | Bibliografía y enlaces útiles |

---

<div align="center">

### 🎓 Academia Politécnica Militar

**Período**: Verano 2026 ☀️

---

```
  ╔═══════════════════════════════════════════════════════╗
  ║  "De los fundamentos teóricos a la práctica real"    ║
  ╚═══════════════════════════════════════════════════════╝
```

![Built with](https://img.shields.io/badge/Built_with-❤️_y_☕-red?style=flat-square)

</div>