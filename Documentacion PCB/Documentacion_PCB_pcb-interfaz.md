---
tags:
  - pcb
  - kicad
  - embebido
  - tt1
  - hardware
aliases:
  - Documentación PCB pcb-interfaz
  - Proceso de Diseño PCB Interfaz STM32
Proyecto: Prototipo de sistema didáctico de banda transportadora (IPN-UPIIH)
Tarjeta: pcb-interfaz (Revisión 1.0)
Fecha: 2026-12-07
---

# Documentación del Proceso de Diseño — PCB `pcb-interfaz`

> [!info] Estado del diseño (7 de diciembre de 2026 — Revisión 1.0)
> Este documento registra el diseño detallado y el proceso paso a paso de creación de la tarjeta de interfaz **`pcb-interfaz`** en **KiCad 10.0.8** mediante el servidor MCP **Konnect EDA**.
>
> Siguiendo la especificación del [[../README|README de pcb-interfaz (Rev 1.0)]], cada elemento está clasificado como **CONFIRMADO**, **PROPUESTA** o **PENDIENTE**. En KiCad se han capturado únicamente los bloques con definiciones confirmadas; los bloques con hardware por confirmar se documentan aquí y quedan listos para su captura en cuanto se cierren los pendientes.

---

## 1. Descripción General y Alcance

### 1.1 Qué es `pcb-interfaz`
Es la **tarjeta de interfaz de baja tensión (24 V DC / 6 V / 5 V / 3.3 V)** del sistema embebido del Trabajo Terminal *"Prototipo de sistema didáctico de banda transportadora para enseñanza y capacitación en automatización industrial mediante PLC"* (IPN-UPIIH). Su objetivo es eliminar el protoboard y los cables jumper sueltos integrando en una sola placa:

- **STM32 Nucleo-F401RE** montado en socket hembra ST Morpho (reemplazable).
- **ESP32-S3** en socket hembra como pasarela WiFi/MQTT de telemetría (antena libre).
- **Entradas desde PLC** aisladas mediante 4 optoacopladores **PC817 DIP-4** (24 V → 3.3 V).
- **Salidas hacia PLC** mediante etapa de **4 relés** armada en la propia PCB.
- **Etapa de alimentación** de baja tensión (24 V DC → 5 V, 3.3 V y 6 V para servos).
- **Borneras de campo** para conexiones seguras (sin headers sueltos).
- **Indicación visual** mediante LEDs SMD con resistencia unificada de **330 Ω**.

### 1.2 Qué NO es y cambio principal de la Revisión 1.0
- **Hipótesis de motor AC:** El motorreductor de 0.5 HP se trata como motor AC mientras se confirma la placa física con el vendedor.
- **Sin potencia AC ni driver BTS7960:** En esta PCB **no entra 110/220 V AC** y **se retira el módulo BTS7960/IBT-2** (puente H DC). El PLC controla el motor directamente desde el gabinete de potencia (contactores o variador de frecuencia VFD) con paro de emergencia por hardware.
- **Sin visión en placa:** La cámara webcam va a la computadora, que clasifica color/QR y envía el resultado al STM32 por USB/serie; el STM32 traduce ese resultado al PLC vía relés.

---

## 2. Arquitectura y Jerarquía de Control

```mermaid
flowchart LR
    PLC["PLC Siemens S7-1200<br/>CPU 1214C AC/DC/RLY"] -->|"Q0.7, Q1.0, Q1.1, Q0.1<br/>(24 V → PC817 → 3.3 V)"| STM["STM32 Nucleo-F401RE<br/>(Socket en PCB)"]
    STM -->|"CH1-CH3 (Visión)<br/>CH4 (Reserva/Falla)"| PLC
    STM -->|"PWM PB6 / PB7"| SRV["2x Servos MG995<br/>(Riel 6 V)"]
    STM <-->|"UART PC6/PC7"| ESP["ESP32-S3<br/>(Pasarela WiFi/MQTT)"]
    SHP["Sharp GP2Y0A21YK0F<br/>(5 V desde PCB)"] -->|"Señal analógica directa"| AI0["PLC AI0"]
    CAM["Webcam → Laptop"] -->|"USB/Serie"| STM
```

