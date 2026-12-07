# PCB de interfaz STM32 — `pcb-interfaz`

Proyecto KiCad 10 de la tarjeta de interfaz del sistema embebido del trabajo
terminal **“Prototipo de sistema didáctico de banda transportadora para
enseñanza y capacitación en automatización industrial mediante PLC”**
(IPN-UPIIH).

> **Estado al 7 de diciembre de 2026: revisión 1.0, diseño por iniciar,
> bloque por bloque.**
>
> Este README es la especificación de trabajo de la PCB. No es el
> esquemático, no es el layout y no autoriza mandar a fabricar nada todavía.
>
> Cada dato está marcado como **CONFIRMADO**, **PROPUESTA** o **PENDIENTE**.
> Lo marcado como propuesta o pendiente no está congelado y no debe
> capturarse en KiCad como si ya estuviera decidido.

## Cambio principal de la revisión 1.0

El motorreductor de la banda se trata, como hipótesis de trabajo, como
**motor AC**. La ficha parecida que encontró Victor es de un motorreductor
WEG colineal de 0.5 HP, 110/220 V, pero **no es la placa física del motor
comprado**. Victor ya pidió la información al vendedor.

Consecuencias de diseño:

- La potencia del motor queda **fuera de la PCB**, en el gabinete de
  potencia.
- En la PCB no entra 110/220 V. Nada de AC en la tarjeta de interfaz.
- El BTS7960/IBT-2 sale del diseño principal. Solo volvería si la placa
  física confirma un motor DC dentro de su rango, aproximadamente 6 a 27 V
  para el módulo.
- El STM32 ya no genera PWM para el motor ni lee R_IS/L_IS.
- El PLC controla el motor directamente mediante contactores o variador de
  frecuencia, según las fases reales del motor.
- El STM32 observa marcha y dirección para telemetría, controla los servos
  y traduce las señales de visión hacia el PLC.

Esto cambia el diseño principal del extenso: driver del motor, función del
STM32, borneras, falla del driver, guardamotor, presupuesto y ladder deben
actualizarse cuando el vendedor confirme la placa. Las entradas y salidas
del PLC sí alcanzan, como se cuenta en la sección 5.

## Fuentes de esta especificación

- Diseño detallado v6 del trabajo terminal, en especial las secciones de
  arquitectura, PCB, EMI/EMC y mapa de puertos.
- Documento de Embebido alineado al extenso, commit `6f17a90` del repo
  `victor22-te/Trabajo-Terminal-Estructura-`.
- Decisiones de Victor del 7 de diciembre de 2026 en el chat
  **Sistemas embebidos — TT**.
- Práctica previa en KiCad `Led-prueba`, terminada el 7 de diciembre de
  2026 con ERC y DRC en cero. Esa práctica validó el flujo de KiCad; no
  forma parte de esta PCB.

Si este README y el extenso se contradicen, el extenso debe corregirse con
la placa real del motor y este README se alinea después. Mientras el motor
no esté confirmado, la parte AC de este documento es hipótesis de trabajo,
no hecho cerrado.

---

## 1. Qué es esta PCB y qué no es

### Qué es

Es la **tarjeta de interfaz de baja tensión** del sistema. Une en una sola
placa:

- STM32 Nucleo-F401RE en socket hembra, reemplazable.
- ESP32-S3 en socket hembra, como pasarela WiFi/MQTT de telemetría.
- Entradas de comando del PLC, aisladas con optoacopladores PC817 DIP.
- Salidas hacia el PLC mediante etapa de relés armada en la propia PCB.
- Alimentación de lógica, relés, sensor Sharp y servos.
- Borneras de campo y potencia de baja tensión.
- Indicación por LED.

La idea es dejar el prototipo sin protoboard y sin cables jumper sueltos en
campo y potencia.

### Qué no es

Esta PCB no es:

- Una placa con STM32 o ESP32 soldados directamente. Ambos micros van en
  sockets hembra para poner y quitar.
