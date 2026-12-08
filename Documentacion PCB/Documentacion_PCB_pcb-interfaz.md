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
Tarjeta: pcb-interfaz (Revisión 1.0 — Cierre de Esquemático)
Fecha: 2026-12-07
---

# Documentación del Proceso de Diseño — PCB `pcb-interfaz`

> [!info] Estado del diseño (7 de diciembre de 2026 — Cierre de Esquemático, Bloques 1 a 8)
> Este documento registra el diseño completo de cierre de esquemático de la tarjeta de interfaz **`pcb-interfaz`** en **KiCad 10.0.8** mediante el servidor MCP **Konnect EDA**.
>
> El esquemático está **cerrado a nivel lógico y de huella provisional** en hoja **A3** (`87` símbolos totales: `85` componentes físicos con footprint asignado + `2` directivas `PWR_FLAG`), con **0 errores en ERC** y **1 advertencia esperada y documentada (`SHARP_AI0`)**. **No se ha ejecutado layout de PCB ni generación de Gerbers**: todo componente o footprint marcado como **PROVISIONAL** o **PENDIENTE** requiere validación física con calibrador antes de pasar a PCB Editor.
>
> **Corrección en rama `fix/leds-reles-pcb-interfaz`:** se corrigió la orientación de los LEDs de relé `D6`, `D8`, `D10` y `D12` y de los diodos flyback `D5`, `D7`, `D9` y `D11`. El PDF `pcb-interfaz_esquematico_rev1.pdf` todavía corresponde a la revisión anterior y queda **pendiente de regenerar** desde el esquemático corregido.

---

## 1. Alcance y Exclusiones

- **Qué integra `pcb-interfaz`:** Tarjeta de interfaz de baja tensión (`24 V DC / 6 V / 5 V / 3.3 V`) que aloja la **STM32 Nucleo-F401RE** en dos sockets hembra `2×19` (`J17` `CN7` y `J18` `CN10`), pasarela **ESP32-S3-DevKitC-1** provisional en socket hembra `2×22` (`U7`) con antena libre, 4 entradas aisladas del PLC con **PC817 DIP-4**, 4 salidas por relé con **BC337 + 1N4007**, alimentación protegida (LM2596 + AMS1117-3.3 + 2× XL4015 de 5 A por borneras), reserva **I2C1** (`J16` + pull-ups `4.7 kΩ`) para `VL53L0X`, sensor **Sharp GP2Y0A21YK0F**, borneras **KF301 paso `5.00 mm`** provisionales e indicadores LED con resistencia única de `330 Ω`.
- **Qué queda fuera:** El motorreductor (hipótesis AC) y su gabinete de potencia (contactores o variador VFD gobernados por el PLC y paro de emergencia por hardware). **No entra 110/220 V AC** en la PCB y **no se capturan `BTS7960`, `RPWM`, `LPWM`, `R_EN`, `L_EN`, `R_IS` ni `L_IS`**.

---

## 2. Arquitectura General

```mermaid
flowchart LR
    PSU["Fuente 24 V DC"] -->|"J5 + F1 4A Lento + D3 Schottky + D4 TVS + FB1 Ferrita"| P24["+24V_PROT"]
    P24 -->|"J6/J7 (LM2596)"| P5["+5V (3 A)"]
    P5 -->|"U6 (AMS1117-3.3)"| P3V3["+3V3 Lógica"]
    P5 -->|"J17-6 (E5V, JP5=E5V, JP1=OFF)"| STM["J17/J18: Nucleo-F401RE"]
    P5 -->|"J1-21 (5V_IN)"| ESP["U7: ESP32-S3-DevKitC-1"]
    P24 -->|"J8/J9 (XL4015 #1)"| S1["J2: Servo 1 MG995 (6V/5A)"]
    P24 -->|"J10/J11 (XL4015 #2)"| S2["J3: Servo 2 MG995 (6V/5A)"]

    PLC["PLC S7-1200 CPU 1214C"] -->|"Q0.7, Q1.0, Q1.1, Q0.1 (J1 → PC817, GND_PLC aislado)"| STM
    STM -->|"BC337 + 1N4007 + Relés K1-K3 (NO)"| PLC
    STM -->|"BC337 + 1N4007 + Relé K4 (CH4 Fail-Safe NO)"| PLC
    STM -->|"PB6 / PB7 PWM"| S1
    STM -->|"PB7 PWM"| S2
    STM <-->|"PC6/PC7 ↔ GPIO18/17 (UART1)"| ESP
    STM <-->|"PB8/PB9 + Pull-ups 4.7k"| I2C["J16: Reserva VL53L0X"]
    SHP["J4: Sharp GP2Y0A21 (5V)"] -->|"SHARP_AI0 directo"| PLC
```