| Equipo / Subsistema | Especificación | Estado |
|---|---|---|
| PLC Principal | Siemens S7-1200 CPU 1214C AC/DC/RLY (`6ES7 214-1BG40-0XB0`) | **CONFIRMADO** |
| HMI | Delta DOP-107WV (Modbus TCP `MB_SERVER`, puerto 502) | **CONFIRMADO** |
| Microcontrolador | STM32 Nucleo-F401RE en socket hembra | **CONFIRMADO** |
| Pasarela IoT | Familia ESP32-S3 en socket hembra, antena libre | **CONFIRMADO** (devkit **PENDIENTE**) |
| Actuadores en PCB | 2× Servos MG995 (compuerta y desviador) | **CONFIRMADO** |
| Sensor de altura | Sharp GP2Y0A21YK0F (alimentado 5 V desde PCB, señal a AI0) | **CONFIRMADO** |
| Motorreductor | 0.5 HP (hipótesis AC, fuera de PCB) | **PENDIENTE** placa física |

---

## 3. Especificación Detallada por Bloques

### Resumen de estado de captura en KiCad

| Bloque | Descripción | Estado de Definición | Estado en KiCad |
|---|---|---|---|
| **Bloque 1** | Alimentación (24 V → 5 V, 3.3 V, 6 V servos) | **PROPUESTA / PENDIENTE** | Pendiente de confirmación |
| **Bloque 2** | STM32 Nucleo-F401RE en socket hembra | **CONFIRMADO** | **Capturado (`U1`)** |
| **Bloque 3** | Entradas PLC → STM32 (4× PC817 DIP) | **CONFIRMADO** | **Capturado (`J1`, `U2`–`U5`, `R1`–`R8`)** |
| **Bloque 4** | Salidas STM32 → PLC (Relés CH1–CH4) | **PENDIENTE** modelo/footprint | Pendiente de confirmación |
| **Bloque 5** | Servos MG995 (2× PWM + 6 V) | **CONFIRMADO** | **Capturado (`J2`, `J3`, `C1`, `C2`)** |
| **Bloque 6** | Sensor Sharp GP2Y0A21YK0F | **CONFIRMADO** | **Capturado (`J4`, `C3`, `C4`)** |
| **Bloque 7** | Pasarela ESP32-S3 en socket hembra | **PENDIENTE** devkit/pinout | Pendiente de confirmación |
| **Bloque 8** | Indicación LED (330 Ω) | **CONFIRMADO** | **Capturado (`D1`, `D2`, `R9`, `R10`)** |

---

### 3.1 Bloque 2 — STM32 Nucleo-F401RE (`U1`) [CAPTURADO]
- **Símbolo KiCad:** `MCU_Module:NUCLEO64-F411RE` (mismo conector ST Morpho 144 pines que F401RE), valor ajustado a `NUCLEO-F401RE`.
- **Footprint:** `Module:ST_Morpho_Connector_144_STLink`.
- **Mapeo de pines capturado:**

| Pin STM32 | Red (Net) en KiCad | Función | Estado |
|---|---|---|---|
| `PC0` (Pin 38) | `PLC_Q0_7_SERVO1` | Entrada optoacoplada Q0.7 (Comando Servo 1) | CONFIRMADO |
| `PC1` (Pin 36) | `PLC_Q1_0_SERVO2` | Entrada optoacoplada Q1.0 (Comando Servo 2) | CONFIRMADO |
| `PC2` (Pin 35) | `PLC_Q1_1_MARCHA` | Observación Q1.1 (Marcha motor) | CONFIRMADO |
| `PC3` (Pin 37) | `PLC_Q0_1_DIR` | Observación Q0.1 (Dirección motor) | CONFIRMADO |
| `PA6` (Pin 51) | `RLY_CH1_COLOR0` | Salida hacia relé CH1 (Color bit 0 → I0.6) | CONFIRMADO |
| `PA7` (Pin 53) | `RLY_CH2_COLOR1` | Salida hacia relé CH2 (Color bit 1 → I0.7) | CONFIRMADO |
| `PB0` (Pin 34) | `RLY_CH3_QR_OK` | Salida hacia relé CH3 (QR válido → I1.0) | CONFIRMADO |
| `PB1` (Pin 62) | `RLY_CH4_RESERVA` | Salida hacia relé CH4 (Reserva / falla → I1.1) | PROPUESTA |
| `PB6` (Pin 55) | `PWM_SERVO1` | `TIM4_CH1` PWM Servo 1 (Compuerta) | CONFIRMADO |
| `PB7` (Pin 21) | `PWM_SERVO2` | `TIM4_CH2` PWM Servo 2 (Desviador) | CONFIRMADO |
| `PC6` (Pin 42) | `UART_ESP_TX` | `USART6_TX` hacia ESP32-S3 | CONFIRMADO |
| `PC7` (Pin 57) | `UART_ESP_RX` | `USART6_RX` desde ESP32-S3 | CONFIRMADO |
| `PB5` (Pin 67) | `LED_ACT` | LED de actividad serie/sistema | PROPUESTA |
| `PB8` (Pin 41) | `I2C1_SCL` | I2C1 opcional (respaldo VL53L0X) | CONFIRMADO reserva |
| `PB9` (Pin 43) | `I2C1_SDA` | I2C1 opcional (respaldo VL53L0X) | CONFIRMADO reserva |

