---
tags:
  - pcb
  - kicad
  - embebido
  - tt1
  - hardware
  - vfd
aliases:
  - Documentación PCB pcb-interfaz
  - Proceso de Diseño PCB Interfaz STM32
Proyecto: Prototipo de sistema didáctico de banda transportadora (IPN-UPIIH)
Tarjeta: pcb-interfaz (Revisión 1.1 — Esquemático Corregido + Arnés VFD)
Fecha: 2026-12-08
---

# Documentación del Proceso de Diseño — PCB `pcb-interfaz`

> [!info] Estado del diseño (8 de diciembre de 2026 — Revisión 1.1, Esquemático Cerrado + Motor Trifásico y VFD Confirmados)
> Este documento registra el proceso detallado de diseño y cierre de esquemático de la tarjeta de interfaz **`pcb-interfaz`** en **KiCad 10.0.8** mediante el servidor MCP **Konnect EDA**.
>
> - **Esquemático cerrado y verificado en hoja A3:** `91` símbolos totales (**`89` componentes físicos** con footprint confirmado o provisional asignado + `2` directivas virtuales `PWR_FLAG`), con **`0` errores en ERC** y **`1` única advertencia esperada y documentada (`SHARP_AI0`)**.
> - **Correcciones aplicadas en Revisión 1.1:**
>   1. Confirmación del motor **U.S. Motors / Emerson `0.50 HP`, AC trifásico, `208/230/460 V`, `1745 rpm`, armazón `56C`** gobernado en la ruta definitiva **`PLC → VFD → motor trifásico` (`208–230 V` baja tensión)**, manteniendo el VFD y toda la potencia AC fuera de la PCB.
>   2. Adición de **4 resistencias pull-down base-emisor de `10 kΩ` (`0805`)** (`R22`, `R23`, `R24`, `R25`) en los transistores `BC337` (`Q1`–`Q4`), conservando intactas las orientaciones corregidas en `main` de los diodos flyback `1N4007` (`D5, D7, D9, D11`) y LEDs de canal (`D6, D8, D10, D12`).
>   3. Especificación de seguridad funcional para **`CH4` (`K4` / `PB1`)**: apagado garantizado durante reset/boot y energización exclusiva tras autodiagnóstico de sistema sano con **watchdog** activo en el STM32.
>   4. Documentación del **arnés externo de gabinete y campo** (`PCB ↔ PLC ↔ VFD ↔ Motor`) y regeneración sincronizada de `pcb-interfaz_esquematico_rev1.pdf`, `esquematico_cierre_rev1.png` y BOM preliminar.
> - **Layout y Gerbers BLOQUEADOS:** No se ha iniciado ruteo en `pcb-interfaz.kicad_pcb` ni generación de Gerbers hasta verificar con calibrador y hardware comprado todos los elementos marcados como **PROVISIONAL** o **PENDIENTE**.

---

## 1. Alcance, Motor Confirmado y Exclusiones de Potencia

- **Qué integra `pcb-interfaz`:** Tarjeta de interfaz industrial de baja tensión (`24 V DC / 6 V / 5 V / 3.3 V`) que aloja la **STM32 Nucleo-F401RE** en dos sockets hembra `2×19` (`J17` `CN7` y `J18` `CN10`), pasarela **ESP32-S3-DevKitC-1** provisional en socket hembra `2×22` (`U7`) con antena libre, 4 entradas aisladas desde el PLC con **PC817 DIP-4** (`U2`–`U5`), 4 salidas por relé con **BC337 + `1 kΩ` serie + `10 kΩ` pull-down B-E + `1N4007` flyback + LED con `330 Ω`**, alimentación protegida (`24 V` → `LM2596` `+5 V`, `AMS1117-3.3` `+3.3 V` y `2× XL4015` de `6 V / 5 A` por borneras), reserva **I2C1** (`J16` + pull-ups `4.7 kΩ`) para `VL53L0X`, bornera de alimentación/señal del sensor **Sharp GP2Y0A21YK0F**, borneras **KF301 paso `5.00 mm`** provisionales e indicadores LED con resistencia unificada de `330 Ω`.
- **Motor y accionamiento confirmados (fuera de la PCB):**
  - **Motor:** **U.S. Motors / Emerson `0.50 HP` (`0.37 kW`), AC trifásico, `208/230/460 V`, `1745 rpm`, armazón `56C`**.
  - **Ruta definitiva:** **`PLC Siemens S7-1200 → Variador de Frecuencia (VFD) → Motor trifásico (conectado en baja tensión 208–230 V 3~)`**. Ya no es hipótesis AC ni ruta principal por contactores.
  - **Exclusión estricta en `pcb-interfaz`:** Ni el VFD ni los `208–230 V AC` entran a la PCB. Quedan descartados definitivamente `BTS7960` y las señales `RPWM`, `LPWM`, `R_EN`, `L_EN`, `R_IS` y `L_IS`.

---

## 2. Arquitectura General del Sistema

