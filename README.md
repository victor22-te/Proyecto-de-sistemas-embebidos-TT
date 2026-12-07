# PCB de interfaz STM32 — `pcb-interfaz`

Proyecto KiCad 10 de la tarjeta de interfaz del sistema embebido del trabajo
terminal **“Prototipo de sistema didáctico de banda transportadora para
enseñanza y capacitación en automatización industrial mediante PLC”**
(IPN-UPIIH).

> **Estado al 7 de diciembre de 2026: diseño por iniciar, bloque por bloque.**
> Este README es la especificación de trabajo de la PCB. No es el esquemático,
> no es el layout y no autoriza mandar a fabricar nada todavía.
>
> Cada dato está marcado como **CONFIRMADO**, **PROPUESTA** o **PENDIENTE**.
> Lo marcado como propuesta o pendiente **no está congelado** y no debe
> capturarse en KiCad como si ya estuviera decidido.

## Fuentes de esta especificación

Esta especificación se armó únicamente a partir de:

- Diseño detallado v6 del trabajo terminal, en especial §5.3–§5.8, §9.1
  “Qué lleva la PCB”, §9.2 “Consideraciones de ruido electromagnético
  (EMI/EMC)” y §12 “Mapa final de puertos”.
- Documento de Embebido alineado al extenso, commit `6f17a90` del repo
  `victor22-te/Trabajo-Terminal-Estructura-`.
- Práctica previa en KiCad `Led-prueba`, terminada el 7 de diciembre de 2026
  con ERC y DRC en cero. Esa práctica solo validó el flujo de trabajo en
  KiCad; no forma parte de esta PCB.

Si este README y el extenso se contradicen, **manda el extenso** y este
README se corrige.

---

## 1. Qué es esta PCB y qué no es

### Qué es

Es la **tarjeta de interfaz del STM32**. Su trabajo es unir en una sola placa:

- El microcontrolador STM32 Nucleo-F401RE, montado en headers.
- Las entradas de comando que vienen del PLC, aisladas con optoacopladores.
- Las salidas hacia el PLC, mediante un módulo comercial de relés de
  4 canales.
- Las fuentes de baja tensión para la lógica, los relés, el sensor Sharp y
  los servos.
- Los conectores de campo para servos, sensor, driver del motor y pasarela
  ESP32.
- La indicación por LED.

La idea es dejar de tener el prototipo en protoboard con cables sueltos.

### Qué no es

Esta PCB **no** es:

- Una placa con el STM32 soldado directamente. En la versión 1 el
  Nucleo-F401RE va en headers y es reemplazable.
- La tarjeta de potencia del motor. El driver del motor va **fuera de la
  PCB**, conectado por cable. La corriente del motor no pasa por esta placa.
- Una placa de visión. No lleva OV2640 ni captura ni decodifica imagen.
- El controlador principal de la máquina. **El PLC gobierna**; el STM32
  ejecuta lo que el PLC le ordena y traduce señales que el PLC no puede
  generar o leer directamente.
- Una placa custom STM32 + ESP32 integrada. Eso queda como trabajo futuro.

### Fuera de alcance del prototipo

No va en esta PCB:

- Cámara OV2640 o visión en placa.
- Modbus RTU por RS-485 como enlace principal.
- PCB custom con STM32F401/F411 soldado.
- Sensor de pallet, empaque, motor NEMA o encoder.
- Control directo de la potencia del motorreductor.

---

## 2. Arquitectura general

```text
                         ┌──────────────────────────────┐
 PLC S7-1200             │        PCB pcb-interfaz       │
                         │                              │
 Q0.7  Servo 1 ─────────►│ PC817 ─► STM32 Nucleo-F401RE │
 Q1.0  Servo 2 ─────────►│ PC817 ─►        │            │
 Q1.1  Marcha motor ────►│ PC817 ─►        ├─► PWM servo 1
 Q0.1  Dirección motor ─►│ PC817 ─►        ├─► PWM servo 2
                         │                 ├─► PWM/DIR driver externo
                         │                 ├─► Módulo relés CH1–CH4
                         │                 └─► UART ESP32 pasarela
                         └──────────────────────────────┘
                                      │ CH1–CH4, contactos a 24 V
                                      ▼
 PLC I0.6  Color bit 0
 PLC I0.7  Color bit 1
 PLC I1.0  QR válido
 PLC I1.1  Falla general, con CH4 en la cadena de falla

 Webcam ─► computadora: color + QR ─► USB/serie ─► STM32 ─► relés CH1–CH3 ─► PLC
 Sharp GP2Y0A21YK0F ─► señal analógica directa a AI0 del PLC
 HMI Delta DOP-107WV ◄─ Modbus TCP, puerto 502 ─► PLC S7-1200
 ESP32 ─► WiFi/MQTT: telemetría, sin mandar la secuencia de la máquina
```

