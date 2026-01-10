# Lógica Digital para Microcontroladores

## Introducción

La lógica digital es fundamental para entender cómo funcionan los microcontroladores. Esta página cubre los conceptos esenciales de electrónica digital que todo programador de sistemas embebidos debe conocer.

---

## Flip-Flop Tipo D

El Flip-Flop tipo D (Data) es uno de los elementos de memoria más importantes en electrónica digital.

```
┌─────────────────────────────────────────────────────────────────┐
│                    FLIP-FLOP TIPO D                             │
│                                                                 │
│  Símbolo:                                                       │
│  ┌─────────────────────────┐                                   │
│  │                         │                                   │
│  │  D ──────►│    Q  ├──────► Salida                          │
│  │           │       │                                         │
│  │  CLK ──►▷│    Q̄  ├──────► Salida invertida                │
│  │           │       │                                         │
│  └─────────────────────────┘                                   │
│                                                                 │
│  Funcionamiento:                                                │
│  • Captura el valor de D en el flanco de reloj                 │
│  • Mantiene el valor hasta el siguiente flanco                 │
│  • Q̄ siempre es el complemento de Q                            │
└─────────────────────────────────────────────────────────────────┘
```

### Tabla de Verdad

| CLK | D | Q(t+1) | Q̄(t+1) | Descripción |
|-----|---|--------|--------|-------------|
| ↑   | 0 | 0      | 1      | Captura 0   |
| ↑   | 1 | 1      | 0      | Captura 1   |
| 0/1 | X | Q(t)   | Q̄(t)   | Mantiene    |

### Diagrama de Tiempos

```
CLK  ──┐  ┌──┐  ┌──┐  ┌──┐  ┌──
       └──┘  └──┘  └──┘  └──┘

D    ────────┐     ┌─────────────
             └─────┘

Q    ────────────┐     ┌─────────
                 └─────┘
         ↑           ↑
    Captura D=1  Captura D=0
    en flanco    en flanco
```

### Entradas SET y RESET

Los Flip-Flops incluyen entradas asíncronas para forzar estados:

```
┌─────────────────────────────────────────────────────────────────┐
│              FLIP-FLOP D CON SET/RESET                          │
│                                                                 │
│       SET (activo bajo)                                        │
│         │                                                       │
│         ▼                                                       │
│  ┌─────────────────────────┐                                   │
│  │  S̄                      │                                   │
│  │                         │                                   │
│  │  D ──────►│    Q  ├──────►                                  │
│  │           │       │                                         │
│  │  CLK ──►▷│    Q̄  ├──────►                                  │
│  │                         │                                   │
│  │  R̄                      │                                   │
│  └─────────────────────────┘                                   │
│         ▲                                                       │
│         │                                                       │
│       RESET (activo bajo)                                      │
└─────────────────────────────────────────────────────────────────┘
```

| S̄ | R̄ | Acción |
|---|---|--------|
| 0 | 1 | SET: Q=1 (forzado) |
| 1 | 0 | RESET: Q=0 (forzado) |
| 1 | 1 | Operación normal |
| 0 | 0 | **Estado inválido** (prohibido) |

> **Importante**: Nunca activar SET y RESET simultáneamente. Esto produce un estado indeterminado.

### Aplicaciones

1. **Registros**: Almacenar datos de N bits
2. **Contadores**: Secuencias de estados
3. **Divisores de frecuencia**: Dividir señal de reloj
4. **Sincronización**: Eliminar rebotes de botones
5. **Máquinas de estado**: FSM en lógica digital

---

## Resistencias Pull-up y Pull-down

### El Problema del Pin Flotante

```
┌─────────────────────────────────────────────────────────────────┐
│               PIN FLOTANTE (PROBLEMA)                           │
│                                                                 │
│  Sin resistencia pull-up/pull-down:                            │
│                                                                 │
│      VCC                                                        │
│       │                                                         │
│       ○ (desconectado)                                         │
│       │                                                         │
│  ┌────┴────┐                                                   │
│  │   MCU   │                                                   │
│  │  GPIO   │◄─── Estado: ¿0? ¿1? ¡INDETERMINADO!              │
│  └─────────┘                                                   │
│       │                                                         │
│       ○ (desconectado)                                         │
│       │                                                         │
│      GND                                                        │
│                                                                 │
│  Resultado: Lecturas erráticas por ruido electromagnético      │
└─────────────────────────────────────────────────────────────────┘
```