- La tarjeta de potencia del motor. No lleva contactor, variador, BTS7960
  ni corriente del motor.
- Una placa de 110/220 V. La alimentación de entrada de la PCB es 24 V DC.
- Una placa de visión. No lleva OV2640 ni procesa imagen.
- Una PCB custom con STM32 y ESP32 integrados en silicio. Eso queda como
  fase futura.

### Fuera de alcance del prototipo

- Visión en placa con OV2640 o Edge AI.
- Modbus RTU RS-485 como enlace principal.
- Pallet, empaque, motor NEMA y encoder.
- Variador de frecuencia armado por el equipo.
- Control de velocidad del motor desde el STM32.

---

## 2. Arquitectura general

```text
                         ┌──────────────────────────────┐
Webcam ─► computadora ─► │ STM32 Nucleo-F401RE          │
  color y QR por USB     │  - servos MG995 por PWM      │
                         │  - relés CH1-CH3 al PLC      │
                         │  - telemetría por UART       │
                         └──────────────┬───────────────┘
                                        │
PLC Siemens S7-1200 ── PC817 ───────────┤ comandos
PLC Siemens S7-1200 ◄── relés ──────────┘ color y QR

PLC ─► contactores o VFD, fuera de la PCB ─► motorreductor AC
PLC ◄─ falla de guardamotor o VFD
Paro de emergencia ─► corte por hardware del mando del motor

STM32 ── UART ─► ESP32-S3 ─► WiFi/MQTT ─► telemetría
Sharp GP2Y0A21YK0F ─► señal analógica directa a AI0 del PLC
HMI Delta DOP-107WV ◄─ Modbus TCP ─► PLC
```

### Jerarquía de control

**CONFIRMADO:** el PLC gobierna por encima del microcontrolador.

- El PLC manda la secuencia.
- El STM32 ejecuta comandos, genera PWM de servos y traduce señales.
- La ESP32-S3 solo es pasarela WiFi/MQTT de telemetría.
- La computadora procesa visión: clasificación de color y decodificación QR.
- El motor AC lo manda el PLC desde el gabinete de potencia.

### Equipos principales

| Equipo | Dato | Estado |
|---|---|---|
| PLC | Siemens S7-1200 CPU 1214C AC/DC/RLY, `6ES7 214-1BG40-0XB0` | CONFIRMADO |
| HMI | Delta DOP-107WV, Modbus TCP, `MB_SERVER`, puerto 502 | CONFIRMADO |
| Microcontrolador | STM32 Nucleo-F401RE en socket hembra | CONFIRMADO |
| Pasarela | ESP32-S3 en socket hembra, antena libre | CONFIRMADO familia; devkit PENDIENTE |
| Servos | 2× MG995, compuerta y desviador | CONFIRMADO |
| Sensor de altura | Sharp GP2Y0A21YK0F a AI0 del PLC | CONFIRMADO |
| Motorreductor | 1/2 HP, hipótesis AC | PENDIENTE placa física |
| Control del motor | Contactor o VFD fuera de la PCB | PENDIENTE según fases |

---

## 3. Motor AC y control fuera de la PCB

### Hipótesis y límite

**PENDIENTE crítico:** falta la placa física del motor. Se necesita marca,
modelo, voltaje, fases, Hz, corriente nominal, potencia, rpm de entrada y
salida, torque, relación de reducción seleccionada, capacitor, número de
cables, reversible y encoder.

La ficha WEG COLINEAL TAM17 que encontró Victor indica 110/220 V, 0.5 HP,
engranes helicoidales, entrada de 1750 RPM y relaciones posibles de 5:1 a
57:1. Eso apunta a motor AC de inducción, pero no confirma el motor de la
banda comprada.

### BTS7960

El BTS7960/IBT-2 es puente H para **motor DC**. No sirve para motor AC
monofásico ni trifásico, aunque voltaje y corriente parezcan estar dentro
de los límites máximos de la hoja de datos.