---

## 3. Auditoría de Alimentación, Tierras, Capacitores y Protecciones

### 3.1 Auditoría de Tierras (`GND` vs `GND_PLC`)
- **`GND` común de baja tensión (verificado con `get_net_components`):** Comparten exactamente la misma referencia eléctrica de `GND`: entrada 24 V (`J5.2`), TVS (`D4.1`), filtros de entrada (`C5.2`, `C6.2`), entrada y salida del buck LM2596 (`J6.2`, `J7.2`, `C7.2`), regulador `AMS1117-3.3` (`U6.1`, `C8.2`–`C11.2`), entradas y salidas de ambos XL4015 (`J8.2`–`J11.2`), ambos servos MG995 (`J2.3`, `C1.2`, `C16.2`, `J3.3`, `C2.2`, `C17.2`), sensor Sharp (`J4.2`, `C3.2`, `C4.2`), STM32 Nucleo-F401RE (`J17` pines `8, 19, 20, 22`; `J18` pines `9, 20`), ESP32-S3 (`U7` pines `22, 23, 43, 44`, `C12.2`–`C15.2`), emisores de optoacopladores lado 3.3 V (`U2.3`–`U5.3`), emisores de drivers `BC337` (`Q1.3`–`Q4.3`), LEDs (`D1.1`, `D2.1`, `D13.1`) y conector reserva I2C (`J16.2`).
  - *Criterio de layout futuro:* Aunque la red eléctrica es única (`GND`), en el ruteo de PCB se separarán los retornos de alta corriente de servos (`XL4015` → `J2`/`J3`) respecto a la referencia de lógica y señal analógica (`U6`, `J17`/`J18`, `U7`, `J4`) uniéndolos en un punto limpio junto a `J5`/`J7`.
- **`GND_PLC` aislado galvánicamente (verificado con `get_net_components`):** Conecta **exclusivamente** el borne `J1.5` (común `0 V` del PLC) con los cátodos lado 24 V de los 4 optoacopladores (`U2.2`–`U5.2`). **No existe unión eléctrica con `GND` de lógica en la PCB.**

### 3.2 Auditoría de Capacitores y Polaridad
- **`C5` (`100 µF / 50 V`, `Device:C_Polarized` en `+24V_PROT`):** Pin 1 (`+`) a `+24V_PROT`, Pin 2 (`-`) a `GND`. Tensión nominal $50\text{ V} > 2\times 24\text{ V}$ nominal.
- **`AMS1117-3.3` (`U6`):** Entrada `+5V` con `C8` (`10 µF`, `0805`) + `C9` (`100 nF`, `0805`); salida `+3V3` con `C10` (`22 µF`, `Device:C_Polarized`, Pin 1 `+` a `+3V3`, Pin 2 `-` a `GND`) + `C11` (`100 nF`, `0805`). La hoja de datos del `AMS1117` exige $\ge 22\ \mu\text{F}$ de tantalio o electrolítico con ESR controlado en salida para evitar oscilación del LDO.
- **`LM2596` (`J6`/`J7`) y `2× XL4015` (`J8`–`J11`):** Los módulos comerciales incluyen sus propios capacitores electrolíticos de entrada/salida, pero para compensar la inductancia del cableado hacia la PCB se añadieron desacoplos locales: `C7` (`100 nF`, `0805`) en `+5V`, `C16` (`470 µF / 16 V` THT polarizado, Pin 1 `+` a `+6V_SERVO1`) + `C1` (`100 nF`) en Servo 1, y `C17` (`470 µF / 16 V` THT polarizado, Pin 1 `+` a `+6V_SERVO2`) + `C2` (`100 nF`) en Servo 2.
- **No inyección de `+3V3` en Nucleo ni ESP32:** `J17-16 (+3V3)` y `J17-18 (+5V)` quedan `No Connect` (Nucleo alimentada por `J17-6 E5V` con `JP5=E5V` y `JP1=OFF`); `U7` alimentada por `J1-21 (5V_IN)` con `ESP_3V3` desacoplada localmente en `C14`/`C15` sin unirse a `+3V3` del `AMS1117`.

