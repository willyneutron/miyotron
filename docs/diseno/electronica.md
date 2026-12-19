# Notas de diseño: electrónica y firmware básico

> Volver al [concepto](../concepto.md) · Ver también [energía](energia.md) y [PCB](pcb.md)
> Resumen de lo hablado el 2026-12-18 sobre hora, alimentación y medida de tensión.

## Mantener la hora

- **No hace falta un RTC externo.** El nRF52832 tiene periféricos RTC que funcionan en reposo con el reloj de baja frecuencia (LFCLK). El conjunto en reposo con RTC consume ≈ 1,5–2 µA.
- La precisión depende de la fuente del LFCLK:

| Fuente | Precisión típica | Deriva | ¿Sirve? |
|---|---|---|---|
| Oscilador RC interno | ≈ ±250 ppm | decenas de segundos al día | No |
| **Cristal de 32,768 kHz** | ≈ ±20 ppm | < 2 s al día, afinable por firmware | **Sí** |

- El **E73-2G4M04S1B trae el cristal de 32,768 kHz** según su [manual](https://manuals.plus/ebyte/e73-2g4m04s1b-nrf52832-ble-4-2-5-0-smd-wireless-module-manual). Lo confirmaremos al abrir el módulo. Si faltara, se puede reutilizar el cristal de diapasón de 32,768 kHz de la placa original del Miyota.
- Como el BLE se conecta **como mucho una vez por minuto**, el móvil puede corregir la hora y la deriva deja de importar. El firmware además puede aprender la deriva del cristal y compensarla entre sincronizaciones.

## Alimentación directa desde el condensador

Todo va colgado del supercondensador, **sin regulador**:

- **nRF52832**: funciona entre **1,7 y 3,6 V**. El núcleo se alimenta de un regulador interno (LDO o DC/DC), pero **los GPIO trabajan a la tensión de entrada (VDD)**. Si el condensador está a 3,2 V, los pines dan 3,2 V; si está a 2,2 V, dan 2,2 V.
- **Motor Lavet**: está pensado para la pila SR626SW de **1,55 V**. A 3 V recibiría el doble de tensión, así que se compensa **acortando el pulso o troceándolo con PWM** para entregar la misma energía.
  - Como la tensión del condensador baja con la descarga, el firmware **mide VDD y ajusta el ancho del pulso** en cada paso o cada cierto tiempo.
- **LEDs**: el blanco, el verde y el azul necesitan ≈ 2,7 V o más y dejarán de lucir en la parte baja de la descarga (ver [PCB](pcb.md#led-de-lectura-nocturna)).

## Motor Lavet: puente H con dos GPIO

- **Sí hay puente H, pero lo forman los propios GPIO**: la bobina va conectada entre dos pines.
  - Paso par: pin A alto, pin B bajo.
  - Paso impar: pin A bajo, pin B alto.
  - En reposo: los dos bajos.
- Es lo mismo que hacía el chip original del Miyota. No hacen falta transistores.
- Los GPIO se configuran en **modo de alta corriente** (_high drive_, ≈ 5 mA). La resistencia de la bobina está pendiente de medir, pero con 1,5–2,5 kΩ y 3 V la corriente es de ≈ 1–2 mA, dentro de margen.

## Medida de la tensión del condensador

- **No hace falta divisor de tensión.** Lo que medimos es la tensión del condensador, no la corriente, y como el nRF52 va conectado directamente al condensador, **esa tensión es su VDD**.
- El ADC (**SAADC**) puede leer VDD por una **entrada interna**, con ganancia 1/6 y referencia interna de 0,6 V, lo que cubre hasta 3,6 V.
- Ventajas: ningún componente ni pin extra, y ningún divisor resistivo que vacíe el condensador con su corriente continua.
- Usos: ajustar el pulso del motor, avisar de batería baja y, si se usa un condensador híbrido de litio, **apagarse antes de su tensión mínima** (≈ 2,5 V, ver [energía](energia.md)).

## Periférico opcional: acelerómetro Bosch BMA400

Añadido el 2026-12-18 como **posible periférico**, no imprescindible.

| Dato | Valor |
|---|---|
| Consumo | **< 1 µA** en modo de bajo consumo |
| Alimentación | Desde **1,72 V**, compatible con la descarga del supercondensador |
| Componentes extra | Sólo condensador de desacoplo e I²C. Se pueden usar los _pull-up_ internos del nRF52 (son débiles, ≈ 13 kΩ; vale para I²C lento con pistas cortas) |
| Funciones integradas | Contador de pasos, detección de toque y de actividad, con **interrupción para despertar al nRF52** |
| Encapsulado | LGA de 2 × 2 mm: soldadura con pasta y aire caliente, igual que el resto del trasplante |

Usos posibles:

- **Encender el LED de noche al girar la muñeca**.
- **Gestos** (doble toque, giro) como entrada sin botones. Complementa a la corona y a los LEDs como sensor de luz (ver [interacción](../investigacion/interaccion.md)).
- **Contador de pasos** básico, sincronizado por BLE.

Descartado en la misma conversación:

- **Pulso óptico**: consume demasiado para un supercondensador.
- El **sensor de temperatura interno del nRF52** existe, pero no se considera una función del reloj.