> [!note] Pines no utilizados
> Todos los pines no utilizados de `U1` (incluidos `PA0`, `PA1`, `PA8`, `PA9`, `PB10`, `PB11` liberados al retirar el BTS7960) fueron marcados explícitamente con banderas `No Connect` (`45` banderas aplicadas) para garantizar limpieza en ERC.

---

### 3.2 Bloque 3 — Entradas PLC a STM32 (`J1`, `U2`–`U5`, `R1`–`R8`) [CAPTURADO]
- **Bornera de entrada:** `J1` (`Screw_Terminal_01x05`, valor `PLC_IN_24V`):
  - Pin 1: `IN_24V_Q0_7` | Pin 2: `IN_24V_Q1_0` | Pin 3: `IN_24V_Q1_1` | Pin 4: `IN_24V_Q0_1` | Pin 5: `GND_PLC` (aislado).
- **Aislamiento galvánico:** 4 optoacopladores `Isolator:PC817` (`Package_DIP:DIP-4_W7.62mm`).
- **Cálculo de limitación lado 24 V (`R1`–`R4`):** Con 24 V DC de entrada del PLC y $V_F \approx 1.2\text{ V}$ en el LED del PC817, una resistencia de **3.3 kΩ** (0805) fija la corriente en $I_F \approx \frac{24 - 1.2}{3300} \approx 6.9\text{ mA}$ (disipación $\approx 0.16\text{ W}$), manteniendo el LED en zona lineal segura.
- **Lógica activa en bajo lado 3.3 V (`R5`–`R8`):** Emisor (pin 3) a `GND`, colector (pin 4) con pull-up de **10 kΩ** (0805) hacia `+3V3`. Cuando el PLC activa 24 V, el fototransistor conduce y el GPIO del STM32 lee nivel **bajo** (`0 V`).

---

### 3.3 Bloque 5 — Servos MG995 (`J2`, `J3`, `C1`, `C2`) [CAPTURADO]
- **Borneras:** `J2` (`SERVO_1_MG995`) y `J3` (`SERVO_2_MG995`), `Screw_Terminal_01x03`:
  - Pin 1: `PWM_SERVO1` / `PWM_SERVO2` (Cable Naranja)
  - Pin 2: `+6V_SERVOS` (Cable Rojo)
  - Pin 3: `GND` (Cable Café)
- **Desacoplo:** `C1` y `C2` de **100 nF** (0805) entre `+6V_SERVOS` y `GND` cerca de cada conector.
- **Advertencia de seguridad:** Confirmar en hoja de datos/prueba física el rango de voltaje del MG995 adquirido antes de energizar a 6 V.

---

### 3.4 Bloque 6 — Sensor Sharp GP2Y0A21YK0F (`J4`, `C3`, `C4`) [CAPTURADO]
- **Bornera:** `J4` (`SHARP_GP2Y0A21`), `Screw_Terminal_01x03`:
  - Pin 1: `+5V` | Pin 2: `GND` | Pin 3: `SHARP_AI0` (sale directo a la entrada analógica `AI0` del PLC).
- **Desacoplo:** `C3` (**100 nF**, 0805) + `C4` (**10 µF**, 0805) en paralelo sobre `+5V` junto a `J4` para filtrar los picos de corriente del LED infrarrojo del sensor.

---

### 3.5 Bloque 8 — Indicación de Alimentación (`D1`, `D2`, `R9`, `R10`) [CAPTURADO]
- **Criterio unificado:** Todas las resistencias de LED son de **330 Ω** (0805) para simplificar la lista de materiales (BOM).
  - `D1` (`LED_5V`, 0805) + `R9` (330 Ω) entre `+5V` y `GND` ($\approx 9\text{ mA}$).
  - `D2` (`LED_3V3`, 0805) + `R10` (330 Ω) entre `+3V3` y `GND` ($\approx 4\text{ mA}$).

---

