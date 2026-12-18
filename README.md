# PCB de interfaz STM32 — `pcb-interfaz`

Proyecto KiCad 10 de la tarjeta de interfaz del sistema embebido del trabajo
terminal **“Prototipo de sistema didáctico de banda transportadora para
enseñanza y capacitación en automatización industrial mediante PLC”**
(IPN-UPIIH).

> **Estado actual del repositorio: revisión 1.3 — Esquemático verificado en
> ERC (`0` errores, `1` warning esperado `SHARP_AI0`), layout completo de
> `192 × 138 mm` en 2 capas, DRC con `0` violaciones y `0` pads sin conectar,
> Gerbers, BOM y documentación incluidos. Antes de fabricar se deben cotejar
> físicamente los componentes comprados contra los footprints definidos.**
>
> Este README es la especificación viva de trabajo de la PCB y de su arnés
> externo hacia el gabinete del PLC y del variador de frecuencia (VFD).

## Vista del diseño

| Layout de la PCB | Vista 3D con modelos |
|---|---|
| ![Layout de la PCB de interfaz](Documentacion%20PCB/capturas/pcb_layout.png) | ![Vista 3D de la PCB de interfaz](Documentacion%20PCB/capturas/pcb_3d_modelos.png) |
| Ruteo y colocación de componentes en KiCad. | Modelos 3D para verificar encajes, conectores y altura de componentes. |

### Esquemático completo

![Esquemático completo de la PCB de interfaz](Documentacion%20PCB/capturas/esquematico_completo_rev1.png)

El PDF del esquemático está en
[`Documentacion PCB/pcb-interfaz_esquematico_rev1.pdf`](Documentacion%20PCB/pcb-interfaz_esquematico_rev1.pdf),
la lista de materiales en
[`Documentacion PCB/BOM_preliminar_pcb-interfaz.csv`](Documentacion%20PCB/BOM_preliminar_pcb-interfaz.csv)
y los archivos de fabricación en [`gerbers/`](gerbers/).
>
> Cada dato está marcado como **CONFIRMADO**, **PROVISIONAL** o **PENDIENTE**.
> Lo marcado como provisional o pendiente no está congelado para fabricación
> hasta verificarse físicamente contra los componentes comprados.

## Cambio principal de la revisión 1.1 (Motor trifásico + VFD confirmados)

Quedó **CONFIRMADO** el motor de la banda transportadora y su ruta principal de
control:

- **Motor confirmado:** **U.S. Motors / Emerson `0.50 HP` (`0.37 kW`), AC
  trifásico, `208/230/460 V`, `1745 rpm`, armazón `56C`**.
- **Ruta principal de potencia y control:** **`PLC → VFD → motor trifásico`**
  cableado en **baja tensión `208–230 V` trifásica**. Ya **no** es hipótesis AC
  ni contactor como ruta principal.
- **Separación total respecto a la PCB:** La potencia del motor y el variador
  de frecuencia (VFD) quedan **fuera de la PCB**, en el gabinete de potencia.
  En `pcb-interfaz` no entra `110/208/220/230 V AC`.
- **Descarte definitivo de `BTS7960`:** El módulo `BTS7960/IBT-2` y las señales
  DC (`RPWM`, `LPWM`, `R_EN`, `L_EN`, `R_IS`, `L_IS`) quedan descartados del
  diseño.
- **Rol del STM32 y de `CH4`:** El STM32 observa marcha (`Q1.1`) y dirección
  (`Q0.1`) para telemetría, genera el PWM de los 2 servos `MG995`, traduce
  color/QR hacia el PLC (`CH1`–`CH3`) y gobierna **`CH4` como relé fail-safe
  `NO` en la cadena de falla general (`I1.1`)**, manteniéndolo **apagado
  durante reset/arranque** gracias a resistencias pull-down base-emisor de
  `10 kΩ` (`0805`) en `Q1`–`Q4` y energizándolo únicamente cuando el firmware
  confirma sistema sano con **watchdog** activo.

## Fuentes de esta especificación

- Diseño detallado v6 del trabajo terminal (arquitectura, PCB, EMI/EMC y mapa
  de puertos).
- Documento de Embebido alineado al extenso, commit `6f17a90` del repo
  `victor22-te/Trabajo-Terminal-Estructura-`.
- Decisiones de Victor del 7 y 8 de diciembre de 2026 en **Sistemas embebidos
  — TT** (confirmación de motor U.S. Motors/Emerson `0.50 HP` trifásico
  `208/230/460 V` armazón `56C`, control `PLC → VFD → motor`, pull-downs
  `10 kΩ` base-emisor en `Q1`–`Q4`, lógica fail-safe + watchdog de `CH4` y
  definición del arnés externo).
- Práctica previa en KiCad `Led-prueba` (7 de diciembre de 2026, ERC y DRC en
  cero), que validó el flujo de trabajo con KiCad 10.

---

## 1. Qué es esta PCB y qué no es

### Qué es

Es la **tarjeta de interfaz de baja tensión (`24 V DC / 6 V / 5 V / 3.3 V`)**
del sistema. Une en una sola placa:

- **STM32 Nucleo-F401RE** en dos sockets hembra `2×19` (`J17` `CN7` y `J18`
  `CN10`), reemplazable y alimentada por `E5V`.
- **ESP32-S3** en socket hembra (`U7`), como pasarela WiFi/MQTT de telemetría
  con antena libre.
