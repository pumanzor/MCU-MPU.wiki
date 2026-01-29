# MCU-MPU 2026: Arquitectura de Microcontroladores y Microprocesadores

<div align="center">

**ACADEMIA POLITÉCNICA MILITAR**

**Departamento de Ingeniería y Tecnología**

---

**Período Académico:** Verano 2026

**Modalidad:** Presencial con componente práctico de laboratorio

</div>

---

## Información del Curso

| | |
|---|---|
| **Código** | APM-MCU-2026 |
| **Créditos** | 4 SCT |
| **Horas Totales** | 72 horas (48 teóricas + 24 laboratorio) |
| **Instructor** | Prof. Pablo Umanzor A. |
| **Contacto** | [LinkedIn](https://www.linkedin.com/in/pumanzor/) |
| **Horario** | Por definir |
| **Sala** | Laboratorio de Electrónica |

---

## Descripción del Curso

Este curso proporciona una comprensión profunda de la arquitectura de computadores desde la perspectiva de sistemas embebidos, abarcando desde los fundamentos matemáticos y lógicos hasta la implementación práctica en plataformas modernas basadas en ARM.

El enfoque integra teoría y práctica, permitiendo a los estudiantes no solo comprender cómo funcionan internamente los microprocesadores y microcontroladores, sino también aplicar este conocimiento en el diseño e implementación de soluciones tecnológicas relevantes para el ámbito de defensa.

El curso culmina con un proyecto aplicado donde los estudiantes desarrollarán un sistema embebido que resuelva un problema real en el contexto militar o de su especialidad.

---

## Objetivos de Aprendizaje (Learning Outcomes)

Al completar exitosamente este curso, el estudiante será capaz de:

### Conocimiento y Comprensión
1. **Explicar** los principios fundamentales de sistemas numéricos y álgebra booleana aplicados a sistemas digitales
2. **Describir** las diferencias arquitectónicas entre Von-Neumann y Harvard, y entre MCU y MPU
3. **Analizar** las características de arquitecturas RISC y CISC, con énfasis en ARM Cortex-M

### Aplicación y Análisis
4. **Interpretar** datasheets y manuales de referencia de microcontroladores profesionales
5. **Diseñar** sistemas embebidos utilizando periféricos como GPIO, ADC, PWM, UART, I2C y SPI
6. **Depurar** código y hardware utilizando herramientas profesionales (debuggers, analizadores lógicos)

### Síntesis y Evaluación
7. **Desarrollar** firmware funcional para microcontroladores ARM Cortex-M
8. **Integrar** sensores, actuadores y protocolos de comunicación en un sistema completo
9. **Evaluar** trade-offs de diseño considerando rendimiento, consumo energético y costo

---

## Prerrequisitos

### Obligatorios
- Fundamentos de programación (C/C++ básico)
- Circuitos eléctricos básicos (Ley de Ohm, divisores de voltaje)

### Recomendados
- Experiencia básica con Arduino o plataformas similares
- Conocimientos de electrónica digital básica

---

## Metodología

El curso emplea una metodología de **aprendizaje activo** que combina:

| Componente | Descripción |
|------------|-------------|
| **Clases Magistrales** | Presentación de conceptos teóricos con ejemplos prácticos |
| **Problem Sets** | Ejercicios semanales para reforzar comprensión |
| **Laboratorios** | Sesiones prácticas hands-on con hardware real |
| **Proyecto** | Desarrollo incremental de un sistema embebido completo |
| **Peer Learning** | Discusiones grupales y revisión de código entre pares |

---

## Evaluación

| Componente | Peso | Descripción |
|------------|------|-------------|
| **Examen Parcial 1** | 30% | Módulos 1-5 (Fundamentos y Arquitectura) |
| **Examen Parcial 2** | 30% | Módulos 6-10 (Procesadores y Plataformas) |
| **Proyecto Final** | 40% | Sistema embebido aplicado |

### Escala de Calificación

| Nota | Rango | Descripción |
|------|-------|-------------|
| 7.0 | 95-100% | Sobresaliente |
| 6.0-6.9 | 80-94% | Muy Bueno |
| 5.0-5.9 | 65-79% | Bueno |
| 4.0-4.9 | 50-64% | Suficiente |
| < 4.0 | < 50% | Insuficiente |

**Nota mínima de aprobación:** 4.0

---

## Calendario del Curso

### Semana 1-2: Fundamentos Matemáticos

| Sesión | Tema | Contenido | Laboratorio |
|--------|------|-----------|-------------|
| 1 | [Sistemas Numéricos](Sistemas-Numericos) | Binario, octal, hexadecimal, conversiones | Calculadora de conversiones |
| 2 | Aritmética Binaria | Suma, resta, complemento a 2, overflow | Operaciones en papel y verificación |
| 3 | [Álgebra de Boole](Algebra-Boole) | Postulados, teoremas, leyes de De Morgan | Simplificación de expresiones |
| 4 | [Lógica Digital](Logica-Digital) | Compuertas básicas, tablas de verdad | Simulación de circuitos combinacionales |

**Entregable:** Problem Set 1 - Conversiones y simplificación booleana

---

### Semana 3-4: Arquitectura del Computador

| Sesión | Tema | Contenido | Laboratorio |
|--------|------|-----------|-------------|
| 5 | [Arquitecturas CPU](Arquitecturas-CPU) | Von-Neumann vs Harvard, fetch-decode-execute | Análisis de diagramas de bloques |
| 6 | [Organización del Computador](Organizacion-Computador) | CPU, ALU, registros, unidad de control | Simulador de CPU simple |
| 7 | [Sistemas de Memoria](Sistemas-Memoria) | RAM, ROM, Flash, jerarquía de memoria | Mapa de memoria de MCU |
| 8 | [Arquitectura de Buses](Arquitectura-Buses) | Bus de datos, direcciones, control | Timing diagrams |

**Entregable:** Problem Set 2 - Análisis de arquitectura

---

### Semana 5: Evaluación Parcial 1

| Sesión | Actividad |
|--------|-----------|
| 9 | Repaso y resolución de dudas |
| 10 | **EXAMEN PARCIAL 1** (30%) - Módulos 1-5 |

---

### Semana 6-7: Arquitecturas de Procesadores

| Sesión | Tema | Contenido | Laboratorio |
|--------|------|-----------|-------------|
| 11 | [RISC vs CISC](RISC-vs-CISC) | Filosofías de diseño, comparación histórica | Análisis de instruction sets |
| 12 | [Intel Legacy](Intel-Legacy) | 8085, 8086, evolución x86 | Estudio de caso: compatibilidad hacia atrás |
| 13 | [Arquitectura ARM](Arquitectura-ARM) | Historia, familias Cortex-M/R/A | Comparación de núcleos |
| 14 | ARM Cortex-M en Profundidad | Pipeline, NVIC, modos de operación | Análisis de código assembly |

**Entregable:** Problem Set 3 - Comparación de arquitecturas

---

### Semana 8-9: Plataformas Modernas

| Sesión | Tema | Contenido | Laboratorio |
|--------|------|-----------|-------------|
| 15 | [ESP32 (Xtensa)](ESP32-Xtensa) | Arquitectura dual-core, WiFi/BT | **Lab 1:** [GPIO y Blink](Lab-01-GPIO) |
| 16 | [Raspberry Pi Pico (RP2040)](RPi-Pico-RP2040) | Cortex-M0+, PIO, SDK | **Lab 2:** [PWM y Servos](Lab-02-PWM) |
| 17 | [STM32F103C8T6](STM32F103C8T6) | Cortex-M3, HAL, CubeMX | **Lab 3:** [Sensores Analógicos](Lab-03-Sensores) |
| 18 | Comparación de Plataformas | Trade-offs, selección para proyectos | Benchmark comparativo |

**Entregable:** Informe de laboratorios 1-3

---

### Semana 10: Comunicaciones y Protocolos

| Sesión | Tema | Contenido | Laboratorio |
|--------|------|-----------|-------------|
| 19 | UART y Serial | Protocolo, baudrate, frames | **Lab 4:** [UART con PC](Lab-04-Comunicaciones) |
| 20 | I2C y SPI | Master/slave, direccionamiento, timing | Lab 4 continuación: Sensores I2C |

**Entregable:** Problem Set 4 - Protocolos de comunicación

---

### Semana 11: Evaluación Parcial 2

| Sesión | Actividad |
|--------|-----------|
| 21 | Repaso y resolución de dudas |
| 22 | **EXAMEN PARCIAL 2** (30%) - Módulos 6-10 |

---

### Semana 12-14: Proyecto Final

| Sesión | Actividad |
|--------|-----------|
| 23 | Presentación de propuestas de proyecto |
| 24 | Revisión de diseño (Design Review) |
| 25-28 | Desarrollo guiado con asesorías |
| 29 | Integración y testing |
| 30 | **PRESENTACIÓN FINAL DE PROYECTOS** (40%) |

---

## Proyecto Final: Sistema Embebido Aplicado

### Descripción

El proyecto final consiste en el diseño, implementación y documentación de un **sistema embebido funcional** que resuelva un problema real en el ámbito militar, de defensa, o relacionado con la especialidad del estudiante.

### Objetivos del Proyecto

1. Aplicar los conocimientos teóricos del curso en un sistema real
2. Demostrar competencia en el uso de microcontroladores ARM
3. Integrar múltiples periféricos y protocolos de comunicación
4. Documentar profesionalmente un proyecto de ingeniería

### Requisitos Técnicos Mínimos

| Requisito | Descripción |
|-----------|-------------|
| **Plataforma** | STM32F103C8T6, ESP32, RP2040, u otro MCU ARM aprobado |
| **Entradas** | Mínimo 2 tipos de sensores o interfaces de entrada |
| **Salidas** | Mínimo 2 tipos de actuadores o interfaces de salida |
| **Comunicación** | Al menos 1 protocolo (UART, I2C, SPI, WiFi, etc.) |
| **Firmware** | Código estructurado, comentado y funcional |

### Áreas Temáticas Sugeridas

#### Defensa y Seguridad
- Sistema de monitoreo perimetral con sensores múltiples
- Dispositivo de comunicación de emergencia
- Sistema de tracking GPS para vehículos/personal
- Monitor de condiciones ambientales para equipamiento
- Sistema de alerta temprana (movimiento, temperatura, gases)

#### Logística Militar
- Control de inventario con RFID/NFC
- Monitor de cadena de frío para suministros médicos
- Sistema de gestión de combustible
- Tracker de activos con geolocalización

#### Vehículos y Equipamiento
- Sistema de diagnóstico vehicular (OBD/CAN)
- Monitor de fatiga de materiales (vibración, temperatura)
- Control de iluminación táctica
- Sistema de energía solar portátil con monitoreo

#### Comunicaciones
- Repetidor de señales de emergencia
- Sistema de mensajería offline (LoRa/mesh)
- Interfaz de radio con logging digital
- Beacon de posición para operaciones

#### Medicina y Bienestar
- Monitor de signos vitales portátil
- Sistema de dosificación de medicamentos
- Alerta de hombre caído (fall detection)
- Monitor de hidratación/fatiga

### Entregables del Proyecto

| Entregable | Peso | Descripción |
|------------|------|-------------|
| **Propuesta** | 5% | Documento de 2 páginas con problema, solución y plan |
| **Design Review** | 10% | Esquemático, BOM, diagrama de software |
| **Prototipo** | 15% | Hardware funcional demostrable |
| **Código Fuente** | 5% | Repositorio con código documentado |
| **Presentación** | 5% | Demo en vivo + presentación de 10 minutos |

### Rúbrica de Evaluación del Proyecto

| Criterio | Excelente (100%) | Bueno (75%) | Suficiente (50%) | Insuficiente (<50%) |
|----------|------------------|-------------|------------------|---------------------|
| **Funcionalidad** | Sistema completo y robusto | Funciona con limitaciones menores | Funcionalidad básica | No funciona |
| **Complejidad Técnica** | Integración avanzada de múltiples sistemas | Buen uso de periféricos | Uso básico de hardware | Muy simple |
| **Código** | Limpio, modular, bien documentado | Organizado y funcional | Funciona pero desordenado | Difícil de entender |
| **Documentación** | Profesional y completa | Clara y suficiente | Básica | Incompleta |
| **Presentación** | Clara, demo impecable | Buena explicación | Confusa en partes | Mal preparada |
| **Relevancia** | Aplicación clara y útil | Aplicación identificable | Conexión débil con problema real | Sin aplicación clara |

### Formato de Documentación

```
proyecto-final/
├── README.md              # Descripción general
├── docs/
│   ├── propuesta.pdf      # Propuesta inicial
│   ├── esquematico.pdf    # Diagrama de circuito
│   ├── bom.csv            # Lista de materiales
│   └── manual-usuario.md  # Instrucciones de uso
├── src/
│   ├── main.c             # Código principal
│   ├── drivers/           # Drivers de periféricos
│   └── lib/               # Librerías utilizadas
├── hardware/
│   └── pcb/               # Archivos de PCB (si aplica)
└── media/
    └── fotos/             # Fotos del prototipo
```

---

## Materiales del Curso

### Hardware Requerido

| Item | Cantidad | Uso |
|------|----------|-----|
| STM32F103C8T6 (Blue Pill) | 1 | Plataforma principal |
| ST-Link V2 | 1 | Programador/debugger |
| Breadboard | 1 | Prototipado |
| Cables jumper | 40+ | Conexiones |
| LEDs variados | 10 | Indicadores |
| Resistencias (kit) | 1 | Varios valores |
| Pulsadores | 5 | Entradas digitales |
| Potenciómetro 10K | 2 | Entradas analógicas |

### Hardware Opcional (para proyecto)

| Item | Aplicación |
|------|------------|
| ESP32 DevKit | WiFi/Bluetooth |
| Raspberry Pi Pico | RP2040 |
| Sensores I2C (BME280, MPU6050) | Ambiente, movimiento |
| Display OLED 128x64 | Visualización |
| Módulo GPS | Posicionamiento |
| Módulo LoRa | Comunicación largo alcance |
| Servomotores | Actuación |
| Relés | Control de potencia |

### Software

| Software | Propósito | Licencia |
|----------|-----------|----------|
| STM32CubeIDE | IDE principal | Gratuito |
| STM32CubeMX | Configuración | Gratuito |
| VS Code + PlatformIO | Alternativa | Gratuito |
| Git | Control de versiones | Gratuito |
| KiCad | Diseño PCB (opcional) | Open Source |

---

## Bibliografía

### Textos Principales

1. **Yiu, J.** (2015). *The Definitive Guide to ARM Cortex-M3 and Cortex-M4 Processors*. 3rd Edition. Newnes.
   - Referencia principal para arquitectura ARM Cortex-M

2. **White, E.** (2011). *Making Embedded Systems: Design Patterns for Great Software*. O'Reilly.
   - Mejores prácticas de diseño de firmware

3. **Patterson, D. & Hennessy, J.** (2017). *Computer Organization and Design ARM Edition*. Morgan Kaufmann.
   - Fundamentos de arquitectura de computadores

### Referencias Técnicas

4. **STMicroelectronics**. *RM0008 Reference Manual - STM32F1xx*
   - [Disponible en st.com](https://www.st.com)

5. **ARM Limited**. *Cortex-M3 Technical Reference Manual*
   - [Disponible en developer.arm.com](https://developer.arm.com)

6. **Espressif**. *ESP32 Technical Reference Manual*
   - [Disponible en espressif.com](https://www.espressif.com)

### Recursos en Línea

- [ARM Developer Documentation](https://developer.arm.com/documentation)
- [STM32 HAL Documentation](https://www.st.com/en/embedded-software/stm32cube-mcu-mpu-packages.html)
- [Embedded Artistry Blog](https://embeddedartistry.com)
- [Interrupt Blog (Memfault)](https://interrupt.memfault.com)

---

## Políticas del Curso

### Asistencia

- La asistencia a clases teóricas es **altamente recomendada**
- La asistencia a **laboratorios es obligatoria** (mínimo 80%)
- Ausencias justificadas deben comunicarse con anticipación

### Entregas Tardías

| Atraso | Penalización |
|--------|--------------|
| 1-24 horas | -10% |
| 24-48 horas | -25% |
| 48-72 horas | -50% |
| > 72 horas | No se acepta |

Excepciones solo con justificación documentada y aprobada previamente.

### Integridad Académica

Se espera que todo el trabajo entregado sea **original y propio**. Está permitido:
- Consultar documentación oficial y libros
- Discutir conceptos con compañeros
- Usar librerías de código abierto (con atribución)

**No está permitido:**
- Copiar código de compañeros
- Usar soluciones de internet sin comprensión
- Presentar trabajo ajeno como propio
- Uso de IA generativa para código sin declaración explícita

Violaciones a la integridad académica resultarán en **nota mínima (1.0)** en la evaluación correspondiente y posibles acciones disciplinarias.

### Uso de Inteligencia Artificial

El uso de herramientas de IA (ChatGPT, Copilot, Claude, etc.) está **permitido como herramienta de aprendizaje** bajo las siguientes condiciones:

1. Debe declararse explícitamente su uso en las entregas
2. El estudiante debe poder explicar y defender todo el código entregado
3. No reemplaza la comprensión de los conceptos fundamentales
4. El proyecto final debe demostrar competencia personal

---

## Canales de Comunicación

| Canal | Uso | Tiempo de Respuesta |
|-------|-----|---------------------|
| Email institucional | Consultas formales | 24-48 horas |
| Horario de consulta | Dudas técnicas | Inmediato |
| Foro del curso | Discusión grupal | Variable |
| Issues en GitHub | Problemas técnicos del proyecto | 24 horas |

---

## Calendario de Evaluaciones

| Evaluación | Fecha | Contenido |
|------------|-------|-----------|
| Problem Set 1 | Semana 2 | Sistemas numéricos y Boole |
| Problem Set 2 | Semana 4 | Arquitectura del computador |
| **Examen Parcial 1** | Semana 5 | Módulos 1-5 |
| Problem Set 3 | Semana 7 | RISC vs CISC, ARM |
| Informe Labs 1-3 | Semana 9 | GPIO, PWM, Sensores |
| Problem Set 4 | Semana 10 | Comunicaciones |
| **Examen Parcial 2** | Semana 11 | Módulos 6-10 |
| Propuesta Proyecto | Semana 12 | Documento inicial |
| Design Review | Semana 13 | Revisión de diseño |
| **Presentación Final** | Semana 14 | Demo y defensa |

---

## Acerca del Instructor

**Prof. Pablo Umanzor A.**

- Master en Inteligencia Artificial
- Ingeniero Electrónico
- Especialista en sistemas embebidos y arquitectura de computadores

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Pablo_Umanzor-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/pumanzor/)

---

<div align="center">

**Academia Politécnica Militar**

*Formando líderes tecnológicos para la defensa nacional*

Verano 2026

---

*Este syllabus está sujeto a modificaciones. Los cambios serán comunicados oportunamente.*

Última actualización: Enero 2026

</div>
