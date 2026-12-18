# Notas de diseño: sistema de energía

> Volver al [concepto](../concepto.md) · Candidatos detallados en [investigación: supercondensadores](../investigacion/supercondensadores.md)

## Principio

- Un único **supercondensador** alimenta todo el reloj.
- **No hay circuito de carga**: los bornes del supercondensador salen al exterior a través de la **caja (−)** y la **corona/tija (+)**. Se carga con un cargador externo que limita tensión y corriente.
- **No hay regulador**: el nRF52832 se alimenta directamente del condensador (admite 1,7–3,6 V) y usa su DC/DC interno para la radio.
- Ventana de trabajo: de **3,0–3,3 V** (cargado) a **1,8 V** (vacío).

## Presupuesto de consumo

Estimación inicial, pendiente de medir sobre prototipo.

| Consumidor | Cómo se estima | Media estimada |
|---|---|---|
| nRF52832 en reposo con RTC y cristal de 32,768 kHz | Hoja de datos: System ON con RTC, ≈ 1,5–2 µA | ≈ 2 µA |
| Motor Lavet (1 paso/s) | El 2035 original gasta ≈ 1 µA de media en total (SR626SW de ≈ 28 mAh durante 3 años). A 3 V hay que trocear el pulso para no doblar el consumo. | ≈ 0,7–1,5 µA |
| LED de lectura nocturna | 1 mA durante 3 s, 10 veces al día | ≈ 0,35 µA |
| LED(s) RGB de notificación | Destellos cortos; similar al LED de noche | ≈ 0,3 µA |
| BLE | **Como mucho 1 evento por minuto** (decisión 2026-12-18). Un evento corto de anuncio o conexión cuesta del orden de decenas a ≈ 100 µC _(a medir)_; repartido en 60 s da ≈ 0,5–2 µA. | ≈ 0,5–2 µA |
| SSD1315 (opcional) | Apagada salvo cuando se consulta. En reposo, unos pocos µA _(a verificar en hoja de datos)_. | 0–5 µA |
| Fuga del supercondensador | ≈ 1 µA/F en celdas CAP-XX de 3 V; hasta 5 µA en algunas | ≈ 0,5–5 µA |

**Total estimado con BLE una vez por minuto: ≈ 4–6 µA** (sin pantalla). Los escenarios de la tabla de candidatos, 3 µA y 10 µA, quedan como cota inferior y superior.

### Estrategia de BLE para ahorrar

- **Decisión (2026-12-18)**: BLE de uso puntual, **como mucho una vez por minuto**. Las notificaciones llegan con hasta 1 minuto de retraso.
- Opciones para implementarlo, a decidir en firmware: un anuncio corto por minuto al que el móvil responde si tiene algo pendiente, o una conexión con intervalo largo (latencia de periférico alta) que despierte cada ≈ 60 s.
- Además se puede forzar una sincronización al **tirar de la corona** (aprovechando el contacto de reset del 2035 como "botón").

## Autonomía esperada

Con `Q = C × (V_carga − 1,8 V)` y `t = Q / I`:

| Candidato preferente | C | V carga | Sólo reloj (3 µA) | Con BLE (10 µA) |
|---|---|---|---|---|
| CAP-XX DMV3N3R0V704 | 700 mF | 3,0 V | ≈ 3 días | ≈ 1 día |
| Taiyo Yuden PAS2026FR2R5504 | 500 mF | 2,5 V | ≈ 1,3 días | ≈ 10 h |
| Elna DSK-3R3H224U-HL (botón) | 220 mF | 3,3 V | ≈ 1,3 días | ≈ 9 h (ESR alta, ver notas) |

| **Eaton HSH0512-3R8305-R (radial, híbrido)** | 3 F | 3,6 V (máx. del nRF52), hasta ≈ 2,5 V | ≈ 5–6 días con ≈ 5 µA más fuga | |

Tabla completa y fuentes en [supercondensadores](../investigacion/supercondensadores.md).

**Radiales (2026-12-18)**: son más baratos y tienen mucha más capacidad. El Eaton HSH de 3 F (Ø5 × 12 mm) es ahora el candidato principal si cabe tumbado en la cara trasera del anillo. Al ser híbrido de litio, el firmware debe apagar el reloj antes de ≈ 2,5 V y el cargador externo no debe pasar de 3,6 V.

Con el consumo estimado de ≈ 5 µA, el CAP-XX da **≈ 2 días** por carga. **La autonomía no se considera un problema** (decisión 2026-12-18): el Miyotron será un reloj de carga cada uno o dos días, y la carga es casi instantánea. Con 100 mA, pasar el CAP-XX de 1,8 a 3,0 V lleva `0,84 C / 0,1 A ≈ 8 s`.

## Carga externa por caja y corona

### Polaridad propuesta

- **Caja = negativo (GND)**. La caja metálica ya toca la platina del movimiento, que es la masa natural.
- **Corona / tija = positivo**. Requiere **aislar la tija de la caja y de la platina**. Ideas:
  - tubo de corona de material aislante, o con casquillo de PTFE/PEEK;
  - tija partida con un tramo aislante, y un muelle o lámina que lleve el positivo desde la tija a un pad de la PCB.
- Alternativa si aislar la tija es inviable: **dos contactos en la tapa trasera** (como muchos relojes deportivos con cargador de pinzas). Rompe la idea de usar la corona, pero es mucho más sencillo.

### Riesgos

1. **Fuga por la piel o el sudor** entre caja y corona: con un consumo de microamperios, una fuga de pocos µA vacía el condensador el doble de rápido.
2. **Corrosión** en los contactos expuestos con tensión aplicada continuamente.
3. **Sobretensión o polaridad invertida** al conectar un cargador equivocado: el nRF52 se rompe por encima de 3,6 V.
4. **Cortocircuito** entre corona y caja con un objeto metálico: descarga instantánea (sin daño previsible en el supercondensador, pero el reloj se para).

### Protección mínima (sin "circuito de carga")

Opciones que no son un cargador, sólo protección, para discutir:

- **Diodo en serie** entre la corona y el condensador, de baja fuga (de silicio, del orden de nA). Bloquea la descarga por la piel y la polaridad invertida. Cuesta ≈ 0,3–0,6 V de caída, que se compensa cargando a algo más de tensión.
- **Limitación en el cargador**: el cargador externo es una fuente de tensión constante (≤ tensión nominal del condensador) con límite de corriente. Toda la "inteligencia" de carga queda fuera del reloj.
- Evitar zéneres o TVS para limitar la tensión dentro del reloj: su fuga a 3 V suele ser comparable a nuestro consumo.

## Medida de carga

- El nRF52 puede leer su propia VDD con el SAADC sin componentes extra.
- Aviso de batería baja: destello del LED RGB y/o **detener el segundero** y avanzar cada 5 s, como hacen los relojes de cuarzo para avisar de fin de pila.

## Preguntas abiertas

- [x] ¿Qué autonomía aceptamos? Basta un supercondensador; no hace falta ir a un LIC.
- [ ] ¿Corona como borne, o contactos en la tapa trasera?
- [ ] ¿Diodo de bloqueo en serie, sí o no?
- [ ] Forma del cargador externo (base con pinza, cable con pogo pins).
- [ ] Medir el consumo real del Lavet del 2035 a 3 V con pulso troceado.