### Solución: Pull-up

```
┌─────────────────────────────────────────────────────────────────┐
│                    PULL-UP                                      │
│                                                                 │
│      VCC (3.3V o 5V)                                           │
│       │                                                         │
│       ├──[R]──┐  R = 10kΩ típico                               │
│       │       │                                                 │
│       │  ┌────┴────┐                                           │
│       │  │   MCU   │                                           │
│       │  │  GPIO   │◄─── Estado por defecto: HIGH (1)          │
│       │  └────┬────┘                                           │
│       │       │                                                 │
│       │      ─┴─                                                │
│       │     /   \   Botón                                      │
│       │    ─┬───┬─                                              │
│       │     │                                                   │
│      GND───┘                                                   │
│                                                                 │
│  Botón abierto: GPIO = HIGH (VCC a través de R)                │
│  Botón cerrado: GPIO = LOW (conectado a GND)                   │
└─────────────────────────────────────────────────────────────────┘
```

### Solución: Pull-down

```
┌─────────────────────────────────────────────────────────────────┐
│                    PULL-DOWN                                    │
│                                                                 │
│      VCC (3.3V o 5V)                                           │
│       │                                                         │
│       │      ─┬─                                                │
│       │     /   \   Botón                                      │
│       └────┬───┬─                                               │
│            │                                                    │
│       ┌────┴────┐                                               │
│       │   MCU   │                                               │
│       │  GPIO   │◄─── Estado por defecto: LOW (0)              │
│       └────┬────┘                                               │
│            │                                                    │
│            ├──[R]──┐  R = 10kΩ típico                          │
│            │       │                                            │
│           GND     GND                                           │
│                                                                 │
│  Botón abierto: GPIO = LOW (GND a través de R)                 │
│  Botón cerrado: GPIO = HIGH (conectado a VCC)                  │
└─────────────────────────────────────────────────────────────────┘
```

### Comparación Pull-up vs Pull-down

| Característica | Pull-up | Pull-down |
|----------------|---------|-----------|
| **Estado reposo** | HIGH (1) | LOW (0) |
| **Al presionar** | LOW (0) | HIGH (1) |
| **Lógica** | Invertida | Directa |
| **Uso común** | Más frecuente | Menos común |
| **I²C/SPI** | Requerido | No aplica |

### Valores de Resistencia

```
┌─────────────────────────────────────────────────────────────────┐
│             SELECCIÓN DE RESISTENCIA                            │
│                                                                 │
│  Valor típico: 10kΩ                                            │
│                                                                 │
│  Rango aceptable:                                               │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  1kΩ ◄────────────► 100kΩ                                │  │
│  │   │                    │                                  │  │
│  │   │                    │                                  │  │
│  │   ▼                    ▼                                  │  │
│  │ Mayor consumo      Menor consumo                         │  │
│  │ Más inmune ruido   Más susceptible ruido                 │  │
│  │                                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Cálculo de corriente (con pull-up 10kΩ a 3.3V):               │
│  I = V/R = 3.3V / 10kΩ = 0.33mA                                │
│                                                                 │
│  Por eso 10kΩ es ideal: bajo consumo + buena inmunidad        │
└─────────────────────────────────────────────────────────────────┘
```

### Pull-up Interno del MCU

Muchos microcontroladores tienen resistencias pull-up internas:

```c
// ESP32 - Activar pull-up interno
gpio_set_pull_mode(GPIO_NUM_4, GPIO_PULLUP_ONLY);

// Raspberry Pi Pico (MicroPython)
from machine import Pin
button = Pin(15, Pin.IN, Pin.PULL_UP)

// RP2040 (C SDK)
gpio_pull_up(15);
```