### 3.3 Cambio de Diodos Flyback a `1N4007` (`D5`, `D7`, `D9`, `D11`)
- Se sustituyeron los `1N4148` (`150 mA` continuos, `DO-35`) por **`1N4007`** (`1000 V` inversos, `1 A` continua, pico no repetitivo `30 A`, encapsulado clásico THT `DO-41` paso `10.16 mm`). Ofrecen más de $12\times$ margen sobre los $\sim 71.4\text{ mA}$ de bobina del `SRD-05VDC-SL-C` y alta disponibilidad en México.

### 3.3.1 Corrección de orientación de LEDs y diodos flyback de relé
- **LEDs de indicación `D6`, `D8`, `D10` y `D12`:** en la revisión anterior estaban invertidos y no encenderían al energizar la bobina. La orientación final por canal es **`+5V` → resistencia de `330 Ω` (`R12`, `R14`, `R16`, `R18`) → ánodo del LED → cátodo del LED → `CHx_COIL_N`**. Cuando el `BC337` conduce, `CHx_COIL_N` baja hacia `GND` y el LED queda en directa.
- **Diodos flyback `D5`, `D7`, `D9` y `D11`:** también se corrigió su orientación. La conexión final es **cátodo a `+5V`** y **ánodo a `CHx_COIL_N`**, en paralelo con la bobina del relé. Así el diodo queda en inversa durante la energización normal y ofrece el camino de recirculación al apagarse la bobina.
- Esta corrección no cambia referencias, valores, footprints ni el BOM; solo cambia la rotación de los ocho símbolos en el esquemático. El PDF `pcb-interfaz_esquematico_rev1.pdf` aún no refleja esta corrección y debe regenerarse antes de usarlo como entregable final.

### 3.4 Criterios de Selección para TVS (`D4`) y Ferrita (`FB1`) — Provisionales
- **Supresor TVS (`D4`, `TVS_PENDIENTE`):** No se congela matrícula hasta medir la fuente de 24 V real. Criterios obligatorios:
  1. Tensión de corte inverso $V_{RWM} \ge 26\text{–}28\text{ V}$ (superior al máximo de la fuente de 24 V considerando $\pm 10\%$ de regulación, sin conducir en régimen normal tras la caída de `D3`).
  2. Tensión de sujeción máxima $V_C$ por debajo del $V_{IN,max}$ de los convertidores adquiridos (`XL4015`: $36\text{–}38\text{ V}$ abs max; `LM2596`: $40\text{ V}$).
  3. Potencia pico $\ge 600\text{ W}$ (serie `P6KE` / `SMBJ`) o $1500\text{ W}$ (`1.5KE`).
- **Ferrita (`FB1`, `FERRITA_>=3A_PENDIENTE`):** Criterios obligatorios:
  1. Corriente DC continua nominal $I_{rated} \ge 3\text{ A}$ sin saturación térmica ni caída significativa de impedancia.
  2. Resistencia DC $R_{DC} < 50\text{ m}\Omega$ para limitar pérdidas a $< 0.45\text{ W}$ en picos de $3\text{ A}$.
  3. Impedancia característica a $100\text{ MHz}$ adecuada para atenuar ruido de conmutación de los bucks hacia la fuente de 24 V.

---

## 4. Corrección Estructural de Nucleo-F401RE y Reserva I2C1