- **4 entradas de comando/observación desde el PLC (`24 V` → `3.3 V`)**,
  aisladas galvánicamente con optoacopladores **PC817 DIP-4** (`GND_PLC`
  separado de `GND`).
- **4 salidas hacia el PLC mediante etapa de relés (`CH1`–`CH4`)** armada en la
  propia PCB con `BC337` (`TO-92`), resistencia de base `1 kΩ` (`0805`),
  **pull-down base-emisor `10 kΩ` (`0805`)**, diodo flyback `1N4007` (`DO-41`)
  y LED indicador con `330 Ω` (`0805`).
- **Alimentación protegida de baja tensión:** entrada `24 V DC`, fusible lento
  `4 A` (pendiente de verificar frente a bloqueo de servos), diodo Schottky
  contra polaridad inversa, TVS y ferrita $\ge 3\text{ A}$, interconexión por
  borneras hacia buck `LM2596` (`+5 V / 3 A`) y dos bucks `XL4015` (`6 V / 5 A`
  cada uno, uno por servo), más regulador `AMS1117-3.3` (`SOT-223`) para lógica
  `+3.3 V`.
- **Reserva I2C1 (`J16`)** con pull-ups de `4.7 kΩ` (`0805`) para sensor
  `VL53L0X` futuro.
- **Borneras de campo** (`KF301` paso `5.00 mm` provisionales) para `24 V`,
  PLC, servos `MG995` y sensor analógico `Sharp GP2Y0A21YK0F`.

### Qué no es

Esta PCB no es:

- Una placa con STM32 o ESP32 soldados directamente en silicio. Ambos módulos
  van en sockets hembra.
- La etapa de potencia del motor: **no lleva VFD, contactores, guardamotor,
  `BTS7960` ni corriente del motor**.
- Una placa con tensión de red AC (`110/208/220/230/460 V AC`). La tensión
  máxima en la PCB es `24 V DC`.
- Una placa de procesamiento de visión (no lleva cámara `OV2640`).

---

## 2. Arquitectura general

```text
                         ┌─────────────────────────────────────────┐
Webcam ─► Computadora ─► │ STM32 Nucleo-F401RE (en pcb-interfaz)   │
  color y QR por USB     │  - PWM servos MG995 (PB6, PB7)          │
                         │  - Relés CH1-CH3 al PLC (color y QR)    │
                         │  - Relé CH4 fail-safe NO + watchdog     │
                         │  - Telemetría UART6 (PC6/PC7)           │
                         └───────────────────┬─────────────────────┘
                                             │
PLC Siemens S7-1200 ── Q0.7,Q1.0,Q1.1,Q0.1 ─►├─ PC817 (24V → 3.3V, GND_PLC aislado)
PLC Siemens S7-1200 ◄─ I0.6,I0.7,I1.0,I1.1 ──┴─ Contactos secos NO CH1-CH4

PLC S7-1200 ── FWD, REV, Preset 0/1 ──► VFD (fuera de PCB) ──► Motor U.S. Motors/Emerson
PLC S7-1200 ◄─ Contacto falla VFD ──────┘   (208-230 V 3~)     0.50 HP, 3~, 1745 rpm, 56C
Paro de emergencia (E-Stop) ──────────► Corte por hardware de habilitación del VFD (STO/EN)

STM32 ── UART1 (GPIO18/17) ─► ESP32-S3 ─► WiFi/MQTT ─► Telemetría
Sharp GP2Y0A21YK0F (5V/GND en PCB) ─► SHARP_AI0 directo a AI0+ del PLC (ref. GND ↔ 2M)
HMI Delta DOP-107WV ◄─ Modbus TCP (puerto 502) ─► PLC S7-1200
```

### Jerarquía de control

**CONFIRMADO:** el PLC gobierna la secuencia industrial por encima del
microcontrolador:

- El **PLC S7-1200** gobierna el **VFD** (marcha adelante, marcha reversa y
  velocidades preset), supervisa la cadena de falla general (`I1.1`, que une en
  serie la falla del VFD y el contacto `NO` fail-safe de `CH4`) y comanda los
  desviadores.
- El **paro de emergencia** corta por hardware la habilitación del VFD.
- El **STM32** acciona los servos `MG995` bajo permiso del PLC, reporta
  clasificación de visión al PLC, mantiene cerrado `CH4` solo mientras el
  sistema embebido esté sano (supervisado por watchdog) y observa marcha y
  dirección del motor hacia el VFD para telemetría.
- La **ESP32-S3** actúa exclusivamente como pasarela WiFi/MQTT.

### Equipos principales

| Equipo | Dato | Estado |
|---|---|---|
| PLC | Siemens S7-1200 CPU 1214C AC/DC/RLY, `6ES7 214-1BG40-0XB0` | **CONFIRMADO** |
| HMI | Delta DOP-107WV, Modbus TCP, `MB_SERVER`, puerto 502 | **CONFIRMADO** |
| Motor | U.S. Motors / Emerson `0.50 HP`, AC trifásico, `208/230/460 V`, `1745 rpm`, armazón `56C` | **CONFIRMADO** |
| Accionamiento | Variador de frecuencia (VFD) `>= 0.50 HP (0.37 kW)` fuera de la PCB, salida `208–230 V` `3~` | **CONFIRMADO** arquitectura / modelo exacto **PENDIENTE** |
| Microcontrolador | STM32 Nucleo-F401RE en dos sockets hembra `2×19` (`J17`, `J18`) | **CONFIRMADO** placa / separación física **PENDIENTE** medir |
| Pasarela | ESP32-S3 en socket hembra (`U7`), antena libre | **CONFIRMADO** familia / footprint y pinout real **PENDIENTE** |
| Servos | 2× MG995, compuerta y desviador (`6 V`, capacidad total `10 A`) | **CONFIRMADO** rol / corriente bloqueo real **PENDIENTE** medir |
| Sensor de altura | Sharp GP2Y0A21YK0F alimentado en PCB, salida directa a `AI0` del PLC | **CONFIRMADO** |