```mermaid
flowchart LR
    PSU["Fuente 24 V DC PCB"] -->|"J5 + F1 4A Lento + D3 Schottky + D4 TVS + FB1 Ferrita"| P24["+24V_PROT"]
    P24 -->|"J6/J7 (LM2596)"| P5["+5V (3 A)"]
    P5 -->|"U6 (AMS1117-3.3)"| P3V3["+3V3 Lógica"]
    P5 -->|"J17-6 (E5V, JP5=E5V, JP1=OFF)"| STM["J17/J18: Nucleo-F401RE"]
    P5 -->|"J1-21 (5V_IN)"| ESP["U7: ESP32-S3-DevKitC-1"]
    P24 -->|"J8/J9 (XL4015 #1)"| S1["J2: Servo 1 MG995 (6V/5A)"]
    P24 -->|"J10/J11 (XL4015 #2)"| S2["J3: Servo 2 MG995 (6V/5A)"]

    PLC["PLC S7-1200 CPU 1214C"] -->|"Q0.7, Q1.0, Q1.1, Q0.1 (J1 → PC817, GND_PLC aislado)"| STM
    STM -->|"BC337 + 10k B-E + 1N4007 + Relés K1-K3 (NO)"| PLC
    STM -->|"BC337 + 10k B-E + Relé K4 (CH4 Fail-Safe NO + Watchdog)"| CAD["Cadena de Falla I1.1"]
    VFD["VFD 0.50 HP (Fuera de PCB)"] -->|"Contacto Falla VFD (en serie)"| CAD
    CAD -->|"I1.1 Fail-Safe"| PLC
    PLC -->|"Q1.1=FWD, Q0.1=REV, Q0.2/Q0.3=Preset"| VFD
    ESTOP["Paro de Emergencia"] -->|"Hardware STO / Enable"| VFD
    VFD -->|"208-230 V AC 3~ + PE"| MOT["Motor U.S. Motors/Emerson 0.50 HP, 1745 rpm, 56C"]

    STM -->|"PB6 PWM"| S1
    STM -->|"PB7 PWM"| S2
    STM <-->|"PC6/PC7 ↔ GPIO18/17 (UART1)"| ESP
    STM <-->|"PB8/PB9 + Pull-ups 4.7k"| I2C["J16: Reserva VL53L0X"]
    SHP["J4: Sharp GP2Y0A21 (5V)"] -->|"SHARP_AI0 → AI0+ (GND ↔ 2M)"| PLC
```

---

## 3. Auditoría de Alimentación, Tierras, Etapa de Relés y Protecciones

### 3.1 Auditoría de Tierras (`GND` vs `GND_PLC`)
- **`GND` común de baja tensión en PCB:** Une entrada 24 V (`J5.2`), TVS (`D4.1`), filtros (`C5.2`, `C6.2`), entrada/salida del buck `LM2596` (`J6.2`, `J7.2`, `C7.2`), regulador `AMS1117-3.3` (`U6.1`, `C8.2`–`C11.2`), entradas/salidas de ambos `XL4015` (`J8.2`–`J11.2`), ambos servos `MG995` (`J2.3`, `C1.2`, `C16.2`, `J3.3`, `C2.2`, `C17.2`), sensor Sharp (`J4.2`, `C3.2`, `C4.2`), STM32 Nucleo-F401RE (`J17` pines `8, 19, 20, 22`; `J18` pines `9, 20`), ESP32-S3 (`U7` pines `22, 23, 43, 44`, `C12.2`–`C15.2`), emisores de optoacopladores lado `3.3 V` (`U2.3`–`U5.3`), emisores de `BC337` (`Q1.3`–`Q4.3`), **resistencias pull-down base-emisor (`R22.2`–`R25.2`)**, LEDs (`D1.1`, `D2.1`, `D13.1`) y conector I2C (`J16.2`).
  - *Criterio de layout futuro:* Separar el camino de retorno de alta corriente de servos (`XL4015` → `J2`/`J3`) respecto a la masa limpia de lógica y del sensor analógico Sharp (`J4.2`), uniéndolos en estrella junto a la entrada de potencia.
- **`GND_PLC` aislado galvánicamente en PCB:** Conecta **exclusivamente** `J1.5` con los cátodos lado `24 V` de los 4 optoacopladores (`U2.2`–`U5.2`), sin unión interna con `GND`.

### 3.2 Capacitores, Polaridad y Alimentación de Módulos
- **`C5` (`100 µF / 50 V` en `+24V_PROT`):** Pin `+` a `+24V_PROT`, Pin `-` a `GND` ($50\text{ V} > 2 \times 24\text{ V}$).
- **`AMS1117-3.3` (`U6`):** Entrada `+5V` con `C8` (`10 µF`, `0805`) + `C9` (`100 nF`, `0805`); salida `+3V3` con `C10` (`22 µF`, polarizado provisional con ESR controlado según hoja de datos) + `C11` (`100 nF`, `0805`).
- **Desacoplo local de bucks y servos:** `C7` (`100 nF`) en salida `+5V` de `LM2596`; `C16` (`470 µF / 16 V`) + `C1` (`100 nF`) en `+6V_SERVO1`; `C17` (`470 µF / 16 V`) + `C2` (`100 nF`) en `+6V_SERVO2`.
- **Alimentación sin contienda en Nucleo y ESP32-S3:** Nucleo alimentada solo por `J17-6 (E5V)` desde `+5V` (`JP5` en `E5V`, `JP1` abierto, energizar `+24 V` antes de conectar USB ST-LINK; `J17-16 +3V3` y `J17-18 +5V` marcados `No Connect`). `ESP32-S3` (`U7`) alimentado por `J1-21 (5V_IN)` desde `+5V`, con su salida `ESP_3V3` desacoplada localmente (`C14`/`C15`) sin conectarse a `+3V3`.