Esos límites son máximos absolutos, no operación normal. Si el motor es AC,
el BTS7960 queda fuera y no se compra.

### Opción A: AC monofásico con capacitor

- Control por **contactor** y velocidad fija.
- Un variador estándar no es la opción para este motor.
- Reversa solo si el motor permite reconectar el devanado auxiliar.
- Si hay reversa, contactores enclavados por ladder y por contactos
  auxiliares NC.
- Guardamotor ajustado a la corriente de placa.
- Contacto auxiliar del guardamotor hacia la cadena de falla del PLC.

### Opción B: AC trifásico, velocidad fija

- Contactores de marcha y reversa con enclavamiento eléctrico y por ladder.
- Guardamotor ajustado a la corriente de placa.
- Es la opción asequible si la banda no necesita velocidad variable.

### Opción C: AC trifásico, velocidad variable

- Variador de frecuencia de 0.37 kW, entrada monofásica 220 V y salida
  trifásica, si la alimentación disponible lo permite.
- PLC hacia entradas digitales del VFD: RUN adelante, RUN reversa y
  velocidades preset.
- Contacto de falla del VFD hacia la cadena de falla del PLC.
- Velocidad por preset, potenciómetro o entrada analógica del VFD. El
  1214C no trae salida analógica integrada.

### Variador propio

**No se recomienda armar un VFD propio.** Un bus DC de unos 311 V, IGBT,
drivers de compuerta, capacitores, protecciones, EMI y seguridad cuestan
más en tiempo y riesgo que un variador genérico o usado.

Precios observados en México el 7 de diciembre de 2026, solo referencia:

- VFD nuevo de marca 0.5 HP: aproximadamente $5,089 a $5,535 MXN.
- SINAMICS V20 0.37 kW: $5,535 MXN en una tienda.
- VFD genérico o usado: zona aproximada de $2,500 a $4,500 MXN, con riesgo
  de usado.
- Contactor miniatura bobina 24 V: $1,020 MXN en una tienda.
- Guardamotor Siemens: $1,623.67 MXN en una tienda; genéricos pueden bajar.

Verificar existencia, envío e IVA antes de comprar.

### Paro de emergencia

**CONFIRMADO:** el paro de emergencia actúa por hardware. Corta el circuito
de mando de contactores o la habilitación del VFD. No depende del STM32 ni
del programa del PLC.

---

## 4. Mapa de señales PLC y PCB

### 4.1 Entradas a la PCB: PLC hacia STM32

**CONFIRMADO:** 4 optoacopladores PC817 en encapsulado DIP, de 24 V a 3.3 V.

| Señal PLC | Función | Pin STM32 | Estado |
|---|---|---|---|
| Q0.7 | Comando servo 1, compuerta | PC0 | CONFIRMADO |
| Q1.0 | Comando servo 2, desviador | PC1 | CONFIRMADO |
| Q1.1 | Marcha del motor, observación | PC2 | CONFIRMADO |
| Q0.1 | Dirección del motor, observación | PC3 | CONFIRMADO |

Salida del PC817 **activa en bajo**, aceptado por Victor:

- PLC manda 24 V, el PC817 conduce y el GPIO del STM32 queda en bajo.
- PLC en 0 V, pull-up a 3.3 V y el GPIO queda en alto.

Marcha y dirección ya no ordenan un driver desde el STM32. Sirven para que
el STM32 sepa el estado del motor y lo reporte por telemetría.

### 4.2 Salidas de la PCB: STM32 hacia PLC

**CONFIRMADO:** etapa de relés armada en la propia PCB, no módulo comercial.

| Canal | Función | Entrada PLC | Pin STM32 | Estado |
|---|---|---|---|---|
| CH1 | Color bit 0 | I0.6 | PA6 | CONFIRMADO |
| CH2 | Color bit 1 | I0.7 | PA7 | CONFIRMADO |
| CH3 | QR válido | I1.0 | PB0 | CONFIRMADO |
| CH4 | Reserva o falla del STM32 | I1.1, cadena de falla | PB1 | PROPUESTA |