### 4.1 Reemplazo del Footprint Morpho-144 por Dos Sockets Hembra `2×19` (`J17`, `J18`)
- En la revisión previa se detectó que `MCU_Module:NUCLEO64-F411RE` asignaba por defecto `Module:ST_Morpho_Connector_144_STLink` (148 pads de Nucleo-144, inválido para `CN10` de Nucleo-64) y que el footprint estándar `PinSocket_2x19_P2.54mm_Vertical` de KiCad invierte el orden impar/par respecto a la vista superior de una tarjeta Nucleo montada hacia arriba.
- Se creó la librería local del proyecto (`pcb-interfaz/lib/pcb_interfaz_prov.kicad_sym` y `pcb_interfaz_prov.pretty`) con:
  - Símbolos `NUCLEO-F401RE_CN7_PROV` (`J17`, 38 pines `1`–`38`) y `NUCLEO-F401RE_CN10_PROV` (`J18`, 38 pines `1`–`38`), mapeados 1-a-1 contra el manual oficial **ST UM1724** (`MB1136`).
  - Footprint provisional `pcb_interfaz_prov:Socket_2x19_Morpho_P2.54mm_PROV` (impares a la izquierda `x=0`, pares a la derecha `x=2.54 mm`, fila `1` arriba). **La separación física entre `J17` (`CN7`) y `J18` (`CN10`) queda pendiente de medir con calibrador antes del layout.**

### 4.2 Reserva I2C1 (`J16`, `R20`, `R21`) para VL53L0X
- Se agregó el conector hembra `J16` (`PinSocket_1x04_P2.54mm_Vertical`, valor `I2C_VL53L0X_PROV`) con pines `+3V3`, `GND`, `I2C1_SCL` (`J18-3` / `PB8`) e `I2C1_SDA` (`J18-5` / `PB9`).
- Se añadieron resistencias pull-up `R20` y `R21` de **`4.7 kΩ` (`0805`)** desde `I2C1_SCL` y `I2C1_SDA` hacia `+3V3`.

---

## 5. Verificación ERC, Redes y Auditoría de Footprints

### 5.1 Reporte ERC Completo (KiCad 10.0.8 CLI — Sin Maquillar)
- **Errores (`errors`):** **`0`**
- **Huérfanos (`find_orphan_items`):** **`0`**
- **Cortos (`find_shorted_nets`):** **`0`**
- **Solapamientos (`check_schematic_overlaps`):** **`0`** (`87/87` límites resueltos)
- **Advertencias (`warnings`):** **`1`**

| # | Regla ERC | Severidad | Etiqueta / Coordenada | Motivo Técnico (Esperado) |
|---|---|---|---|---|
| 1 | `isolated_pin_label` | `warning` | `SHARP_AI0` (`J4` pin 3, `x=259.08, y=109.22`) | La salida analógica del sensor Sharp `GP2Y0A21YK0F` viaja directamente por cable externo desde la bornera `J4.3` hasta la entrada analógica `AI0` del PLC S7-1200, sin entrar al STM32. No se duplicó borne para no alterar la bornera física de 3 posiciones. |

*(Los 2 warnings anteriores de `I2C1_SCL` e `I2C1_SDA` quedaron completamente resueltos al conectar `J16`, `R20` y `R21`.)*

### 5.2 Lista Completa de Redes (`41` redes totales)
- **Alimentación y referencia (8):** `+24V_RAW`, `+24V_POL`, `+24V_PROT`, `+5V`, `+3V3`, `+6V_SERVO1`, `+6V_SERVO2`, `ESP_3V3`, `GND`, `GND_PLC` *(10 rieles/tierras)*.
- **Entradas PLC 24 V → 3.3 V (7):** `IN_24V_Q0_7`, `IN_24V_Q1_1`, `IN_24V_Q0_1` *(más nodo `J1.2–R2.1`)*, `PLC_Q0_7_SERVO1`, `PLC_Q1_0_SERVO2`, `PLC_Q1_1_MARCHA`, `PLC_Q0_1_DIR`.
- **Etapa de relés CH1–CH4 (16):** `RLY_CH1_COLOR0`, `RLY_CH2_COLOR1`, `RLY_CH3_QR_OK`, `RLY_CH4_RESERVA`, `CH1_COIL_N`, `CH1_COM`, `CH1_NO`, `CH2_COIL_N`, `CH2_COM`, `CH2_NO`, `CH3_COIL_N`, `CH3_COM`, `CH3_NO`, `CH4_COIL_N`, `CH4_COM`, `CH4_NO`.
- **Servos, Sharp, UART, I2C e Indicación (8):** `PWM_SERVO1`, `PWM_SERVO2`, `SHARP_AI0`, `UART_ESP_TX`, `UART_ESP_RX`, `I2C1_SCL`, `I2C1_SDA`, `LED_ACT`.