### 3.3 Etapa de Relés `CH1`–`CH4`: Pull-Downs Base-Emisor `10 kΩ` (`R22`–`R25`), Orientación `D5`–`D12` y Lógica Fail-Safe + Watchdog de `CH4`
- **Diodos flyback `1N4007` (`D5, D7, D9, D11`) y LEDs (`D6, D8, D10, D12`):** Se conserva intacta la orientación corregida en `main`:
  - `1N4007` (`DO-41`): **cátodo a `+5V`** y **ánodo a `CHx_COIL_N`** (en inversa durante conducción normal y recirculando corriente inductiva al corte).
  - LEDs `0805`: **`+5V` → `330 Ω` (`R12, R14, R16, R18`) → ánodo LED → cátodo LED → `CHx_COIL_N`**.
- **Nuevas resistencias pull-down base-emisor de `10 kΩ` (`0805`) (`R22`–`R25`):**
  - Conectadas directamente entre la base de cada `BC337` (`Q1.2`–`Q4.2`) y su emisor (`GND`): `R22` en `Q1` (`CH1`), `R23` en `Q2` (`CH2`), `R24` en `Q3` (`CH3`) y `R25` en `Q4` (`CH4`).
  - **Cálculo de saturación con divisor base-emisor:** Con $V_{\text{GPIO}} = 3.3\text{ V}$, $V_{BE(\text{sat})} \approx 0.7\text{ V}$, $R_{\text{base}} = 1\text{ k}\Omega$ (`R11, R13, R15, R17`) y $R_{BE} = 10\text{ k}\Omega$ (`R22`–`R25`):

    $$I_{R_{\text{base}}} = \frac{3.3\text{ V} - 0.7\text{ V}}{1\text{ k}\Omega} = 2.60\text{ mA}, \qquad I_{R_{BE}} = \frac{0.7\text{ V}}{10\text{ k}\Omega} = 0.07\text{ mA}$$

    $$I_B = I_{R_{\text{base}}} - I_{R_{BE}} = 2.53\text{ mA}$$

    Para una corriente total de colector $I_C \approx 71.4\text{ mA}\ (\text{bobina provisional } 70\ \Omega) + 9.1\text{ mA}\ (\text{LED}) = 80.5\text{ mA}$, la ganancia forzada resulta $\beta_{\text{forzado}} = 80.5 / 2.53 \approx 31.8$, muy por debajo del $h_{FE(\min)} = 100$ del `BC337`, garantizando saturación franca ($V_{CE(\text{sat})} < 0.2\text{ V}$) cuando el GPIO está en alto y corte absoluto ($V_{BE} = 0\text{ V}$) cuando el GPIO está en `Hi-Z`.
- **Requisito obligatorio de seguridad y firmware para `CH4` (`K4` / `PB1`):**
  1. **Durante reset, arranque o pérdida de energía:** `PB1` permanece en `Hi-Z` y `R25` (`10 kΩ`) fuerza `Q4` al corte; `K4` permanece **apagado** y su contacto `NO` (`J15`) mantiene **abierta** la cadena de falla `I1.1` del PLC.
  2. **Condición de activación y watchdog:** El firmware bare-metal del STM32 **solo debe energizar `CH4` (`PB1 = 1`) después de completar la inicialización y confirmar que el sistema está sano** (reloj, temporizadores PWM, entradas/salidas y enlace serie operativos), manteniendo habilitado el **watchdog independiente (`IWDG` / `WWDG`)**. Si ocurre un bloqueo de ejecución, `HardFault` o expiración del watchdog, el reset del microcontrolador devuelve `PB1` a `Hi-Z` y `R25` desenergiza `K4` de inmediato, abriendo la cadena de falla general del PLC.

### 3.4 Criterios de Selección Pendientes: TVS (`D4`), Ferrita (`FB1`) y Fusible Lento `F1` (`4 A`)
- **Supresor TVS (`D4`, `TVS_PENDIENTE`):** Matrícula y footprint pendientes de definir sin inventar valores hasta medir la regulación real de la fuente de `24 V` y confirmar el $V_{IN,\max}$ exacto de los módulos `LM2596` y `XL4015` comprados ($V_{RWM} \ge 26\text{–}28\text{ V}$, $V_C < V_{IN,\max}$).
- **Ferrita (`FB1`, `FERRITA_>=3A_PENDIENTE`):** Matrícula y footprint pendientes; debe soportar corriente continua $I_{\text{rated}} \ge 3\text{ A}$ con baja $R_{DC}$ ($< 50\text{ m}\Omega$) y atenuación efectiva en alta frecuencia (`~100 MHz`).
- **Verificación del fusible lento de `4 A` (`F1`):** Pendiente de contrastar experimentalmente contra la corriente real de entrada a `24 V` demandada por los **dos módulos `XL4015` con ambos servos `MG995` en bloqueo simultáneo** más el consumo del `LM2596` y el pico *inrush* de encendido:

  $$I_{24V,\text{pico}} = \frac{6\text{ V} \cdot (I_{\text{stall,S1}} + I_{\text{stall,S2}})}{\eta_{\text{XL4015}} \cdot 24\text{ V}} + \frac{5\text{ V} \cdot I_{5V,\text{máx}}}{\eta_{\text{LM2596}} \cdot 24\text{ V}}$$

---

## 4. Arnés Externo de Campo y Gabinete (`PCB ↔ PLC ↔ VFD ↔ Motor`)

> [!example] 📸 Espacio para captura / foto manual — Diagrama unifilar y borneras del gabinete de potencia (PLC + VFD + Motor)
> *[Insertar fotografía del gabinete con el PLC S7-1200, el VFD de 0.50 HP, el botón de paro de emergencia y la placa de datos física del motor U.S. Motors/Emerson armazón 56C conectado en 208–230 V trifásica]*

### 4.1 Diagrama de Interconexión del Arnés Externo