---

## 3. Motor AC trifásico y control por VFD fuera de la PCB

### Datos confirmados del motor y conexión en baja tensión

- **Marca:** U.S. Motors / Emerson.
- **Potencia y velocidad:** `0.50 HP` (`0.37 kW`), `1745 rpm` nominales (4
  polos a `60 Hz`).
- **Alimentación nominal:** AC trifásico doble tensión `208/230/460 V`.
- **Armazón mecánico:** NEMA `56C` (brida C acoplada al reductor de la banda).
- **Configuración eléctrica en el prototipo:** La caja de bornes del motor se
  conecta en el esquema de **baja tensión (`208–230 V` trifásica)** según su
  placa de conexiones (9 puntas / doble estrella o doble triángulo según placa
  impresa del motor), alimentada directamente desde las terminales `U / V / W`
  del VFD más conductor de tierra física `PE` al chasis.
- **Pendiente de levantar de la placa/gabinete:** corriente nominal exacta
  (`FLA` a `208–230 V`) para parametrizar la protección térmica electrónica del
  VFD, relación del reductor mecánico y modelo exacto del VFD comprado.

### Ruta de control `PLC → VFD → Motor`

- **RUN adelante (`FWD`):** salida del PLC `Q1.1` hacia entrada digital de
  marcha adelante del VFD (y derivada en paralelo a `J1.3` de `pcb-interfaz`
  para observación del STM32).
- **RUN reversa (`REV`):** salida del PLC `Q0.1` hacia entrada digital de
  marcha reversa/dirección del VFD (con enclavamiento mutuo en ladder y en
  parámetros del VFD; derivada en paralelo a `J1.4` de `pcb-interfaz`).
- **Velocidades preset:** salidas del PLC `Q0.2` y `Q0.3` hacia entradas
  digitales multi-velocidad (`Preset Speed 1 / 2`) del VFD. El S7-1200 CPU
  1214C no posee salida analógica integrada, por lo que las velocidades fijas
  escalonadas por entradas digitales evitan módulos extra.
- **Cadena de falla general (`I1.1`):** el contacto seco de falla/alarma del
  VFD se conecta **en serie** con el contacto `NO` de `CH4` (`J15`) de
  `pcb-interfaz` hacia `I1.1`. La cadena opera en lógica **fail-safe** (`1` =
  sistema sano; `0` = falla de VFD, falla/reset del STM32 o cable abierto).
- **Paro de emergencia por hardware:** corta físicamente la entrada de
  habilitación por hardware del VFD (`STO` / `Enable` / circuito de habilitación
  segura), deteniendo el par del motor sin depender del software del PLC ni del
  STM32, además de notificar al PLC (`I1.2` o cadena de seguridad).

---

## 4. Mapa de señales PLC y PCB (`pcb-interfaz`)

### 4.1 Entradas a la PCB: PLC hacia STM32 (Bloque 3)

**CONFIRMADO:** 4 optoacopladores `PC817` (`U2`–`U5`, `DIP-4`), resistencias
limitadoras `R1`–`R4` de `3.3 kΩ` (`0805`, $\sim 6.9\text{ mA}$ @ `24 V`) y
pull-ups `R5`–`R8` de `10 kΩ` (`0805`) a `+3V3`. Tierra de entrada `GND_PLC`
(`J1.5`) **aislada galvánicamente** de `GND` lógico.

| Borne `J1` | Señal PLC | Función en el sistema | Pin STM32 | Lógica en GPIO | Estado |
|---|---|---|---|---|---|
| `J1.1` | `Q0.7` | Comando servo 1 (compuerta) | `PC0` (`J17-38`) | Activa en bajo (`24 V` → `0`) | **CONFIRMADO** |
| `J1.2` | `Q1.0` | Comando servo 2 (desviador) | `PC1` (`J17-36`) | Activa en bajo (`24 V` → `0`) | **CONFIRMADO** |
| `J1.3` | `Q1.1` | Observación de RUN adelante al VFD | `PC2` (`J17-35`) | Activa en bajo (`24 V` → `0`) | **CONFIRMADO** |
| `J1.4` | `Q0.1` | Observación de RUN reversa al VFD | `PC3` (`J17-37`) | Activa en bajo (`24 V` → `0`) | **CONFIRMADO** |
| `J1.5` | `0 V` (`M`) | Retorno aislado `GND_PLC` de `U2`–`U5` | *(Aislado)* | Referencia lado 24 V | **CONFIRMADO** |

### 4.2 Salidas de la PCB: STM32 hacia PLC por relés `CH1`–`CH4` (Bloque 4)

**CONFIRMADO (topología):** Etapa discreta en la PCB por cada canal (`K1`–`K4`
`SRD-05VDC-SL-C` `5 V` provisional):

