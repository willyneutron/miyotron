# Fase 0: prototipo de banco

> Volver al [concepto](../concepto.md)
> Propuesta del 2026-12-18. **Valoración: tiene sentido** y es el paso correcto antes de diseñar la PCB-esfera. Valida las suposiciones que más condicionan el diseño sin fabricar nada.

## Montaje

- **Módulo E73-2G4M04S1B entero**, sin desoldar nada, en una placa de adaptación o con hilos.
- **Un supercondensador** conectado directamente a VCC/GND del módulo.
- **Un MIYOTA 2035 sin electrónica ni pila**, con **dos cables a la bobina** del motor Lavet, conectados a dos GPIO del E73.
- Opcional: un tercer cable desde el contacto de la corona a un GPIO.

```
 [Supercondensador] ──VCC/GND── [E73 / nRF52832] ──GPIO A──┐
                                       │                     ├── bobina Lavet (2035)
                                       └─────────GPIO B──────┘
                                       └───GPIO C── contacto de corona (opcional)
```

## Objetivos

1. Comprobar que el nRF52 mueve el 2035 de forma fiable alimentado directamente del condensador.
2. Medir los datos que faltan para diseñar la PCB y cerrar el presupuesto de energía.
3. Tener un primer firmware: RTC, pulso del motor, medida de VDD y BLE puntual.

## Qué medir

| # | Medida | Para qué | Cómo |
|---|---|---|---|
| 1 | Resistencia de la bobina | Corriente por paso y uso de GPIO en alta corriente | Multímetro, antes de conectar nada |
| 2 | Forma y duración del pulso original | Referencia para nuestro pulso | Osciloscopio sobre otro 2035 intacto con pila |
| 3 | Ancho mínimo de pulso que avanza bien, según VDD (3,3 / 3,0 / 2,5 / 2,0 / 1,8 V) | Tabla de ancho de pulso en función de VDD para el firmware | Fuente de laboratorio con barrido de tensión |
| 4 | Frecuencia máxima de pasos sin perder ninguno | Corregir la hora desde el móvil avanzando rápido | Mandar ráfagas y comprobar contra el segundero |
| 5 | Corriente media en reposo y por paso | Presupuesto de consumo real | Medidor de µA, idealmente un Nordic Power Profiler Kit II |
| 6 | Coste de un evento BLE por minuto | Confirmar la estimación de ≈ 0,5–2 µA | El mismo medidor |
| 7 | Curva de descarga del condensador en 24–72 h | Autonomía real, incluyendo la fuga | Registrar VDD con el SAADC y enviarla por BLE |
| 8 | Deriva del cristal de 32,768 kHz | Ver cuánto hay que corregir por BLE | Comparar con la hora del móvil durante días |
| 9 | Contacto de la corona (opcional) | Confirmar que sirve como entrada y si está a masa o a positivo | Multímetro y GPIO con _pull-up_ |

## Notas prácticas

- **Programación**: los E73 nuevos vienen con protección de lectura activada. Hace falta un programador SWD (J-Link, o una placa de desarrollo nRF52 DK que hace de programador) para el _recover_ y para cargar el firmware.
- **Hilos de la bobina**: el hilo de la bobina es extremadamente fino. Hay que soldar a los **terminales del bloque de la bobina** o a los pads de la placa original donde apoya, nunca al hilo esmaltado.
- **Placa de circuito original**: si al quitarla el movimiento pierde sujeción mecánica (tornillos o puentes que la usan como apoyo), conviene **dejarla puesta y retirar sólo el chip y el contacto de la pila**, y soldar los cables a sus pads de bobina.
- **Primero con fuente, luego con condensador**: hacer las medidas 1–6 con una fuente de laboratorio limitada en corriente, y las 7–8 ya con el supercondensador.
- **Supercondensador para la fase 0**: el candidato principal (Eaton HSH, 3 F) para validarlo de paso. Si se usa un híbrido de litio, no hay que cargarlo por encima de 3,6 V ni dejarlo bajar de su tensión mínima (≈ 2,5 V, a confirmar). Un EDLC de 2,7 V es más tolerante para las primeras pruebas.
- **Antena**: en la fase 0 se usa la antena del propio E73, sin caja. El tema de la antena dentro de la caja queda para la fase 1.

## Fuera de alcance de la fase 0

- Trasplante de componentes y PCB-esfera.
- Antena propia y caja.
- Carga por caja y corona.
- LEDs y pantalla (se pueden probar en la placa del E73 si sobra tiempo).

## Criterio de éxito

El 2035 marca la hora correctamente durante **al menos 24 h** alimentado sólo por el supercondensador, con una sincronización BLE por minuto, y tenemos los valores de las medidas 1–8 apuntados en este documento.