CH4 ya no es falla del driver BTS7960. La falla real del motor llega al PLC
desde guardamotor o VFD. CH4 puede quedar como reserva o como falla del
STM32/sistema dentro de la cadena de falla general. Su contacto NO/NC y
estado seguro al perder alimentación siguen **PENDIENTES**.

Etapa propuesta por canal:

```text
GPIO STM32 ─► resistencia de base ─► BC337 o 2N2222 ─► bobina relé 5 V
                                                        │
                                                   diodo flyback
                                                        │
                                                   LED de canal

Contacto del relé ─► borneras ─► PLC
```

También puede usarse ULN2003A para los canales. Relé exacto de 5 V,
transistor final, corriente de bobina y footprint siguen **PENDIENTES**.

Los relés solo conmutan señales lentas. El PWM de servos nunca pasa por
relé.

### 4.3 Servos

| Señal | Pin STM32 | Función |
|---|---|---|
| PWM servo 1 | PB6 | TIM4_CH1 |
| PWM servo 2 | PB7 | TIM4_CH2 |

Cable estándar MG995 confirmado por imagen:

- Naranja: PWM.
- Rojo: VCC.
- Café: GND.

La imagen decía +5 V y el diseño usa riel de 6 V para servos. Antes de
energizar hay que verificar el rango del servo exacto comprado y su
corriente de bloqueo.

### 4.4 Sharp

- Sensor Sharp GP2Y0A21YK0F.
- La PCB le da alimentación de 5 V, GND, desacoplo y bornera de 3
  posiciones.
- La señal analógica va directa a AI0 del PLC.
- La señal no necesita entrar al STM32.

### 4.5 ESP32-S3

| Señal | Pin STM32 | Función |
|---|---|---|
| UART TX | PC6 | USART6_TX |
| UART RX | PC7 | USART6_RX |

ESP32-S3 en socket hembra, antena libre y sin cobre ni componentes que la
tapen. Devkit exacto, pinout, footprint y alimentación exacta siguen
**PENDIENTES**.

### 4.6 Reservas del STM32

- PA2/PA3: USART2 del ST-LINK.
- PA5: LED LD2 de la Nucleo.
- PC13: botón de usuario.
- PA13/PA14: SWD.
- PB5: LED de actividad propuesto.
- PB8/PB9: I2C1 opcional para VL53L0X futuro.
- PA0, PA1, PA8, PA9, PB10 y PB11 quedan libres al salir el BTS7960. No se
  capturan como RPWM, LPWM, R_EN, L_EN, R_IS ni L_IS si se confirma AC.

Firmware: **bare-metal con acceso directo a registros mediante punteros, no
HAL/CubeMX**, preferencia permanente de Victor.

---

## 5. Entradas y salidas del PLC

CPU 1214C: **14 entradas digitales, 10 salidas digitales y 2 entradas
analógicas**.

### Entradas digitales

Base sin botonera:

- I0.0 a I0.4: 5 ópticos.
- I0.5: inductivo.
- I0.6 e I0.7: color, 2 bits.
- I1.0: QR válido.
- I1.1: falla general.
- I1.2: paro de emergencia actuado.

Total: **11 de 14**. Sobran 3 entradas.

Con botonera de 4 funciones y paro integrado en la cadena de falla general:
**14 de 14**. No sobra ninguna entrada.

La falla de guardamotor o VFD entra en la cadena de falla general I1.1, sin
consumir una entrada extra. Retroalimentación de contactor o VFD en marcha
solo cabe si no se usa la botonera completa.

### Salidas digitales

Base:

- Q0.0: contactor de potencia o habilitación.
- Q0.1: dirección del motor.
- Q0.4 a Q0.6: pilotos verde, ámbar y rojo.
- Q0.7: servo 1.
- Q1.0: servo 2.
- Q1.1: marcha del motor.

Total base: **8 de 10**. Sobran Q0.2 y Q0.3.

Con contactor AC, marcha y reversa reutilizan Q1.1 y Q0.1. Total **8 de
10**.

Con VFD, RUN adelante, RUN reversa y dos velocidades preset reutilizan
Q1.1, Q0.1, Q0.2 y Q0.3. Total **9 de 10** sin habilitación separada, o
**10 de 10** con Q0.0 como habilitación.

### Entradas analógicas

- AI0: Sharp GP2Y0A21YK0F.
- AI1: libre.

Total: **1 de 2**. La segunda entrada analógica no sirve como salida de
velocidad para el VFD.

Conclusión: **las entradas y salidas sí dan**. Lo que cambia es la función
del STM32 y el bloque de potencia, no la capacidad del PLC.

---

## 6. Alimentación

### Entrada

- Entrada de PCB: 24 V DC por borneras.
- Protección propuesta y aceptada en principio: fusible lento de 4 A,
  TVS según tolerancia real de la fuente y voltaje máximo de los bucks,
  ferrita de al menos 3 A y protección contra polaridad invertida.
- Valores finales sujetos a fuente y reguladores comprados.

### Rieles

| Riel | Uso | Implementación propuesta | Estado |
|---|---|---|---|
| +5 V | Relés, Sharp, lógica auxiliar | Módulo buck LM2596 5 V / 3 A por borneras | PROPUESTA |
| +3.3 V lógica | STM32 y PC817 | AMS1117-3.3 SOT-223 | PROPUESTA |
| +3.3 V ESP32-S3 | WiFi/MQTT | Regulador separado de al menos 1 A o regulador del devkit | PENDIENTE devkit |
| +6 V servos | 2× MG995 | Capacidad total 6 V / 10 A | CONFIRMADO capacidad |
| 24 V | Entrada y comandos PLC | Fuente externa | CONFIRMADO |

Implementación de servos propuesta: un módulo buck de 10 A por borneras o
dos módulos XL4015 de 5 A, uno por servo. La segunda opción reparte calor y
falla. Confirmar con compra real.

Comprar módulos buck por borneras sale más rentable que armar el buck
discreto para una sola placa: chip, inductor, diodo, capacitores, área de
PCB y disipación cuestan más en tiempo y riesgo.

### Presupuesto de corriente estimado

Estimación aceptada por Victor como realista:

- +5 V: 0.7 a 1.2 A.
- +3.3 V lógica sin ESP32-S3: 0.1 a 0.25 A.
- ESP32-S3: hasta aproximadamente 0.6 A pico por WiFi.
- Servos: 1 a 5 A en operación, capacidad de diseño 10 A.
- Entrada 24 V de la PCB: 0.3 a 0.6 A normal y hasta aproximadamente 3 A
  en bloqueo de servos.
- La corriente del motor no pasa por la PCB.

---

## 7. Bloques del esquemático

Orden propuesto de captura, bloque por bloque:

1. Alimentación: entrada 24 V protegida, buck 5 V, LDO 3.3 V, riel de
   servos 6 V y alimentación ESP32-S3.
2. Nucleo-F401RE en socket hembra.
3. Entradas PLC hacia STM32 con 4× PC817 DIP.
4. Salidas STM32 hacia PLC con etapa de relés CH1 a CH4 en la PCB.
5. Servos MG995: 2× PWM y alimentación separada.
6. Sharp: bornera de 3 posiciones y señal a AI0 del PLC.
7. ESP32-S3 pasarela: socket hembra, UART y antena libre.
8. Indicación: LED 5 V, LED 3.3 V, LED por canal y actividad serie.

El bloque de driver del motor sale del esquemático si se confirma AC. No se
capturan RPWM, LPWM, R_EN, L_EN, R_IS ni L_IS.

