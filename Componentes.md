# Componentes Electrónicos para Sistemas Embebidos

## Introducción

Este documento cubre los componentes electrónicos fundamentales que se usan con microcontroladores, incluyendo las fórmulas esenciales para su cálculo.

---

## Ley de Ohm

La base de toda electrónica:

```
┌─────────────────────────────────────────────────────────────────┐
│                      LEY DE OHM                                 │
│                                                                 │
│                    ┌─────────────┐                              │
│                    │             │                              │
│                    │   V = I × R │                              │
│                    │             │                              │
│                    └─────────────┘                              │
│                                                                 │
│  Donde:                                                         │
│  • V = Voltaje (Volts)                                         │
│  • I = Corriente (Amperes)                                     │
│  • R = Resistencia (Ohms)                                      │
│                                                                 │
│  Formas despejadas:                                             │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐               │
│  │  V = I×R   │  │  I = V/R   │  │  R = V/I   │               │
│  └────────────┘  └────────────┘  └────────────┘               │
│                                                                 │
│  Triángulo mnemónico:                                          │
│           V                                                     │
│          ───                                                    │
│         │   │                                                   │
│        I  ×  R                                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Potencia Eléctrica

```
┌─────────────────────────────────────────────────────────────────┐
│                      POTENCIA                                   │
│                                                                 │
│  Fórmulas equivalentes:                                        │
│                                                                 │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                                                         │    │
│  │  P = V × I       (Potencia = Voltaje × Corriente)     │    │
│  │                                                         │    │
│  │  P = I² × R      (usando V = I×R)                      │    │
│  │                                                         │    │
│  │  P = V² / R      (usando I = V/R)                      │    │
│  │                                                         │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                 │
│  Unidad: Watts (W)                                             │
│  1 mW = 0.001 W                                                 │
│  1 kW = 1000 W                                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Resistencias

### Código de Colores

```
┌─────────────────────────────────────────────────────────────────┐
│              CÓDIGO DE COLORES (4 bandas)                       │
│                                                                 │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                                                         │    │
│  │    ╔═══╗───────────────────────────────────╔═══╗      │    │
│  │    ║ 1 ║  ║ 2 ║  ║ 3 ║              ║ 4 ║ │    │
│  │    ╚═══╝───────────────────────────────────╚═══╝      │    │
│  │      │      │      │                  │               │    │
│  │   1er     2do   Multipli-         Tolerancia          │    │
│  │  dígito  dígito  cador                                │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                 │
│  Tabla de colores:                                              │
│  ┌─────────┬────────┬─────────────┬─────────────┐              │
│  │ Color   │ Dígito │ Multiplicador│ Tolerancia  │              │
│  ├─────────┼────────┼─────────────┼─────────────┤              │
│  │ Negro   │   0    │    ×1       │     -       │              │
│  │ Marrón  │   1    │    ×10      │    ±1%      │              │
│  │ Rojo    │   2    │    ×100     │    ±2%      │              │
│  │ Naranja │   3    │    ×1k      │     -       │              │
│  │ Amarillo│   4    │    ×10k     │     -       │              │
│  │ Verde   │   5    │    ×100k    │   ±0.5%     │              │
│  │ Azul    │   6    │    ×1M      │   ±0.25%    │              │
│  │ Violeta │   7    │    ×10M     │   ±0.1%     │              │
│  │ Gris    │   8    │    -        │     -       │              │
│  │ Blanco  │   9    │    -        │     -       │              │
│  │ Dorado  │   -    │    ×0.1     │    ±5%      │              │
│  │ Plateado│   -    │    ×0.01    │   ±10%      │              │
│  └─────────┴────────┴─────────────┴─────────────┘              │
│                                                                 │
│  Ejemplo: Marrón-Negro-Rojo-Dorado = 10 × 100 = 1kΩ ±5%       │
└─────────────────────────────────────────────────────────────────┘
```

### Valores Comunes