```text
GPIO STM32 ──► R_base (1 kΩ, 0805) ──┬──► Base BC337 (Q1..Q4, TO-92)
                                     │       ├── Emisor ──► GND
                 R_pd (10 kΩ, 0805) ─┴──► GND└── Colector (`CHx_COIL_N`):
                                                    ├── Bobina relé 5 V ──► +5V
                                                    ├── Ánodo 1N4007 (cátodo a +5V)
                                                    └── Cátodo LED 0805 ──► 330 Ω ──► +5V

Contacto seco NO (COM / NO) ──► Bornera KF301 2 pos (J12..J15) ──► Entrada PLC
```

| Canal | Relé / Bornera | Función | Entrada PLC | Pin STM32 | Estado |
|---|---|---|---|---|---|
| `CH1` | `K1` / `J12` | Color bit 0 (contacto `NO`) | `I0.6` | `PA6` (`J18-13`) | **CONFIRMADO** |
| `CH2` | `K2` / `J13` | Color bit 1 (contacto `NO`) | `I0.7` | `PA7` (`J18-15`) | **CONFIRMADO** |
| `CH3` | `K3` / `J14` | QR válido (contacto `NO`) | `I1.0` | `PB0` (`J17-34`) | **CONFIRMADO** |
| `CH4` | `K4` / `J15` | Salud STM32 en cadena de falla (fail-safe `NO`) | `I1.1` (en serie con falla VFD) | `PB1` (`J18-24`) | **CONFIRMADO** |

#### Regla obligatoria de seguridad y firmware para `CH4` (`K4` / `PB1`)

1. **Apagado garantizado durante reset y arranque:** Durante `NRST`, power-on o
   reprogramación SWD, `PB1` permanece en alta impedancia (`Hi-Z`). La
   resistencia pull-down base-emisor **`R25` (`10 kΩ`, `0805`)** descarga la
   base de `Q4` a `GND`, manteniendo `K4` **desenergizado** y el contacto `NO`
   (`J15`) **abierto** (el PLC interpreta cadena abierta = condición de falla /
   no listo).
2. **Energización condicionada a sistema sano + watchdog:** El firmware
   bare-metal del STM32 **no debe activar `PB1` al inicio del `main()` sin
   validar primero reloj, periféricos, UART y lazo principal**, y debe operar
   bajo supervisión de **watchdog por hardware (`IWDG` / `WWDG`)**. Solo cuando
   el sistema embebido confirma estado sano se pone `PB1 = 1` (cerrando `J15`);
   ante bloqueo de software, `HardFault`, caída de `+5V`/`+3V3` o disparo del
   watchdog, `PB1` vuelve a `Hi-Z`/`0` y `K4` abre inmediatamente la cadena de
   falla general `I1.1`.

### 4.3 Servos `MG995` (Bloque 5)

| Bornera | Señal PWM | Pin STM32 | Alimentación dedicada | Filtrado local en PCB |
|---|---|---|---|---|
| `J2` | `PWM_SERVO1` | `PB6` (`TIM4_CH1`, `J18-17`) | `+6V_SERVO1` (`XL4015 #1` vía `J8`/`J9`) | `C1` (`100 nF`) + `C16` (`470 µF / 16 V` prov.) |
| `J3` | `PWM_SERVO2` | `PB7` (`TIM4_CH2`, `J17-21`) | `+6V_SERVO2` (`XL4015 #2` vía `J10`/`J11`) | `C2` (`100 nF`) + `C17` (`470 µF / 16 V` prov.) |

### 4.4 Sensor Sharp `GP2Y0A21YK0F` (Bloque 6)

- Bornera `J4` (`1×03`): `+5V` (`J4.1`), `GND` (`J4.2`) y `SHARP_AI0` (`J4.3`)
  con desacoplo local `C3` (`100 nF`) + `C4` (`10 µF`).
- `SHARP_AI0` sale directamente por cable externo hacia la entrada analógica
  `AI0` (`0+`) del PLC S7-1200, sin entrar al ADC del STM32 (produce el único
  warning esperado de ERC: `isolated_pin_label`).

### 4.5 Pasarela `ESP32-S3` y Reserva `I2C1` (Bloques 7 y 2)

- **`U7` (`ESP32-S3-DevKitC-1_PROV`):** Alimentado en `5V_IN` desde `+5V` con
  `C12` (`100 nF`) + `C13` (`10 µF`); su salida `3V3` propia (`ESP_3V3`) solo se
  desacopla localmente (`C14`, `C15`) sin unirse al `+3V3` del `AMS1117-3.3`.
  Enlace serie cruzado: `STM32 PC6 (USART6_TX)` → `ESP GPIO18 (U1RXD)` y
  `ESP GPIO17 (U1TXD)` → `STM32 PC7 (USART6_RX)`.
- **Reserva `I2C1` (`J16`):** Socket `1×04` (`+3V3`, `GND`, `PB8/SCL`,
  `PB9/SDA`) con pull-ups `R20` y `R21` de `4.7 kΩ` (`0805`) para sensor
  `VL53L0X` futuro.

---

## 5. Arnés externo y cableado de gabinete (`PCB ↔ PLC ↔ VFD ↔ Motor`)

### 5.1 Diagrama del arnés externo

