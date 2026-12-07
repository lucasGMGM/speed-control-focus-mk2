# Activación de Control de Velocidad Crucero — Ford Focus II Trend Plus Duratec 2.0 (Argentina)

Guía paso a paso basada en documentación de la comunidad Ford (Argentina / Latinoamérica y plataforma C1) para habilitar el control de velocidad crucero en un **Ford Focus II (Mk2 / Mk2.5, fabricado en General Pacheco entre 2008 y 2013), versión Trend Plus con motor Duratec 2.0L HE** (PCM Visteon **ESU-131 / ESU-411 / ESU-418**).

En Argentina este equipamiento venía de serie solo en la versión **Ghia**, pero la arquitectura eléctrica del Focus II permite habilitarlo activando el parámetro en **tres módulos**: **GEM** (carrocería), **HEC** (tablero) y **PCM** (motor).

![Diagrama de arquitectura del sistema de control crucero: GEM, HEC y PCM](images/00_arquitectura_gem_hec_pcm.png)

| Módulo | Nombre completo | Bus | Función en el crucero |
|--------|----------------|-----|----------------------|
| **GEM** | Generic Electronic Module | MS-CAN (125 kbps) | Recibe la señal resistiva de los botones del volante y de los pedales (freno/embrague) a través del conector **C103** (pines 10 y 18). Actúa como gateway entre MS-CAN y HS-CAN. |
| **HEC** | Hybrid Electronic Cluster | HS-CAN (500 kbps) | Tablero de instrumentos. Muestra el indicador visual **CRUISE** cuando el sistema está activo. |
| **PCM** | Powertrain Control Module | HS-CAN (500 kbps) | Computadora del motor (Visteon ESU-131/411/418). Controla el acelerador electrónico (ETC) para mantener la velocidad fijada. |

---

## 1. Verificación previa sin OBD2: Prueba del pitido (Modo Test del GEM)

En el Focus II, los botones del control crucero **no funcionan por CAN-bus dentro del volante**, sino mediante una **escalera resistiva** que pasa por la cinta espiral del airbag hasta el módulo **GEM** (ubicado detrás de la guantera/fusiblera, conector azul **C103**, pines **10** y **18**). El GEM posee un modo de autodiagnóstico integrado para comprobar las entradas físicas sin necesidad de escáner.

### Cómo entrar y realizar la prueba
1. Con el vehículo detenido y la llave en posición **0** (apagado), **mantené presionado el botón del desempañador de la luneta térmica trasera**.
2. **Sin soltar ese botón**, girá la llave de encendido a la posición **II** (contacto abierto, luces del tablero encendidas, **sin dar arranque**).
3. Esperá unos segundos hasta escuchar un **pitido** (y/o ver un destello de las balizas). En ese momento **soltá el botón de la luneta**.
4. **Probá las entradas una por una:**
   - Pulsá cada tecla del control crucero en el volante (**`ON`**, **`OFF`**, **`SET+`**, **`SET-`**, **`RES`**). Cada pulsación reconocida debería emitir un **pitido**.
   - **Probá la pedalera:** pisá el pedal de **freno** y el de **embrague** (en caja manual). Si los interruptores de ambos pedales están presentes y cableados al GEM, también deberían emitir un pitido al accionarlos/soltarlos.
5. **Para salir del test:** girá la llave a posición **0** (o dejá de tocar comandos durante ~20 segundos).

### Interpretación del resultado
- **Si pitan todas las teclas y ambos pedales:** la botonera, la cinta espiral del airbag, el cableado hacia el GEM y los sensores de pedal están completos y operativos; solo resta activar por software.
- **Si NO pita ninguna tecla del crucero:**
  - Verificá que la **cinta espiral (*clock spring*)** tenga los 6 pines activos (4 corresponden a airbag + bocina y 2 a las teclas de crucero). Algunas unidades Trend / Trend Plus según el lote traen cinta sin pistas para crucero o les falta el cableado hasta el conector **C103 (pines 10 y 18)** del GEM.
  - *Compatibilidad de volante:* los volantes Mk2 pre-restyling y Mk2.5 (restyling) usan distintos valores de resistencia en la escalera. Si el volante no coincide con la generación del GEM, las teclas pueden no responder o arrojar el DTC **P0578** tras la activación.
  - *Compatibilidad del GEM:* algunas variantes muy básicas de GEM carecen de soporte físico interno para esas entradas; si el cableado y la cinta están verificados (midiendo resistencia en $\Omega$ al pulsar cada botón) y aun así el GEM no emite pitido, conviene verificar si el módulo GEM instalado soporta control crucero.