```mermaid
flowchart LR
    subgraph F24["Fuentes 24 V DC"]
        PS_PCB["Fuente 24 V PCB"]
        PS_PLC["Fuente 24 V Campo/PLC<br/>(+24V_PLC / M_PLC)"]
    end

    subgraph PCB["pcb-interfaz"]
        J5["J5: Entrada 24 V"]
        J1["J1.1..4: Entradas PC817<br/>J1.5: GND_PLC (aislado)"]
        J12_14["J12..J14: CH1..CH3 (COM/NO)"]
        J15["J15: CH4 Fail-Safe NO"]
        J4["J4: Sharp (+5V / GND / SHARP_AI0)"]
    end

    subgraph PLC["PLC S7-1200 CPU 1214C"]
        DO["Salidas Relé (1L/2L = +24V_PLC):<br/>Q0.7, Q1.0, Q1.1, Q0.1, Q0.2, Q0.3"]
        DI["Entradas Digitales (1M = M_PLC):<br/>I0.6, I0.7, I1.0, I1.1, I1.2"]
        AI["Entrada Analógica:<br/>AI0+ (0+) y 2M"]
    end

    subgraph SEG["Seguridad Hardware"]
        EM1["E-Stop NC #1"]
        EM2["E-Stop NC #2"]
    end

    subgraph POT["Potencia (Fuera de PCB)"]
        VFD["Variador de Frecuencia (VFD)<br/>FWD, REV, Preset 1/2 | STO/EN | Relé Falla"]
        MOT["Motor U.S. Motors/Emerson<br/>0.50 HP, 3~, 1745 rpm, 56C<br/>Baja Tensión 208-230 V 3~"]
    end

    PS_PCB -->|"+24 V / GND"| J5
    PS_PLC -->|"+24V_PLC"| DO
    PS_PLC -->|"M_PLC (0 V)"| J1
    DO -->|"Q0.7, Q1.0, Q1.1, Q0.1 (+24 V)"| J1

    PS_PLC -->|"+24V_PLC a COM (PLC Sinking)"| J12_14
    J12_14 -->|"NO → I0.6, I0.7, I1.0"| DI

    PS_PLC -->|"+24V_PLC → J15.1"| J15
    J15 -->|"J15.2 en serie"| VFD
    VFD -->|"Contacto Falla VFD → I1.1"| DI

    J4 -->|"J4.3 SHARP_AI0 → AI0+"| AI
    J4 -->|"J4.2 GND → 2M (ref. común)"| AI

    DO -->|"Q1.1=FWD, Q0.1=REV, Q0.2/Q0.3=Presets"| VFD
    EM1 -->|"Corta STO / Enable por hardware"| VFD
    EM2 -->|"E-Stop → I1.2"| DI
    VFD -->|"U, V, W + PE (208-230 V 3~)"| MOT
```

### 4.2 Tabla de Cableado del Arnés Externo

| Tramo del Arnés | Origen (Borne) | Destino (Borne) | Nivel / Tipo de Señal | Especificación Funcional y Sinking / Sourcing |
|---|---|---|---|---|
| **1. Fuente/común 24 V para PC817** | Fuente `24 V` PLC (`+24V_PLC` y `M_PLC`) | `+24V_PLC` → comunes `1L`/`2L` del PLC; `M_PLC (0 V)` → `pcb-interfaz` `J1.5` (`GND_PLC`) | `24 V DC` / retorno aislado | Al cerrar `Q0.7` (`J1.1`), `Q1.0` (`J1.2`), `Q1.1` (`J1.3`) o `Q0.1` (`J1.4`), el PLC inyecta `+24 V` (*sourcing*) a `R1`–`R4` (`3.3 kΩ`) y retorna por `J1.5` (`GND_PLC`) sin tocar `GND` lógico de la PCB. |
| **2. Común de contactos `CH1`–`CH4` a DI del PLC** | `pcb-interfaz` `J12.1`, `J13.1`, `J14.1`, `J15.1` (`COM`) y PLC `1M` | `J12.2` → `I0.6`, `J13.2` → `I0.7`, `J14.2` → `I1.0`; `J15.2` → serie falla → `I1.1` | Contactos secos `24 V DC` | **Modo recomendado — Entradas PLC *Sinking* (contactos *Sourcing* `+24 V`):** conectar `1M` del PLC a `M_PLC (0 V)` y alimentar `COM` (`J12.1`–`J15.1`) con `+24V_PLC`. **Modo alternativo — Entradas PLC *Sourcing* (contactos *Sinking* `0 V`):** conectar `1M` a `+24V_PLC` y `COM` a `M_PLC (0 V)`. Todos los sensores del bloque `1M` deben compartir el mismo criterio. |
| **3. Referencia común para `SHARP_AI0`** | `pcb-interfaz` `J4.3` (`SHARP_AI0`) y `J4.2` (`GND`) | PLC `AI0+` (`0+`) y retorno analógico `2M` | `0.4–3.1 V` analógico + referencia `0 V` | Cablear en par trenzado desde `J4.3`/`J4.2` directo a `AI0+`/`2M`. Establece referencia común entre `GND` de la PCB y el convertidor analógico del PLC en un solo punto estrella (`2M`), manteniendo `GND_PLC` (`J1.5`) separado en la PCB. |
| **4. Salidas del PLC al VFD** | PLC `Q1.1`, `Q0.1`, `Q0.2`, `Q0.3` | VFD `DI_FWD` (adelante), `DI_REV` (reversa), `DI_PRESET1`, `DI_PRESET2` | `24 V DC` mando digital | `Q1.1` y `Q0.1` alimentan simultáneamente al VFD y a `J1.3`/`J1.4` (observación de telemetría en STM32). Si el VFD requiere común propio aislado (`DICOM`), independizar el común `2L` o intercalar relé auxiliar. |
| **5. Contacto de falla del VFD** | Relé de alarma/falla del VFD (`FAULT`, cerrado = VFD sano) | En serie con `J15.2` (`CH4_NO`) hacia entrada `I1.1` del PLC | `24 V DC` cadena fail-safe | Integra en una sola entrada (`I1.1`) la salud del VFD y la salud del STM32 (`CH4` con watchdog) sin gastar entradas adicionales del S7-1200. |
| **6. Paro de emergencia por hardware** | Botón E-Stop doble contacto (`NC #1` y `NC #2`) | `NC #1` → entrada `STO / ENABLE` por hardware del VFD; `NC #2` → PLC `I1.2` | Seguridad hardware directa | Al oprimir E-Stop se abre físicamente la habilitación del VFD cortando el par al motor con independencia total del PLC y del STM32. |
| **7. Potencia VFD → Motor** | Salida trifásica VFD `U/T1`, `V/T2`, `W/T3` + `PE` | Motor U.S. Motors/Emerson `0.50 HP`, `1745 rpm`, armazón `56C` | **`208–230 V AC` `3~`** + tierra física `PE` | Configurar los puentes de la caja de bornes del motor para **baja tensión `208–230 V`** (no `460 V`) y aterrizar sólidamente la carcasa `56C` al borne `PE` del VFD/gabinete. |