### Jerarquía de control

1. **PLC S7-1200:** gobierna la secuencia, la seguridad lógica y las salidas
   de comando.
2. **STM32 Nucleo-F401RE:** genera PWM, lee comandos aislados, traduce el
   resultado de visión a relés y reporta telemetría local.
3. **Computadora:** procesa la webcam, clasifica color y decodifica QR.
4. **ESP32:** solo pasarela WiFi/MQTT de telemetría. No captura visión, no
   decodifica QR y no manda la secuencia.
5. **Driver del motor:** etapa de potencia externa. Obedece la señal del
   STM32 si el motor resulta DC, o queda sustituido por VFD/contactor si el
   motor resulta AC.

Principio de diseño: **todo lo que el PLC no puede hacer lo hace el micro;
el micro solo manda la señal de control al PLC. El STM32 no decide solo:
ejecuta lo que el PLC le ordena.**

---

## 3. Datos confirmados del sistema

| Elemento | Dato | Estado |
|---|---|---|
| PLC | Siemens S7-1200 CPU 1214C AC/DC/RLY, `6ES7 214-1BG40-0XB0` | CONFIRMADO |
| HMI | Delta DOP-107WV, comunicación con PLC por Modbus TCP, `MB_SERVER`, puerto 502 | CONFIRMADO |
| Microcontrolador | STM32 Nucleo-F401RE, montado en headers | CONFIRMADO |
| Módulo de relés | Comercial, 5 V, optoacoplado, 4 canales, montado en headers | CONFIRMADO |
| Entradas PLC → STM32 | 4 optoacopladores PC817, 24 V → 3.3 V | CONFIRMADO |
| Servos | 2 servos, compuerta y desviador; MG995 según tablas | Modelo por confirmar con la compra |
| Sensor de altura | Sharp GP2Y0A21YK0F, señal a AI0 del PLC | CONFIRMADO |
| Visión | Webcam → computadora → STM32 por USB/serie → relés CH1–CH3 → PLC | CONFIRMADO |
| Pasarela | Módulo ESP32 aparte, WiFi/MQTT | Modelo exacto PENDIENTE |
| Driver | BTS7960/IBT-2 propuesto si el motor es DC | PENDIENTE placa del motor |
| Tamaño de PCB | Aproximadamente 160 × 100 mm | PROPUESTA, confirmar con módulos reales |
| Fabricación | 2 capas, FR-4 de 1.6 mm, cobre de 1 oz | CONFIRMADO como propuesta de diseño |
| Montaje | 4 agujeros M3 con separadores | PROPUESTA |

---

## 4. Mapa de señales PLC ↔ PCB

### 4.1 Entradas a la PCB: PLC → STM32

Cada salida de relé del PLC entrega 24 V a un optoacoplador PC817 de la PCB.
La salida del optoacoplador entrega una señal lógica de 3.3 V al STM32.

| Salida PLC | Señal | Destino en PCB | Función |
|---|---|---|---|
| Q0.7 | Servo 1, comando | PC817 → GPIO STM32 | Compuerta, posición A/B |
| Q1.0 | Servo 2, comando | PC817 → GPIO STM32 | Desviador, bandeja A/B |
| Q1.1 | Marcha del motor | PC817 → GPIO STM32 | El STM32 genera la señal al driver |
| Q0.1 | Dirección del motor | PC817 → GPIO STM32 | Adelante/atrás |

Reglas:

- Ningún GPIO del STM32 recibe 24 V directos.
- Cada canal lleva su resistencia serie en el LED del PC817.
- La polaridad lógica final, activo en alto o activo en bajo, debe quedar
  escrita en el esquemático y coincidir con el firmware.
- Los servos no se comandan por el módulo de relés de 5 V. El relé del PLC
  da el comando, el PC817 adapta el nivel y el STM32 genera el PWM.

### 4.2 Salidas de la PCB: STM32 → PLC

El STM32 comanda el módulo de relés de 5 V. Los contactos del módulo trabajan
del lado de 24 V hacia las entradas digitales del PLC.

