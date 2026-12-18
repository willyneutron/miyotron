# Notas de diseño: PCB-esfera

> Volver al [concepto](../concepto.md) · Ver también [sistema de energía](energia.md)

## Idea

La PCB hace de **esfera** del reloj:

- La **serigrafía** dibuja índices, marcas de minutos y logotipo.
- Los componentes del nRF52832 quedan **a la vista** a través del cristal.
- El MIYOTA 2035 queda **expuesto entero** en un recorte central; la PCB es un anillo a su alrededor.

## Punto de partida: módulo Ebyte E73-2G4M04S1B

Datos del módulo ([manual](https://manuals.plus/ebyte/e73-2g4m04s1b-nrf52832-ble-4-2-5-0-smd-wireless-module-manual), [LCSC](https://www.lcsc.com/product-detail/C411306.html)):

| Dato | Valor |
|---|---|
| SoC | Nordic **nRF52832-QFAA** (QFN48 6 × 6 mm), Cortex-M4F, 512 KB flash, 64 KB RAM |
| Tamaño del módulo | 17,5 × 28,7 mm |
| Alimentación | 1,8–3,6 V (3,3 V típicos para máxima potencia de emisión) |
| Reposo | ≈ 2 µA |
| Cristal de alta frecuencia | 32 MHz según la descripción. La tabla del manual dice 24 MHz, pero el nRF52832 necesita 32 MHz _(confirmar al abrirlo)_ |
| Cristal de baja frecuencia | **32,768 kHz incluido**, imprescindible para el RTC del reloj |
| Antena | **Impresa en la PCB del módulo** (la variante BX lleva conector IPEX) |

### Plan de trasplante

1. Quitar la tapa metálica de blindaje con aire caliente.
2. Fotografiar y documentar la colocación de los componentes **antes** de desoldar nada (las fotos van a `docs/img/e73/`).
3. Identificar y medir cada pasivo. Lo esperado, según el diseño de referencia de Nordic:
   - nRF52832 QFN48;
   - cristal de 32 MHz y su par de condensadores de carga;
   - cristal de 32,768 kHz y su par de condensadores de carga;
   - bobinas del DC/DC (≈ 10 µH y ≈ 15 nH);
   - condensadores de desacoplo (DEC1–DEC4, VDD);
   - red de adaptación de RF hacia la antena.
4. Desoldar con aire caliente y recolocar en nuestra PCB con plantilla (_stencil_) y pasta, sobre todo el QFN48.

### Observaciones

- **La antena no se puede trasplantar**: es una pista de cobre de la PCB del E73. **Decisión (2026-12-18)**: diseñamos una **antena impresa en la propia esfera**, que radie **a través del cristal**.
  - Tiene que caber en el anillo alrededor del movimiento. Lo más probable es una antena tipo meandro o un arco de F invertida en la zona más ancha (a las 6 o a las 12).
  - El movimiento metálico en el centro y la caja metálica alrededor la desintonizan: dejar una **red de adaptación en pi** con huellas para ajustar con un analizador de redes (NanoVNA).
  - Mantener la zona de la antena sin plano de masa debajo y lejos de la platina.
- Los módulos E73 nuevos vienen con **protección de lectura/escritura** activada. Hay que dejar **pads SWD** (SWDIO, SWDCLK, GND, VDD) accesibles en la parte trasera para hacer un _recover_ y programar.
- Alternativa más fácil a desoldar: comprar el nRF52832 y los cristales sueltos. Se pierde el "toque" de reutilizar el módulo, pero se gana fiabilidad. Lo dejamos como plan B.

## Geometría de la esfera: movimiento a la vista

**Decisión (2026-12-18)**: la PCB no lleva sólo un agujero para las agujas. Tiene un **recorte del tamaño del movimiento** y el 2035 queda **expuesto entero** en el centro de la esfera. La PCB es un anillo alrededor del movimiento.

Ventajas:

- La PCB queda a la altura de la base del movimiento, no justo debajo de las agujas. Entre la cara visible de la PCB y las agujas hay **toda la altura del movimiento** (≈ 3,15 mm), así que los componentes (QFN48 de 0,85 mm, cristales, LEDs) caben debajo del barrido de las agujas sin agujas especiales.
- El movimiento se ve, en la línea de la estética "mecanismo y electrónica a la vista".
- La conexión con la bobina, la platina y el contacto de reset queda **en el mismo plano y accesible**: se puede hacer con hilos o láminas cortas desde el borde del recorte.
- El anillo de PCB puede hacer también de **suplemento de encaje** (_movement spacer_) que centra el movimiento en la caja.

| Parámetro | Valor | Estado |
|---|---|---|
| Movimiento | 2035, ≈ 18,5 × 15,3 mm, 3,15 mm de alto | Dato de fabricante |
| Recorte central | Contorno del 2035 más holgura, sacado del plano oficial | Pendiente del plano (_Drawing PDF_ de miyotamovement.com) |
| Diámetro exterior | El de la caja elegida (≈ 28–34 mm) | Pendiente elegir caja |
| Anillo útil | ≈ (Ø esfera − 18,5 mm) / 2, es decir ≈ 5–8 mm de ancho en el lado estrecho | Depende de la caja |
| Grosor de la PCB | Libre, 0,8–1,0 mm da rigidez como suplemento | Por decidir |
| Altura de la PCB | Cara visible a ras de la base del movimiento o algo más arriba, siempre por debajo de la aguja de horas menos la altura del componente más alto | Medir |
| Sujeción del movimiento | La propia PCB-anillo con pestañas o tornillos de la caja, en lugar de pies de esfera | A diseñar |

### Cosas a vigilar

- **Barrido de las agujas**: ya no hay choque de altura, pero hay que comprobar que ningún componente alto (cristal, pantalla) supere la holgura bajo la aguja de horas.
- **Polvo y luz**: el movimiento queda abierto hacia el cristal. El lado esfera del 2035 tiene la rodadura (_motion works_) a la vista. Comprobar que no hay piezas que necesiten la esfera como tapa.
- **Ancho del anillo**: el E73 completo mide 17,5 × 28,7 mm, pero sólo trasplantamos componentes. El QFN48 de 6 × 6 mm y los cristales caben en un anillo de 6–8 mm. La antena tiene que repartirse por el anillo.
- **Supercondensador radial**: si se usa uno cilíndrico (p. ej. Eaton HSH Ø5 × 12 mm), va tumbado en un **recorte del anillo**, en la zona ancha. Ver [supercondensadores](../investigacion/supercondensadores.md).
- **Pantalla SSD1315**: ahora tiene que ir en el anillo, fuera del recorte. A las 6 o a las 12, donde el anillo es más ancho por la forma rectangular del movimiento.

## Conexiones entre la PCB y el movimiento

Al retirar la electrónica del 2035 hay que conectar:

| Señal | Origen en el movimiento | Destino |
|---|---|---|
| Bobina A | Extremo 1 de la bobina del Lavet | GPIO del nRF52 |
| Bobina B | Extremo 2 de la bobina del Lavet | GPIO del nRF52 |
| GND | Platina | GND de la PCB y caja (−) |
| Corona tirada | Contacto de reset del 2035 | GPIO con _pull-up_ |
| + supercondensador | Tija / corona aislada, o directo del condensador | VDD (vía diodo opcional, ver [energía](energia.md)) |

Con el movimiento en el recorte, la PCB y el movimiento quedan lado a lado. Ideas: aprovechar la placa de circuito original del 2035 como "puente", cortando las pistas del IC y soldando hilos finos hasta pads en el borde del recorte; o **láminas de muelle** desde el borde del recorte hasta los pads del movimiento. _(Hay que desmontar un 2035 y ver qué queda accesible.)_

## Periféricos

### Motor Lavet

- Dos GPIO en configuración de puente H. Los GPIO del nRF52 admiten modo de alta corriente (≈ 5 mA), suficiente para la bobina _(medir resistencia de la bobina)_.
- Pulso troceado con el PWM para emular el pulso de ≈ 1,55 V del original cuando VDD está a 3 V.

### LED de lectura nocturna

- LED blanco o cálido, idealmente de **emisión lateral** en el borde de la esfera para bañarla de luz sin deslumbrar.
- **Problema de tensión**: un LED blanco necesita ≈ 2,7–3 V. Con el supercondensador bajando hacia 1,8 V **dejará de lucir** en la segunda mitad de la descarga. Opciones: LED ámbar o rojo (≈ 1,8–2 V), o una bomba de carga minúscula sólo para el LED.

### LED(s) RGB de notificación

- RGB de 1,6 × 1,5 mm o menor. El mismo problema de tensión: el verde y el azul no lucen por debajo de ≈ 2,6–2,8 V, el rojo sí.
- Valorar si 1 LED en el centro de una cifra o varios repartidos por la esfera.

### Pantalla SSD1315 72 × 40 (opcional)

- OLED de 0,42" por I²C. Necesita un **hueco en la esfera** (ventana) o ir fuera del barrido de las agujas, por ejemplo a las 6.
- Comprobar la tensión mínima de funcionamiento del módulo y su consumo en reposo.

## Preguntas abiertas

- [ ] Elegir caja de referencia: define el diámetro de la esfera y el anillo libre para componentes.
- [ ] Descargar el plano del 2035 y dibujar el contorno del recorte.
- [ ] Medir la holgura real entre la base del movimiento y la aguja de horas.
- [ ] Diseñar la antena impresa en el anillo y elegir el material de la caja.
- [ ] Color de los LEDs según la tensión mínima.
- [ ] Desmontar un 2035 y fotografiar la placa de circuito y la bobina.
- [ ] Desmontar un E73 y catalogar los componentes.