---

## 5. Sockets de Nucleo-F401RE y Reserva I2C1

### 5.1 Dos Sockets Hembra `2×19` (`J17`, `J18`)
- Se reemplazó el footprint erróneo `ST_Morpho_Connector_144_STLink` (148 pads de Nucleo-144) por los símbolos `NUCLEO-F401RE_CN7_PROV` (`J17`) y `NUCLEO-F401RE_CN10_PROV` (`J18`) en `pcb-interfaz/lib/pcb_interfaz_prov.kicad_sym`, asociados al footprint provisional `pcb_interfaz_prov:Socket_2x19_Morpho_P2.54mm_PROV` (impares a la izquierda `x = 0`, pares a la derecha `x = 2.54 mm` según **ST UM1724 / MB1136**).
- **La separación centro-a-centro entre `J17` (`CN7`) y `J18` (`CN10`) queda bloqueada como pendiente de medir con calibrador sobre la Nucleo-F401RE física antes del layout.**

### 5.2 Reserva I2C1 (`J16`, `R20`, `R21`) para `VL53L0X`
- Conector hembra `J16` (`PinSocket_1x04_P2.54mm_Vertical`: `+3V3`, `GND`, `I2C1_SCL` en `PB8`, `I2C1_SDA` en `PB9`) con resistencias pull-up `R20` y `R21` de `4.7 kΩ` (`0805`) hacia `+3V3`.

---

## 6. Verificación ERC Completa, Redes y Auditoría de Footprints

### 6.1 Reporte ERC Completo tras Correcciones (KiCad 10.0.8 — Sin Maquillar)
- **Severidad evaluada:** `info` / `warning` / `error` (vía `konnect-eda` con bibliotecas globales y locales cargadas).
- **Errores (`errors`):** **`0`**
- **Huérfanos (`find_orphan_items`):** **`0`**
- **Cortos (`find_shorted_nets`):** **`0`**
- **Solapamientos (`check_schematic_overlaps`):** **`0`** (`91/91` símbolos resueltos: `89` componentes físicos + `2` `PWR_FLAG`)
- **Advertencias (`warnings`):** **`1`**

| # | Regla ERC | Severidad | Etiqueta / Coordenada | Motivo Técnico (Esperado) |
|---|---|---|---|---|
| 1 | `isolated_pin_label` | `warning` | `SHARP_AI0` (`J4` pin 3, `x=259.08, y=109.22`) | La salida analógica del sensor Sharp `GP2Y0A21YK0F` sale directamente por el arnés externo desde `J4.3` hasta `AI0+` del PLC S7-1200 (con referencia `J4.2 GND ↔ 2M`), sin entrar al STM32. No se duplica borne para respetar la bornera real de 3 posiciones. |

### 6.2 Verificación de Netlist para `R22`–`R25` y `Q1`–`Q4`
Verificado mediante exportación de netlist de KiCad 10 (`kicad-cli sch export netlist`):
- `Net-(Q1-B)`: `R11.2`, `Q1.2 (B)`, `R22.1` | `R22.2` → `GND` (`Q1.3 E`).
- `Net-(Q2-B)`: `R13.2`, `Q2.2 (B)`, `R23.1` | `R23.2` → `GND` (`Q2.3 E`).
- `Net-(Q3-B)`: `R15.2`, `Q3.2 (B)`, `R24.1` | `R24.2` → `GND` (`Q3.3 E`).
- `Net-(Q4-B)`: `R17.2`, `Q4.2 (B)`, `R25.1` | `R25.2` → `GND` (`Q4.3 E`).
- Total de redes en el diseño: **`41` redes etiquetadas** + nodos locales internos verificados; aislamiento `GND` vs `GND_PLC` intacto.

### 6.3 Componentes sin Footprint
- **Símbolos virtuales sin footprint (`2`):** `#FLG01` y `#FLG02` (`power:PWR_FLAG`, directivas de ERC).
- **Componentes físicos sin footprint:** **`0`** (los **89 componentes físicos** cuentan con footprint confirmado o provisional asignado).