| Valor | Uso Típico |
|-------|------------|
| 220Ω | LED con 5V |
| 330Ω | LED con 3.3V |
| 1kΩ | Divisores de voltaje |
| 4.7kΩ | Pull-up I2C |
| 10kΩ | Pull-up/Pull-down general |
| 100kΩ | Alta impedancia |

### Resistencias en Serie y Paralelo

```
┌─────────────────────────────────────────────────────────────────┐
│              CONEXIÓN DE RESISTENCIAS                           │
│                                                                 │
│  EN SERIE:                                                      │
│  ──[R1]──[R2]──[R3]──                                          │
│                                                                 │
│  R_total = R1 + R2 + R3                                        │
│                                                                 │
│  Ejemplo: 1kΩ + 2kΩ + 3kΩ = 6kΩ                                │
│                                                                 │
│  ─────────────────────────────────────────────────────         │
│                                                                 │
│  EN PARALELO:                                                   │
│      ┌──[R1]──┐                                                │
│  ────┼──[R2]──┼────                                            │
│      └──[R3]──┘                                                │
│                                                                 │
│  1/R_total = 1/R1 + 1/R2 + 1/R3                                │
│                                                                 │
│  Para 2 resistencias: R_total = (R1 × R2) / (R1 + R2)         │
│                                                                 │
│  Ejemplo: (1kΩ × 2kΩ) / (1kΩ + 2kΩ) = 667Ω                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## LEDs

### Características

```
┌─────────────────────────────────────────────────────────────────┐
│                    LED (Light Emitting Diode)                   │
│                                                                 │
│  Símbolo:        Polaridad:                                    │
│      │           ┌─────────────────────────────────┐           │
│     ─┼─          │  Ánodo (+)    ──►    Cátodo (-) │           │
│    ◄─┼─►         │  (pata larga)       (pata corta)│           │
│      │           │  (lado redondo)     (lado plano)│           │
│      ▼           └─────────────────────────────────┘           │
│                                                                 │
│  Voltaje directo (Vf) típico:                                  │
│  ┌────────────┬─────────┬───────────┐                          │
│  │ Color      │   Vf    │ Longitud  │                          │
│  ├────────────┼─────────┼───────────┤                          │
│  │ Infrarrojo │  1.2V   │  940nm    │                          │
│  │ Rojo       │  1.8V   │  660nm    │                          │
│  │ Naranja    │  2.0V   │  610nm    │                          │
│  │ Amarillo   │  2.0V   │  590nm    │                          │
│  │ Verde      │  2.2V   │  525nm    │                          │
│  │ Azul       │  3.2V   │  470nm    │                          │
│  │ Blanco     │  3.2V   │  -        │                          │
│  └────────────┴─────────┴───────────┘                          │
│                                                                 │
│  Corriente típica: 10-20mA (máx común: 25mA)                   │
└─────────────────────────────────────────────────────────────────┘
```

### Cálculo de Resistencia Limitadora

```
┌─────────────────────────────────────────────────────────────────┐
│           RESISTENCIA LIMITADORA PARA LED                       │
│                                                                 │
│  Circuito:                                                      │
│                                                                 │
│  Vfuente ──[R]──►│──── GND                                     │
│                  LED                                            │
│                                                                 │
│  Fórmula:                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │         Vfuente - V_LED                                  │   │
│  │    R = ─────────────────                                 │   │
│  │              I_LED                                       │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EJEMPLO 1: LED rojo con ESP32 (3.3V)                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  V_LED = 1.8V (rojo)                                    │   │
│  │  I_LED = 10mA = 0.01A                                   │   │
│  │                                                          │   │
│  │  R = (3.3V - 1.8V) / 0.01A                              │   │
│  │  R = 1.5V / 0.01A                                       │   │
│  │  R = 150Ω                                               │   │
│  │                                                          │   │
│  │  Valor comercial: 150Ω o 220Ω                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EJEMPLO 2: LED azul con Arduino (5V)                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  V_LED = 3.2V (azul)                                    │   │
│  │  I_LED = 10mA = 0.01A                                   │   │
│  │                                                          │   │
│  │  R = (5V - 3.2V) / 0.01A                                │   │
│  │  R = 1.8V / 0.01A                                       │   │
│  │  R = 180Ω                                               │   │
│  │                                                          │   │
│  │  Valor comercial: 180Ω o 220Ω                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Tabla de Referencia Rápida

