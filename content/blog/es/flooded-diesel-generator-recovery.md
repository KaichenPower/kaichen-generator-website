---
title: "Generador diésel tras una inundación: qué hacer antes de intentar arrancarlo"
date: "2026-12-30"
excerpt: "Un grupo que ha estado bajo el agua se recupera muchas más veces de lo que esperan los propietarios, pero no si se gira la llave para averiguarlo. Esta guía repasa qué daña realmente el agua de inundación, el orden de trabajo desde el aislamiento y la retirada de lodo hasta el secado del devanado, cómo leer la resistencia de aislamiento antes de energizar y cuándo rebobinar cuesta menos que reemplazar."
image: "/images/blog/flooded-diesel-generator-recovery.jpg"
---

![Grupo electrógeno diésel naranja montado sobre remolque con capó insonorizado, sobre una solera de hormigón junto a una rejilla de desagüe](/images/blog/flooded-diesel-generator-recovery.jpg)

El agua ha bajado, el patio se está secando y el grupo sigue donde siempre: salvo que la mitad inferior del capó continúa mojada y hay una línea de lodo cruzada sobre las puertas. Alguien se acerca con la llave, porque un generador que arranca es un generador que sobrevivió. Ese único gesto, hecho solo para responder a una pregunta, es lo que convierte un incidente recuperable en un rebobinado, un controlador nuevo y, a veces, un motor nuevo.

El agua no destruye un generador por estar presente. Lo destruye al conducir corriente por un aislamiento que no debería conducir, al quedarse encima de un pistón que no puede comprimirla y al dejar cloruros y lodo sobre cobre, contactos de conectores y placas durante semanas, después de que la superficie ya parezca seca. Por eso todo lo que sigue trata de ganar tiempo y de hacer primero las comprobaciones baratas.

## Qué alcanza el agua de inundación, por orden de importancia

La profundidad se registra primero, y no de memoria. Marque la línea de lodo en el capó o en la bancada con cinta y fotografíela junto a una cinta métrica, junto con el horómetro, las placas de características y el estado general de la sala. Si el siniestro va al seguro, esa carpeta de fotos decide si la reclamación es una visita de servicio o una sustitución.

| Componente | Qué le hace el agua | Consecuencia si se ignora |
|---|---|---|
| Devanado del estator y del rotor | El aislamiento húmedo conduce; el cobre corroe bajo el barniz | Falta a tierra, arco, rebobinado completo |
| AVR y placa de control | Corrosión bajo componentes y en terminales de conectores | Sin excitación, tensión inestable, falsas alarmas |
| Bomba de inyección e inyectores | Agua y lodo rayan émbolos y toberas | Arranque difícil, marcha irregular, bomba gripada |
| Cilindros | El agua sobre el pistón no se puede comprimir | Biela doblada, camisa agrietada, motor de arranque roto |
| Aceite y filtro | El aceite emulsionado pierde película lubricante | Daño de cojinetes y turbo en minutos de marcha |
| Cojinetes y motor de arranque | El agua lava la grasa y oxida las pistas | Ruido, gripado, fallos de arranque repetidos |
| Batería y cableado | Electrolito diluido, bornes corroídos | Sin giro, uniones calientes, fallo de cable |

La naturaleza del agua importa tanto como la profundidad. El agua de lluvia limpia que entró y se fue en una hora deja al grupo con una posibilidad razonable. El agua salada, las aguas residuales o el agua de río cargada de limo que estuvo días es otro caso: los cloruros atacan el cobre con agresividad, el limo se asienta en cada conducto de refrigeración y en cada conector, y cuanto más tiempo permanece mojo el grupo, más electrónica deja de ser recuperable. Los grupos que estuvieron completamente sumergidos más de uno o dos días normalmente ya son una pérdida económica antes de abrir el primer panel: esa decisión conviene tomarla pronto y no después de tres semanas de trabajo.

## Parar, aislar y no hacer girar

Antes de cualquier inspección, desconecte el borne negativo de la batería y bloquee el panel de control. Una placa de control mojada puede cerrar un contacto de arranque en cualquier momento, y un grupo que arranca mientras alguien tiene la mano dentro del capó es un segundo incidente sobre el primero.

No utilice el motor de arranque para "ver si gira". Si entró agua por la admisión o el escape, está encima de uno o varios pistones, y el motor de arranque tiene par suficiente para doblar una biela contra ella. Gire primero el motor a mano por la polea del cigüeñal, despacio, dos vueltas completas. Si no se mueve, deténgase y desmonte los inyectores o las bujías de incandescencia antes de seguir.

Vacíe todo lo que retiene agua: cárter, depósito de combustible, radiador cuando el refrigerante está contaminado, caja del filtro de aire, trampa de agua del escape y tapones de drenaje del capó. Retire el lodo de la bancada y de alrededor del ventilador y del radiador con baja presión y cepillo suave, no con una hidrolimpiadora apuntada hacia el lado del devanado del alternador.

## Primero el motor, después la electricidad

Un motor que ha funcionado cinco minutos con aceite emulsionado puede costar más que el alternador. Cambie aceite y filtro, no haga funcionar nada y vuelva a cambiar tras la primera marcha real, porque el primer drenaje nunca saca toda el agua de galerías y del enfriador de aceite. Sustituya los filtros de combustible, vacíe y lave depósito y líneas; el agua que llegó a la bomba de inyección es la causa más común de que un grupo recuperado arranque y se pare en un minuto. Cambie el elemento de aire en lugar de secarlo y revise el turbo y el intercooler por agua y lodo si la admisión quedó sumergida.

