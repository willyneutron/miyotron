# Miyotron: documento de trabajo del concepto

> Estado: **borrador de concepto**. Este documento se irá corrigiendo hasta que el concepto esté claro. Lo que está marcado como _(a verificar)_ es una suposición que hay que confirmar midiendo o con la hoja de datos.

## 1. Qué es

El Miyotron es un reloj de pulsera analógico **híbrido**:

- La parte mecánica es un movimiento de cuarzo **MIYOTA 2035** (Citizen), del que conservamos el tren de engranajes, el motor paso a paso (motor Lavet), la tija (_stem_) y la corona.
- La parte electrónica original del Miyota (circuito integrado, cuarzo y pila) se **retira** y se sustituye por nuestra propia lógica basada en un **nRF52832** (BLE), tomado de un módulo **Ebyte E73-2G4M04S1B**.
- La energía viene de un **supercondensador**, sin circuito de carga. Sus bornes se exponen al exterior usando la **caja y la corona** como contactos para cargarlo con un cargador externo.
- La **PCB es la esfera**: la serigrafía dibuja índices y marcas, y los componentes del nRF52 quedan a la vista como parte de la estética. El **movimiento queda expuesto entero** en un recorte central de la PCB.

## 2. Objetivos y no-objetivos

**Objetivos**

1. Que entre en una caja de reloj de pulsera convencional (pensada para un 2035).
2. Que la hora se mantenga con la tija y la corona del Miyota, como en cualquier reloj de cuarzo.
3. Consumo mínimo: que funcione el máximo de tiempo posible con una carga del supercondensador.
4. Estética "electrónica a la vista": la PCB-esfera es el elemento visual principal.

**No-objetivos (de momento)**

- Circuito de carga, gestión de batería o carga inalámbrica.
- Pantalla táctil, pulso óptico u otros sensores de alto consumo. (El acelerómetro BMA400 queda como periférico opcional.)
- Mover las agujas de forma independiente (el 2035 tiene un único motor para las tres agujas).

## 3. Funcionalidad