```mermaid
flowchart LR
    subgraph PSU24["Fuentes DC de Baja Tensión"]
        F_PCB["Fuente 24 V DC PCB"]
        F_PLC["Fuente 24 V DC Campo/PLC (+24V_PLC / M_PLC)"]
    end

    subgraph PCB["Tarjeta pcb-interfaz (Baja Tensión)"]
        J5_B["J5: +24V / GND"]
        J1_B["J1.1..4: Ánodos PC817 (Q0.7, Q1.0, Q1.1, Q0.1)<br/>J1.5: GND_PLC (aislado)"]
        J12_14["J12..J14: Contactos NO CH1..CH3"]
        J15_B["J15: Contacto NO CH4 (Salud STM32 + Watchdog)"]
        J4_B["J4.1: +5V | J4.2: GND | J4.3: SHARP_AI0"]
    end

    subgraph PLC["PLC Siemens S7-1200 CPU 1214C AC/DC/RLY"]
        Q_RLY["Salidas Relé (1L/2L = +24V_PLC):<br/>Q0.7, Q1.0, Q1.1, Q0.1, Q0.2, Q0.3"]
        DI_PLC["Entradas Digitales (1M = M_PLC [Sinking rec.]):<br/>I0.6, I0.7, I1.0, I1.1 (Falla), I1.2 (E-Stop)"]
        AI_PLC["Entrada Analógica AI0:<br/>AI0+ (0+) y Retorno 2M"]
    end

    subgraph ESTOP["Seguridad por Hardware"]
        ES1["Paro de Emergencia NC #1"]
        ES2["Paro de Emergencia NC #2"]
    end

    subgraph VFD_CAB["Gabinete de Potencia (Fuera de PCB)"]
        VFD["Variador de Frecuencia (VFD 0.50 HP)<br/>DI: FWD, REV, Preset 1/2 | STO/EN | Relé Falla"]
        MOT["Motor U.S. Motors / Emerson 0.50 HP<br/>3~, 1745 rpm, Armazón 56C<br/>Conectado en Baja Tensión 208-230 V 3~"]
    end

    F_PCB -->|"+24 V / GND"| J5_B
    F_PLC -->|"+24V_PLC a 1L/2L"| Q_RLY
    F_PLC -->|"M_PLC (0 V)"| J1_B
    Q_RLY -->|"Q0.7, Q1.0, Q1.1, Q0.1 (+24 V)"| J1_B

    F_PLC -->|"+24V_PLC a COM J12..J14 (modo Sinking PLC)"| J12_14
    J12_14 -->|"NO → I0.6, I0.7, I1.0"| DI_PLC

    F_PLC -->|"+24V_PLC"| J15_B
    J15_B -->|"Serie cadena de falla"| VFD
    VFD -->|"Contacto Falla VFD (cerrado=OK) → I1.1"| DI_PLC

    J4_B -->|"J4.3 SHARP_AI0 → AI0+ (par trenzado)"| AI_PLC
    J4_B -->|"J4.2 GND → 2M (referencia analógica común)"| AI_PLC

    Q_RLY -->|"Q1.1=FWD, Q0.1=REV, Q0.2/Q0.3=Velocidades Preset"| VFD
    ES1 -->|"Corta STO / Habilitación por hardware"| VFD
    ES2 -->|"Estado E-Stop → I1.2"| DI_PLC
    VFD -->|"U, V, W + PE (208-230 V 3~)"| MOT
```

### 5.2 Tabla maestra de cableado del arnés externo

| Subsistema | Origen (Equipo / Borne) | Destino (Equipo / Borne) | Señal / Tensión | Notas técnicas y criterio Sinking / Sourcing |
|---|---|---|---|---|
| **Común y entradas PC817** | Fuente `24 V` PLC (`+24V_PLC`) | PLC `1L` / `2L` (comunes salidas relé) | `+24 V DC` | Configura las salidas a relé del S7-1200 como *sourcing* (`+24 V` al cerrar). |
| **Entradas PC817** | PLC `Q0.7`, `Q1.0`, `Q1.1`, `Q0.1` | `pcb-interfaz` `J1.1`, `J1.2`, `J1.3`, `J1.4` | `0 / 24 V DC` (`~6.9 mA`/canal) | `Q1.1` y `Q0.1` van en rama paralela hacia el VFD (observación STM32). |
| **Retorno PC817** | `pcb-interfaz` `J1.5` (`GND_PLC`) | Fuente `24 V` PLC (`M_PLC` / `0 V`) | `0 V` aislado | Cierra corriente de los LEDs de `U2`–`U5`; **no unir** a `GND` dentro de la PCB. |
| **Común DI PLC y CH1–CH3** | Fuente `24 V` PLC (`M_PLC` o `+24V_PLC`) | PLC `1M` y `pcb-interfaz` `J12.1`, `J13.1`, `J14.1` (`COM`) | `24 V DC` (contacto seco) | **Opción recomendada (PLC *sinking* / contacto *sourcing*):** `1M = M_PLC (0 V)` y `J12.1..J14.1 = +24V_PLC`. *(Alternativa PLC *sourcing* / contacto *sinking*: `1M = +24V_PLC` y `COM = M_PLC`; debe coincidir con sensores ópticos/inductivo del grupo `1M`)*. |
| **Salidas CH1–CH3** | `pcb-interfaz` `J12.2`, `J13.2`, `J14.2` (`NO`) | PLC `I0.6` (color 0), `I0.7` (color 1), `I1.0` (QR OK) | `0 / 24 V DC` | Conmutación lenta de validación de visión hacia el PLC. |
| **Cadena de falla (`CH4` + VFD)** | `+24V_PLC` *(o `M_PLC` si `1M=+24V`)* → `J15.1` (`CH4_COM`) → `J15.2` (`CH4_NO`) | En serie por contacto seco de falla del VFD (`FAULT` cerrado=sano) → PLC `I1.1` | `24 V DC` fail-safe | `I1.1 = 1` solo si STM32 está sano con watchdog **y** VFD sin alarma; cualquier falla o corte de cable abre `I1.1 = 0`. |
| **Señal y referencia Sharp** | `pcb-interfaz` `J4.3` (`SHARP_AI0`) y `J4.2` (`GND`) | PLC `AI0+` (`0+`) y retorno analógico `2M` | `0.4–3.1 V` analógico + ref. `0 V` | Cable par trenzado/apantallado desde `J4.3`/`J4.2` hasta `AI0+`/`2M` del PLC para referencia común limpia sin lazo de corriente por `GND_PLC`. |
| **Mando PLC → VFD** | PLC `Q1.1`, `Q0.1`, `Q0.2`, `Q0.3` | VFD `DI_FWD`, `DI_REV`, `DI_PRESET1`, `DI_PRESET2` | `24 V DC` | Si el VFD usa fuente `24 V` interna aislada (`DICOM`), usar grupo de relés `2L` del PLC dedicado a `DICOM` o relé auxiliar para no cruzar fuentes. |
| **Paro de emergencia** | Botón E-Stop (Canal `NC #1` / Canal `NC #2`) | `NC #1` → Borne `STO / ENABLE` del VFD; `NC #2` → PLC `I1.2` | Corte directo por hardware | Corta habilitación del VFD físicamente sin pasar por firmware ni ladder. |
| **Potencia VFD → Motor** | Salida VFD `U/T1`, `V/T2`, `W/T3` + `PE` | Caja de bornes motor U.S. Motors/Emerson `0.50 HP` (`56C`) | **`208–230 V AC` trifásica** + `PE` | Motor puenteado en **baja tensión (`208–230 V`)**, nunca en `460 V`; tierra física continua al armazón `56C`. |