**Valores típicos de pull-up interno:**

| Plataforma | Resistencia interna |
|------------|---------------------|
| ESP32 | 45kΩ aproximado |
| RP2040 | 50-80kΩ |
| ATmega | 20-50kΩ |
| STM32 | 30-50kΩ |

> **Nota**: Para aplicaciones críticas o alta velocidad, usar resistencias externas de 10kΩ.

---

## PWM - Modulación por Ancho de Pulso

### Concepto

PWM permite simular voltajes analógicos usando señales digitales.

```
┌─────────────────────────────────────────────────────────────────┐
│                    PWM - DUTY CYCLE                             │
│                                                                 │
│  25% Duty Cycle (LED tenue):                                   │
│  ┌──┐     ┌──┐     ┌──┐     ┌──┐                              │
│  │  │     │  │     │  │     │  │                              │
│  ┘  └─────┘  └─────┘  └─────┘  └─────                         │
│   ON  OFF   ON  OFF   ON  OFF   ON  OFF                        │
│                                                                 │
│  50% Duty Cycle (LED medio):                                   │
│  ┌────┐   ┌────┐   ┌────┐   ┌────┐                            │
│  │    │   │    │   │    │   │    │                            │
│  ┘    └───┘    └───┘    └───┘    └───                         │
│                                                                 │
│  75% Duty Cycle (LED brillante):                               │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐                          │
│  │      │ │      │ │      │ │      │                          │
│  ┘      └─┘      └─┘      └─┘      └─                         │
│                                                                 │
│  100% Duty Cycle (LED máximo):                                 │
│  ────────────────────────────────────                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Fórmulas

```
┌─────────────────────────────────────────────────────────────────┐
│                    FÓRMULAS PWM                                 │
│                                                                 │
│  Duty Cycle (D):                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    t_on                                  │   │
│  │         D = ─────────────── × 100%                       │   │
│  │              t_on + t_off                                │   │
│  │                                                          │   │
│  │         D = t_on / T × 100%                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Voltaje promedio:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │         V_prom = V_max × D                               │   │
│  │                                                          │   │
│  │         Ejemplo: 3.3V × 0.5 = 1.65V promedio            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Potencia con PWM:                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │         P_pwm = V × I × D                                │   │
│  │                                                          │   │
│  │         Ejemplo: 3.3V × 20mA × 0.25 = 16.5mW            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Frecuencia:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │         f = 1/T                                          │   │
│  │                                                          │   │
│  │         Típico: 1kHz - 40kHz para LEDs                  │   │
│  │         Típico: 50Hz para servos                         │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Tabla Duty Cycle vs Efecto

| Duty Cycle | Voltaje Prom (3.3V) | Brillo LED | Velocidad Motor |
|------------|---------------------|------------|-----------------|
| 0% | 0V | Apagado | Detenido |
| 25% | 0.825V | Tenue | 25% velocidad |
| 50% | 1.65V | Medio | 50% velocidad |
| 75% | 2.475V | Brillante | 75% velocidad |
| 100% | 3.3V | Máximo | Máxima |

### Código Ejemplo

```c
// ESP32 - Control LED con PWM
#include "driver/ledc.h"

void setup_pwm() {
    ledc_timer_config_t timer = {
        .speed_mode = LEDC_LOW_SPEED_MODE,
        .duty_resolution = LEDC_TIMER_8_BIT,  // 0-255
        .timer_num = LEDC_TIMER_0,
        .freq_hz = 5000,  // 5kHz
        .clk_cfg = LEDC_AUTO_CLK
    };
    ledc_timer_config(&timer);

    ledc_channel_config_t channel = {
        .gpio_num = 2,
        .speed_mode = LEDC_LOW_SPEED_MODE,
        .channel = LEDC_CHANNEL_0,
        .timer_sel = LEDC_TIMER_0,
        .duty = 128,  // 50% duty cycle
        .hpoint = 0
    };
    ledc_channel_config(&channel);
}

// Cambiar brillo (0-255)
void set_brightness(uint8_t level) {
    ledc_set_duty(LEDC_LOW_SPEED_MODE, LEDC_CHANNEL_0, level);
    ledc_update_duty(LEDC_LOW_SPEED_MODE, LEDC_CHANNEL_0);
}
```