### Indicación

**CONFIRMADO:** LED con resistencia de 330 Ω como valor único.

- Desde 5 V: aproximadamente 9 mA con LED rojo típico.
- Desde 3.3 V: aproximadamente 4 mA con LED rojo típico.

Unificar en 330 Ω simplifica la BOM.

---

## 8. Borneras y conectores

**CONFIRMADO:** borneras para campo y potencia. Victor prefiere borneras
porque los headers con jumpers traen ruido, se desconectan y hacen falsos
contactos. Esto no elimina los sockets hembra soldados para los micros.

Base recalculada sin driver del motor: **24 posiciones**.

| Grupo | Posiciones |
|---|---:|
| Entrada +24 V y 0 V | 2 |
| Comandos PLC Q0.7, Q1.0, Q1.1, Q0.1 y común 0 V | 5 |
| Contactos de relé CH1 a CH4, COM y salida | 8 |
| Servos: PWM, 6 V y GND por servo | 6 |
| Sharp: 5 V, GND y señal | 3 |
| **Total base** | **24** |

No incluye borneras extra si los bucks o la ESP32-S3 quedan fuera de la
placa. El paso real comprado manda el footprint. Ojo: borneras KF301
observadas son paso **5 mm**, no 5.08 mm.

Tamaño de PCB abierto hasta capturar el esquemático, asignar footprints y
optimizar en KiCad. La referencia previa de 160 × 100 mm no es medida
congelada.

---

## 9. Híbrido SMD y componentes clásicos

**CONFIRMADO:** el laboratorio tiene stencil, pero no horno de reflujo. El
ensamble SMD sería con pistola de calor.

Victor quiere un híbrido entre SMD y clásicos para precio razonable y
componentes fáciles de conseguir. Hay cosas en SMD que no son fáciles de
conseguir.

Regla de diseño:

- SMD solo lo grande, barato y fácil de conseguir: resistencias y
  capacitores **0805**, LED 0805 si conviene y AMS1117 **SOT-223**.
- THT clásico para PC817 DIP, relés, BC337, borneras, sockets,
  electrolíticos y potencia.
- Nada de 0402, 0603, QFN ni pitch fino.
- Nada que dependa de horno de reflujo controlado.

Orden de ensamble propuesto:

1. SMD con stencil y pistola de calor.
2. THT.
3. Plásticos sensibles al calor al final: relés, borneras, sockets y
   electrolíticos.

---

## 10. Precios y criterio de compra

Precios de referencia en tiendas mexicanas de electrónica, observados el 7
de diciembre de 2026. No son cotización cerrada. Verificar existencia,
envío e IVA antes de comprar.

| Componente | Precio observado |
|---|---:|
| Módulo LM2596 3 A | $36 MXN |
| Módulo XL4015 5 A | $40 a $52 MXN |
| Módulo buck 10 A LB07 | $117 MXN |
| AMS1117-3.3 SOT-223 | $3 MXN; $2.26 desde 25; $1.83 desde 100 |
| PC817 DIP-4 | $4 MXN |
| Relé SRD-05VDC-SL-C | $11 a $11.90 MXN |
| BC337 TO-92 | $5 MXN |
| Bornera KF301 2/3/4 pines, paso 5 mm | $3 a $5 MXN |
| Resistencia 1/4 W | $0.40 MXN |
| ESP32-S3 devkit | $180 MXN en una tienda |
| Módulo BTS7960 IBT-2 | $145 MXN en una tienda; $280 a $315 MXN en otras |

El BTS7960 no se compra hasta confirmar motor DC. Con hipótesis AC, queda
fuera.

Volumen solo en componentes baratos y universales: PC817, relés, BC337,
AMS1117, resistencias, LED, capacitores, diodos, fusibles y borneras. No
volumen en ESP32-S3, Nucleo ni servos; máximo un repuesto si el presupuesto
lo permite.

---

