# Notas de diseño: PCB-esfera

> Volver al [concepto](../concepto.md) · Ver también [sistema de energía](energia.md)

## Idea

La PCB hace de **esfera** del reloj:

- La **serigrafía** dibuja índices, marcas de minutos y logotipo.
- Los componentes del nRF52832 quedan **a la vista** a través del cristal.
- Por el centro pasan los ejes de las agujas del MIYOTA 2035.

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

- **La antena no se puede trasplantar**: es una pista de cobre de la PCB del E73. Opciones:
  - redibujar una antena impresa en la propia esfera, que puede ser parte de la estética, siguiendo el diseño de referencia de Nordic o copiando la del E73;
  - una **antena chip** de 2,4 GHz;
  - en ambos casos, la radiación sale **hacia el cristal**. Una caja metálica rodea la antena y la desintoniza, así que conviene una red de adaptación ajustable.
- Los módulos E73 nuevos vienen con **protección de lectura/escritura** activada. Hay que dejar **pads SWD** (SWDIO, SWDCLK, GND, VDD) accesibles en la parte trasera para hacer un _recover_ y programar.
- Alternativa más fácil a desoldar: comprar el nRF52832 y los cristales sueltos. Se pierde el "toque" de reutilizar el módulo, pero se gana fiabilidad. Lo dejamos como plan B.

## Geometría de la esfera

| Parámetro | Valor | Estado |
|---|---|---|
| Movimiento | 2035, ≈ 18,5 × 15,3 mm, 3,15 mm de alto | Dato de fabricante |
| Diámetro de la esfera | El de la caja elegida (≈ 28–34 mm) | Pendiente elegir caja |
| Grosor de la PCB | Lo más fino posible: 0,4–0,6 mm | Por decidir según hueco entre esfera y agujas |
| Agujero central | Para el cañón de horas. Agujas: horas Ø1,20, minutos Ø0,70, segundos Ø0,17 mm | Medir sobre el plano del 2035 |
| Pies de esfera | En el 2035 a las 7:00 y 11:00 _(a verificar)_, o pegada con adhesivo de esfera | A verificar |

### Choque con las agujas: el problema principal

La aguja de horas pasa a unas décimas de milímetro de la esfera, y un QFN48 mide 0,85 mm de alto. **Los componentes de la cara visible chocarán con las agujas** si están dentro de su barrido. Opciones:

1. Agujas **cortas** y todos los componentes en un **anillo exterior**, fuera del barrido de la aguja de minutos.
2. Componentes en la cara **trasera** (hacia el movimiento) y en la cara visible sólo serigrafía, cobre expuesto, LEDs de perfil bajo y la antena.
3. Agujas **elevadas** (tubos de agujas más altos) para ganar holgura. Hay que ver si existen para el 2035.
4. Esfera **escalonada**: un anillo de rehundido (_chapter ring_) más alto, con los componentes debajo, visibles por ventanas.

Recomendación inicial: **opción 1**, porque mantiene la estética de "electrónica a la vista" sin piezas especiales.

## Conexiones entre la PCB y el movimiento

Al retirar la electrónica del 2035 hay que conectar:

| Señal | Origen en el movimiento | Destino |
|---|---|---|
| Bobina A | Extremo 1 de la bobina del Lavet | GPIO del nRF52 |
| Bobina B | Extremo 2 de la bobina del Lavet | GPIO del nRF52 |
| GND | Platina | GND de la PCB y caja (−) |
| Corona tirada | Contacto de reset del 2035 | GPIO con _pull-up_ |
| + supercondensador | Tija / corona aislada, o directo del condensador | VDD (vía diodo opcional, ver [energía](energia.md)) |

Ideas para la conexión física: aprovechar la placa de circuito original del 2035 como "puente" cortando las pistas del IC y soldando hilos finos; o usar **contactos de muelle** o pogo pins desde la cara trasera de la PCB hasta los pads del movimiento. _(Hay que desmontar un 2035 y ver qué queda accesible.)_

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
- [ ] Medir el hueco entre la esfera original del 2035 y la aguja de horas.
- [ ] Antena impresa o chip, y material de la caja.
- [ ] Color de los LEDs según la tensión mínima.
- [ ] Desmontar un 2035 y fotografiar la placa de circuito y la bobina.
- [ ] Desmontar un E73 y catalogar los componentes.