| Canal | Señal | Entrada PLC | Origen |
|---|---|---|---|
| CH1 | Color, bit 0 | I0.6 | Resultado de visión desde la computadora |
| CH2 | Color, bit 1 | I0.7 | Resultado de visión desde la computadora |
| CH3 | QR válido | I1.0 | Decodificación QR desde la computadora |
| CH4 | Falla del driver | I1.1 | Sobrecorriente/falla detectada por el STM32 |

CH4 forma parte de la cadena de **“Falla general”** en I1.1, junto con el
contacto del paro de emergencia actuado y el contacto auxiliar del
guardamotor o interruptor DC disparado. El PLC sabe que hay falla, pero no
cuál de las tres la causó; el operador revisa físicamente cada elemento.

Reglas:

- Verificar si el módulo de relés real se dispara en alto o en bajo.
- Verificar que la entrada del módulo acepte de forma confiable la salida
  de 3.3 V del STM32. Si el módulo espera lógica de 5 V, se agrega la etapa
  de excitación necesaria; no se deja “a ver si alcanza”.
- Verificar el puente JD-VCC del módulo y documentar si la alimentación de
  bobinas queda aislada de la lógica.
- Verificar que el módulo traiga diodos flyback en las bobinas antes de
  soldarlo o energizarlo.
- El estado de los relés al encender, al resetear el STM32 y al perder
  comunicación debe ser seguro y quedar documentado.

---

## 5. Bloques del esquemático

El esquemático se captura **bloque por bloque**, en este orden. No se empieza
el layout hasta cerrar el esquemático completo, asignar footprints y pasar
ERC en cero.

### Bloque 1 — Alimentación

Entrada principal de control: **24 V DC**.

```text
24 V DC ─► bornera ─► fusible ─► TVS + ferrita ─► riel +24V de la PCB
                                                    │
                                                    ├─► buck 5 V / 3 A
                                                    │     ├─► módulo de relés
                                                    │     ├─► Nucleo-F401RE
                                                    │     └─► Sharp
                                                    │
                                                    ├─► LDO 3.3 V / 800 mA
                                                    │     └─► lógica STM32
                                                    │
                                                    └─► buck 6 V servos + fusible
                                                          ├─► servo 1
                                                          └─► servo 2
```

Requisitos confirmados:

- Bornera de tornillo de 5.08 mm para la entrada de 24 V, etiquetada con
  polaridad en serigrafía.
- Protección de entrada: fusible, diodo TVS y ferrita, según §9.2.
- Buck de **5 V / 3 A** para módulo de relés, Nucleo y Sharp.
- LDO de **3.3 V / 800 mA** para la lógica del STM32.
- Buck separado de **6 V** para los 2 servos, con su propio fusible.
- La alimentación de servos no se comparte con la lógica.
- Bulk de **470 µF** en la alimentación de servos.
- Desacoplo de **100 nF** en la alimentación del Sharp y del módulo de relés.
- LED de indicación de 5 V y LED de indicación de 3.3 V.

Pendientes de este bloque:

- **PENDIENTE:** número de parte o módulo exacto del buck de 5 V / 3 A.
- **PENDIENTE:** número de parte exacto del LDO de 3.3 V / 800 mA.
- **PENDIENTE:** decidir si el buck de servos queda en 6 V / 5 A o sube a
  10 A. Con MG995, el bloqueo reportado es de 1.2 a 2.5 A por servo; si los
  dos bloquean al mismo tiempo, 5 A queda justo.
- **PENDIENTE:** valores finales de fusibles, TVS y ferrita, calculados con
  el consumo real y el voltaje máximo de entrada de los reguladores elegidos.
- **PENDIENTE:** decidir si los bucks van como módulos comerciales en
  headers o como convertidores discretos soldados en la PCB. El footprint
  depende de esta decisión.
- **PENDIENTE:** presupuesto de corriente por riel: 24 V, 5 V, 3.3 V y 6 V,
  en operación normal y en peor caso.

Cuidados específicos:

- No alimentar el Nucleo por USB y por la fuente externa de 5 V al mismo
  tiempo sin revisar antes la configuración de jumpers de alimentación de
  la Nucleo-F401RE en su manual UM1724.
- El TVS de un riel de 24 V se elige por voltaje de trabajo y voltaje de
  clamp; el clamp debe quedar por debajo del voltaje máximo que soporten
  los bucks conectados a ese riel.
- La ferrita debe soportar la corriente total de entrada sin saturarse.
- El retorno de corriente de los servos no debe compartir camino con el
  retorno de la lógica.

### Bloque 2 — Nucleo-F401RE en headers

Requisitos confirmados:

- STM32 Nucleo-F401RE montado en headers, reemplazable.
- No soldar el microcontrolador directamente en la versión 1.
- USB del Nucleo hacia la computadora para serie/telemetría y resultado de
  visión.
- Header SWD para depuración.
- Botón de reset accesible.
- Desacoplo de 100 nF cerámico en cada pin VDD que corresponda y bulk de
  10 µF, según §9.2.
- Ninguna traza de potencia pasa bajo el microcontrolador.

Pendientes de este bloque:

- **PENDIENTE:** footprint exacto de los headers según la Nucleo-F401RE real
  en mano. Medir paso, separación entre filas, longitud y orientación antes
  de asignar footprint.
- **PENDIENTE:** mapa final de pines STM32. Todavía no hay asignación
  congelada de GPIO.
- **PENDIENTE:** confirmar qué pines quedan libres para expansión y cuáles
  quedan reservados por USB, SWD, reset y funciones internas del Nucleo.

Señales que el mapa de pines debe cubrir, como mínimo:

| Señal | Tipo requerido | Cantidad |
|---|---|---:|
| Entradas desde PC817 | GPIO digital de entrada | 4 |
| Salidas a relés CH1–CH4 | GPIO digital de salida | 4 |
| PWM servo 1 y servo 2 | Salida de timer/PWM | 2 |
| Driver: RPWM/LPWM y R_EN/L_EN, si se usa BTS7960 | PWM + GPIO | 4 |
| Driver: sensado de corriente IS, si se usa BTS7960 | Entrada ADC | 1 o más, según módulo real |
| UART hacia ESP32 | TX/RX | 2 |
| LED de actividad serie | GPIO digital de salida | 1 |
| I2C para VL53L0X | Solo respaldo/trabajo futuro | 2, opcionales |

El mapa final debe validarse contra el manual de la Nucleo-F401RE y contra
las funciones alternas reales del STM32F401RE antes de capturar conexiones
definitivas.

### Bloque 3 — Entradas optoaisladas PLC → STM32

Componentes confirmados:

- 4 optoacopladores **PC817**.
- 1 resistencia serie por cada LED de entrada.
- Borneras de tornillo de 5.08 mm, etiquetadas por señal: Q0.7, Q1.0, Q1.1
  y Q0.1, con su común correspondiente.

Cálculo propuesto para la resistencia serie, a validar con la hoja de datos
del PC817 comprado:

```text
Voltaje de entrada:        24 V
Caída típica del LED:      aprox. 1.2 V
Corriente objetivo:        aprox. 5 mA
R = (24 - 1.2) / 0.005  =  4.56 kΩ  →  valor comercial propuesto: 4.7 kΩ
Potencia en la resistencia: aprox. 0.11 W → usar al menos 0.25 W
```

**PROPUESTA:** resistencia serie de 4.7 kΩ, 0.25 W por canal y pull-up de
10 kΩ a 3.3 V en la salida del optoacoplador, o la configuración equivalente
que deje la polaridad lógica claramente documentada.

Pendientes de este bloque:

- **PENDIENTE:** validar corriente del LED, CTR del PC817 y tiempo de
  respuesta contra la hoja de datos del componente real.
- **PENDIENTE:** definir si la salida del PC817 será activa en alto o activa
  en bajo hacia el STM32.
- **PENDIENTE:** footprint exacto del PC817 comprado, DIP o SMD.

### Bloque 4 — Salidas por módulo de relés STM32 → PLC

Requisitos confirmados:

- Módulo comercial de relés de **5 V, 4 canales, optoacoplado**.
- Módulo montado en headers, reemplazable.
- 4 GPIO del STM32 hacia las entradas del módulo.
- Contactos de salida hacia borneras etiquetadas CH1, CH2, CH3 y CH4.
- LED por cada canal de relé, si el módulo no los trae o si se requiere
  indicación adicional en la PCB.
- Desacoplo de 100 nF en la alimentación del módulo.
- Verificar diodos flyback de bobina en el módulo real.

Pendientes de este bloque:

- **PENDIENTE:** modelo exacto del módulo de relés.
- **PENDIENTE:** disparo en alto o en bajo.
- **PENDIENTE:** compatibilidad de la entrada del módulo con lógica de
  3.3 V.
- **PENDIENTE:** configuración del puente JD-VCC y separación de tierras.
- **PENDIENTE:** footprint y medidas reales del módulo, incluidos orificios
  de montaje y posición de borneras del propio módulo.

### Bloque 5 — Servos

Requisitos confirmados:

- 2 servos: servo 1 de compuerta y servo 2 desviador.
- PWM directo desde el STM32, un canal por servo.
- Alimentación de 6 V desde el buck separado de servos.
- Fusible propio en el riel de servos.
- Bulk de 470 µF en la alimentación de servos.
- Conector de 3 pines por servo: PWM, 6 V y GND, con la orientación
  etiquetada en serigrafía.
- Resistencia serie de 220 Ω y pull-down en las salidas PWM, según §9.1.

Pendientes de este bloque:

- **PENDIENTE:** modelo exacto de los servos. MG995 es el modelo de las
  tablas, por confirmar con la compra.
- **PENDIENTE:** corriente de bloqueo real del servo comprado.
- **PENDIENTE:** decidir buck de servos de 5 A o 10 A.
- **PENDIENTE:** tipo exacto de conector de servo y orden de pines del
  cable real.

Regla: el PWM del servo nunca pasa por el módulo de relés. Un relé conmuta
en milisegundos y no puede reproducir el pulso de servo de 1 a 2 ms con
periodo de 20 ms.

### Bloque 6 — Sensor Sharp GP2Y0A21YK0F

Requisitos confirmados:

- Header de 3 pines: 5 V, GND y señal.
- Alimentación de 5 V desde la PCB.
- Desacoplo de 100 nF en su alimentación.
- La señal analógica sigue hacia la entrada **AI0 del PLC**; no entra al
  ADC del STM32 en el diseño principal.
- La referencia de tierra de la señal analógica debe quedar definida en el
  cableado hacia el PLC, para que la medición no quede flotante.

Pendiente:

- **PENDIENTE:** conector exacto y orden de pines según el cable/sensor real.

El VL53L0X por I2C queda solo como respaldo o trabajo futuro. No se captura
como parte principal de esta PCB salvo que se decida expresamente dejar el
header previsto.

### Bloque 7 — Interfaz al driver del motor

El driver va **fuera de la PCB**. Esta placa solo entrega señales de control
y recibe, si aplica, la señal de falla.

Propuesta si el motorreductor es DC:

- Puente H **BTS7960**, módulo IBT-2 de 43 A, fuera de la PCB.
- STM32 → RPWM/LPWM + R_EN/L_EN del driver.
- Pin IS de sensado de corriente del driver → ADC del STM32.
- Si el STM32 detecta sobrecorriente o falla, activa el relé CH4 hacia la
  cadena de “Falla general” I1.1.
- Fuente de motor separada, propuesta de 24 V / 20 A dedicada si el motor
  es DC de 1/2 HP.
- Interruptor DC en el riel de 24 V entre la fuente del motor y el driver.
  Su contacto auxiliar va a la cadena de “Falla general”.
- La corriente del motor **no pasa por la PCB de interfaz**.

Si el motor es AC trifásico, la propuesta cambia a VFD de 0.4 kW. Si es AC
monofásico con capacitor, la propuesta es contactor y velocidad fija.

Pendientes de este bloque:

- **PENDIENTE CRÍTICO:** placa del motorreductor: tipo de motor, voltaje,
  corriente, rpm y torque.
- **PENDIENTE:** con esa placa se decide BTS7960, VFD o contactor.
- **PENDIENTE:** conector exacto de señales hacia el driver y orden de
  pines.
- **PENDIENTE:** acondicionamiento de la señal IS hacia el ADC, según el
  módulo driver real. Ninguna señal que pueda superar 3.3 V entra directa
  al STM32.

No se cierra este bloque en el esquemático hasta tener la placa del motor.

### Bloque 8 — ESP32 pasarela WiFi/MQTT

Requisitos confirmados:

- Módulo ESP32 **aparte**, no integrado como chip soldado en esta PCB.
- Comunicación con el STM32 por UART.
- Función única: publicar telemetría por WiFi/MQTT.
- Tema MQTT de referencia del documento de Embebido:
  `upiih/banda01/telemetria`.
- No captura cámara, no decodifica QR y no manda la secuencia.

Pendientes de este bloque:

- **PENDIENTE:** modelo exacto de ESP32 o tarjeta de desarrollo.
- **PENDIENTE:** si va en headers sobre la PCB, en conector externo o fuera
  de la placa conectado por cable.
- **PENDIENTE:** alimentación de la ESP32. Los picos de corriente WiFi deben
  considerarse en el presupuesto del riel que la alimente; no asumir que el
  LDO de 3.3 V / 800 mA de la lógica alcanza para todo sin calcularlo.