## 11. Proyecto KiCad y flujo de trabajo

Ruta local propuesta:

```text
~/Repos/Trabajo-Terminal-Estructura-/Embebido/PCB-KiCad/
```

Nombre propuesto del proyecto:

```text
pcb-interfaz
```

No consta que Victor ya haya creado `pcb-interfaz` ni enviado captura de la
hoja vacía.

Flujo:

1. Crear proyecto con plantilla `default`.
2. Capturar esquemático bloque por bloque.
3. Revisar ERC por bloque y al final.
4. Asignar footprints después del esquemático.
5. Descargar o dibujar footprints y verificarlos contra hardware real.
6. Medir con calibrador Nucleo, ESP32-S3, bucks, relés y módulos.
7. Actualizar PCB, colocar componentes y rutear.
8. DRC en cero antes de pensar en fabricar.
9. Vista 3D y revisión de antena ESP32-S3, sockets y borneras.
10. Gerbers solo cuando los pendientes críticos estén cerrados.

La práctica `Led-prueba` ya validó este flujo con LED, resistencia de
330 Ω, ERC en cero, DRC en cero y vista 3D correcta.

---

## 12. Seguridad

- Nada de 110/220 V en la PCB de interfaz.
- Potencia del motor en gabinete separado, con protección y paro por
  hardware.
- La corriente del motor no pasa por la PCB.
- Servos con riel separado de 6 V y tierra común controlada.
- Verificar rango de voltaje del MG995 exacto antes de energizar a 6 V.
- No energizar bucks sin revisar polaridad, voltaje de salida y corriente.
- No comprar BTS7960, contactor ni VFD hasta tener la placa del motor.
- No mandar a fabricar con footprints sin verificar contra hardware real.

---

## 13. Pendientes reales

1. **Placa física del motor:** AC o DC, fases, voltaje, Hz, corriente,
   potencia, rpm, torque, reducción, capacitor, cables, reversible y
   encoder. Decide contactor contra VFD y cierra el bloque de potencia.
2. **Crear proyecto KiCad `pcb-interfaz`** y enviar captura de hoja vacía.
3. **Devkit exacto ESP32-S3:** placa, pinout, footprint, socket,
   alimentación y antena.
4. **Relé exacto de 5 V:** modelo, footprint, bobina, contacto NO/NC y
   estado seguro de CH4.
5. **Función final de CH4:** reserva o falla del STM32/sistema.
6. **Implementación exacta de alimentación:** LM2596, XL4015 por servo o
   buck 10 A, AMS1117 y regulador ESP32-S3.
7. **Borneras exactas:** paso real, posiciones finales y corriente admisible.
8. **Medidas reales con calibrador** de micros, bucks, relés y módulos.
9. **MG995 exacto:** rango de voltaje y corriente de bloqueo.
10. **Botonera sí o no:** decide si sobran entradas digitales del PLC.
11. **Footprints exactos**, después del esquemático y contra hardware real.
12. **Actualizar extenso, ladder y presupuesto** con motor AC fuera de la
    PCB cuando el vendedor confirme.
13. **Decidir si este README se sube al repo** en
    `Embebido/PCB-KiCad/README.md` en commit nuevo o Victor lo coloca
    localmente.
14. **Subir o verificar las 19 figuras** a `Diseño/figuras/` en el repo.

---

## 14. Historial de revisiones

- Revisión 0.2, 7 de diciembre de 2026: decisiones de PC817 DIP activa en
  bajo, MG995, ESP32-S3 en socket, buck de servos 6 V / 10 A, borneras,
  LED 330 Ω, precios e híbrido SMD/THT.
- Revisión 1.0, 7 de diciembre de 2026: hipótesis de motor AC, potencia
  fuera de la PCB, BTS7960 fuera del diseño principal, PLC controla
  contactor o VFD, STM32 observa marcha y dirección, conteo de E/S del PLC
  y borneras recalculadas a 24 posiciones base.