### 3.6 Bloques Pendientes de Confirmación de Hardware (No congelados en KiCad)
1. **Bloque 1 (Alimentación):** Entrada 24 V DC protegida (fusible lento 4 A, TVS, ferrita $\ge 3\text{ A}$, protección de polaridad inversa), módulo buck LM2596 (+5 V / 3 A), regulador LDO `AMS1117-3.3` (`SOT-223`), riel +6 V / 10 A para servos (buck 10 A o 2× XL4015 5 A), y regulador separado para ESP32-S3 ($\ge 1\text{ A}$).
2. **Bloque 4 (Etapa de Relés CH1–CH4):** Relé de 5 V exacto (ej. `SRD-05VDC-SL-C`), driver (`BC337` TO-92 o `ULN2003A`), diodo flyback, LED de canal (330 Ω), borneras de salida al PLC y definición de contacto NO/NC y estado seguro de CH4.
3. **Bloque 7 (ESP32-S3):** Devkit exacto, pinout, footprint del socket hembra, alimentación exacta y zona de exclusión de cobre bajo la antena.

---

## 4. Reglas de Ensamble Híbrido SMD / THT

- **Equipamiento de laboratorio:** Se cuenta con **stencil** y **pistola de calor** (sin horno de reflujo).
- **Componentes SMD permitidos:** Únicamente encapsulados grandes y fáciles de soldar: resistencias/capacitores **0805**, LEDs **0805** y regulador **SOT-223**. Prohibidos 0402, 0603, QFN y pitch fino.
- **Componentes THT:** PC817 DIP-4, relés de 5 V, transistores TO-92, borneras (KF301 paso 5 mm), sockets hembra y capacitores electrolíticos.
- **Orden de ensamble:**
  1. Soldadura SMD con pasta, stencil y pistola de calor.
  2. Soldadura THT estándar.
  3. Soldadura al final de componentes plásticos sensibles al calor (relés, borneras, sockets, electrolíticos).

---

## 5. Registro Paso a Paso del Proceso en KiCad

### Paso 1: Creación del proyecto `pcb-interfaz`
Se creó el proyecto en `pcb-interfaz/pcb-interfaz.kicad_pro` (junto con `.kicad_sch` y `.kicad_pcb`) usando la herramienta `create_project` de Konnect EDA y cargando los toolsets `sch_components`, `sch_wiring`, `sch_export`, `library` y `editor_navigation`.

> [!example] 📸 Espacio para captura 1 — Proyecto vacío creado en KiCad
> *[Insertar aquí captura de pantalla del gestor de proyectos de KiCad 10 mostrando `pcb-interfaz.kicad_pro` y la hoja vacía inicial]*

---

### Paso 2: Captura del Bloque 2 (STM32 Nucleo-F401RE)
Se insertó el símbolo `MCU_Module:NUCLEO64-F411RE` en el centro de la hoja (`x=175.26, y=105.41`) con referencia `U1`, valor `NUCLEO-F401RE` y footprint `Module:ST_Morpho_Connector_144_STLink`. Se etiquetaron los 15 pines de señal confirmados/propuestos y los rieles `+3V3`, `+5V` y `GND`, y se agregaron 45 banderas `No Connect` en los pines sin uso.

> [!example] 📸 Espacio para captura 2 — Símbolo `U1` y mapeo de pines en esquemático
> *[Insertar aquí captura de detalle del bloque `U1` en Eeschema mostrando etiquetas de red y banderas No Connect]*

---

### Paso 3: Captura del Bloque 3 (Entradas PLC optoacopladas)
Se colocaron la bornera `J1` (`Screw_Terminal_01x05`), los 4 optoacopladores `U2`–`U5` (`Isolator:PC817` DIP-4), las resistencias limitadoras `R1`–`R4` (`3.3k`, 0805) y los pull-ups `R5`–`R8` (`10k`, 0805). Se verificó el aislamiento entre `GND_PLC` (lado 24 V) y `GND` (lado 3.3 V).

> [!example] 📸 Espacio para captura 3 — Etapa de optoacopladores `PC817`
> *[Insertar aquí captura de detalle de `J1`, `R1`–`R4`, `U2`–`U5` y `R5`–`R8`]*

---

### Paso 4: Captura de Bloques 5, 6 y 8 (Servos, Sharp e Indicación)
En el lado derecho del esquemático se capturaron las borneras `J2` y `J3` para los servos MG995 con desacoplo `C1`/`C2` (`100nF`), la bornera `J4` para el sensor Sharp con desacoplo `C3`/`C4` (`100nF` + `10uF`), y los LEDs de alimentación `D1` (`+5V`) y `D2` (`+3V3`) con resistencias de `330 Ω` (`R9`, `R10`).

