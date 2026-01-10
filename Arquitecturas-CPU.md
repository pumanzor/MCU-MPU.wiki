# Arquitecturas de CPU

## Von-Neumann vs Harvard

Las dos arquitecturas fundamentales que definen cómo un procesador organiza y accede a memoria.

---

## Arquitectura Von-Neumann (Princeton)

Propuesta por John von Neumann en 1945. Característica principal: **memoria unificada** para instrucciones y datos.

```
┌────────────────────────────────────────────────────────────┐
│                  ARQUITECTURA VON-NEUMANN                  │
│                                                            │
│    ┌──────────────────────────────────────────────────┐   │
│    │                     MEMORIA                       │   │
│    │         (Instrucciones + Datos)                   │   │
│    └───────────────────────┬──────────────────────────┘   │
│                            │                               │
│                     Bus Único                              │
│                   (Datos + Dir)                            │
│                            │                               │
│    ┌───────────────────────┴──────────────────────────┐   │
│    │                      CPU                          │   │
│    │  ┌─────────┐  ┌─────────┐  ┌─────────────────┐  │   │
│    │  │   ALU   │  │Registros│  │ Unidad Control  │  │   │
│    │  └─────────┘  └─────────┘  └─────────────────┘  │   │
│    └──────────────────────────────────────────────────┘   │
│                            │                               │
│                     Bus Único                              │
│                            │                               │
│    ┌───────────────────────┴──────────────────────────┐   │
│    │                    I/O                            │   │
│    └──────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

### Características

| Aspecto | Descripción |
|---------|-------------|
| Memoria | Única para código y datos |
| Buses | Un solo bus compartido |
| Simplicidad | Diseño más simple |
| Cuello de botella | Bus compartido limita throughput |

### El Cuello de Botella Von-Neumann

El problema fundamental: la CPU debe usar el mismo bus para:
1. Fetch de instrucción
2. Lectura de operandos
3. Escritura de resultados

**No puede hacer fetch y acceso a datos simultáneamente.**

```
Ciclo típico Von-Neumann:
┌─────────┬─────────┬─────────┬─────────┐
│ Fetch   │ Decode  │ Execute │ Write   │
│  Instr  │         │ (Data)  │ Back    │
└────┬────┴────┬────┴────┬────┴────┬────┘
     │         │         │         │
     ▼         ▼         ▼         ▼
   [BUS]     [CPU]    [BUS]     [BUS]
```

### Ejemplos
- Intel x86 (conceptualmente, aunque usa caché separada)
- ARM Cortex-A (también usa cachés para mitigar)
- La mayoría de procesadores de propósito general

---

## Arquitectura Harvard

Desarrollada en Harvard para la Mark I (1944). Característica: **memorias separadas** para instrucciones y datos.

```
┌────────────────────────────────────────────────────────────┐
│                   ARQUITECTURA HARVARD                      │
│                                                            │
│  ┌───────────────┐              ┌───────────────┐         │
│  │    MEMORIA    │              │    MEMORIA    │         │
│  │ INSTRUCCIONES │              │     DATOS     │         │
│  │    (Flash)    │              │     (RAM)     │         │
│  └───────┬───────┘              └───────┬───────┘         │
│          │                              │                  │
│     Bus Instr                      Bus Datos               │
│          │                              │                  │
│  ┌───────┴──────────────────────────────┴───────┐         │
│  │                     CPU                       │         │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────────┐  │         │
│  │  │   ALU   │  │Registros│  │ Unidad Ctrl │  │         │
│  │  └─────────┘  └─────────┘  └─────────────┘  │         │
│  └──────────────────────────────────────────────┘         │
└────────────────────────────────────────────────────────────┘
```

### Características

| Aspecto | Descripción |
|---------|-------------|
| Memoria | Separada (programa/datos) |
| Buses | Independientes para código y datos |
| Rendimiento | Acceso simultáneo posible |
| Complejidad | Hardware más complejo |

### Ventajas de Harvard

1. **Fetch paralelo**: Puede leer instrucción y datos simultáneamente
2. **Anchos diferentes**: Bus de instrucciones puede ser más ancho
3. **Protección natural**: Código no puede ser modificado por datos
4. **Optimización**: Cada memoria optimizada para su propósito

```
Ciclo Harvard (simplificado):
┌─────────┬─────────┬─────────┐
│ Fetch   │ Execute │ Write   │
│  Instr  │ (Data)  │ Back    │
└────┬────┴────┬────┴────┬────┘
     │         │         │
     ▼         ▼         ▼
[BUS INSTR] [BUS DATA] [BUS DATA]
     ↓         ↓         ↓
  Paralelo  Paralelo  Paralelo
```

### Ejemplos
- **AVR (ATmega)**: Flash para código, SRAM para datos
- **PIC**: Memoria de programa separada
- **ESP32 (Xtensa)**: Harvard modificada
- **ARM Cortex-M**: Harvard modificada

---

## Harvard Modificada

La mayoría de los microcontroladores modernos usan **Harvard Modificada**:

```
┌────────────────────────────────────────────────────────────┐
│               ARQUITECTURA HARVARD MODIFICADA              │
│                                                            │
│  ┌───────────────┐              ┌───────────────┐         │
│  │    FLASH      │              │     SRAM      │         │
│  │ (Instruc+Const)              │    (Datos)    │         │
│  └───────┬───────┘              └───────┬───────┘         │
│          │                              │                  │
│     Bus Instr                      Bus Datos               │
│          │                              │                  │
│  ┌───────┴──────────────────────────────┴───────┐         │
│  │                     CPU                       │         │
│  │    ┌─────────────────────────────────────┐   │         │
│  │    │  Permite leer constantes desde      │   │         │
│  │    │  memoria de programa (PROGMEM)      │   │         │
│  │    └─────────────────────────────────────┘   │         │
│  └──────────────────────────────────────────────┘         │
└────────────────────────────────────────────────────────────┘
```

Permite:
- Leer datos constantes desde Flash (tablas, strings)
- Mantener beneficios de performance de Harvard
- Ejecutar código desde RAM en algunos casos

---

## Comparación Práctica

| Característica | Von-Neumann | Harvard | Harvard Mod. |
|----------------|-------------|---------|--------------|
| Buses | 1 | 2 | 2 |
| Paralelismo | No | Sí | Sí |
| Datos en Flash | N/A | No | Sí |
| Código en RAM | Sí | No | A veces |
| Complejidad HW | Baja | Alta | Media |
| Uso típico | Desktop/Server | DSP | MCU |

---

## Implicaciones para Programadores

### En Harvard pura (AVR clásico)
```c
// Constante en Flash - requiere PROGMEM
const char mensaje[] PROGMEM = "Hola";

// Para leer necesitas función especial
char c = pgm_read_byte(&mensaje[0]);
```

### En Harvard modificada (ESP32, ARM)
```c
// Constante en Flash - acceso transparente
const char mensaje[] = "Hola";

// Lectura directa funciona
char c = mensaje[0];
```

---

## Relevancia en Plataformas del Curso

| Plataforma | Arquitectura | Notas |
|------------|--------------|-------|
| [ESP32](ESP32-Xtensa) | Harvard Modificada | Cache unificada L1 |
| [RP2040](RPi-Pico-RP2040) | Harvard (Cortex-M0+) | Buses AHB-Lite separados |
| [Orange Pi](Orange-Pi-Zero2) | Von-Neumann (Cortex-A53) | Cache L1/L2 mitigan cuello botella |

---

[← Volver a Home](Home) | [Siguiente: Organización del Computador →](Organizacion-Computador)