| Fuente | LED Rojo (1.8V) | LED Verde (2.2V) | LED Azul (3.2V) |
|--------|-----------------|------------------|-----------------|
| 3.3V | 150Ω | 110Ω | 10Ω* |
| 5V | 320Ω | 280Ω | 180Ω |

*LED azul en 3.3V: margen muy bajo, no recomendado

---

## Capacitores

### Tipos y Aplicaciones

```
┌─────────────────────────────────────────────────────────────────┐
│                    CAPACITORES                                  │
│                                                                 │
│  Símbolo:                                                       │
│     │ │    (no polarizado)                                     │
│    ─┤ ├─                                                       │
│                                                                 │
│     │ │                                                         │
│    ─┤ ├─   (electrolítico, polarizado)                         │
│     + -                                                         │
│                                                                 │
│  Unidades:                                                      │
│  • 1 F (Farad) - muy grande, raro                              │
│  • 1 mF = 0.001 F                                              │
│  • 1 µF = 0.000001 F (microfaradio)                            │
│  • 1 nF = 0.000000001 F (nanofaradio)                          │
│  • 1 pF = 0.000000000001 F (picofaradio)                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Carga y Descarga

```
┌─────────────────────────────────────────────────────────────────┐
│              CONSTANTE DE TIEMPO RC                             │
│                                                                 │
│  Circuito RC:                                                   │
│                                                                 │
│  V ──[R]──┬──                                                  │
│           │                                                     │
│          ═══ C                                                  │
│           │                                                     │
│          GND                                                    │
│                                                                 │
│  Constante de tiempo:                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │         τ = R × C                                        │   │
│  │                                                          │   │
│  │  Ejemplo: 10kΩ × 100µF = 1 segundo                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Voltaje durante carga:                                         │
│  V(t) = Vmax × (1 - e^(-t/τ))                                  │
│                                                                 │
│  Tiempos de carga:                                              │
│  • 1τ → 63.2% de Vmax                                          │
│  • 3τ → 95% de Vmax                                            │
│  • 5τ → 99.3% de Vmax (prácticamente completo)                 │
│                                                                 │
│  Curva:                                                         │
│  V │     ╭────────── Vmax                                      │
│    │    ╱                                                       │
│    │   ╱                                                        │
│    │  ╱                                                         │
│    │ ╱                                                          │
│    │╱                                                           │
│    └──────────────────── t                                      │
│       1τ  2τ  3τ  4τ  5τ                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Aplicaciones Comunes

| Capacitor | Uso | Ubicación |
|-----------|-----|-----------|
| 100nF (0.1µF) | Desacople (bypass) | Entre VCC y GND de ICs |
| 10µF | Filtrado de fuente | Entrada de reguladores |
| 100µF-1000µF | Filtrado principal | Fuente de alimentación |
| 22pF | Cristal oscilador | Junto al cristal |

### Capacitor de Desacople

