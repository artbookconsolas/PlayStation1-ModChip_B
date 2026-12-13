# PlayStation 1 ModChip (B)

Este repositorio reúne los **esquemas de instalación**, la documentación y la **PCB** para montar modchips basados en el **ATtiny25/45/85** con firmware **[PsNee](https://github.com/kalymos/PsNee)** en consolas **PlayStation 1 Fat y Slim**. La placa está lista para fabricar (Gerber incluido) y monta el microcontrolador en encapsulado **SOIC-8**.

![Microcontrolador](https://img.shields.io/badge/MCU-ATtiny25%2F45%2F85-00599C)
![Firmware](https://img.shields.io/badge/firmware-PsNee-2ea44f)
![Consolas](https://img.shields.io/badge/PS1-Fat%20%7C%20Slim-6f42c1)

> [!TIP]
> Si ya sabes qué placa tienes, ve directo a la [tabla de puntos de soldadura](#puntos-de-soldadura-por-placa). Si quieres fabricar y programar la PCB, salta a [PCB y fabricación](#pcb-y-fabricación).

## Índice

- [Puntos de soldadura por placa](#puntos-de-soldadura-por-placa)
- [Antes de soldar](#antes-de-soldar)
  - [El láser](#el-láser)
  - [Consolas japonesas (NTSC-J)](#consolas-japonesas-ntsc-j)
  - [Color en juegos de otra región](#color-en-juegos-de-otra-región)
- [Buenas prácticas de instalación](#buenas-prácticas-de-instalación)
- [PsNee: funcionamiento, firmware y PCB](#psnee-funcionamiento-firmware-y-pcb)
  - [¿Qué es PsNee y por qué es stealth?](#qué-es-psnee-y-por-qué-es-stealth)
  - [Chips y firmware](#chips-y-firmware)
  - [PCB y fabricación](#pcb-y-fabricación)
- [Créditos](#créditos)
- [Aviso](#aviso)

## Puntos de soldadura por placa

El modelo de placa aparece serigrafiado en la propia PCB (por ejemplo, `PU-22` o `PM-41`). Búscalo en la tabla y abre el esquema correspondiente.

| Placa | Consolas SCPH | Esquema |
| --- | --- | --- |
| **PU-7** | SCPH-1000 y primeros 1001/1002/3000/3500 | [Ver](./Esquemas/PU-7-8.jpg) |
| **PU-8** | Mayoría de 1001/1002/3000/3500 · todos los 5000 | [Ver](./Esquemas/PU-7-8.jpg) |
| **PU-16** | SCPH-5903 | [Ver en Quade](https://quade.co/ps1-modchip-guide/psnee/pu-16/) |
| **PU-18** | 5001 · 5500/5501/5502/5503 · 5552 · primeros 7000/7001/7002/7003 y 7501 | [Ver](./Esquemas/PU-18.jpg) |
| **PU-20** | Mayoría de 7000/7001/7002/7003 | [Ver](./Esquemas/PU-20.jpg) |
| **PU-22** | 7500 · mayoría de 7501 · 7502/7503 · primeros 9000/9001/9002/9003 | [Ver](./Esquemas/PU-22.jpg) |
| **PU-23** | Mayoría de 9000/9001/9002/9003 | [Ver](./Esquemas/PU-23.jpg) |
| **PM-41** | Primeros 100/101/102/103 (PSone) | [Ver](./Esquemas/PM-41.jpg) |
| **PM-41(2)** | Últimos 100/101/102/103 (PSone) | [Ver](./Esquemas/PM-41%282%29.jpg) |

> Cuando el esquema enlaza a una fuente externa, significa que ese diagrama no está incluido en este repositorio.

**Recomendaciones:**

- **PU-7, PU-8 y PU-18:** PsNee es la opción más recomendable. Su monitoreo de `SUBQ/SQCK` funciona especialmente bien en estas placas antiguas.
- **PU-20, PU-22 y PU-23:** compatibilidad completa, con arranque rápido y estable.
- **PM-41 y PM-41(2):** compatibles con todas las regiones. En la **PSone europea (SCPH-102)** conviene usar **OneChip** (repositorio [ModChip A](https://github.com/artbookconsolas/PlayStation1-ModChip_A)): el parche de BIOS que corrige la señal NTSC solo está disponible en PsNee para microcontroladores **ATmega**, no en el ATtiny.

> [!NOTE]
> Para chips PIC tradicionales (MM3, Mayumi V4, OneChip) consulta el repositorio hermano: **[PlayStation 1 ModChip (A)](https://github.com/artbookconsolas/PlayStation1-ModChip_A)**.

## Antes de soldar

### El láser

El modchip no da vida a un lector gastado. Si la consola ya tiene problemas para leer originales, conviene revisar o sustituir el láser antes de instalar el chip; de lo contrario, los discos grabados serán todavía más difíciles de leer.

### Consolas japonesas (NTSC-J)

A partir de la serie **SCPH-3000**, las consolas japonesas añaden un bloqueo de región directamente en la BIOS, además de la verificación del lector. Si instalas este modchip en una consola japonesa:

- ✅ Podrás jugar copias de seguridad de juegos japoneses sin problemas.
- ❌ **No podrás arrancar juegos americanos (NTSC-U) ni europeos (PAL) directamente.** El chip engaña al lector, pero la BIOS detecta que el juego no es de su región y bloquea el arranque.

Para jugar títulos de otras regiones en una consola japonesa con modchip necesitarás un disco de arranque (como *Import Player*), usar *FreePSXBoot* con un juego japonés original o sustituir el chip BIOS de la consola.

### Color en juegos de otra región

El modchip permite saltar el bloqueo del CD y arrancar un juego europeo (PAL) en una consola americana (NTSC), o viceversa, pero **no modifica el hardware de vídeo**. El oscilador que genera la subportadora de color está fijado a la frecuencia de la región nativa de la consola.

Si fuerzas el arranque de un juego europeo (50 Hz) en una consola americana (60 Hz) —o al contrario—, el codificador de vídeo no consigue sincronizar la frecuencia cromática correcta. El resultado con vídeo compuesto (los clásicos RCA amarillo, blanco y rojo) o S-Video es una imagen **en blanco y negro** o **rodando verticalmente**.

**Soluciones:**

- **Cable RGB/SCART:** evita la codificación de color y suele ser la opción más sencilla si tu televisor lo admite. El juego seguirá corriendo a la velocidad de su región (50 o 60 Hz).
- **DFO/MFO (avanzado):** instalar un mod adicional conocido como **DFO** (*Dual Frequency Oscillator*) o **MFO**. Implica desoldar el oscilador original de la placa y sustituirlo por una pequeña placa que cambia la frecuencia según la región del juego insertado.

## Buenas prácticas de instalación

- Desconecta la consola de la corriente y espera unos minutos antes de soldar.
- Usa una punta fina, flux y estaño de calidad; los pads son pequeños.
- Mantén los cables cortos y fija la PCB con cinta de kapton o termorretráctil para evitar cortocircuitos. Revisa que ningún cable atraviese la placa y toque el blindaje metálico.
- Comprueba con un multímetro que no haya cortos entre alimentación y masa antes de encender.
- Prueba la consola antes de cerrarla y verifica que el lector siga leyendo originales.
- Si algo no funciona, revisa primero las soldaduras y la orientación del chip antes de tocar el firmware.

## PsNee: funcionamiento, firmware y PCB

### ¿Qué es PsNee y por qué es stealth?

La protección regional de la PS1 se basa en un código grabado físicamente en la pista del disco original (conocido como *wobble groove*). Las grabadoras de CD convencionales no pueden replicar esa pista. Los códigos son:

| Código | Región |
| --- | --- |
| **SCEA** | América (NTSC-U/C) |
| **SCEE** | Europa (PAL) |
| **SCEI** | Japón (NTSC-J) |

Los chips clásicos, como el MM3, inyectan el código de región de forma continua hacia el **Mechacon**, el controlador del lector. PsNee es un modchip **inteligente**: se conecta a las líneas de subcódigo `SUBQ` (*Subcode Q*) y `SQCK` (*Subcode Clock*), escucha la posición del láser y espera a que la consola entre en la zona inicial del disco (*lead-in*). En ese momento inyecta la cadena de región (`SCEx`) justo cuando la consola la solicita.

Una vez entregado el código, PsNee libera sus salidas y queda en un estado pasivo de **alta impedancia**. Para la consola y el juego, el chip deja de existir en el circuito, lo que evita los sistemas **anti-modchip** de juegos tardíos y la temida pantalla **"SOFTWARE TERMINATED"**.

> [!IMPORTANT]
> No confundir *anti-modchip* con **LibCrypt**. LibCrypt no lo comprueba la consola al arrancar, sino el propio juego, leyendo un ID de 16 bits del subcanal Q del disco. Por eso PsNee no puede saltarlo: en un disco original el chequeo pasa sin problemas, pero en los títulos protegidos una copia grabada puede arrancar y luego congelarse o fallar. La solución es aplicar un parche PPF *anti-libcrypt* a la imagen o, en algunos casos, grabar a baja velocidad (1x–4x) con un grabador que conserve el subcanal. La mayoría de los juegos NTSC-U/C no usan LibCrypt (allí predomina *anti-modchip v2*), así que los dumps 1:1 suelen funcionar sin problema; los casos conflictivos son ciertos juegos PAL (LC1–LC4) y algunos NTSC-J de finales de 1998. Más información en la [wiki de PsNee](https://github.com/kalymos/PsNee/wiki/PlayStation-1-Protection:-LibCrypt-&-Anti%E2%80%90Modchip).

### Chips y firmware

PsNee funciona con los tres microcontroladores de la familia, con el mismo firmware:

| Chip | Memoria | Notas |
| --- | --- | --- |
| **ATtiny25** | 2 KB | Suficiente para PsNee |
| **ATtiny45** | 4 KB | Opción intermedia |
| **ATtiny85** | 8 KB | El más habitual y fácil de conseguir |

El código debe compilarse para **8 MHz internos**. El ATtiny sale de fábrica con el divisor de reloj activado (`CKDIV8`), así que hay que **desactivar ese fusible** al programarlo; de lo contrario, el chip correrá a 1 MHz y no funcionará.

Pasos generales:

1. Instala **ATtinyCore** en el Arduino IDE y selecciona el ATtiny25/45/85 a **8 MHz internos**. El firmware actual detecta la familia del microcontrolador automáticamente; no necesitas definir `ATTINY_X5`.
2. Descarga el firmware de [PsNee](https://github.com/kalymos/PsNee) (V9.0 o posterior).
3. Compila el proyecto y obtén el archivo `.hex`.
4. Graba el chip con tu programador habitual (TL866, USBasp, Arduino como ISP, etc.). Configura los fusibles **High `0xDF`, Low `0xE2`, Extended `0xFF`**, que dejan el ATtiny a 8 MHz internos y desactivan `CKDIV8`.
5. Consulta la [wiki de PsNee](https://github.com/kalymos/PsNee/wiki) para variantes de hardware y configuración.

> [!NOTE]
> Los ATtiny **no soportan el parche de BIOS** de la SCPH-102 europea. Para esa función se necesita un PsNee basado en ATmega (o un OneChip).

### PCB y fabricación

<p align="center">
  <a href="./PCB/PS1.Modchip.B.frente.jpg"><img src="./PCB/PS1.Modchip.B.frente.jpg" alt="PCB ModChip B, frente" width="380"></a>
  <a href="./PCB/PS1.Modchip.B.atras.jpg"><img src="./PCB/PS1.Modchip.B.atras.jpg" alt="PCB ModChip B, reverso" width="380"></a>
</p>

La PCB está pensada para montar el **ATtiny25/45/85 en encapsulado SOIC-8** e incluye espacio para su condensador de desacoplo de **100 nF (0.1 µF)**.

**Lista de materiales (BOM):**

| Cantidad | Componente | Notas |
| :---: | --- | --- |
| 1 | ATtiny25/45/85 | SOIC-8; cualquiera de los tres sirve |
| 1 | Condensador cerámico 100 nF (0.1 µF) | Montaje superficial |
| 1 | PCB ModChip B | Gerber en este repositorio |
| — | Cable fino para instalación | Mantenerlo corto y flexible |

**Archivos:**

- **Gerber:** [PS1.ModChip.B.170726.zip](./PCB/PS1.ModChip.B.170726.zip)
- **Fotos:** [frente](./PCB/PS1.Modchip.B.frente.jpg) · [reverso](./PCB/PS1.Modchip.B.atras.jpg)
- **Conexionado genérico:** [PsNee sobre ATtiny](./Esquemas/psnee-attiny.jpg)

También puedes consultar el esquema de conexionado genérico de PsNee sobre ATtiny:

<p align="center">
  <a href="./Esquemas/psnee-attiny.jpg"><img src="./Esquemas/psnee-attiny.jpg" alt="Conexionado genérico de PsNee sobre ATtiny" width="720"></a>
</p>

## Créditos

- [kalymos](https://github.com/kalymos) por el desarrollo original de [PsNee](https://github.com/kalymos/PsNee).
- [Quade](https://quade.co/ps1-modchip-guide/psnee/) por la documentación y recopilación de los diagramas de instalación.
- A la comunidad de preservación retro, por mantener viva la escena de la PS1.

## Aviso

Este proyecto se distribuye con fines educativos y de preservación. Modificar una consola anula su garantía y conlleva riesgo de dañarla; realiza las modificaciones bajo tu responsabilidad. Utiliza copias de seguridad solo de discos que poseas legalmente y respeta la legislación de tu país.

¿Encontraste un error en un esquema o quieres añadir una placa? Abre un *issue* o envía un *pull request*.