Desmonte los inyectores o las bujías, gire el motor a mano o con el arranque con el combustible cortado para expulsar el agua residual de los cilindros y vuelva a montarlos con juntas nuevas. Solo cuando el motor gira libre a mano, marca presión de aceite durante unos segundos de arranque con el electroimán de parada sin alimentar y llega combustible limpio a los inyectores, tiene sentido hablar de un primer arranque.

## El devanado se seca con una medición, no con espera

En el alternador se decide en realidad la mayoría de los casos de inundación, y la única prueba honesta es la resistencia de aislamiento. Con el grupo aislado, el AVR desconectado y el devanado separado de la bancada, mida entre devanado y bancada con un megóhmetro de 500 V CC. Práctica de campo en máquinas de baja tensión:

| Lectura (500 V CC, devanado a bancada) | Significado | Acción |
|---|---|---|
| Más de 5 MΩ | Aislamiento seco y sano | Monte un AVR nuevo, arme y pruebe en vacío |
| 1–5 MΩ | Húmedo, pero aún no conductivo | Siga secando y repita la medición cada pocas horas |
| Menos de 1 MΩ | La humedad aún puentea el aislamiento | No energice; continúe secando |
| Menos de 0,1 MΩ o sin recuperación en 48 horas | Agua y lodo dentro del devanado | Rebobinar o sustituir |

Secar significa aire caliente, seco y en movimiento por el alternador con el capó abierto, normalmente 60–80 °C en el devanado, durante horas y no minutos. Los métodos habituales son calefactores, bancos de lámparas o un calentador de aire forzado; la llama abierta, la pistola de calor pegada al devanado y la soldadora usada como fuente de corriente son las tres maneras de cocer el barniz y convertir una máquina recuperable en chatarra. Si el aparato lo permite, tome el índice de polarización (resistencia a 10 minutos dividida por la de 1 minuto): un valor por encima de 2,0 es una señal razonable de que la humedad ya no está migrando.

Mientras el devanado se seca, ocupe todo lo atornillado a él. El AVR, el controlador y cualquier sensor con conector corroído deben considerarse sospechosos hasta que se demuestre lo contrario: limpiador de contactos y cepillo suave en una placa que ha visto agua sucia normalmente solo retrasan el fallo. Cambie la batería en lugar de cargarla, limpie cada borne y compruebe el conductor de protección y la conexión de bancada a tierra, porque un grupo que derivó corriente al agua suele tener también dañado el camino de puesta a tierra.

## Primer arranque y luego carga por etapas

Cuando el aislamiento supera 5 MΩ y motor, combustible y electricidad están limpios, arranque el grupo con el interruptor de salida abierto y trabaje en vacío diez a quince minutos, vigilando humo, ruido, vibración, temperatura anormal y tensión estable cerca de la nominal. Luego cargue por etapas — un cuarto, la mitad, tres cuartos — comprobando en cada paso el desequilibrio de tensión, la estabilidad de frecuencia y la temperatura del devanado. Un grupo que llevaba una carga real antes de la inundación debe llevar la misma después; si no puede, el fallo sigue estando normalmente en el AVR o en una conexión corroída, no en el motor.

Mantenga las primeras doscientas horas un intervalo más corto de aceite y filtros y repita la medición de aislamiento al mes. La humedad atrapada en el núcleo puede migrar lentamente hacia fuera, y una lectura de 6 MΩ en la primera semana y 1,5 MΩ en la quinta le está diciendo que el secado quedó incompleto.

## Mantener la próxima crecida fuera del grupo

La mayor parte del coste de una inundación se decide mucho antes de que llegue el agua: en el lugar donde está el grupo. Un pedestal de 300–500 mm sobre el pavimento, un desagüe limpio delante del capó, entradas de cables selladas por abajo, una compuerta de escape que cierre al parar el motor y juntas de puerta que sellen de verdad son baratos frente a un rebobinado. Para emplazamientos con historial de agua estancada, un grupo contenerizado con capó sellado y entradas de cables elevadas ofrece mucha mejor oportunidad que una unidad abierta en el suelo, por ejemplo nuestro [generador contenerizado de 100–150 kW](/products/kaichen-100-150kw-containerized-diesel-generator/).

Ayudan también dos costumbres. Haga funcionar el grupo bajo carga todos los meses para que el agua encuentre una máquina caliente y no una fría, y mantenga el depósito lleno para que la condensación tenga menos aire con el que trabajar; las averías de combustible que empiezan con agua están en [agua en el gasóleo](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/). Si el grupo ya no arrancaba por motivos ajenos a la inundación, repase primero la [guía de fallos de arranque](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/) y use la [lista mensual de mantenimiento](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/) como rutina cuando vuelva a servicio.

Cada grupo que sale de nuestra fábrica de Yangzhou se somete a prueba de aislamiento y de carga antes del envío, y la hoja de prueba viaja con la máquina. Tras una inundación, esa hoja sirve de otra manera: indica la resistencia de devanado que el alternador tenía en seco, lo que hace que 3 MΩ después del secado parezcan obviamente incompletos y no tranquilizadoramente normales. Fotografíe la línea de lodo, mida antes de energizar, seque hasta que los números lo digan, y una cantidad sorprendente de grupos inundados vuelve al trabajo.