---

## 6. Conteo actualizado de entradas y salidas del PLC (`CPU 1214C`)

Capacidad integrada: **14 DI, 10 DO (relé) y 2 AI (`0–10 V`)**.

- **Entradas digitales (`11/14` sin botonera; `14/14` con botonera de 4 funciones y paro integrado):**
  - `I0.0`–`I0.4`: 5 sensores ópticos.
  - `I0.5`: sensor inductivo.
  - `I0.6`, `I0.7`: `CH1`, `CH2` (color bits 0 y 1).
  - `I1.0`: `CH3` (QR válido).
  - `I1.1`: cadena de falla general (`CH4` STM32 en serie con contacto de falla del VFD).
  - `I1.2`: estado de paro de emergencia (`NC #2`).
- **Salidas digitales con VFD (`9/10` sin habilitación extra, o `10/10` con `Q0.0`):**
  - `Q0.0`: habilitación general / permiso de mando al VFD (en serie después del E-Stop por hardware).
  - `Q0.1`: `RUN reversa` al VFD + observación STM32 (`J1.4`).
  - `Q0.2`, `Q0.3`: `Velocidad preset 1` y `Velocidad preset 2` al VFD.
  - `Q0.4`–`Q0.6`: torreta/pilotos verde, ámbar y rojo.
  - `Q0.7`: comando Servo 1 (`J1.1`).
  - `Q1.0`: comando Servo 2 (`J1.2`).
  - `Q1.1`: `RUN adelante` al VFD + observación STM32 (`J1.3`).
- **Entradas analógicas (`1/2`):** `AI0` = `SHARP_AI0`; `AI1` = libre.

---

## 7. Alimentación y verificación pendiente de `F1` (`4 A` lento)

### Rieles capturados en `pcb-interfaz`

| Riel | Uso | Implementación en esquemático | Estado |
|---|---|---|---|
| `+24V_PROT` | Entrada general PCB | `J5` + fusible lento `F1` (`4 A`) + Schottky `D3` + TVS `D4` + ferrita `FB1` ($\ge 3\text{ A}$) | Valor de `D4`/`FB1` y margen de `F1` **PENDIENTES** |
| `+5V` | Relés `K1`–`K4`, Sharp, `E5V` Nucleo, `5V_IN` ESP32-S3, entrada `U6` | Módulo buck externo `LM2596` (`5 V / 3 A`) conectado por `J6`/`J7` | **PROVISIONAL** (verificar módulo real) |
| `+3V3` | Lógica STM32 I/O pull-ups, `PC817`, `I2C1` | `AMS1117-3.3` (`U6`, `SOT-223`) con `10 µF + 100 nF` entrada y `22 µF + 100 nF` salida | **CONFIRMADO** (`C10` ESR **PROVISIONAL**) |
| `ESP_3V3` | Riel interno del devkit `ESP32-S3` | Regulador propio del devkit alimentado desde `+5V`, desacoplo local `10 µF + 100 nF` | **PROVISIONAL** (verificar devkit real) |
| `+6V_SERVO1/2` | `2× MG995` independientes | `2×` módulos buck `XL4015` (`6 V / 5 A` c/u, `10 A` total) por `J8`–`J11` + `470 µF + 100 nF` por canal | **PROVISIONAL** (verificar bucks, borneras y bloqueo real) |

### Verificación obligatoria del fusible lento `F1` (`4 A`)