```
┌─────────────────────────────────────────────────────────────────┐
│           CAPACITOR DE DESACOPLE (BYPASS)                       │
│                                                                 │
│  Problema: Ruido en la alimentación del MCU                    │
│                                                                 │
│  Solución: Capacitor 100nF cerca del chip                      │
│                                                                 │
│       VCC ────┬────────────┬──── Pin VCC                       │
│               │            │                                    │
│              ═══          ┌┴┐                                  │
│              100nF        │ │ MCU                              │
│               │           └┬┘                                  │
│       GND ────┴────────────┴──── Pin GND                       │
│                                                                 │
│  • Colocar lo más cerca posible del IC                         │
│  • Un capacitor por cada par VCC/GND                           │
│  • Usar cerámico (respuesta rápida)                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Límites de Corriente GPIO

### Tabla por Plataforma

```
┌─────────────────────────────────────────────────────────────────┐
│              CORRIENTE GPIO POR PLATAFORMA                      │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Plataforma  │  Máximo  │  Recomendado  │  Total MCU    │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │ ESP32       │  40mA    │    20mA       │   1200mA *    │   │
│  │ RP2040      │  50mA    │    16mA       │    300mA      │   │
│  │ Orange Pi   │   6mA    │     3mA       │     -         │   │
│  │ ATmega328   │  40mA    │    20mA       │    200mA      │   │
│  │ STM32F1     │  25mA    │     8mA       │    150mA      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  * ESP32 1200mA es total del chip, no solo GPIO                │
│                                                                 │
│  IMPORTANTE:                                                    │
│  • Orange Pi tiene GPIO de 3.3V MUY limitados (6mA max)        │
│  • SIEMPRE usar transistor/MOSFET para cargas > 20mA           │
│  • NO conectar LED directamente a GPIO de Orange Pi            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Conexión de Cargas Mayores

```
┌─────────────────────────────────────────────────────────────────┐
│           TRANSISTOR COMO SWITCH                                │
│                                                                 │
│  Para cargas > 20mA, usar transistor NPN:                      │
│                                                                 │
│       VCC (12V)                                                 │
│         │                                                       │
│        [CARGA]  (motor, relay, etc.)                           │
│         │                                                       │
│         C                                                       │
│  GPIO ──[R]──B    2N2222 / BC547                               │
│         1kΩ  E                                                 │
│              │                                                  │
│             GND                                                 │
│                                                                 │
│  R_base = (V_GPIO - 0.7V) / I_base                             │
│  I_base = I_carga / hFE                                        │
│                                                                 │
│  Ejemplo: Motor 500mA, hFE=100                                 │
│  I_base = 500mA / 100 = 5mA                                    │
│  R_base = (3.3V - 0.7V) / 5mA = 520Ω → usar 470Ω              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### MOSFET para Altas Corrientes

```
┌─────────────────────────────────────────────────────────────────┐
│           MOSFET COMO SWITCH                                    │
│                                                                 │
│  Para cargas de alta corriente (>1A), usar MOSFET:             │
│                                                                 │
│       VCC (12V)                                                 │
│         │                                                       │
│        [CARGA]                                                  │
│         │                                                       │
│         D                                                       │
│  GPIO ──G    IRLZ44N (logic level)                             │
│         S                                                       │
│         │                                                       │
│        GND                                                      │
│                                                                 │
│  Ventajas sobre transistor BJT:                                │
│  • No consume corriente en gate (voltaje, no corriente)        │
│  • Menor disipación de calor                                   │
│  • Conmutación más rápida                                      │
│                                                                 │
│  IMPORTANTE: Usar MOSFET "logic level" para 3.3V GPIO          │
│  (Vgs_th < 2V: IRLZ44N, IRL540, etc.)                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Diodos

### Tipos Comunes