> [!example] 📸 Espacio para captura 4 — Bloques de Servos, Sharp e Indicación LED
> *[Insertar aquí captura de detalle de `J2`, `J3`, `J4`, `D1`, `D2`]*

---

### Paso 5: Verificación ERC y renderizado del avance actual
Se ejecutó `run_erc` (KiCad 10.0.8 CLI) sobre `pcb-interfaz.kicad_sch`:
- **Advertencias (Warnings):** `0`
- **Errores de cableado/cortocircuitos:** `0`
- **Errores totales:** `3` — exclusivamente `power_pin_not_driven` en los rieles `GND`, `+3V3` y `+5V`, lo cual es esperado porque el **Bloque 1 (Alimentación)** aún está pendiente de confirmación para ser capturado.

Se generó automáticamente la captura del esquemático completo mediante `render_schematic_png`:

![Avance 1 del Esquemático pcb-interfaz](capturas/esquematico_avance_1.png)

> [!example] 📸 Espacio para captura 5 — Ventana de ERC en KiCad
> *[Insertar aquí captura opcional de la ventana de ERC de KiCad mostrando los 3 avisos de rieles de alimentación pendientes y 0 errores de conexión]*

---

### Paso 6 (Siguiente): Captura de Bloques 1, 4 y 7
Una vez confirmados:
1. Modelo exacto del devkit ESP32-S3,
2. Relé de 5 V y configuración de CH4,
3. Módulos buck/LDO definitivos y borneras KF301 reales medidas con calibrador,

se procederá a capturar los Bloques 1, 4 y 7 y ejecutar ERC en **0 errores y 0 advertencias**.

> [!example] 📸 Espacio para captura 6 — Esquemático completo (Bloques 1 a 8) con ERC en 0
> *[Insertar aquí captura del esquemático final con ERC en cero]*

---

### Paso 7 (Siguiente): Asignación de footprints y actualización de PCB
- Verificar con calibrador Vernier las dimensiones físicas de Nucleo-F401RE, ESP32-S3, borneras KF301 (paso 5.0 mm vs 5.08 mm), relés y módulos buck.
- Asignar footprints faltantes a `J1`–`J4` y nuevos conectores.
- Ejecutar `Update PCB from Schematic`.

> [!example] 📸 Espacio para captura 7 — Tabla de asignación de footprints
> *[Insertar aquí captura de Assign Footprints]*

---

### Paso 8 (Siguiente): Layout PCB, Ruteo, DRC en cero y Vista 3D
- Definir contorno de placa, planos de `GND`, separación física entre zona `GND_PLC` (24 V) y lógica (3.3 V / 5 V), ancho de pistas para riel `+6V_SERVOS` (hasta 10 A) y área libre de cobre bajo la antena de la ESP32-S3.
- Ejecutar DRC hasta obtener **0 errores**.
- Revisar vista 3D de colisiones mecánicas entre borneras, relés y sockets.

> [!example] 📸 Espacio para captura 8 — Layout 2D y Ruteo en PCB Editor
> *[Insertar aquí captura del PCB Editor con pistas y planos de cobre]*

> [!example] 📸 Espacio para captura 9 — Resultado de DRC en cero y Vista 3D
> *[Insertar aquí capturas del reporte DRC en 0 y del Visor 3D]*

---

## 6. Lista de Pendientes Críticos (Checklist de Cierre)

1. **Placa física del motor:** Confirmar AC/DC, fases, voltaje, corriente y relación de reducción para cerrar gabinete de potencia (contactor vs VFD).
2. **Devkit exacto ESP32-S3:** Definir placa exacta, pinout, footprint de socket y antena libre.
3. **Relé exacto de 5 V:** Confirmar modelo (ej. `SRD-05VDC-SL-C`), driver (`BC337` o `ULN2003A`) y función/estado seguro de `CH4`.
4. **Alimentación definitiva:** Confirmar LM2596, XL4015 (o buck 10 A), AMS1117-3.3 y protecciones de 24 V.
5. **Borneras exactas:** Confirmar paso real (5 mm) y corriente admisible.
6. **Medición física con calibrador:** Nucleo, ESP32-S3, bucks, relés y borneras antes de generar Gerbers.
7. **Rango de voltaje MG995:** Validar compatibilidad real a 6 V y corriente de bloqueo.
8. **Botonera en tablero:** Definir si se usa botonera completa (consume 14/14 DI del PLC).