Antes de congelar el valor final de `F1`, debe medirse en banco la **corriente
real de entrada a `24 V` de los dos módulos `XL4015` con ambos servos `MG995` en
bloqueo simultáneo** más la carga de `+5 V` (`LM2596`):

$$I_{24V,\text{pico}} = \frac{6\text{ V} \cdot (I_{\text{stall,S1}} + I_{\text{stall,S2}})}{\eta_{\text{XL4015}} \cdot 24\text{ V}} + \frac{5\text{ V} \cdot I_{5V,\text{máx}}}{\eta_{\text{LM2596}} \cdot 24\text{ V}}$$

Además del régimen de bloqueo, debe verificarse el pulso transitorio de carga
(*inrush*) de los capacitores de entrada de los módulos `XL4015`/`LM2596` y de
`C5`/`C16`/`C17` frente a la curva $I^2 t$ del fusible `5×20 mm` lento (`4 A`).

---

## 8. Criterio híbrido SMD / THT

- **SMD permitido (ensamble con stencil y pistola de calor, sin horno):**
  pasivos y LEDs **`0805`** (`R1`–`R25`, `C1`–`C4`, `C6`–`C9`, `C11`–`C15`,
  `D1`, `D2`, `D6`, `D8`, `D10`, `D12`, `D13`) y regulador **`SOT-223`** (`U6`
  `AMS1117-3.3`). Prohibido `0402`, `0603`, `QFN` o pitch fino.
- **THT clásico:** `PC817` (`DIP-4`), relés `K1`–`K4`, `BC337` (`TO-92`),
  diodos `1N4007` (`DO-41`), protecciones `F1`/`D3`/`D4`/`FB1`, capacitores
  radiales `C5`/`C10`/`C16`/`C17`, sockets hembra (`J16`–`J18`, `U7`) y borneras
  `KF301` paso **`5.00 mm`** (`J1`–`J15`; nunca usar `5.08 mm` por defecto).

---

## 9. Pendientes explícitos que bloquean el Layout de la PCB

No se debe iniciar el ruteo en `pcb-interfaz.kicad_pcb` ni generar Gerbers hasta
cerrar con hardware real y calibrador:

1. **Matrícula y footprint de `D4` (TVS) y `FB1` (ferrita $\ge 3\text{ A}$):**
   definir número de parte exacto contra la tolerancia medida de la fuente de
   `24 V` y el $V_{IN,\max}$ real de los módulos `LM2596` / `XL4015` comprados.
2. **Verificación del fusible lento `F1` (`4 A`) y su portafusible:** medir
   corriente real a `24 V` con los dos `XL4015` alimentando los servos `MG995`
   en bloqueo y medir el paso físico del portafusible `5×20 mm` comprado.
3. **Devkit `ESP32-S3` real comprado (`U7`):** confirmar cantidad de pines por
   fila (`22` vs `20`), separación entre filas (`22.86 mm` vs `25.40 mm`),
   pinout exacto (`5V`, `GND`, `GPIO17`, `GPIO18`) y dimensiones del voladizo de
   antena para la zona libre de cobre (*keepout*).
4. **Separación física de sockets de `Nucleo-F401RE` (`J17`, `J18`):** medir con
   calibrador la distancia exacta centro-a-centro entre `CN7` y `CN10`
   (`~60.96 mm` teóricos) y la holgura mecánica del conector USB del ST-LINK.
5. **Relé exacto de `5 V` comprado (`K1`–`K4`):** confirmar modelo, geometría de
   los 5 pines (`COM`, `NO`, `NC`, bobina) y resistencia real de bobina medida
   con multímetro.
6. **Borneras `KF301` (`J1`–`J15`) y corriente admisible para servos:** medir
   paso exacto (`5.00 mm`), diámetro de pin, dimensiones de carcasa y verificar
   la corriente continua/pico admisible en `J8`–`J11` y `J2`–`J3` para los
   rieles de `6 V / 5 A` por servo (además de confirmar rango de `6 V` en los
   `MG995` comprados).
7. **Medidas físicas con calibrador de restantes componentes THT:** `D3`
   (Schottky), capacitores radiales `C5`, `C10`, `C16`, `C17` y dimensiones/
   barrenos de montaje en gabinete para los módulos `LM2596` y `2× XL4015`.
8. **Datos finales de placa para parametrización en gabinete (fuera de PCB):**
   corriente nominal `FLA` a `208–230 V` del motor U.S. Motors/Emerson `0.50 HP`
   armazón `56C`, relación del reductor acoplado y modelo exacto del VFD.

---

## 10. Historial de revisiones

- **Revisión 0.2 (7 de diciembre de 2026):** decisiones de `PC817` `DIP-4`
  activa en bajo, `MG995`, `ESP32-S3` en socket, riel de servos `6 V / 10 A`,
  borneras, LED con `330 Ω`, precios de referencia e híbrido SMD/THT.
- **Revisión 1.0 (7 de diciembre de 2026):** hipótesis inicial de motor AC con
  potencia fuera de la PCB, salida de `BTS7960`, captura completa de bloques
  1–8 en KiCad 10 y corrección de orientación de `D5`–`D12` en PR #1.
- **Revisión 1.1 (8 de diciembre de 2026):** confirmación del motor
  **U.S. Motors / Emerson `0.50 HP`, AC trifásico `208/230/460 V`, `1745 rpm`,
  armazón `56C`** controlado mediante **`PLC → VFD → motor`** en baja tensión
  `208–230 V` trifásica; adición de pull-downs `10 kΩ` `0805` base-emisor
  (`R22`–`R25`) en `Q1`–`Q4`; especificación de apagado en reset y watchdog para
  `CH4`; documentación completa del arnés externo y verificación ERC actualizada
  (`0` errores, `1` warning esperado en `SHARP_AI0`).