| Función | Descripción | Prioridad |
|---|---|---|
| Agujas de horas, minutos y segundos | El nRF52 genera un pulso alterno al motor Lavet cada segundo. Las tres agujas se mueven por el tren del Miyota. | Imprescindible |
| LED de lectura nocturna | LED blanco/cálido que ilumina la esfera a demanda. | Imprescindible |
| LED(s) RGB de notificación | 1 o más LEDs RGB que avisan de notificaciones recibidas por BLE. | Imprescindible |
| Pantalla de fecha | OLED **SSD1315 72×40** (0,42") para la fecha. | Opcional |
| Acelerómetro BMA400 | Gestos (girar la muñeca para el LED, doble toque) y contador de pasos básico. < 1 µA. Ver [electrónica](diseno/electronica.md#periférico-opcional-acelerómetro-bosch-bma400). | Opcional |
| Sincronización por BLE | Ajustar la hora desde el móvil avanzando agujas en modo rápido, corregir la deriva del cristal y recibir notificaciones. **Uso puntual: como mucho una vez por minuto.** | Deseable |

## 4. Arquitectura

```
                 ┌──────────── Caja (−) ───────────┐
 Cargador ext. ──┤                                  │
                 └──── Corona / tija (+) ──┐        │
                                           │        │
                                  [diodo de bloqueo?]
                                           │        │
                                   ┌───────┴────────┴──┐
                                   │  Supercondensador │
                                   └───────┬───────────┘
                                           │ VCC (sin regulador)
          ┌────────────────────────────────┴────────────────────────┐
          │                nRF52832 (componentes del E73)            │
          │  RTC + cristal 32,768 kHz   DC/DC interno   Radio BLE    │
          │     │                │            │              │      │
          │  GPIO A/B ──► bobina Lavet    LED noche   LED RGB   I²C ─┼─► SSD1315 (opc.)
          │  GPIO ◄── contacto de corona tirada (reset del 2035)    │
          └──────────────────────────────────────────────────────────┘
```

Piezas clave:

- **Movimiento MIYOTA 2035**: 6¾×8''' (≈ 18,5 × 15,3 mm), 3,15 mm de alto, 3 agujas centrales, originalmente con pila SR626SW y unos 3 años de autonomía ([miyotamovement.com](https://miyotamovement.com/product/2035/), [calibercorner](https://calibercorner.com/miyota-caliber-2035)). Diámetros de agujero de agujas: horas 1,20 mm, minutos 0,70 mm, segundos 0,17 mm.
- **nRF52832** del módulo E73-2G4M04S1B (Cortex-M4F, 512 KB flash, 64 KB RAM, 1,8–3,6 V). Ver [diseño de la PCB](diseno/pcb.md).
- **Supercondensador** y carga externa. Ver [sistema de energía](diseno/energia.md) y [candidatos](investigacion/supercondensadores.md).
- **Hora, alimentación del motor y medida de VDD**: ver [electrónica](diseno/electronica.md).
- **Interacción sin botones**: corona, LEDs como sensor de luz y otras opciones. Ver [comunicarse con el reloj](investigacion/interaccion.md).

## 5. Cómo funciona el movimiento con nuestra lógica

- El 2035 usa un **motor Lavet**: una bobina y un rotor imantado. Cada segundo el IC original manda un pulso corto a la bobina, con **polaridad alterna** en cada paso. Con un único motor y el tren de engranajes se mueven las tres agujas.
- Nosotros conectamos los dos extremos de la bobina a **dos GPIO del nRF52**, que funcionan como un puente H: un GPIO a nivel alto y el otro a bajo, y al paso siguiente al revés.
- El pulso original dura unos pocos milisegundos a ≈ 1,55 V (tensión de la SR626SW). Si alimentamos a 2,5–3 V, el pulso hay que **acortarlo o trocearlo con PWM** para no gastar el doble de corriente ni forzar el rotor. _(Duración y forma del pulso a medir con osciloscopio sobre un 2035 original.)_
- **Ajuste de hora con la corona**: al tirar de la corona, la tija mueve las agujas mecánicamente. En el 2035 la posición de "ajuste" cierra un contacto de reset que para el segundero. Llevamos ese contacto a un GPIO para dejar de mandar pulsos mientras la corona está fuera. _(A verificar sobre el movimiento.)_
- **Ajuste por BLE**: como sólo podemos avanzar, para corregir la hora desde el móvil se mandan pulsos rápidos hasta alcanzar la hora objetivo. La frecuencia máxima a la que el rotor sigue los pulsos hay que medirla.
- **Precisión**: el Miyota da ±20 s/mes. El cristal de 32,768 kHz del módulo será de ±20 ppm típicos (≈ ±50 s/mes), pero se puede corregir por software, calibrando o sincronizando por BLE.

## 6. Decisiones tomadas

| # | Decisión | Motivo |
|---|---|---|
| D1 | Movimiento MIYOTA 2035 | Barato, fácil de conseguir, cajas compatibles abundantes. |
| D2 | nRF52832 desde un E73-2G4M04S1B, componentes trasplantados a nuestra PCB | Aprovechar un módulo conocido y dejar el silicio a la vista. |
| D3 | Supercondensador sin circuito de carga | Sencillez, ciclos de vida casi ilimitados, sin química de litio. |
| D4 | Caja y corona como bornes de carga | No hay conector visible. |
| D5 | La PCB hace de esfera | Estética y ahorro de una pieza. |
| D6 | BLE de uso puntual, como mucho una vez por minuto | Consumo de ≈ 5 µA en total; con ≈ 2 días por carga la autonomía no es un problema. |
| D7 | Antena impresa en la PCB-esfera, radiando a través del cristal | La antena del E73 es parte de su PCB y no se puede trasplantar. |
| D8 | Movimiento expuesto entero en un recorte de la PCB, no sólo un agujero para las agujas | Da toda la altura del movimiento como holgura para los componentes bajo las agujas, y deja el mecanismo a la vista. |

## 7. Riesgos y preguntas abiertas

1. ~~Autonomía~~: resuelto por D6. Con BLE una vez por minuto, el CAP-XX da ≈ 2 días (ver [energía](diseno/energia.md)).
2. **Antena** (D7): hay que diseñarla en el anillo de PCB alrededor del movimiento. El movimiento y la caja metálica la desintonizan, así que hará falta ajustarla.
3. ~~Altura entre esfera y agujas~~: resuelto por D8. Queda comprobar que el componente más alto no toca la aguja de horas.
4. **Aislamiento de la corona**: la tija toca la platina del movimiento y la caja. Para usarla como borne hay que aislarla de la caja (por ejemplo con un tubo o junta aislante) y llevarla a un contacto de la PCB.
5. **Sudor y fugas**: con la caja y la corona expuestas, la piel puede cerrar un camino de fuga entre los bornes. A microamperios de consumo, esa fuga importa.
6. **Grosor**: movimiento 3,15 mm + PCB-esfera + supercondensador + caja. El supercondensador probablemente va **debajo del movimiento** o a su lado; hay que elegir la caja.
7. **Pantalla SSD1315**: necesita una ventana en la esfera o ir fuera del barrido de las agujas. Gasta poco si se refresca pocas veces al día, pero también hay que presupuestarla.
8. **Interacción con la caja cerrada**: sin botones ni taladros. Se empieza por la corona y los LEDs como sensor de luz (ver [interacción](investigacion/interaccion.md)). Si la corona es también borne de carga, puede chocar con su contacto de reset.

## 8. Próximos pasos

- [ ] **[Fase 0](plan/fase-0.md)**: prototipo de banco con el E73 entero, un supercondensador y un 2035 sin electrónica con dos cables a la bobina.

- [ ] Conseguir un 2035 y medir: resistencia de la bobina, forma y duración del pulso, contacto de reset de la corona.
- [ ] Elegir caja de referencia (diámetro de esfera, profundidad, tubo de corona).
- [ ] Medir el consumo real y cerrar el supercondensador.
- [ ] Diseñar la antena impresa en el anillo.
- [ ] Dibujar el recorte del movimiento a partir del plano oficial del 2035.
- [ ] Primer esquema y _layout_ de la PCB-esfera.