---

## 7. BOM Preliminar Actualizada (`89` Componentes Físicos)

*(Sincronizada con [BOM_preliminar_pcb-interfaz.csv](BOM_preliminar_pcb-interfaz.csv))*

| Cant. | Referencias | Valor | Encapsulado / Footprint KiCad | Estado Valor / FP |
|---:|---|---|---|---|
| 9 | `C1–C3, C6–C7, C9, C11–C12, C14` | `100nF` | `Capacitor_SMD:C_0805_2012Metric` | **CONFIRMADO** |
| 4 | `C4, C8, C13, C15` | `10uF` | `Capacitor_SMD:C_0805_2012Metric` | **CONFIRMADO** |
| 1 | `C5` | `100uF_50V` | `Capacitor_THT:CP_Radial_D8.0mm_P3.50mm` | **PROVISIONAL** (medir cuerpo/paso) |
| 1 | `C10` | `22uF_TANT_PROV` | `Capacitor_THT:CP_Radial_D5.0mm_P2.00mm` | **PROVISIONAL** (verificar ESR AMS1117 y paso) |
| 2 | `C16, C17` | `470uF_16V_PROV` | `Capacitor_THT:CP_Radial_D8.0mm_P3.50mm` | **PROVISIONAL** (medir cuerpo/paso) |
| 7 | `D1–D2, D6, D8, D10, D12–D13` | `LED (0805)` | `LED_SMD:LED_0805_2012Metric` | **CONFIRMADO** (`D6,8,10,12` orientación OK) |
| 1 | `D3` | `SB560_POL_INV_PROV` | `Diode_THT:D_DO-201AD_P15.24mm_Horizontal` | **PROVISIONAL** (verificar Schottky comprado) |
| 1 | `D4` | `TVS_PENDIENTE` | `Diode_THT:D_DO-15_P12.70mm_Horizontal` | **PENDIENTE** matrícula y footprint |
| 4 | `D5, D7, D9, D11` | `1N4007` | `Diode_THT:D_DO-41_SOD81_P10.16mm_Horizontal` | **CONFIRMADO** (orientación flyback OK) |
| 1 | `F1` | `4A_LENTO` | `Fuse:Fuseholder_Cylinder-5x20mm_Stelvio-Kontek_PTF78_Horizontal_Open` | **PENDIENTE** verificar c/ bloqueo `2× XL4015` / FP **PROVISIONAL** |
| 1 | `FB1` | `FERRITA_>=3A_PENDIENTE` | `Inductor_THT:L_Axial_L9.5mm_D4.0mm_P12.70mm_Horizontal_Fastron_SMCC` | **PENDIENTE** matrícula y footprint |
| 1 | `J1` | `PLC_IN_24V` | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-5_1x05_P5.00mm_Horizontal` | **PROVISIONAL** (KF301 paso `5.00 mm`) |
| 2 | `J2, J3` | `SERVO_1, SERVO_2` | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-3_1x03_P5.00mm_Horizontal` | **PROVISIONAL** (verificar paso `5.00 mm` e $I_{\max}$ servos) |
| 1 | `J4` | `SHARP_GP2Y0A21` | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-3_1x03_P5.00mm_Horizontal` | **PROVISIONAL** (KF301 paso `5.00 mm`) |
| 11 | `J5–J15` | `24V, LM2596, 2× XL4015, Relés CH1–4` | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-2_1x02_P5.00mm_Horizontal` | **PROVISIONAL** (verificar paso `5.00 mm` e $I_{\max}$ en `J8`–`J11`) |
| 1 | `J16` | `I2C_VL53L0X_PROV` | `Connector_PinSocket_2.54mm:PinSocket_1x04_P2.54mm_Vertical` | **PROVISIONAL** (reserva I2C1) |
| 2 | `J17, J18` | `NUCLEO_CN7/CN10_2x19_PROV` | `pcb_interfaz_prov:Socket_2x19_Morpho_P2.54mm_PROV` | **PROVISIONAL** (**PENDIENTE** medir separación CN7–CN10) |
| 4 | `K1–K4` | `SRD-05VDC-SL-C_PROV` | `Relay_THT:Relay_SPDT_SANYOU_SRD_Series_Form_C` | **PROVISIONAL** (**PENDIENTE** confirmar relé exacto y pines) |
| 4 | `Q1–Q4` | `BC337` | `Package_TO_SOT_THT:TO-92_Inline` | **CONFIRMADO** |
| 4 | `R1–R4` | `3.3k` | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** |
| 4 | `R5–R8` | `10k` (pull-up PC817) | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** (total `8× 10k 0805` con `R22`–`R25`) |
| 4 | `R22–R25` | `10k` (pull-down B-E `Q1`–`Q4`) | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** *(agregados en Rev 1.1)* |
| 7 | `R9–R10, R12, R14, R16, R18–R19` | `330` | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** |
| 4 | `R11, R13, R15, R17` | `1k` | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** |
| 2 | `R20, R21` | `4.7k` | `Resistor_SMD:R_0805_2012Metric` | **CONFIRMADO** |
| 4 | `U2–U5` | `PC817` | `Package_DIP:DIP-4_W7.62mm` | **CONFIRMADO** |
| 1 | `U6` | `AMS1117-3.3` | `Package_TO_SOT_SMD:SOT-223-3_TabPin2` | **CONFIRMADO** |
| 1 | `U7` | `ESP32-S3-DevKitC-1_PROV` | `pcb_interfaz_prov:ESP32-S3-DevKitC-1_2x22_Socket_PROV` | **PROVISIONAL** (**PENDIENTE** pinout/footprint real y antena) |