---

## 2. Interfaz OBD2 recomendada (y qué evitar)

- **Opción 1 (Clásica y 100 % probada con ELMConfig para Focus II):**
  - **ELM327 USB modificado con switch físico HS-CAN / MS-CAN**, basado en chip **PIC18F25K80** real y conversor USB-UART **FTDI (FT232RL)** estable a **500.000 bps (500 kbps)**.
  - **Compras en MercadoLibre Argentina:**
    - [ELM327 USB v1.5 con interruptor HS/MS para Ford FORScan](https://www.mercadolibre.com.ar/elm327-usb-v15-con-interruptor-hs-ms-para-ford-forscan/up/MLAU4880132410)
    - [OBD2 ELM327 USB para FORScan con MS-HS CAN](https://www.mercadolibre.com.ar/obd2-elm327-usb-para-forscan-con-ms-hs-can-tech-compatible-c/up/MLAU4469120474)
    - [Listado general de ELM327 HS/MS en MercadoLibre Argentina](https://listado.mercadolibre.com.ar/elm327-ms-hs)
- **Opción 2 (Moderna, sin switch manual):**
  - **Vgate vLinker FS USB** o **ELS27**. Posee conmutación electrónica automática entre HS-CAN y MS-CAN, alta velocidad estable y soporte de señal **FEPS (18 V)** en el pin 13.
  - **Compra en MercadoLibre Argentina:** [Adaptador Vgate vLinker FS USB FORScan OBD2 HS/MS-CAN](https://www.mercadolibre.com.ar/adaptador-vgate-vlinker-fs-usb-forscan-obd2-para-hsms-can/p/MLA2072549735?pdp_filters=item_id%3AMLA3803917234)
  - *Nota práctica:* funciona excelente en **FORScan**; en versiones antiguas de **ELMConfig**, algunos usuarios reportan dificultades para la conmutación automática a MS-CAN. En ese caso se puede respaldar/configurar GEM y HEC con FORScan y dejar ELMConfig para la PCM (que opera sobre HS-CAN), o elegir un ELM327 USB con switch físico para hacer todo en ELMConfig.
- **Evitar:** adaptadores Bluetooth/WiFi económicos o cables USB con chips clones inestables (ej. CH340 sin soporte real a 500 kbps). Una pérdida de paquetes durante la escritura de la PCM puede corromperla.

### Cambiar el baudrate del ELM327 (si tu interfaz solo llega a 38400)

> ⚠️ Información de referencia general (datasheet ELM327), no verificada con todos los clones. Muchos clones "v1.5" ignoran estos comandos. Un valor mal grabado puede dejar la interfaz inutilizable.

1. **Programa para enviar comandos AT (Windows 11):** [Tera Term](https://github.com/TeraTermProject/teraterm/releases) (instalador `.exe` o `.zip`, "teraterm-x.xx.exe"). Alternativa: [PuTTY](https://www.putty.org/).
2. Conectá la interfaz por USB, anotá el puerto COM en el *Administrador de dispositivos* y abrí Tera Term → *Serial* → ese COM, velocidad **38400**, 8N1, sin control de flujo. Activá *Setup → Terminal → Transmit: CR*.
3. Verificá comunicación: `ATZ` → debe responder `ELM327 v…`.
4. **Prueba temporal (no se guarda):** `AT BRD 23` (≈115200 bps; divisor `baud = 4000/hh` kbps, hh en hexadecimal). Si responde `OK`, cambiá Tera Term a la nueva velocidad: debe llegar `ELM327 v…`; confirmá enviando un carácter (CR). Si no hay respuesta, el chip vuelve a 38400 tras el timeout (`AT BRT` ajusta ese tiempo).
5. **Cambio permanente (solo si el paso 4 funcionó):** `AT PP 0C SV 23` y luego `AT PP 0C ON` (o `AT PPS`), y reiniciá con `ATZ`. Para volver al valor de fábrica: `AT PP 0C OFF`.
6. Si el módulo es Bluetooth (HC-05/HC-06), su UART también debe configurarse a la misma velocidad (`AT+UART=115200,0,0`). En interfaces USB con FTDI el límite no suele estar en el cable.
7. Después ajustá la velocidad del puerto COM en FORScan/ELMConfig (*Configuración → Puerto serie*). Para escritura de PCM se recomienda el valor estable ya probado (ver Opción 1).

---

## 3. Software y precauciones críticas

### Software necesario (Windows) — descargado en `software/`
- **FORScan** (para respaldo As-Built `.ab`, lectura de PIDs en vivo y borrado de DTCs):
  - Instalador descargado: [`software/FORScanSetup2.3.72.release.exe`](software/FORScanSetup2.3.72.release.exe) (fuente oficial: [forscan.org/download.html](https://forscan.org/download.html)).
- **ELMConfig** (habitualmente **v0.2.17c**; en algunas PCM ESU-411/418 puede requerirse **v0.2.10** si la 0.2.17c arroja error en la escritura del firmware/VID):
  - Paquete descargado y extraído (incluye los `.ocx` y `.dll` necesarios): [`software/elmconfig_0.2.17c.zip`](software/elmconfig_0.2.17c.zip) → ejecutar [`software/ELMConfig_0.2.17c/ELMConfig.exe`](software/ELMConfig_0.2.17c/ELMConfig.exe). *(Nota: si Windows reporta falta de registro de algún `.ocx`, ejecutar como Administrador o registrar el `.ocx` con `regsvr32`).*
- **Drivers FTDI VCP:**
  - En Windows 10/11 suelen instalarse automáticamente por Windows Update al conectar el cable USB. Si necesitás el instalador manual oficial, descargalo desde tu navegador en [ftdichip.com/drivers/vcp-drivers](https://ftdichip.com/drivers/vcp-drivers/) (el sitio utiliza verificación anti-bot en navegador, por lo que no se incluye descarga automática en la carpeta).
  - Una vez instalado, en el *Administrador de dispositivos* de Windows configurá el puerto COM con **tiempo de latencia en `1 ms`**.

### Precauciones eléctricas obligatorias
- Conectar la batería del vehículo a un **cargador / mantenedor de batería** durante todo el procedimiento (la lectura/escritura de la PCM demora varios minutos y **una caída de tensión puede inmovilizar el vehículo**).
- Notebook cargada y enchufada a la corriente, sin suspensión automática ni antivirus interfiriendo.
- Conectar la interfaz **directamente al puerto OBD2** del vehículo (sin alargues genéricos, ya que muchos omiten los pines 3 y 11 del bus MS-CAN).

---

## 4. Paso 1: Copias de seguridad de los módulos (ANTES de escribir)

Creá una carpeta dedicada en la PC (por ejemplo `Backup_Focus2_Original`) y realizá ambos respaldos antes de modificar cualquier parámetro.

### A) Respaldo As-Built en FORScan (GEM, HEC/IPC y PCM)
1. Contacto en posición **II** (motor apagado).
2. Abrí **FORScan**, conectá al vehículo (cambiando el switch manual de HS a MS cuando FORScan lo solicite) y esperá la detección de módulos.
3. Ingresá a **Configuración y programación** (ícono de chip/engranaje).
4. Para cada módulo (**GEM**, **HEC / IPC** y **PCM**) en su entrada **`(AS-BUILT format)`**:
   - Seleccionalo y pulsá **Play / Ejecutar**.

   ![Lista de módulos AS-BUILT en FORScan](images/01_forscan_modulos_asbuilt.png)

   - Presioná **`Guardar todo`** (*Save All*) para exportar el archivo `.ab` (ej.: `GEM_original.ab`, `HEC_original.ab`, `PCM_original.ab`).

   ![Botón Save All en FORScan AS-BUILT](images/02_forscan_guardar_todo.png)

   ![Diálogo Guardar archivo .abt en FORScan](images/03_forscan_dialogo_abt.png)

   - *(Opcional adicional: con el número de VIN se pueden descargar los archivos As-Built originales de fábrica desde el sitio oficial de Motorcraft).*

### B) Respaldo en ELMConfig (`.elm` y firmware `.bin` de PCM)
1. Abrí **ELMConfig**, elegí el idioma **English**, el puerto COM, velocidad **Auto select / 500000** bps y plataforma **Focus II / C-Max / Kuga**. Al abrir puerto, confirmá si tu adaptador posee switch **HS/MS-CAN** (`Yes`).

   ![Configuración inicial de adaptador en ELMConfig](images/04a_elmconfig_adapter_setup.png)

   ![Confirmación de switch HS/MS-CAN en ELMConfig](images/04_elmconfig_conexion_inicial.png)

2. **Respaldo GEM (MS-CAN):**
   - Switch en **MS-CAN** → pestaña **`GEM`** → **`Configuration`**.
   - Pulsá **`Read from GEM`** en cada página (`Page 1`, `Page 2`, `Page 3`) y luego **`Save to file`** (ej. `GEM_page3_orig.elm`).

   ![Lectura y respaldo de GEM Configuration en ELMConfig](images/05_elmconfig_gem_respaldo.png)

3. **Respaldo HEC / Tablero (HS-CAN):**
   - Switch en **HS-CAN** → pestaña **`HEC`** → **`Configuration`** → **`Read from HEC`** → **`Save to file`** (ej. `HEC_orig.elm`).
4. **Respaldo Configuración + Firmware completo de PCM (HS-CAN):**
   - Switch en **HS-CAN** → pestaña **`PCM`**.
   - En **`Information`**, pulsá **`Read`** y verificá el modelo exacto de tu PCM (ej. `ESU-411`, `ESU-418` o `ESU-131`).

   ![Pestaña Information de la PCM en ELMConfig](images/08_elmconfig_pcm_info.png)

   - Luego **seleccionalo exactamente** en el desplegable `PCM type` (para Duratec 2.0L: `ESU-131/132` o `ESU-411/418` según lo leído).

   ![Selector de tipo de PCM mostrando ESU-131 y ESU-411/418](images/08b_elmconfig_pcm_selector_esu.png)

   - En **`Configuration`** → **`Read from PCM`** → **`Save to file`** (ej. `PCM_VID_orig.elm`).
   - En **`Procedures`** → **`Page 2`** → **`Read firmware from PCM to BIN-file`** y guardalo como `PCM_firmware_orig.bin`.

   ![Pestaña PCM Procedures Page 2 lectura y escritura de firmware](images/09_elmconfig_pcm_procedures_page2.png)

   - *Nota:* leer el `.bin` completo por ELM327 puede demorar entre 10–20 minutos y más de 60 minutos según el adaptador y versión de ESU. Es normal que el tablero parpadee o muestre *"Avería de motor"* durante la lectura. **No interrumpir el proceso.**

---

## 5. Paso 2: Activación (escritura) en los 3 módulos

### 1) Módulo GEM (Bus MS-CAN)
1. Switch en **MS-CAN**.
2. En ELMConfig: **`GEM`** → **`Configuration`** → **`Page 3`** (o la página correspondiente según versión de ELMConfig).
3. Clic en **`Read from GEM`**.
4. Tildá **`Cruise Control Configuration`** (o *Cruise Control*).
5. Clic en **`Write to GEM`**. El tablero puede reiniciarse brevemente.

![Habilitación de Cruise Control Configuration en GEM Page 3](images/06_elmconfig_gem_crucero.png)

### 2) Módulo HEC / Tablero (Bus HS-CAN)
1. Switch en **HS-CAN**.
2. En ELMConfig: **`HEC`** → **`Configuration`** → **`Page 1`**.
3. Clic en **`Read from HEC`**.
4. Tildá **`Cruise Control Configuration`** (habilita el testigo visual en el cuadro de instrumentos).
5. Clic en **`Write to HEC`**.

![Habilitación de Cruise Control Configuration en HEC Page 1](images/07_elmconfig_hec_crucero.png)

### 3) Módulo PCM (Bus HS-CAN — paso más delicado)
1. Switch en **HS-CAN** y verificá que esté seleccionado el **tipo exacto de PCM** leído previamente (`ESU-411` / `ESU-418` / `ESU-131`).
2. En **`PCM`** → **`Configuration`** → **`Read from PCM`**.
3. Tildá **`Integrated Speed Control`**.
4. Guardá esta configuración modificada en un archivo nuevo mediante **`Save to file`** (ej. `PCM_VID_con_crucero.elm`).

![Opción Integrated Speed Control en PCM Configuration](images/10_elmconfig_pcm_integrated_speed_control.png)

5. **Escritura en la PCM:**
   - En algunas variantes permite escribir directo con **`Write to PCM`** desde `Configuration`.
   - En las **ESU-411 / ESU-418 / ESU-131**, el bloque VID suele estar protegido y arrojar error al escribir directo. En ese caso:
     1. Ingresá a **`PCM`** → **`Procedures`** → **`Page 2`** *(si ELMConfig v0.2.17c falla al escribir en la ESU, probar con ELMConfig **v0.2.10** para este paso)*.
     2. Cargá tu firmware original con **`Load firmware from PHF/HEX/BIN-file`** (`PCM_firmware_orig.bin`).
     3. Cargá tu configuración modificada con **`Load VID-block from file`** (`PCM_VID_con_crucero.elm`).
     4. Pulsá **`Write current firmware to PCM`**.
   - **Durante el flasheo:** aparecerá *"Avería de motor / Engine Malfunction"* en el display por la interrupción temporal de comunicación. **No apagues el contacto, no desconectes el cable ni cierres el programa** hasta que termine por completo.

---

## 6. Paso 3: Cierre, borrado de DTCs y prueba en ruta

1. Finalizada la escritura de la PCM, quitá el contacto (posición **0**), desconectá la interfaz OBD2 y esperá unos minutos a que los módulos entren en reposo.
2. Volvé a dar contacto y conectate con **FORScan** o **ELMConfig** (`Read DTC` / `Clear DTC`) para **leer y borrar todos los códigos de error (DTC)** generados durante la programación.

![Verificación y borrado de DTCs en ELMConfig](images/11_elmconfig_dtc.png)

3. **Prueba en ruta segura:**
   - El sistema recién se acopla por encima de **30–40 km/h**.
   - Pulsá **`ON`** (debería encenderse el testigo en el tablero) y luego **`SET+`** o **`SET-`** para fijar la velocidad.
   - Verificá que se desacopla de inmediato al pisar el **freno**, el **embrague** o pulsar **`OFF`**.
   - *Tip:* si en el uso futuro el crucero dejara de responder repentinamente, un reseteo frecuente reportado en clubes de Focus II argentinos consiste en desconectar el borne negativo de la batería durante 5–10 minutos.

---

## Registro de avances / Notas del vehículo

- **Vehículo:** Ford Focus II (Pacheco, Argentina) — Trend Plus — Motor Duratec 2.0L
- **Estado volante:** Instalado volante con teclas de control crucero
- **Prueba de pitido (Test GEM):** *Pendiente de verificar*
- **Interfaz OBD2:** *Pendiente de adquisición*
- **Backup módulos (GEM / HEC / PCM):** *Pendiente*
- **Activación y prueba en ruta:** *Pendiente*
