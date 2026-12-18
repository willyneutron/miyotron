# Investigación: supercondensadores candidatos

> Objetivo: encontrar un supercondensador que quepa en una caja de reloj de pulsera pensada para un MIYOTA 2035 y que dé la máxima autonomía posible al Miyotron.
> Volver al [sistema de energía](../diseno/energia.md) · [concepto](../concepto.md)

## Restricciones de espacio

- Movimiento 2035: ≈ 18,5 × 15,3 mm, 3,15 mm de alto.
- Una caja típica para el 2035 tiene una esfera de ≈ 28–34 mm. Alrededor del movimiento queda un anillo de pocos milímetros, y **debajo del movimiento** (hacia la tapa trasera) cabe una pieza plana de unos 20 × 20 mm si la caja tiene algo de fondo. _(A confirmar con la caja elegida.)_
- Por eso miramos dos formatos: **planos tipo "pouch"** de < 1–2 mm de grosor, para ir debajo del movimiento, y **botón o chip pequeños** para ir al lado.

## Cómo comparamos

La autonomía de un supercondensador sin regulador depende de la carga útil entre la tensión de carga y la tensión mínima de funcionamiento:

```
Q_útil = C × (V_carga − V_min)          t = Q_útil / I_media
```

- `V_min` = **1,8 V** (el nRF52832 funciona desde 1,7 V; el Lavet original iba a 1,55 V).
- `V_carga` = la tensión nominal del condensador, con un máximo de **3,3 V** porque el nRF52 no admite más de 3,6 V.
- `I_media`: dos escenarios del [presupuesto de consumo](../diseno/energia.md#presupuesto-de-consumo), **3 µA** (sólo reloj, BLE casi siempre apagado) y **10 µA** (con BLE periódico y alguna notificación).
- No se descuenta la **corriente de fuga** propia del condensador, que en algunos casos domina (ver notas).

## Candidatos

| # | Pieza | Fabricante | C | V nominal | ESR | Tamaño (mm) | Q útil | Autonomía 3 µA | Autonomía 10 µA |
|---|---|---|---|---|---|---|---|---|---|
| 1 | **DMV3N3R0V704M2DTA0** | CAP-XX | 700 mF | 3,0 V | 150 mΩ (DC) | formato "A" ≈ 20 × 18, 1–2 de grosor _(a verificar en la hoja de datos)_ | 0,84 C | **≈ 78 h (3,2 días)** | ≈ 23 h |
| 2 | **DMT334R2S474M3DTA0** | Murata | 470 mF | 4,2 V (se carga a 3,3 V) | 130 mΩ | 21 × 14 × 3,5 | 0,71 C | ≈ 65 h, pero ver fuga | ≈ 20 h |
| 3 | **PAS2026FR2R5504** | Taiyo Yuden | 500 mF | 2,5 V | < 55 mΩ | 20 × 26 × 0,9 | 0,35 C | ≈ 32 h | ≈ 10 h |
| 4 | **DSK-3R3H224U-HL** | Elna | 220 mF | 3,3 V | 200 Ω (1 kHz) | Ø 6,8 × 2,1 (botón) | 0,33 C | ≈ 31 h | ≈ 9 h |
| 5 | Thinline serie A (p. ej. 180 mF) | CAP-XX | 60–180 mF | 2,3 / 2,75 V | 45–200 mΩ | 19,5 × 20 × 0,6–0,9 | 0,17 C (180 mF) | ≈ 16 h | ≈ 5 h |
| 6 | **DMHA14R5V353M4ATA0** | Murata / CAP-XX | 35 mF | 4,5 V (se carga a 3,3 V) | 300 mΩ | 20 × 20 × 0,4 | 0,05 C | ≈ 5 h | ≈ 1,5 h |
| 7 | **CPH3225A** | Seiko Instruments | 11 mF | 3,3 V | 160 Ω | 3,2 × 2,5 × 0,9 (chip SMD) | 0,017 C | ≈ 1,5 h | < 1 h |

### Notas por candidato

1. **CAP-XX DMV3N3R0V704 (3 V, 700 mF)**: el mejor equilibrio que hemos encontrado entre capacidad, tensión y ESR. 3 V encaja directamente con el nRF52 sin pasar de 3,6 V. CAP-XX da una fuga de ≈ 1 µA/F en sus celdas de 3 V, lo que aquí supone **≈ 0,7 µA extra**, algo comparable al propio consumo del reloj. Pendiente confirmar el grosor y la huella exactos en la hoja de datos. Fuentes: [CAP-XX](https://www.cap-xx.com/products/dmv3n3r0v754m2dta0), [artículo 3 V CAP-XX](https://passive-components.eu/supercapacitors-characteristics-for-wearables-sensors-coin-cells-and-energy-harvesters/).
2. **Murata DMT (470 mF, 4,2 V)**: buena capacidad, pero 3,5 mm de grosor y una fuga especificada de **hasta 5 µA**, más que todo nuestro consumo. Además hay que limitar la carga a 3,3 V. Probablemente descartado. Fuente: [hoja de datos DMT](https://www.ttieurope.com/content/dam/tti-europe/manufacturers/murata/resources/High_Performance_Supercapacitor_EDLC_DMT_Series.pdf).
3. **Taiyo Yuden PAS2026 (500 mF, 2,5 V)**: muy plano (0,9 mm) y de ESR bajísima, pero 2,5 V deja sólo 0,7 V de margen hasta 1,8 V. Opera de −25 a +60 °C. Fuente: [hoja de datos](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/390/PAS_Series_2026.pdf).
4. **Elna DSK (220 mF, 3,3 V, botón Ø6,8 mm)**: cabe al lado del movimiento y va a 3,3 V, pero su **ESR de 200 Ω** hace imposible alimentar la radio directamente: un pico de 7 mA del BLE bajaría 1,4 V. Sólo sirve con un condensador cerámico grande en paralelo como colchón, o con el BLE muy limitado. Fuente: [hoja de datos DSK](https://www.mouser.com/datasheet/2/129/DS_DSKe-5640.pdf).
5. **CAP-XX Thinline**: muy delgados, pero con tensiones de 2,3–2,75 V y capacidades bajas. Fuente: [EEPower](https://eepower.com/new-industry-products/0-6mm-thin-supercapacitors-for-wearables-and-ultra-thin-devices/).
6. **Murata DMH (35 mF, 0,4 mm)**: el más fino, pero con muy poca capacidad. Útil sólo si se acepta cargar a diario o como complemento. Fuente: [hoja de datos](https://www.mouser.com/datasheet/2/281/C2M1CXS325DE_Datasheet_DMHA14R5V353M4ATA0-1147037.pdf).
7. **Seiko CPH3225A (11 mF, chip SMD)**: diminuto, pero sólo da para respaldo de minutos u horas. Interesante como "pila de reserva" junto a otro principal. Fuente: [Seiko Micro Battery](https://www.mouser.com/datasheet/2/360/Seiko_Instruments_MicroBattery_E_20230330_2024Jan_-3561061.pdf).

## Radiales (cilíndricos), añadidos 2026-12-18

Son más baratos y tienen mucha más capacidad por volumen. El precio es la forma: un cilindro de Ø5–6,3 mm. **Tumbado**, suma 5–6,3 mm de grosor, más que el propio movimiento (3,15 mm). Hay dos sitios donde puede ir:

- **En el anillo de PCB alrededor del movimiento**, en la zona ancha (a las 6 o a las 12), donde caben 12–14 mm en recto. Sobresale 2–3 mm por encima o por debajo del movimiento, así que va **por la cara trasera** del anillo.
- **Debajo del movimiento**, hacia la tapa: más sencillo, pero el reloj engorda unos 5–6 mm.
- **Encajado en un recorte (_cutout_) del anillo de PCB** (propuesta 2026-12-18): el cilindro tumbado se hunde en una ranura de unos 12–14 × 5 mm de la PCB. Así su grosor se reparte a ambos lados de la placa y sobresale menos: con una PCB de 1 mm, un Ø5 asoma ≈ 2 mm por cada cara en lugar de 5 mm por una sola. Las patas se sueldan directamente a pads en el borde de la ranura. Si va en la zona visible, el condensador también queda a la vista, como el resto de la electrónica.

| # | Pieza | Fabricante | C | V nominal | ESR | Fuga | Tamaño (mm) | Precio aprox. |
|---|---|---|---|---|---|---|---|---|
| R1 | **HSH0512-3R8305-R** (híbrido de litio) | Eaton | 3 F | 3,8 V | 9 Ω DC (4 Ω a 1 kHz) | 1,8 µA | Ø5 × 12 (14 máx. con asiento) | ≈ 3,3 $ unidad |
| R2 | **ADCR-E02R7SA504MB** | Abracon | 0,5 F | 2,7 V | 280 mΩ | 13 µA (especificada) | Ø6,3 × 12,5 | — |
| R3 | **ADCR-E02R7SA105MB** | Abracon | 1 F | 2,7 V | 240 mΩ | 16 µA (especificada) | Ø6,3 × 12,5 | — |

Fuentes: [Eaton HSH0512](https://www.eaton.com/ph/en-us/skuPage.HSH0512-3R8305-R.html), [DigiKey HSH0512](https://www.digikey.com/en/products/detail/eaton-electronics-division/HSH0512-3R8305-R/26262339), [Abracon ADCR-E02R7S](https://abracon.com/datasheets/ADCR-E02R7S.pdf).

### Notas

- **R1, Eaton HSH (3 F, Ø5 × 12 mm)**: es el más interesante. Es un **condensador híbrido de litio**: más energía, pero con una **tensión mínima** por debajo de la cual se daña (probablemente ≈ 2,5 V, _a confirmar en la hoja de datos de la familia_). Además, 3,8 V supera los 3,6 V del nRF52, así que **hay que cargarlo como mucho a 3,6 V**.
  - Ventana útil de 3,6 a 2,5 V: `Q ≈ 3 F × 1,1 V = 3,3 C`. Con ≈ 5 µA de consumo más 1,8 µA de fuga, da **≈ 5–6 días**, el doble que el mejor plano.
  - Su ESR de 9 Ω no aguanta los picos de la radio (≈ 7 mA darían ≈ 60 mV de caída, aceptable) pero sí conviene un cerámico de 22–47 µF en paralelo.
  - El firmware tiene que **pararse antes de 2,5 V** (aviso de batería baja y apagado) para no dañar la celda.
- **R2 y R3, Abracon (EDLC de 2,7 V)**: baratos y con ESR baja, pero la **fuga especificada de 13–16 µA** es el triple de todo nuestro consumo. Estas cifras suelen ser conservadoras (medidas a las pocas horas de cargar); la fuga real tras días de carga suele ser mucho menor. Habría que **medirla**. Además, 2,7 V sólo deja 0,9 V de margen hasta 1,8 V.

## Dónde comprar (España, consultado el 2026-12-18)

Prioridad: envío desde la UE o con aranceles ya incluidos, sin pagar una fortuna.

| Tienda | Pieza | Precio unidad | Por 10 | Envío | Notas |
|---|---|---|---|---|---|
| **[Mouser.es](https://www.mouser.es/c/?q=HSH0512-3R8305-R)** | Eaton HSH0512-3R8305-R | 2,68 € | 1,89 € | Gratis a partir de **75 €**. Por debajo cobra portes, del orden de 20 € _(confirmar en el carrito)_ | Precios **DDP**: aranceles e impuestos incluidos, sin sorpresas en la entrega. 1.945 en stock |
| **[DigiKey.es](https://www.digikey.es/es/products/detail/eaton-electronics-division/HSH0512-3R8305-R/26262339)** | Eaton HSH0512-3R8305-R | 3,05 € + IVA (3,69 €) | 2,13 € + IVA | Umbral de envío gratis similar _(confirmar en el carrito)_ | 678 en stock |
| [eBay.de, vendedor en Francia](https://www.ebay.de/itm/194417029080) | Eaton 1 F 2,7 V radial 8 × 10 mm (EDLC, no híbrido) | 8 € IVA incl. | — | Sin indicar | Envío dentro de la UE, pero más caro, más grande y con menos capacidad. No compensa |

### AliExpress

No se han podido abrir los anuncios de AliExpress desde la herramienta de investigación, así que no hay precios verificados. Lo que aparece en búsquedas:

- **Condensadores de ion-litio genéricos de 3,8 V**: el más pequeño visto es de **10 F en Ø6,3 × 13 mm** (anuncio de Amazon de la marca HNEJA, el mismo producto que circula por AliExpress). Sería 3 veces la capacidad del Eaton HSH a cambio de 1,3 mm más de diámetro. Referencia de marca comparable en distribuidor: Tecate TPLC-3R8-10MR8X14 (10 F, 3,8 V, Ø8 × 14).
- **EDLC genéricos de 2,7 V y 1 F** en lotes de 50–100 unidades, de Ø6,8 × 10 mm.
- El Eaton HSH original no aparece; si aparece, es probable que sea una reetiqueta.

Riesgos para nuestro caso:

- **Fuga sin especificar**: es el parámetro que más nos importa (consumimos ≈ 5 µA) y en los genéricos no se publica.
- **Capacidad inflada** o celdas reetiquetadas.
- **Tensión mínima desconocida** en los de litio: sin hoja de datos no sabemos dónde cortar.
- Para evitar aduanas: filtrar por "Envío desde: España" o comprar productos Choice, que llegan con el IVA cobrado en el pago.

Si se compran, **medir capacidad y fuga** de cada unidad antes de usarla (cargar a 3,6 V, desconectar y registrar la caída de tensión durante 24–72 h).

**Conclusión**: el HSH0512 es barato en sí (≈ 2–3 €). Lo que encarece son los portes de un pedido pequeño. La forma de pagar poco es **juntar el pedido de la fase 0 en Mouser** hasta pasar de 75 €. Por ejemplo, 10 condensadores (≈ 19 €) más un medidor de consumo Nordic Power Profiler Kit II, que hace falta igualmente para las [medidas de la fase 0](../plan/fase-0.md), y algunos pasivos. Farnell y RS no se han podido consultar.

## Líneas por investigar

- [ ] **Condensadores de ion-litio (LIC)**: trabajan entre 2,2 y 3,8 V y tienen mucha más densidad de energía que un supercondensador. Los cilíndricos de Taiyo Yuden más pequeños (Ø12,5 × 35 mm, 40 F) no caben, pero hay que buscar formatos botón o planos. Ojo: 3,8 V supera los 3,6 V del nRF52 y no admiten descarga por debajo de 2,2 V.
- [ ] Hoja de datos de la familia Eaton HSH: tensión mínima, fuga a 3,6 V, ciclos.
- [ ] Comprobar con la caja elegida si un cilindro de Ø5 × 12 mm cabe tumbado en el anillo.
- [ ] Confirmar huella y grosor del CAP-XX DMV3N3R0V704 y su disponibilidad.
- [ ] Medir la fuga real a 3 V de los candidatos 1, 3 y 4 tras 24–96 h de carga.
- [ ] Buscar más celdas planas de 3 V y 0,3–1 F (Kyocera AVX BestCap, Vinatech, Kemet).

## Conclusión provisional

**Actualización 2026-12-18**: el radial **Eaton HSH0512-3R8305-R** (3 F, Ø5 × 12 mm) pasa a ser el candidato principal si cabe tumbado en la cara trasera del anillo de PCB. Da unos 5–6 días por carga, a cambio de cuidar la tensión mínima. Lo que sigue es la conclusión anterior, para planos:

Con lo que cabe en un reloj, un supercondensador da **de 1 a 3 días** como mucho con consumo de reloj puro, y menos con BLE. El candidato a probar primero es el **CAP-XX DMV3N3R0V704** (3 V, 700 mF) debajo del movimiento. El **Taiyo Yuden PAS2026** es la alternativa plana. Si la autonomía no es suficiente, la siguiente línea es un LIC.