- **PENDIENTE:** niveles lógicos UART y referencia de tierra entre STM32 y
  ESP32.
- **PENDIENTE:** footprint o conector según el módulo real.

### Bloque 9 — Indicación y conectores de campo

Indicación requerida:

- LED de riel de 5 V.
- LED de riel de 3.3 V.
- LED por cada canal de relé, en la PCB o en el módulo comercial.
- LED de actividad serie.

Conectores de campo:

- Borneras de tornillo de **5.08 mm**, etiquetadas, para:
  - Entrada de 24 V.
  - Comandos del PLC Q0.7, Q1.0, Q1.1 y Q0.1.
  - Salidas de relé CH1, CH2, CH3 y CH4.
  - Alimentación y señales que el diseño final requiera hacia campo.
- Headers o conectores específicos para servos, Sharp, driver y ESP32,
  según el bloque correspondiente.
- Toda bornera lleva etiqueta en serigrafía con señal y polaridad o común.

Pendiente:

- **PENDIENTE:** lista final de borneras y número exacto de posiciones,
  después de cerrar alimentación, driver y ESP32.

---

## 6. Reglas de layout

Estas reglas vienen de §9.2 y son obligatorias para esta PCB:

- **2 capas**, FR-4 de 1.6 mm, cobre de 1 oz. Cobre de 2 oz en zona de
  potencia solo si el fabricante lo permite y el diseño lo justifica.
- Tamaño propuesto: **aproximadamente 160 × 100 mm**, a confirmar con los
  módulos reales en mano.
- 4 agujeros M3 con separadores, como propuesta de montaje.
- Plano de tierra continuo en 2 capas, sin cortes bajo señales rápidas y
  con retornos lo más cortos posible.
- Zona de potencia, 24 V, relés y servos, separada físicamente de la zona
  lógica, STM32 y 3.3 V.
- Ninguna traza de potencia pasa bajo el microcontrolador.
- Optoaislamiento en todo lo que viene o va a 24 V.
- Tierras de potencia y lógica unidas en **un solo punto**, tierra en
  estrella.
- Nunca compartir el retorno de los servos con la lógica.
- Desacoplo:
  - 100 nF cerámico en cada pin VDD que corresponda del STM32.
  - Bulk de 10 µF en la lógica.
  - 100 nF en alimentación del Sharp.
  - 100 nF en alimentación del módulo de relés.
  - Bulk de 470 µF en alimentación de servos.
- Entrada de 24 V protegida con fusible, TVS y ferrita.
- Diodo flyback en antiparalelo en cada bobina de relé. Si el módulo
  comercial ya los trae, se verifica y se documenta; no se asume.
- Fuentes separadas: el riel de servos no se comparte con la lógica.
- Serigrafía legible: referencias, polaridades, nombres de borneras,
  orientación de módulos, +24 V, +5 V, +3.3 V, +6 V y GND.
- Dejar espacio físico para insertar y retirar la Nucleo, el módulo de
  relés y la ESP32 sin desoldar nada.

Antes de rutear se deben medir con calibrador los módulos reales: Nucleo,
módulo de relés, bucks si van en headers y ESP32 si va sobre la placa. Un
footprint bonito pero medido “a ojo” es una placa para tirar.

---

## 7. Nombres de redes propuestos

Usar nombres consistentes en todo el esquemático:

| Red | Significado |
|---|---|
| `+24V` | Riel de control de 24 V ya protegido |
| `+5V` | Riel de 5 V para relés, Nucleo y Sharp |
| `+3V3` | Riel lógico de 3.3 V |
| `+6V_SERVO` | Riel separado de servos |
| `GND` | Tierra lógica |
| `GND_PWR` | Retorno de potencia, unido a GND en un solo punto |
| `PLC_Q07_SERVO1` | Comando servo 1 desde PLC |
| `PLC_Q10_SERVO2` | Comando servo 2 desde PLC |
| `PLC_Q11_MARCHA` | Comando de marcha desde PLC |
| `PLC_Q01_DIRECCION` | Comando de dirección desde PLC |
| `RELE_CH1_COLOR0` | Salida CH1 hacia PLC I0.6 |
| `RELE_CH2_COLOR1` | Salida CH2 hacia PLC I0.7 |
| `RELE_CH3_QR` | Salida CH3 hacia PLC I1.0 |
| `RELE_CH4_FALLA` | Salida CH4 hacia cadena de falla I1.1 |
| `PWM_SERVO1` | PWM del servo de compuerta |
| `PWM_SERVO2` | PWM del servo desviador |
| `UART_ESP32_TX` | STM32 hacia ESP32 |
| `UART_ESP32_RX` | ESP32 hacia STM32 |

