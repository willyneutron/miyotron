# Investigación: comunicarse con el reloj con la caja cerrada

> Volver al [concepto](../concepto.md)
> Restricción (2026-12-18): **sin taladrar la caja y sin botones**. El acelerómetro se valoró después como periférico opcional (BMA400).

El BLE ya cubre todo lo que se haga desde el móvil. Aquí buscamos formas de dar órdenes **en el propio reloj**: despertar el BLE, encender el LED de noche, entrar en modo de emparejamiento, ver la fecha o el nivel de carga.

## Opciones

Ordenadas de menos a más componentes.

| # | Opción | Componentes extra | Consumo extra | Fiabilidad | Estado |
|---|---|---|---|---|---|
| 1 | **Corona** (contacto de ajuste del 2035) | Ninguno | ≈ 0 (GPIO con _pull-up_ e interrupción) | Alta | **Recomendada** |
| 2 | **LEDs como sensor de luz** | Ninguno | ≈ 0 si se mide de vez en cuando | Media | **Recomendada** |
| 3 | Capacitivo a través del cristal | Un electrodo de cobre en la PCB | Bajo, según frecuencia de muestreo | Baja o media con caja metálica | A probar |
| 4 | Sensor Hall y un imán | Un chip Hall de muy bajo consumo | ≈ 0,1–1 µA | Muy alta | Plan B |
| 5 | Detección del cargador | Ninguno, o una resistencia | ≈ 0 | Alta | Para modos especiales |
| 6 | NFC del nRF52832 | Bobina impresa en la PCB y condensadores de sintonía | 0 (lo alimenta el campo del móvil) | Media con caja metálica | A investigar |
| 7 | Golpecitos detectados por la bobina del Lavet | Ninguno | Bajo | Desconocida | A investigar |
| 8 | Acelerómetro BMA400 (opcional) | Un chip LGA 2 × 2 mm y su desacoplo | < 1 µA | Alta | Periférico opcional, ver [electrónica](../diseno/electronica.md#periférico-opcional-acelerómetro-bosch-bma400) |

### 1. La corona

- Según la [hoja del 2035](https://cdn.shopify.com/s/files/1/0273/4289/7255/files/Miyota2035.pdf), al sacar la corona a la posición de ajuste se para el segundero, y vuelve a andar al meterla. La [hoja de especificaciones de Miyota](https://miyotamovement.com/uploads/product/product_pgSIG6yWb0akqcUhDf.pdf) dice además que el consumo baja al mínimo con la tija fuera. Así que **el circuito original detecta eléctricamente la posición de la tija**. Normalmente lo hace una pieza del mecanismo de ajuste que toca un pad de reset de la placa.
  - _A verificar al desmontar_: qué pieza hace el contacto, contra qué pad, y si está a masa o a positivo.
- Lo llevamos a un GPIO con interrupción. Patrones posibles:
  - un tirón corto: encender el LED de noche;
  - dos tirones: despertar el BLE y sincronizar;
  - fuera más de N segundos: modo ajuste de hora normal (parar pulsos).
- Problema: sacar la corona mueve las agujas si se gira sin querer. Mejor usar la posición de ajuste sólo con tirones cortos, sin girar.
- **Conflicto con la carga**: en el [sistema de energía](../diseno/energia.md) proponíamos la corona como borne positivo, aislada de la platina. Si el contacto de reset usa la tija o el mecanismo de ajuste, ambas funciones pueden interferir. Hay que decidir una de dos: carga por la tapa trasera, o comprobar que el contacto de reset está aislado de la tija.

### 2. Los LEDs como sensor de luz

- Un LED polarizado en inverso se comporta como un fotodiodo minúsculo: se carga su capacidad con un GPIO y se mide cuánto tarda en descargarse, o se lee con el SAADC. Cuanta más luz, más rápido se descarga.
- Gestos posibles: **tapar el reloj con la mano** unos segundos, o **dar con la linterna del móvil** (incluso con parpadeos codificados, como un canal de datos lento).
- Funciona con el LED de noche y con los RGB. El rojo suele ser el más sensible.
- Coste: muestrear cada pocos segundos gasta muy poco, pero hay que medirlo.
- Extra: también sirve para saber si es de noche y encender el LED de lectura de forma automática.

### 3. Capacitivo a través del cristal

- Un electrodo de cobre en el anillo de la PCB, medido con el comparador o el SAADC del nRF52, sin chip extra.
- Detecta un dedo sobre el cristal, pero con 2–3 mm de cristal y la caja metálica a masa alrededor, la señal es pequeña y cambia con la humedad y la temperatura. Necesita calibración continua.

### 4. Sensor Hall y un imán

- Pasar un imán por encima del reloj activa un interruptor Hall de muy bajo consumo.
- Es la opción más fiable, pero añade un chip y obliga a llevar un imán (por ejemplo en el cargador o en un llavero).

### 5. El cargador como canal

- Con el cargador conectado, la tensión sube de forma brusca y el nRF52 lo detecta con el SAADC.
- Sirve para órdenes poco frecuentes: modo de emparejamiento, reinicio, actualización de firmware.

### 6. NFC

- El nRF52832 tiene una **etiqueta NFC-A** integrada que se alimenta del campo del móvil. Acercar el móvil podría despertar el reloj o emparejarlo.
- Necesita una bobina de antena. Se podría imprimir en el anillo de PCB, pero el movimiento y la caja metálicos atenúan mucho el campo. Es la opción más dudosa de las mecánicas.

### 7. Golpecitos por la bobina del Lavet

- El 2035 tiene "detección de golpes" (_shock detection_). Un golpe seco mueve el rotor y genera una pequeña tensión en la bobina. Si podemos leerla con el comparador del nRF52, **dar dos golpecitos al cristal** sería un gesto sin componentes extra.
- Es especulativo: hay que medir con osciloscopio qué señal da la bobina.

## Recomendación

Empezar por **la corona** y **los LEDs como sensor de luz**: no cuestan componentes y, junto con el BLE desde el móvil, cubren lo necesario. El capacitivo y los golpecitos se pueden probar en el prototipo sin cambiar la PCB. El Hall queda como plan B si nada de lo anterior es fiable.

## Pendiente

- [ ] Desmontar un 2035 y localizar el contacto de reset de la corona.
- [ ] Decidir si la corona sigue siendo borne de carga o se carga por la tapa trasera.
- [ ] Probar un LED rojo de 0603 como sensor de luz con un nRF52 de desarrollo.
- [ ] Medir con osciloscopio la tensión que induce un golpe en la bobina del Lavet.