```
┌─────────────────────────────────────────────────────────────────┐
│                    TIPOS DE DIODOS                              │
│                                                                 │
│  Diodo rectificador (1N4007):                                  │
│  ──►│──                                                        │
│  Vf = 0.7V, corriente hasta 1A                                 │
│  Uso: Rectificación, protección                                │
│                                                                 │
│  Diodo Schottky (1N5819):                                      │
│  ──►│──                                                        │
│  Vf = 0.3V, conmutación rápida                                 │
│  Uso: Fuentes switching, protección                            │
│                                                                 │
│  Diodo Zener:                                                   │
│  ──►│◄──                                                       │
│  Mantiene voltaje constante (regulación)                       │
│  Uso: Regulación de voltaje, protección                        │
│                                                                 │
│  LED:                                                           │
│  ──►│──                                                        │
│  Vf = 1.8-3.2V según color                                     │
│  Uso: Indicadores, iluminación                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diodo de Protección (Flyback)

```
┌─────────────────────────────────────────────────────────────────┐
│           DIODO DE PROTECCIÓN PARA RELAY/MOTOR                  │
│                                                                 │
│  Problema: Al apagar una carga inductiva, se genera           │
│  un pico de voltaje que puede dañar el transistor              │
│                                                                 │
│       VCC                                                       │
│         │                                                       │
│        ─┬─                                                      │
│        │ │  Relay/Motor                                        │
│        │ │  (carga inductiva)                                  │
│        ─┼─  ←────┐                                             │
│         │       │                                               │
│         │     ──┼──  Diodo 1N4007                              │
│         │       ▼    (en paralelo, invertido)                  │
│         C       │                                               │
│  GPIO ──B       │                                               │
│         E───────┴─── GND                                       │
│                                                                 │
│  El diodo absorbe el pico de voltaje cuando se                 │
│  apaga la carga, protegiendo el transistor                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Sensores Comunes

### DHT22 (Temperatura y Humedad)

```
┌─────────────────────────────────────────────────────────────────┐
│                    DHT22                                        │
│                                                                 │
│  Especificaciones:                                              │
│  • Temperatura: -40°C a 80°C (±0.5°C)                          │
│  • Humedad: 0-100% RH (±2%)                                    │
│  • Voltaje: 3.3V - 5V                                          │
│  • Protocolo: 1-Wire propietario                               │
│                                                                 │
│  Conexión:                                                      │
│  ┌───────────┐                                                  │
│  │  DHT22    │                                                  │
│  │ 1 2 3 4   │                                                  │
│  └─┬─┬─┬─┬───┘                                                  │
│    │ │ │ │                                                      │
│    │ │ │ └── GND                                               │
│    │ │ └──── NC (no conectar)                                  │
│    │ └────── DATA ──[10kΩ]── VCC (pull-up)                     │
│    └──────── VCC (3.3V o 5V)                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### HC-SR04 (Ultrasonido)

```
┌─────────────────────────────────────────────────────────────────┐
│                    HC-SR04                                      │
│                                                                 │
│  Especificaciones:                                              │
│  • Rango: 2cm - 400cm                                          │
│  • Precisión: ±3mm                                              │
│  • Ángulo: 15°                                                  │
│  • Voltaje: 5V                                                  │
│                                                                 │
│  Conexión:                                                      │
│  ┌───────────────┐                                              │
│  │    HC-SR04    │                                              │
│  │ VCC TRIG ECHO GND │                                         │
│  └──┬───┬───┬───┬───┘                                          │
│     │   │   │   │                                               │
│     │   │   │   └── GND                                        │
│     │   │   └────── GPIO (entrada) *                           │
│     │   └────────── GPIO (salida)                              │
│     └────────────── 5V                                         │
│                                                                 │
│  * Si MCU es 3.3V, usar divisor de voltaje en ECHO:           │
│    ECHO ──[1kΩ]──┬──[2kΩ]── GND                               │
│                  └── GPIO (3.3V)                               │
│                                                                 │
│  Fórmula distancia:                                             │
│  distancia_cm = (tiempo_us × 0.034) / 2                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Resumen de Fórmulas

| Fórmula | Variables | Uso |
|---------|-----------|-----|
| V = I × R | V:volts, I:amps, R:ohms | Ley de Ohm |
| P = V × I | P:watts | Potencia |
| R_led = (Vs - Vf) / I | Vs:fuente, Vf:LED | Resistencia para LED |
| τ = R × C | τ:segundos | Constante tiempo RC |
| D = ton / T | D:duty cycle | PWM |
| P_pwm = V × I × D | D:duty cycle | Potencia con PWM |

---

[← Lógica Digital](Logica-Digital) | [Home](Home) | [Herramientas →](Herramientas)