Si se usa `GND_PWR`, el punto único de unión con `GND` debe quedar dibujado
explícitamente en el esquemático. No se dejan dos tierras “a ver si KiCad
entiende”.

---

## 8. Estructura del proyecto en el repo

Carpeta del proyecto:

```text
Embebido/PCB-KiCad/
├── README.md
├── pcb-interfaz.kicad_pro
├── pcb-interfaz.kicad_sch
├── pcb-interfaz.kicad_pcb
├── bom/
│   └── bom-pcb-interfaz.csv
└── fabricacion/
    └── README.md
```

Reglas:

- El proyecto se crea con plantilla **default** de KiCad.
- Nombre del proyecto: **`pcb-interfaz`**.
- No subir archivos temporales, respaldos automáticos ni cachés de KiCad.
- Los Gerbers solo se versionan cuando correspondan a una revisión cerrada
  y aprobada para fabricar, dentro de `fabricacion/` y con su revisión
  identificada.
- Cada cambio de esquemático o layout se acompaña de la actualización de
  este README si cambia una decisión, un pendiente o el mapa de señales.

Herramienta:

- KiCad 10. En Arch Linux: paquetes oficiales `kicad`, `kicad-library` y
  `kicad-library-3d`.
- La práctica `Led-prueba` queda como referencia del flujo aprendido:
  esquemático → ERC → footprints → PCB → contorno → ruteo → DRC → vista 3D.

---

## 9. Orden de trabajo y compuertas de revisión

### Orden de captura

- [ ] Bloque 0: crear proyecto `pcb-interfaz` y hoja de esquemático.
- [ ] Bloque 1: alimentación y protección de entrada.
- [ ] Bloque 2: Nucleo-F401RE en headers y mapa de pines.
- [ ] Bloque 3: 4 entradas PC817 desde el PLC.
- [ ] Bloque 4: módulo de relés CH1–CH4 hacia el PLC.
- [ ] Bloque 5: servos y riel de 6 V.
- [ ] Bloque 6: header del Sharp.
- [ ] Bloque 7: interfaz al driver, solo al tener la placa del motor.
- [ ] Bloque 8: ESP32 pasarela, solo al definir el modelo exacto.
- [ ] Bloque 9: indicación, borneras y etiquetas.
- [ ] ERC en cero.
- [ ] Asignación completa de footprints.
- [ ] Verificación física de footprints contra módulos reales.
- [ ] Layout por zonas: potencia separada de lógica.
- [ ] DRC en cero.
- [ ] Vista 3D y revisión mecánica.
- [ ] BOM final.
- [ ] Gerbers y archivos de taladro de la revisión aprobada.

### No se manda a fabricar hasta cumplir todo esto

- ERC con **0 errores**.
- DRC con **0 infracciones** y **0 elementos sin conectar**.
- Mapa final de pines STM32 congelado y revisado contra UM1724.
- Modelo exacto de módulo de relés, disparo en alto/bajo y compatibilidad
  con 3.3 V verificados.
- Bucks y LDO con número de parte o módulo exacto y footprint medido.
- Decisión cerrada del buck de servos: 5 A o 10 A.
- Placa del motorreductor conocida y driver decidido.
- Modelo exacto de ESP32 y su alimentación definidos.
- Footprints de Nucleo, relés, bucks y ESP32 medidos contra el hardware
  real.
- Presupuesto de corriente por riel calculado.
- Polaridades, serigrafía y etiquetas de borneras revisadas por segunda
  persona o en una segunda pasada completa.
- Cadena de “Falla general” revisada: paro de emergencia, CH4 y
  guardamotor/interruptor DC en serie hacia I1.1.

Si falta uno de estos puntos, la placa todavía es un borrador, aunque el 3D
se vea bonito.

---

## 10. BOM preliminar

Sin precios. Los precios se agregan solo con cotización o compra real.

