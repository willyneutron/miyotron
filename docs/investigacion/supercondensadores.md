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

## Líneas por investigar

- [ ] **Condensadores de ion-litio (LIC)**: trabajan entre 2,2 y 3,8 V y tienen mucha más densidad de energía que un supercondensador. Los cilíndricos de Taiyo Yuden más pequeños (Ø12,5 × 35 mm, 40 F) no caben, pero hay que buscar formatos botón o planos. Ojo: 3,8 V supera los 3,6 V del nRF52 y no admiten descarga por debajo de 2,2 V.
- [ ] Confirmar huella y grosor del CAP-XX DMV3N3R0V704 y su disponibilidad.
- [ ] Medir la fuga real a 3 V de los candidatos 1, 3 y 4 tras 24–96 h de carga.
- [ ] Buscar más celdas planas de 3 V y 0,3–1 F (Kyocera AVX BestCap, Vinatech, Kemet).

## Conclusión provisional

Con lo que cabe en un reloj, un supercondensador da **de 1 a 3 días** como mucho con consumo de reloj puro, y menos con BLE. El candidato a probar primero es el **CAP-XX DMV3N3R0V704** (3 V, 700 mF) debajo del movimiento. El **Taiyo Yuden PAS2026** es la alternativa plana. Si la autonomía no es suficiente, la siguiente línea es un LIC.