## Revisión 1.2 — variantes y medidas definidas para compra (8 dic 2026)

Victor comprará exactamente estas variantes; dejan de ser pendientes genéricos:

- **ESP32-S3-DevKitC-1** oficial o clon mecánicamente idéntico: 25.4 × 62.74 mm, headers 2×22, paso 2.54 mm, filas separadas 22.86 mm, margen de antena libre 8.00 mm.
- **Nucleo-F401RE Morpho CN7–CN10:** sockets 2×19, paso 2.54 mm, separación exacta entre conectores 60.96 mm según plano/plantilla oficial.
- **Relés SRD-05VDC-SL-C:** aprox. 19 × 15.5 × 15.3 mm, bobina 5 V / 70 Ω, footprint SPDT Form C.
- **Borneras KF301-5.0:** paso 5.00 mm, taladro 1.2 mm, posiciones 2, 3 y 5 según esquemático.
- **TVS D4:** P6KE30A unidireccional DO-15, cátodo a +24 V; fuente regulada de 24 V con máximo aprox. 25.6 V.
- **Ferrita FB1:** Laird 28L0138-40R-10 axial, 135 Ω a 100 MHz, 5 A, Rdc 10 mΩ, cuerpo 8.89 × 3.51 mm, alambre 0.64 mm.
- **Fusible F1:** lento 4 A verificado por cálculo: ambos MG995 bloqueados a 2.5 A cada uno más lógica ≈1.78 A de entrada; límite de diseño de ambos XL4015 ≈3.25 A.

Estado: esquemático y footprints actualizados a estas variantes; colocación previa en PCB sin ruteo ni Gerbers. Antes de fabricar, verificar físicamente que lo comprado coincide con estas medidas.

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

Se agregaron modelos 3D paramétricos (VRML, en `pcb-interfaz/lib/3dmodels/`)
a los footprints custom que no se veían en la vista 3D: sockets Nucleo
CN7/CN10 (J17/J18), sockets ESP32-S3 (U7), borneras KF301-5.0
(J1–J15) y ferrita FB1 (Laird 28L0138-40R-10; el fusible es F1,
portafusible). Son aproximaciones visuales con las medidas ya definidas
(KF301: cuerpo n×5 × 7.6 × 10 mm; socket Morpho 5.08 × 48.26 × 8.5 mm;
sockets ESP32 filas a 22.86 mm; FB1 cuerpo 8.89 × Ø3.51 mm), sin cambiar
pads, redes, ruteo ni esquemático. DRC re-corrido: 0 violaciones,
0 sin conectar. Los barrenos M3 (H1–H4) no llevan modelo, como es normal.

## Modelos 3D reales (feat/modelos-3d-reales)

Se reemplazaron los modelos paramétricos cuadrados por STEP de la librería oficial KiCad `kicad-packages3D` (GitLab, https://gitlab.com/kicad/libraries/kicad-packages3D), guardados en `pcb-interfaz/lib/3dmodels/`:
- Sockets Nucleo CN7/CN10: `PinSocket_2x19_P2.54mm_Vertical.step`
- Sockets ESP32-S3: dos `PinSocket_1x22_P2.54mm_Vertical.step` separados 22.86 mm
- Borneras KF301-5.0: Phoenix `TerminalBlock_Phoenix_MKDS-1,5-2/3/5_1x02/03/05_P5.00mm_Horizontal.step` (equivalente visual paso 5.00 mm)
- FB1 ferrita Laird 28L0138-40R-10 (8.89 × Ø3.51 mm): aproximación visual `L_Axial_L9.5mm_D4.0mm_P12.70mm_Horizontal_Fastron_SMCC.step`, mismo paso 12.70 mm; cuerpo ligeramente mayor, solo visual.
Sin cambios de pads, redes, ruteo ni esquemático. DRC KiCad: 0 violaciones, 0 sin conectar.

Corrección de alineación (fix/sockets-3d-alineacion): el STEP PinSocket_2x19 tiene sus columnas de pines en x=0 y x=-2.54 mm, mientras los pads de J17/J18 están en x=0 y x=+2.54 mm; con offset 0 el modelo quedaba desplazado 2.54 mm y dejaba una fila de pads expuesta. Se ajustó solo el offset 3D a x=+2.54 mm (librería y PCB). Pads, redes y ruteo intactos; U7 ESP32 y borneras verificados sin ese offset. DRC 0/0, render regenerado.

## Logo Spider-Man en serigrafía

A petición de Victor se agregó su imagen de Spider-Man como footprint de
serigrafía monocromo `Logo_SpiderMan_SilkS_18x20mm` (F.SilkS) en la esquina
libre junto a los relés, debajo de K4/J15 y sin tapar pads, pistas, textos
ni el barreno H4. La primera versión quedó como silueta blanca sólida; se
rehízo en lineart usando solo la tinta negra de la imagen (contornos, ojos
y líneas de telaraña en blanco sobre el verde), a 22 × 24.4 mm con centro
en (209, 153.5) mm. Sin cambios de pads, redes, ruteo ni esquemático.
DRC KiCad 10.0.8: 0 violaciones, 0 sin conectar. Gerber de serigrafía
regenerado.