| Cantidad | Parte | Detalle | Estado |
|---:|---|---|---|
| 1 | STM32 Nucleo-F401RE | En headers, reemplazable | CONFIRMADO |
| 1 | Módulo de relés | 5 V, optoacoplado, 4 canales, en headers | Modelo exacto PENDIENTE |
| 4 | PC817 | Optoacoplador de entrada 24 V → 3.3 V | CONFIRMADO |
| 4 | Resistencia serie PC817 | 4.7 kΩ, 0.25 W | PROPUESTA, validar |
| 4 | Pull-up salida PC817 | 10 kΩ a 3.3 V o equivalente | PROPUESTA, validar |
| 1 | Buck 5 V / 3 A | Relés + Nucleo + Sharp | Parte exacta PENDIENTE |
| 1 | LDO 3.3 V / 800 mA | Lógica STM32 | Parte exacta PENDIENTE |
| 1 | Buck 6 V servos | 5 A o 10 A, con fusible | PENDIENTE decisión |
| 2 | Servo | MG995 según tablas | Modelo por confirmar |
| 1 | Sharp GP2Y0A21YK0F | Altura, señal a AI0 del PLC | CONFIRMADO |
| 1 | ESP32 | Módulo aparte, pasarela WiFi/MQTT | Modelo exacto PENDIENTE |
| 1 | Driver de motor | BTS7960 si DC, VFD si AC trifásico, contactor si AC monofásico | PENDIENTE placa del motor |
| Varias | Borneras 5.08 mm | Campo, etiquetadas | Posiciones finales PENDIENTES |
| Varios | Capacitores 100 nF | Desacoplo | CONFIRMADO |
| 1 | Capacitor bulk 10 µF | Lógica | CONFIRMADO |
| 1 | Capacitor bulk 470 µF | Alimentación de servos | CONFIRMADO |
| Varios | LED + resistencia | 5 V, 3.3 V, relés y actividad serie | Valores por definir |
| 1 | Fusible de entrada 24 V | Protección principal | Valor PENDIENTE |
| 1 | Fusible riel servos | Protección de servos | Valor PENDIENTE |
| 1 | TVS entrada 24 V | Protección contra transitorios | Parte exacta PENDIENTE |
| 1 | Ferrita de entrada | Filtrado de alimentación | Parte exacta PENDIENTE |

---

## 11. Pendientes que bloquean decisiones

| Pendiente | Qué bloquea | Quién lo pasa |
|---|---|---|
| Placa del motorreductor: tipo, voltaje, corriente, rpm, torque | Driver BTS7960/VFD/contactor, conector del Bloque 7, fuente del motor | Victor / equipo |
| Modelo exacto de ESP32 | Footprint o conector, alimentación, UART, Bloque 8 | Victor |
| Modelo exacto de servos | Corriente de bloqueo, conector, buck de servos | Victor / compra |
| Buck de servos 5 A o 10 A | Bloque 1 y Bloque 5 | Victor |
| Módulo exacto de relés | Footprint, disparo alto/bajo, JD-VCC, compatibilidad 3.3 V | Victor / compra |
| Bucks y LDO exactos | Footprints, protección de entrada, presupuesto de corriente | Victor / diseño |
| Mapa final de pines STM32 | Conexiones definitivas de todos los bloques | Diseño + firmware |
| Medidas reales de módulos | Footprints y tamaño final de la PCB | Victor, con calibrador |

Los bloques 1 a 6 y 9 pueden avanzar sin esperar la placa del motor ni el
modelo de ESP32, siempre que los pendientes internos de cada bloque queden
marcados y no se inventen valores.

---

## 12. Seguridad

- El paro de emergencia es por hardware e independiente del PLC, del STM32
  y de esta PCB. La PCB solo participa en la señal de monitoreo/falla.
- Ninguna salida de esta PCB sustituye el paro de emergencia, el
  guardamotor o el interruptor DC del motor.
- La corriente del motor no pasa por esta PCB.
- Antes de energizar la primera placa fabricada:
  1. Revisar cortos entre +24 V, +5 V, +3.3 V, +6 V y GND.
  2. Energizar solo la alimentación, sin Nucleo, sin relés y sin servos.
  3. Medir +5 V, +3.3 V y +6 V con multímetro.
  4. Conectar el Nucleo y verificar que no haya retroalimentación por USB.
  5. Probar un canal PC817 con 24 V y medir la salida de 3.3 V.
  6. Probar un canal de relé sin carga de campo.
  7. Probar servos de uno en uno y medir caída del riel de 6 V.
  8. Solo después conectar PLC, driver y motor, en ese orden.

---

## 13. Historial de revisiones

| Fecha | Revisión | Cambio |
|---|---|---|
| 2026-12-07 | 0.1 | README inicial de especificación. Proyecto por iniciar bloque por bloque. Sin esquemático ni layout todavía. |

Cuando exista la primera revisión fabricable, se agrega aquí como revisión
1.0 con fecha, ERC/DRC en cero, BOM cerrada y carpeta de fabricación
correspondiente.
