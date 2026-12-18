# Miyotron

Reloj de pulsera híbrido: un movimiento **MIYOTA 2035** al que se le retira la electrónica original y se sustituye por un microcontrolador **nRF52832** (Bluetooth Low Energy) que mueve el motor Lavet del Miyota. Todo el conjunto se alimenta con un **supercondensador** que se carga desde fuera a través de la caja y la corona. La propia PCB hace de esfera, con el diseño en la serigrafía.

Proyecto en fase de concepto. Toda la documentación de trabajo vive en [`docs/`](docs/):

| Documento | Contenido |
|---|---|
| [Concepto](docs/concepto.md) | Documento de trabajo principal: objetivo, funcionalidad, arquitectura, decisiones y preguntas abiertas |
| [Sistema de energía](docs/diseno/energia.md) | Supercondensador, presupuesto de consumo, carga externa por caja y corona |
| [Diseño de la PCB](docs/diseno/pcb.md) | PCB-esfera, trasplante de componentes del E73-2G4M04S1B, conexión al movimiento |
| [Investigación: supercondensadores](docs/investigacion/supercondensadores.md) | Candidatos con dimensiones, capacidad, ESR y autonomía estimada |
| [Investigación: interacción](docs/investigacion/interaccion.md) | Cómo dar órdenes al reloj con la caja cerrada, sin botones |
| [Electrónica](docs/diseno/electronica.md) | Hora con el RTC del nRF52, motor Lavet entre dos GPIO, medida de VDD sin divisor |
| [Fase 0](docs/plan/fase-0.md) | Prototipo de banco y lista de medidas |
