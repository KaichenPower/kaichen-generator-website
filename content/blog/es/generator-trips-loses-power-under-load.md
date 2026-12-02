---
title: "Por qué un generador diésel dispara o pierde potencia bajo carga: capacidad, alimentación de combustible y arranque de motores"
date: "2026-12-02"
excerpt: "Un generador que va bien en vacío pero dispara el interruptor, cae de voltaje o se detiene en cuanto se aplica carga suele apuntar a una de cuatro áreas: capacidad insuficiente, restricción de combustible o aire, corriente de arranque de los motores o fallo de excitación. Esta guía las separa paso a paso."
image: "/images/blog/blog-cummins-450kw-silent.jpg"
---

![Un grupo electrógeno diésel cerrado y silencioso de color naranja en el taller de montaje](/images/blog/blog-cummins-450kw-silent.jpg)

Un generador que arranca sin problema pero no puede mantener la carga es uno de los avisos más habituales que recibe nuestro equipo de servicio tras la puesta en marcha. El conjunto funciona solo y sin dificultad, el controlador muestra la velocidad y el voltaje correctos, pero en cuanto se conecta una bomba, un compresor, un ascensor o una línea de producción, salta el interruptor, baja el voltaje o el motor se ralentiza y se detiene.

Este problema es distinto del de un conjunto que no arranca en absoluto, y también del de un conjunto que funciona pero no transfiere energía al cuadro. La diferencia importa porque el camino de la reparación no coincide: un fallo de arranque apunta a la batería, el suministro de combustible o el circuito de arranque; un fallo de transferencia al ATS apunta al interruptor de transferencia automática y al cableado de control; mientras que un fallo del lado de la carga apunta a la capacidad, la alimentación de combustible, la corriente de arranque de los motores o el sistema de excitación del alternador.

Esta guía sigue el modo en que nuestros ingenieros separan las causas en el sitio: primero se determina si el fallo aparece solo cuando se aplica la carga, luego se distingue la capacidad de la restricción de combustible/aire y de la excitación eléctrica, y por último se indican las lecturas que deben registrarse antes de que un técnico abra el motor o el alternador. Los trabajos en el sistema de combustible, el circuito de excitación y el interruptor de salida principal deben realizarlos un técnico cualificado siguiendo los procedimientos de bloqueo y desconexión.

## 1. Lea el síntoma antes de culpar al motor

La primera distinción útil es qué ocurre realmente cuando llega la carga:

1. **Voltaje y frecuencia normales en vacío, que bajan juntos con la carga:** la velocidad del motor y el voltaje se mueven a la vez, lo que suele apuntar a restricción de combustible o aire, respuesta del regulador de velocidad o a que el conjunto supera su rango de salida estable.
2. **Frecuencia estable pero voltaje que cae o colapsa:** la velocidad del motor se mantiene y solo se debilita la salida eléctrica, lo que apunta al alternador, al regulador de voltaje (AVR), las escobillas o el bobinado.
3. **El interruptor salta en el instante en que arranca un motor grande:** el conjunto puede estar bien dimensionado para la carga continua, pero no soporta la corriente de arranque de ese motor, o el ajuste de la protección del interruptor es demasiado estricto.
4. **El motor se ralentiza, humea o se para bajo carga:** la combustión y la alimentación de combustible no pueden seguir la potencia exigida.

Registrar cuál de estos casos se observa ya acota la búsqueda a uno o dos sistemas, en lugar de retirar filtros, inyectores y alternador uno tras otro.

## 2. Compare la carga real conectada con la capacidad nominal

Muchos fallos del lado de la carga no son una avería de la máquina: la carga supera de verdad lo que el conjunto seleccionado puede llevar.

Al revisar la capacidad, cuente dos cifras y no una:

- **Carga continua de trabajo:** los kW continuos totales que consumen iluminación, calefactores, ordenadores y motores en marcha, comparados con la potencia prime o standby del conjunto.
- **kVA de arranque de los motores:** los motores consumen varias veces su corriente de funcionamiento durante la primera fracción de segundo mientras el rotor acelera. Un conjunto dimensionado solo para los kW continuos puede quedarse corto ante ese arranque.

Algunos puntos de dimensionamiento que importan en el sitio:

- **Régimen de potencia:** un conjunto standby se dimensiona para interrupciones breves, mientras que un conjunto prime debe llevar carga variable durante largas horas de funcionamiento. Mezclar ambos regímenes genera expectativas que el nominal no puede cumplir. La diferencia entre ambos se explica en nuestra guía sobre [potencia standby y prime a 550 kW](/blog/standby-vs-prime-at-550kw-choosing-the-duty-that-matches/).
- **Arranque simultáneo:** varios motores grandes que arrancan a la vez suman sus corrientes de arranque, aunque su carga continua parezca modesta.
- **Diversidad de carga:** no todos los aparatos trabajan a su nominal todo el tiempo, pero el motor más grande más la carga continua deben seguir entrando con holgura en el nominal del conjunto.
- **Nivel de carga prolongado:** trabajar durante mucho tiempo cerca del 100% de la salida aumenta el desgaste y la temperatura, mientras que un conjunto mantenido bajo alrededor del 30% de carga durante largo tiempo puede acumular carbón, arrastre de aceite y empañamiento del escape. La banda de funcionamiento estable de la mayoría de conjuntos industriales se sitúa en la parte media-alta de su nominal.

Si la lista de carga conectada nunca se reconcilió después de añadir equipos en el sitio, esa lista debe reconstruirse a partir de los motores, transformadores y calefactores reales antes de juzgar el conjunto como defectuoso.

## 3. Combustible y aire que limitan la salida bajo carga

Incluso un conjunto bien dimensionado pierde potencia cuando el combustible o el aire no pueden seguir la demanda. Estas restricciones apenas se notan en vacío, pero se hacen evidentes al subir la carga.

Causas habituales que se revisan en el sitio:

- **Filtro de combustible obstruido:** un filtro que supera su intervalo de servicio limita el paso de combustible; el motor respira sin carga pero se queda sin combustible cuando se exige potencia.
- **Aire en el circuito de combustible:** el aire introducido tras un cambio de filtro o por un racor suelto forma burbujas que interrumpen el suministro bajo carga.
- **Agua en el combustible:** el agua en el diésel altera la inyección y la combustión, produciendo marcha irregular, pérdida de potencia y humo inestable. El separador de agua debe revisarse y vaciarse en el intervalo previsto.
- **Entrada de aire restringida:** un filtro de aire obstruido bloquea el oxígeno, de modo que el motor funciona mezcla rica y no entrega plena potencia, a menudo con humo negro bajo carga.
- **Inyectores desgastados o mala atomización:** los inyectores que pulverizan de forma irregular dejan parte del combustible sin quemar, limitando la salida.
- **Fallo del turbocompresor:** en motores grandes, un turbo desgastado o atascado reduce la presión de sobrealimentación y limita la potencia disponible.
- **Calidad del combustible:** el combustible de baja calidad o contaminado arde de forma irregular y reduce la salida, sobre todo bajo carga continua.

| Punto de control | Qué inspeccionar | Signo típico de la causa |
|---|---|---|
| Filtro y líneas de combustible | Antigüedad del filtro, estanqueidad de racores, aire en el sistema | Marcha irregular o pérdida de potencia al subir la carga apunta a restricción de combustible |
| Separador de agua | Intervalo de vaciado, nivel de agua, estado de almacenamiento | Acumulación recurrente de agua apunta a combustible o sellado del depósito |
| Filtro de aire y admisión | Estado del filtro, conducto y manguera | Humo negro más potencia débil bajo carga apunta a restricción de aire |
| Inyectores y turbo | Atomización, carbón, presión de sobrealimentación | Pérdida persistente de potencia tras renovar filtros apunta a desgaste de inyectores o turbo |
| Origen del combustible | Proveedor, antigüedad del almacenamiento, contaminación | Mala marcha en todos los regímenes remonta a la calidad del combustible |