### 5.3 Componentes sin Footprint
- **Símbolos virtuales sin footprint (`2`):** `#FLG01` (`power:PWR_FLAG`) y `#FLG02` (`power:PWR_FLAG`). Son directivas puras de ERC en KiCad, no representan hardware físico.
- **Componentes físicos sin footprint:** **`0`** (los **85 componentes físicos** tienen un footprint asignado: confirmado o provisional).

---

## 6. BOM Preliminar y Estado de Footprints

*(Archivo exportado también en [BOM_preliminar_pcb-interfaz.csv](BOM_preliminar_pcb-interfaz.csv))*

| Cant. | Referencias | Valor | Encapsulado / Footprint KiCad | Estado Valor / FP |
|---:|---|---|---|---|
| 9 | `C1–C3, C6–C7, C9, C11–C12, C14` | `100nF` | `Capacitor_SMD:C_0805_2012Metric` | **CONFIRMADO** |
| 4 | `C4, C8, C13, C15` | `10uF` | `Capacitor_SMD:C_0805_2012Metric` | **CONFIRMADO** |
| 1 | `C5` | `100uF_50V` | `Capacitor_THT:CP_Radial_D8.0mm_P3.50mm` | **PROVISIONAL** (medir cuerpo/paso) |
| 1 | `C10` | `22uF_TANT_PROV` | `Capacitor_THT:CP_Radial_D5.0mm_P2.00mm` | **PROVISIONAL** (verificar ESR AMS1117) |
| 2 | `C16, C17` | `470uF_16V_PROV` | `Capacitor_THT:CP_Radial_D8.0mm_P3.50mm` | **PROVISIONAL** (medir cuerpo/paso) |
| 7 | `D1–D2, D6, D8, D10, D12–D13` | `LED (0805)` | `LED_SMD:LED_0805_2012Metric` | **CONFIRMADO** |
| 1 | `D3` | `SB560_POL_INV_PROV` | `Diode_THT:D_DO-201AD_P15.24mm_Horizontal` | **PROVISIONAL** (verificar Schottky comprado) |
| 1 | `D4` | `TVS_PENDIENTE` | `Diode_THT:D_DO-15_P12.70mm_Horizontal` | **PENDIENTE** valor / **PROVISIONAL** FP |
| 4 | `D5, D7, D9, D11` | `1N4007` | `Diode_THT:D_DO-41_SOD81_P10.16mm_Horizontal` | **CONFIRMADO** |
| 1 | `F1` | `4A_LENTO` | `Fuse:Fuseholder_Cylinder-5x20mm_Stelvio-Kontek_PTF78_Horizontal_Open` | Valor **CONFIRMADO** / FP **PROVISIONAL** |
| 1 | `FB1` | `FERRITA_>=3A_PENDIENTE` | `Inductor_THT:L_Axial_L9.5mm_D4.0mm_P12.70mm_Horizontal_Fastron_SMCC` | **PENDIENTE** valor / **PROVISIONAL** FP |
| 1 | `J1` | `PLC_IN_24V` | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-5_1x05_P5.00mm_Horizontal` | **PROVISIONAL** (KF301 `5.00 mm`) |
| 3 | `J2, J3, J4` | `SERVO_1, SERVO_2, SHARP` | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-3_1x03_P5.00mm_Horizontal` | **PROVISIONAL** (KF301 `5.00 mm`) |
| 11 | `J5–J15` | `24V, Bucks, Relés CH1–4` | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-2_1x02_P5.00mm_Horizontal` | **PROVISIONAL** (KF301 `5.00 mm`) |
| 1 | `J16` | `I2C_VL53L0X_PROV` | `Connector_PinSocket_2.54mm:PinSocket_1x04_P2.54mm_Vertical` | **PROVISIONAL** (reserva I2C) |
| 2 | `J17, J18` | `NUCLEO_CN7/CN10_2x19_PROV` | `pcb_interfaz_prov:Socket_2x19_Morpho_P2.54mm_PROV` | **PROVISIONAL** (medir separación CN7–CN10) |
| 4 | `K1–K4` | `SRD-05VDC-SL-C_PROV` | `Relay_THT:Relay_SPDT_SANYOU_SRD_Series_Form_C` | **PROVISIONAL** (verificar relé comprado) |
| 4 | `Q1–Q4` | `BC337` | `Package_TO_SOT_THT:TO-92_Inline` | **CONFIRMADO** |
| 4 | `R1–R4` | `3.3k` | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** |
| 4 | `R5–R8` | `10k` | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** |
| 7 | `R9–R10, R12, R14, R16, R18–R19` | `330` | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** |
| 4 | `R11, R13, R15, R17` | `1k` | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** |
| 2 | `R20, R21` | `4.7k` | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** |
| 4 | `U2–U5` | `PC817` | `Package_DIP:DIP-4_W7.62mm` | **CONFIRMADO** |
| 1 | `U6` | `AMS1117-3.3` | `Package_TO_SOT_SMD:SOT-223-3_TabPin2` | **CONFIRMADO** |
| 1 | `U7` | `ESP32-S3-DevKitC-1_PROV` | `pcb_interfaz_prov:ESP32-S3-DevKitC-1_2x22_Socket_PROV` | **PROVISIONAL** (medir devkit y antena) |

---

## 7. Medidas Físicas con Calibrador Necesarias Antes del Layout

1. **Nucleo-F401RE (`J17`, `J18`):** Separación centro-a-centro exacta entre `CN7` pin 1 y `CN10` pin 1 (esperada `60.96 mm` en MB1136, verificar físicamente), diámetro de pines, alto total de la placa y holgura del conector mini-USB ST-LINK respecto a componentes vecinos (`J2`/`J4`).
2. **Devkit ESP32-S3 (`U7`):** Número real de pines por fila (`22` vs `20`), distancia entre filas (`22.86 mm` vs `25.40 mm`), largo/ancho del PCB, posición exacta de `5V`, `GND`, `GPIO17`/`GPIO18`, y longitud del saliente de la antena PCB para dejar zona libre de cobre (`keepout`).
3. **Borneras KF301 (`J1`–`J15`):** Confirmar paso exacto `5.00 mm`, diámetro de pin (para taladro `1.3 mm`), ancho y profundidad de la caja plástica (para evitar colisión con componentes cercanos y orientación de entrada de cables).
4. **Relés 5 V (`K1`–`K4`):** Distancia entre los 5 pines del `SRD-05VDC-SL-C` comprado, dimensiones del cuerpo (`~19 × 15.5 mm`) y resistencia de bobina con multímetro.
5. **Módulos Buck (`LM2596` y `2× XL4015`):** Largo, ancho y posición de barrenos de montaje en caso de fijarse dentro del gabinete o encima de la PCB.
6. **Portafusible (`F1`), Schottky (`D3`), TVS (`D4`), Ferrita (`FB1`) y Electrolíticos (`C5`, `C10`, `C16`, `C17`):** Diámetro de cuerpo, separación de pines (`pitch`) y diámetro de alambre/terminal tras la compra real.

---

## 8. Registro Visual del Cierre de Esquemático

- **PDF vectorial del esquemático completo:** [pcb-interfaz_esquematico_rev1.pdf](pcb-interfaz_esquematico_rev1.pdf)
- **PNG de cierre de esquemático (3600 px, A3):**
![Esquemático Cierre Rev 1](capturas/esquematico_cierre_rev1.png)

> [!example] 📸 Espacio para captura manual — Esquemático final verificado en KiCad 10 Eeschema
> *[Insertar captura de la ventana de KiCad 10 mostrando el ERC final con 0 errores y 1 warning esperado (`SHARP_AI0`), más capturas físicas con calibrador de Nucleo-F401RE, ESP32-S3, KF301 y SRD-05VDC-SL-C antes de iniciar Layout]*