---

## 8. Pendientes Explícitos que Bloquean el Layout

> [!warning] Ningún valor o medida pendiente ha sido inventado; todos los puntos siguientes deben cerrarse con piezas reales antes de abrir `pcb-interfaz.kicad_pcb`:

1. **Matrícula y footprint real de TVS (`D4`) y ferrita (`FB1`, $\ge 3\text{ A}$):** seleccionar matrícula comercial disponible tras medir la fuente de `24 V` y verificar el voltaje máximo de entrada de los bucks `LM2596` y `XL4015` comprados.
2. **Verificación experimental del fusible lento de `4 A` (`F1`) y portafusible:** medir la corriente real de entrada en `24 V` alimentando simultáneamente los dos módulos `XL4015` con los servos `MG995` en condición de bloqueo (*stall*) más el consumo de `+5 V`, y medir con calibrador el portafusible `5×20 mm` adquirido.
3. **Footprint, dimensiones y pinout real del devkit `ESP32-S3` (`U7`):** confirmar número de pines por hilera (`22` vs `20`), separación entre hileras (`22.86 mm` vs `25.40 mm`), ubicación física de `5V`, `GND`, `GPIO17` y `GPIO18`, y voladizo de la antena PCB para trazar el *keepout* sin cobre.
4. **Separación real entre sockets `CN7` y `CN10` de la `Nucleo-F401RE` (`J17`, `J18`):** medir con calibrador la distancia exacta centro-a-centro entre las dos tiras `2×19` (`~60.96 mm` nominales) y el despeje mecánico del puerto USB del ST-LINK.
5. **Relé exacto de `5 V` (`K1`–`K4`):** verificar matrícula comprada frente al provisional `SRD-05VDC-SL-C`, medir paso exacto de sus 5 pines (`COM`, `NO`, `NC`, bobina) y medir la resistencia DC de bobina con multímetro.
6. **Borneras `KF301` (`J1`–`J15`) y corriente admisible para servos:** confirmar paso exacto de `5.00 mm` (no `5.08 mm`), diámetro de pin, dimensiones de carcasa y corriente continua/pico soportada por las borneras de `XL4015` y servos (`J8`–`J11`, `J2`–`J3`), además de validar el rango de operación a `6 V` en los `MG995` comprados.
7. **Medidas con calibrador de componentes THT restantes:** diodo Schottky `D3`, capacitores radiales `C5`, `C10`, `C16`, `C17` y dimensiones/barrenos mecánicos de los módulos externos `LM2596` y `2× XL4015`.

---

## 9. Registro Visual Actualizado del Esquemático (Revisión 1.1)

- **PDF vectorial regenerado (incluye corrección `D5`–`D12` + `R22`–`R25` + nota `CH4`):** [pcb-interfaz_esquematico_rev1.pdf](pcb-interfaz_esquematico_rev1.pdf)
- **PNG de alta resolución regenerado (`3600 × 2546 px`, hoja A3):**
![Esquemático Cierre Rev 1.1](capturas/esquematico_cierre_rev1.png)

> [!example] 📸 Espacio para captura manual — Esquemático Revisión 1.1 en KiCad 10 Eeschema y mediciones con calibrador
> *[Insertar captura de KiCad 10 mostrando el Bloque 4 con `R22`–`R25` (`10 kΩ` B-E), `D5`–`D12` corregidos y la ventana ERC con `0` errores y `1` warning esperado (`SHARP_AI0`), seguida de las fotos de medición con calibrador antes de pasar a PCB Editor]*

## Actualización 8 dic 2026 — variantes definidas y colocación previa

Se cerraron las variantes de compra y medidas estándar: ESP32-S3-DevKitC-1 25.4 × 62.74 mm, 2×22, paso 2.54 mm, filas 22.86 mm y antena libre 8.00 mm; Nucleo Morpho CN7–CN10 2×19 con separación 60.96 mm; relés SRD-05VDC-SL-C; borneras KF301-5.0 paso 5.00 mm y taladro 1.2 mm; TVS D4 P6KE30A DO-15; ferrita FB1 Laird 28L0138-40R-10 axial 8.89 × 3.51 mm, 135 Ω a 100 MHz, 5 A, Rdc 10 mΩ; fusible F1 lento 4 A verificado por cálculo (≈1.78 A con ambos MG995 bloqueados a 2.5 A más lógica; ≈3.25 A al límite de diseño XL4015).

El esquemático quedó actualizado en D4/FB1 y footprints exactos en librería local `pcb_interfaz`. La PCB tiene colocación previa sin segmentos de ruteo ni Gerbers. Pendiente antes de fabricar: cotejar físicamente las piezas compradas contra estas variantes.

## Revisión 1.3 — Layout completo, ruteo, DRC y Gerbers (8 dic 2026)

Placa **192 × 138 mm**, 2 capas, cobre **1 oz**, 93 footprints (89 físicos +
4 barrenos M3 H1–H4), contorno Edge.Cuts y barrenos de fijación definidos.
Borneras KF301-5.0 en bordes, antena ESP32-S3 con keepout sin cobre en
F.Cu/B.Cu, Nucleo CN7–CN10 separados 60.96 mm, plano GND en B.Cu, vertido
+3V3 en F.Cu alrededor del AMS1117 (U6) para disipación, GND_PLC aislado
de GND (solo se unen fuera de la PCB según arnés). Ruteo con Freerouting
2.1.0 desde DSN exportado por KiCad 10.0.8 + corrección manual de 1 conexión.
**DRC (KiCad 10.0.8, severity-all, zonas rellenadas): 0 violaciones,
0 pads sin conectar, 0 errores de footprint.** Gerbers + drill en `gerbers/`.
Imagen: `Documentacion PCB/capturas/pcb_layout.png`. Antes de fabricar:
cotejar físicamente las variantes compradas.