El primer paso seguro es reducir la carga y registrar si la velocidad y el voltaje se recuperan. Cambiar filtros y vaciar el separador son tareas rutinarias que no requieren abrir el motor; la prueba de inyectores, la inspección del turbo y el ajuste del regulador deben hacerse en taller o por un técnico de servicio en sitio.

## 4. Controles de salida eléctrica y excitación

Cuando el motor mantiene la velocidad pero el voltaje cae o el alternador entrega poca salida, el fallo está en el lado eléctrico y no en el combustible.

Puntos que revisará un técnico:

- **Regulador de voltaje (AVR):** el regulador automático controla la excitación; un AVR defectuoso o mal calibrado deja oscilar o caer el voltaje bajo carga.
- **Circuito y bobinado de excitación:** conexiones flojas o un bobinado de excitación debilitado reducen el campo magnético que el alternador necesita para generar voltaje.
- **Escobillas y anillos colectores:** en alternadores con escobillas, las escobillas gastadas o los anillos sucios interrumpen la corriente de campo. Los alternadores sin escobillas que han estado mucho tiempo parados también pueden perder el magnetismo remanente y necesitan re-imantación antes de recuperar el voltaje.
- **Interruptor de salida y terminales:** un interruptor abierto o medio cerrado, un terminal de salida flojo o una fase mal conectada pueden cortar o debilitar la entrega incluso cuando el alternador está sano.
- **Equilibrio de fases:** una carga trifásica muy desequilibrada sobrecarga una fase y puede disparar la protección o bajar el voltaje en esa fase.
- **Sección y longitud del cable:** un cable de salida demasiado fino o largo crea su propia caída de voltaje entre los terminales del alternador y la carga, de modo que el conjunto se ve débil en el extremo lejano aunque sus terminales marquen correcto.

Este lado eléctrico solapa con las comprobaciones de la guía del [conjunto que arranca pero no transfiere energía](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/), donde el AVR, el interruptor y el camino de excitación se revisan en el contexto del ATS.

## 5. Corriente de arranque de los motores y opciones de arranque suave

Un motor grande es a menudo el detonante que dispara un conjunto por lo demás sano. Cuando un motor arranca directo a línea, consume una corriente de arranque elevada hasta que el rotor alcanza la velocidad, y esa corriente puede exigir más kVA en los primeros instantes que la propia carga de funcionamiento.

Formas de reducir ese golpe de arranque:

- **Arranque suave:** eleva el voltaje del motor de forma gradual para limitar el escalón inicial de corriente.
- **Arranque estrella-triángulo:** conecta los bobinados del motor en estrella durante el arranque y luego pasa a triángulo en marcha, reduciendo la corriente de arranque.
- **Secuencia de arranque:** arranque primero los motores más grandes o escalone los arranques, en lugar de conectar todos a la vez.
- **Carga del motor al arrancar:** descargar bombas y compresores antes del arranque reduce el par que el motor debe vencer durante la aceleración.

Si el conjunto dispara solo cuando arranca un motor concreto, compare el kVA de arranque de ese motor con la capacidad de arranque a corto plazo del conjunto antes de concluir que el alternador o el motor están defectuosos.

## 6. Ajustes de protección e instalación del sitio

A veces la máquina está sana pero la protección o el cableado están ajustados para una condición incorrecta:

- **Ajuste del interruptor:** el disparo por sobrecorriente o sobrecarga puede estar fijado por debajo de la carga continua real, sobre todo tras un cambio de panel o la adición de una nueva carga al cuadro.
- **Transformadores de corriente y parámetros de protección:** ratios de TC desajustados o umbrales de protección inadecuados pueden disparar ante una corriente que aún está dentro del nominal del conjunto.
- **Sección del cable:** cables demasiado finos para la distancia llevan una caída resistiva y se calientan bajo carga, lo que se lee como potencia débil en el extremo de la carga.
- **Conexiones de tierra y neutro:** tomas de tierra flojas o mal ejecutadas pueden disparar la protección de fallo a tierra o crear tensiones de fase inestables.

Estos son puntos de instalación en el sitio y no defectos del motor, y a menudo se pasan por alto cuando un fallo del lado de la carga se atribuye al propio generador.

## 7. Qué registrar antes de llamar a un técnico

Un registro claro acorta la visita de reparación y evita sustituir piezas que nunca fueron la causa real. Anote:

- Si el fallo aparece en vacío o solo bajo carga, y qué equipo se conectaba en ese momento.
- Lecturas del controlador: voltaje, frecuencia/velocidad del motor, porcentaje de carga, presión de aceite, temperatura del refrigerante y horas de funcionamiento.
- Si el voltaje y la frecuencia bajan juntos, o la frecuencia se mantiene y solo cae el voltaje.
- Lista de motores con sus kW y cualquier arranque suave o esquema estrella-triángulo conocido.
- Origen del combustible, último servicio de filtros y aceite, y frecuencia de vaciado del separador de agua.
- Código o mensaje de alarma del controlador que haya, más el indicador de disparo del interruptor.
- Fotos del display del controlador y del cuadro de salida, tomadas desde una posición segura, lejos de superficies calientes y piezas en movimiento.

Como contexto, un conjunto que se sobrecalienta bajo carga tiene su propio conjunto de causas tratado en la [guía de diagnóstico del sobrecalentamiento](/blog/diesel-generator-overheating-8-causes-and-how-to-fix-them/), y el mantenimiento rutinario que mantienen sanos los sistemas de combustible, aire y aceite figura en la [lista mensual de revisión](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). El consumo de combustible y el coste de explotación por potencia se explican por separado en la guía de [cuánto combustible consume un generador diésel](/blog/how-much-fuel-does-a-diesel-generator-use-running-cost-explained-for-buyers/).

## 8. Ajustar el conjunto a la carga real

Cuando la revisión de capacidad muestra que el conjunto existente no puede llevar tanto la carga continua como la corriente de arranque de los motores, la solución habitual es subir de potencia o añadir un segundo conjunto, en lugar de buscar fallos en una máquina que simplemente ha superado su límite. Los conjuntos cerrados silenciosos como el [generador diésel silencioso Cummins de 500 kW](/products/cummins-500kw-silent-diesel-generator/) se eligen con frecuencia para sitios donde importan tanto el control de ruido como una capacidad standby estable; nuestro equipo de ingeniería puede ayudar a reconciliar la lista de carga conectada, el kVA de arranque de los motores y el régimen de potencia antes de presupuestar un conjunto.

Nuestra fábrica de Yangzhou prueba bajo carga cada conjunto de exportación antes del envío en un banco de carga digital de 2 MW, revisando voltaje, frecuencia, presión de aceite, temperatura del refrigerante y funciones de protección en todo el rango de carga. La garantía de fábrica estándar cubre un año o 1000 horas de funcionamiento, lo que ocurra primero; el motor, el alternador y el controlador se tratan según el contrato de compra y el documento de garantía.

## Envíenos su lista de carga y lecturas

Si su generador dispara, cae o se detiene cuando llega la carga, envíenos las lecturas del controlador, la lista de carga de motores y equipos, las horas de funcionamiento, el historial de servicio de combustible y aceite, y cualquier código de alarma. Nuestro equipo de ingeniería puede ayudar a distinguir si el problema apunta al dimensionamiento de la capacidad, a restricción de combustible o aire, a la corriente de arranque de los motores, o a un fallo de excitación y protección, antes de organizar el servicio en sitio.