```python
# Raspberry Pi Pico - MicroPython
from machine import Pin, PWM

led = PWM(Pin(25))
led.freq(1000)  # 1kHz

# Brillo 50% (duty 0-65535)
led.duty_u16(32768)

# Fade in
for i in range(0, 65536, 1000):
    led.duty_u16(i)
    time.sleep_ms(10)
```

### Aplicaciones de PWM

1. **Control de LEDs**: Dimming suave
2. **Motores DC**: Control de velocidad
3. **Servomotores**: Control de posición
4. **Audio**: Generación de tonos
5. **Convertidores DC-DC**: Regulación de voltaje

---

## Rebote de Contactos (Debouncing)

### El Problema

```
┌─────────────────────────────────────────────────────────────────┐
│               REBOTE DE CONTACTOS                               │
│                                                                 │
│  Al presionar un botón, los contactos mecánicos "rebotan":     │
│                                                                 │
│  Señal ideal:           Señal real:                            │
│  ┌────────────          ┌─┐┌┐┌──────                           │
│  │                      │ ││││                                 │
│  ┘                      ┘ └┘└┘                                 │
│                         ▲                                       │
│                         │                                       │
│                    Rebotes (5-20ms)                            │
│                                                                 │
│  El MCU puede detectar múltiples "pulsaciones"                 │
└─────────────────────────────────────────────────────────────────┘
```

### Solución por Software

```c
// Debounce por software
#define DEBOUNCE_MS 50

bool read_button_debounced(int pin) {
    static uint32_t last_time = 0;
    static bool last_state = false;

    bool current = gpio_get(pin);
    uint32_t now = millis();

    if (current != last_state) {
        if ((now - last_time) > DEBOUNCE_MS) {
            last_state = current;
            last_time = now;
            return current;
        }
    }
    return last_state;
}
```

### Solución por Hardware

```
┌─────────────────────────────────────────────────────────────────┐
│           FILTRO RC ANTI-REBOTE                                 │
│                                                                 │
│      VCC                                                        │
│       │                                                         │
│      [R1] 10kΩ (pull-up)                                       │
│       │                                                         │
│       ├──────────┬──────────► GPIO                             │
│       │          │                                              │
│      ─┴─        [R2] 1kΩ                                       │
│     /   \        │                                              │
│    ───┬───      ═══ 100nF                                      │
│       │          │                                              │
│      GND        GND                                             │
│                                                                 │
│  Constante de tiempo: τ = R2 × C = 1kΩ × 100nF = 0.1ms        │
│  Tiempo establecimiento: ~5τ = 0.5ms                           │
└─────────────────────────────────────────────────────────────────┘
```

### Solución con Flip-Flop (Schmitt Trigger)

```
┌─────────────────────────────────────────────────────────────────┐
│           SCHMITT TRIGGER                                       │
│                                                                 │
│  El Schmitt Trigger tiene histéresis:                          │
│                                                                 │
│  Entrada ──►│>o├──► Salida limpia                              │
│                                                                 │
│  Umbral superior: 2.0V (para ir a HIGH)                        │
│  Umbral inferior: 0.8V (para ir a LOW)                         │
│                                                                 │
│  Los rebotes entre 0.8V y 2.0V no afectan la salida           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Resumen

| Concepto | Uso Principal | Consideración Clave |
|----------|---------------|---------------------|
| **Flip-Flop D** | Almacenar bits, registros | Evitar SET=RESET=activo |
| **Pull-up** | Entrada de botones (lógica invertida) | 10kΩ típico |
| **Pull-down** | Entrada de botones (lógica directa) | Menos común |
| **PWM** | Control analógico con digital | Frecuencia según aplicación |
| **Debouncing** | Lectura confiable de botones | 20-50ms de delay |

---

[← Organización Computador](Organizacion-Computador) | [Home](Home) | [Componentes →](Componentes)