### Capas de cobre y vías (cómo leer el visor 3D)

La placa tiene **2 capas de cobre**: **F.Cu** es la capa de arriba, donde
van los componentes, y **B.Cu** es la capa de abajo, donde quedó el
**plano GND** (una lámina grande de cobre de tierra; el vertido +3V3 del
AMS1117 va en F.Cu). Una pista puede cambiar de capa mediante una **vía**:
un barreno metalizado que conecta F.Cu con B.Cu. Así una pista baja por una
vía, cruza por debajo de otra pista sin tocarla y sube por otra vía, como
un puente entre pisos; el puntito donde una pista "termina" en el visor es
esa vía. En el **visor 3D de KiCad** las pistas de B.Cu se dibujan
semitransparentes a través de la placa, por lo que parecen estar "volando"
o flotando sobre la superficie: en realidad van por la cara de abajo. Para
ver cada capa por separado, en el panel de apariencia del visor se apaga el
ojo de B.Cu o el de F.Cu.

### Cálculo de ancho de pista y espaciado (evidencia)

Normativa aplicada de verdad: **IPC-2221 §6.2** (ancho por corriente,
fórmula `I = k·ΔT^0.44·A^0.725`, k=0.048 capa externa, A en mil²) y
**IPC-2221B Tabla 6-1** (espaciado por voltaje: 0–15 V y 16–30 V, columna
B2 externa sin recubrir = 0.10 mm; A6 terminales sin recubrir 16–30 V =
0.25 mm). Parámetros: cobre 1 oz (35 µm = 1.378 mil), ΔT = 10 °C, capas
externas F.Cu/B.Cu. En la calculadora de KiCad (PCB Calculator →
Track Width): se introduce corriente, ΔT=10 °C, espesor 35 µm y capa
externa; la salida coincide con la fórmula anterior. Valores por clase:

| Clase / redes | Corriente diseño | Ancho calculado IPC-2221 | Ancho aplicado | Espaciado aplicado |
|---|---|---|---|---|
| PWR24 (+24V_RAW/POL/PROT) | 3.25 A (límite XL4015) | 1.53 mm | 1.8 mm | 0.30 mm |
| SERVO (+6V_SERVO1/2) | 2.5 A (MG995 bloqueado) | 1.06 mm | 1.5 mm | 0.25 mm |
| PWR5 (+5V) | 1.2 A | 0.39 mm | 0.6 mm | 0.20 mm |
| PWR3V3 (+3V3, ESP_3V3) | 0.6 A pico ESP32 | 0.15 mm | 0.4 mm | 0.20 mm |
| GNDC (GND) | retorno servos/lógica | — (plano B.Cu) | 1.0 mm + plano | 0.20 mm |
| PLC24 (IN_24V_*, GND_PLC) | ~7 mA LED PC817, 24 V | despreciable | 0.4 mm | 0.30 mm |
| Default (lógica/PWM/UART/relés) | ≤0.1 A | 0.013 mm | 0.25 mm | 0.20 mm |

Todos los anchos aplicados superan el mínimo calculado y el espaciado
supera el mínimo IPC-2221B Tabla 6-1 para ≤30 V (0.10 mm B2 / 0.25 mm A6).
Las clases quedaron guardadas en `pcb-interfaz.kicad_pro`
(net_settings) y el DRC las verificó sin violaciones.

### Modelos 3D (8 dic 2026)

Modelos 3D paramétricos VRML en `pcb-interfaz/lib/3dmodels/` para
sockets Nucleo CN7/CN10, sockets ESP32-S3, borneras KF301-5.0 y ferrita
FB1 (Laird 28L0138-40R-10; fusible = F1). Aproximaciones visuales con
medidas ya definidas, sin cambios eléctricos ni de ruteo. DRC: 0/0.

## Modelos 3D reales
STEP oficiales KiCad `kicad-packages3D` en `pcb-interfaz/lib/3dmodels/`: PinSocket 2x19 (Nucleo), 2× PinSocket 1x22 separados 22.86 mm (ESP32-S3), Phoenix MKDS-1,5 paso 5.00 mm (borneras KF301, equivalente visual) y Fastron SMCC axial L9.5×Ø4.0 paso 12.70 mm como aproximación visual de FB1 Laird 8.89×Ø3.51 mm. DRC 0 violaciones / 0 sin conectar.

Corrección de alineación sockets Nucleo: el STEP 2x19 trae columnas en x=0/-2.54 mm y los pads J17/J18 en x=0/+2.54 mm; offset 3D corregido a x=+2.54 mm (solo visual, pads/redes/ruteo intactos). U7 y borneras sin offset. DRC 0/0.

## Logo Spider-Man en serigrafía

Imagen de Victor convertida a footprint monocromo F.SilkS
`Logo_SpiderMan_SilkS_18x20mm` en la esquina libre junto a los relés
(debajo de K4/J15, sin tapar pads ni H4). Corregido a lineart: solo tinta
negra de la imagen (contornos, ojos y telaraña), 22 × 24.4 mm, centro
(209, 153.5) mm; ya no es silueta blanca sólida.
DRC KiCad 10.0.8: 0 violaciones, 0 sin conectar. Gerber F_Silkscreen regenerado.
