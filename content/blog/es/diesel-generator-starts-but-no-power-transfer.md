---
title: "El generador diésel arranca pero no transfiere la energía: comprobación del ATS, el interruptor y el AVR"
date: "2026-11-28"
excerpt: "Cuando el motor funciona pero el edificio sigue sin luz, la causa suele estar en el interruptor de salida, la lógica del ATS, el sistema de excitación/AVR o el cableado de la carga. Esta guía explica dónde medir primero y qué información enviar al técnico."
image: "/images/blog/blog-cummins-200kw-standard.jpg"
---

![Grupo electrógeno diésel abierto preparado para una inspección eléctrica](/images/blog/blog-cummins-200kw-standard.jpg)

Un generador que arranca pero no toma carga es un fallo distinto al de un equipo que no enciende. El motor ya ha demostrado que puede girar, encenderse y funcionar, pero la iluminación, los motores o los equipos de proceso siguen con alimentación de red, o permanecen sin corriente después de que el ATS debería haber transferido el cuadro. En este punto, revisar solo la batería o el combustible no resolverá el problema.

Esta guía sigue la secuencia que usa nuestro equipo de servicio en obra: primero confirmar si el alternador produce tensión, después revisar el interruptor de salida y la protección, luego el interruptor de transferencia automática y, por último, el cableado y el equilibrio de la carga. Las mediciones eléctricas deben realizarlas un técnico cualificado, con bloqueo y etiquetado, puntas de prueba adecuadas y el esquema unifilar del sitio.

## 1. Separar “el motor funciona” de “la energía llega a la carga”

Un sistema de respaldo puede fallar de forma independiente en cuatro etapas:

1. El controlador recibe la señal de pérdida de red y arranca el motor.
2. El alternador genera tensión cuando el motor alcanza la velocidad nominal.
3. El interruptor de salida cierra y el sistema de protección permite alimentar la carga.
4. El ATS transfiere el cuadro del edificio de la red al generador.

Si el motor funciona pero el cuadro del edificio no cambia, el fallo puede estar en cualquier etapa posterior al arranque. No suponga que el generador está defectuoso hasta medir la tensión en los bornes del alternador, el interruptor del lado del generador, la entrada del ATS y los bornes de la carga.

Es útil anotar lo que muestra el controlador: alarma, retardo de transferencia, interruptor abierto, baja tensión, sobrecorriente o falta de fase. Esos mensajes reducen la búsqueda antes de abrir cualquier cuadro.

## 2. Comprobar la salida del alternador: tensión, frecuencia y velocidad

Antes de revisar el ATS, verifique si el generador produce electricidad.

En un equipo de 50 Hz, la velocidad nominal suele ser 1500 rpm; en uno de 60 Hz, 1800 rpm. Mida la frecuencia en el controlador o en los bornes del alternador. Si la frecuencia es baja o inestable, el motor puede no alcanzar la velocidad nominal por restricción de combustible, problema del regulador, aire en el circuito de combustible o sobrecarga. Si la frecuencia es estable pero la tensión falta o fluctúa, lo más probable es que el fallo esté en la excitación, el AVR, las escobillas, el bobinado de campo o el magnetismo residual.

En un alternador sin escobillas que ha estado parado mucho tiempo, el magnetismo residual puede perderse. El motor funciona con normalidad, pero el alternador no puede crear la tensión inicial necesaria para la excitación. Se diagnostica cuando la velocidad y el combustible son normales y la tensión de salida sigue cerca de cero.

| Punto de comprobación | Qué medir | Causa típica de ausencia de energía |
|---|---|---|
| Pantalla del controlador | Frecuencia, tensión, código de alarma | Velocidad normal pero tensión cero: excitación o AVR |
| Bornes del alternador | Tensión entre fases y fase-neutro | Sin tensión aquí significa fallo antes del interruptor |
| Velocidad del motor | 1500 rpm a 50 Hz o 1800 rpm a 60 Hz | Velocidad baja o inestable apunta a combustible/regulador |
| Batería y alimentación de control | Tensión de 12 V o 24 V | Alimentación de control débil puede impedir el cierre del interruptor o la transferencia del ATS |

## 3. Revisar el interruptor de salida y el bloqueo de protección

Si el alternador produce la tensión correcta pero la carga sigue sin energía, el siguiente punto es el interruptor del lado del generador.

Compruebe si el interruptor ha disparado a la posición abierta. Una sobrecorriente, cortocircuito, fallo a tierra o bloqueo de protección puede dejar el motor en marcha pero impedir que el interruptor alimente el cuadro. Registre la indicación de disparo antes de reiniciar nada. Reiniciar un interruptor sin encontrar la causa puede repetir el disparo durante un corte.

También revise:

- Bornes del interruptor con conexiones flojas, quemadas o decoloradas.
- Alimentación del circuito de cierre del interruptor.
- Ajustes de protección de baja tensión, sobrecorriente y fallo a tierra.
- Sección y terminaciones del cable de salida para una caída de tensión excesiva.
- Equilibrio de las tres fases una vez restaurada la carga.

El arranque de un motor genera una corriente de irrupción elevada. Si el interruptor dispara solo al arrancar motores, revise el método de arranque, la sección del cable, el ajuste del controlador y si la capacidad del generador cubre el kVA de arranque del motor.

## 4. Probar la lógica de transferencia del ATS y la detección de red

El ATS decide cuándo desconectar la red, cerrar el contactor del generador y devolver el cuadro cuando la red se estabiliza. Un generador puede funcionar perfectamente y que el ATS no transfiera por un problema de detección, alimentación de control o contactor.

Compruebe en este orden:

1. **Modo automático:** confirme que el controlador y el ATS están en modo automático, no manual ni de prueba.
2. **Detección de red:** verifique que el circuito de medición de red detecta una pérdida real de suministro. Un cable de muestra roto, una fase perdida o una señal de transformador incorrecta puede hacer que el ATS crea que la red sigue sana.
3. **Alimentación de control:** el circuito auxiliar del ATS necesita alimentación estable. Una batería débil, un fusible flojo o una alimentación de control muerta puede impedir que el contactor cierre.
4. **Bobina del contactor o del interruptor:** escuche si el contactor de transferencia energiza. Si la bobina no atrae, puede necesitar sustitución; si atrae pero el cuadro no cambia, busque contactos, interbloqueo o enlace mecánico.
5. **Retardo de transferencia y de retorno:** algunos controladores esperan el calentamiento del motor, la estabilidad de red y un retardo fijo antes de transferir o volver. Confirme que los ajustes coinciden con el diseño del sitio.
6. **Interbloqueo mecánico:** los contactores de red y generador no deben cerrar juntos. Un interbloqueo dañado o mal ajustado puede bloquear la transferencia del generador por seguridad.

Si la red regresa pero el generador no se detiene, revise por separado el circuito de detección del ATS y el parámetro de retardo de retorno del controlador.

## 5. Rastrear el lado de la carga después del ATS

Cuando el ATS muestra transferencia pero el equipo no funciona, avance hacia el cuadro de carga.

Compruebe si el interruptor del lado de la carga está cerrado, si los bornes están apretados y si se ha perdido alguna fase. Un desequilibrio trifásico severo, una conexión de neutro floja o un disparo de fuga a tierra puede dejar algunos dispositivos con corriente y otros detenidos. Para tomas monofásicas, confirme fase y neutro; para motores trifásicos, conficie secuencia de fases y ajustes de protección del motor.

Si hay tensión a la salida del ATS pero no en un cuadro de distribución, el punto abierto suele estar en un cable, bornera, interruptor o conexión entre ambos. Mida la tensión en cada paso accesible en lugar de suponer que el cable está bueno.

## 6. Distinguir fallos de tensión de fallos del motor

El patrón ayuda a identificar el lado del sistema:

- **Frecuencia y tensión fluctúan juntas:** revise combustible, filtro, restricción de aire, regulador, actuador y cambios de carga.
- **Frecuencia estable, tensión fluctúa o cae con carga:** revise AVR, bobinado de campo, escobillas en alternadores con escobillas, conexiones de excitación sueltas y equilibrio trifásico.
- **Tensión normal en el alternador, ausente en el ATS:** céntrese en interruptor, bloqueo de protección, cableado de control y contactos del ATS.
- **ATS transferido pero cuadro de carga sin corriente:** revise interruptores downstream, bornes, continuidad de fase y protección de neutro/tierra.

## 7. Secuencia correcta de transferencia automática

Antes de diagnosticar una avería, conviene conocer la secuencia que debe seguir el sistema. Cuando la tensión de red cae por debajo del umbral del controlador, el ATS o el relé de detección de red envía una señal de arranque al controlador del generador. El motor gira, arranca y completa un breve calentamiento según el retardo programado. Cuando la frecuencia y la tensión entran en el margen admisible, cierra el interruptor del generador. Solo entonces el ATS abre el contactor de red, cierra el contactor del generador y transfiere el bus del edificio.

Cuando la red regresa y permanece estable durante el retardo configurado, el sistema vuelve a red, deja trabajar el generador durante el enfriamiento y lo detiene. Si falta algún paso, la pantalla del controlador suele mostrar dónde se detuvo la secuencia: fallo de arranque, subtensión, interruptor no cerrado, falta de realimentación del contactor del ATS o retorno en curso.

Un error de instalación frecuente es tratar el ATS como un simple interruptor. Forma parte del sistema de protección e interbloqueo. Los contactores de red y generador nunca deben alimentar juntos, el circuito de control debe permanecer activo durante el apagón y los contactos de realimentación deben indicar al controlador si cada contactor alcanzó su posición.

## 8. Lecturas esperadas y qué indican

Las lecturas son más útiles que las suposiciones. Regístrelas en cada punto accesible, desde el alternador hasta la carga.

| Punto de medición | Condición esperada | Si la lectura no coincide |
|---|---|---|
| Batería o alimentación de control | Sistema 12V: unos 12,6–12,8V cargado; sistema 24V: unos 25,2–25,6V | Alimentación débil puede impedir el arranque, cierre del interruptor o transferencia del ATS |
| Velocidad / frecuencia | 1500 rpm a 50Hz o 1800 rpm a 60Hz | Frecuencia baja o inestable apunta a combustible, regulador o motor |
| Tensión del alternador | Según placa del sitio, como 400/230V trifásico 50Hz o 480/240V trifásico 60Hz | Sin tensión a velocidad nominal: revisar excitación, AVR, magnetismo residual o bobinado |
| Entrada del ATS | Misma tensión de generador en terminales lado ATS | Sin tensión entre alternador y ATS: interruptor, cables o terminales |
| Salida del ATS | Misma tensión transferida al bus del edificio | Entrada normal, salida ausente: contactos ATS, bobina del contactor, interbloqueo o lógica de control |
| Cuadro de carga | Tensión fase-fase y fase-neutro estable, fases equilibradas | Después del ATS revisar fase perdida, neutro flojo, interruptor posterior o disparo de fallo a tierra |

Si hay tensión en el alternador pero desaparece antes del ATS, no sustituya el AVR. La avería está entre esos dos puntos. Si la salida del ATS es normal pero un cuadro está muerto, el alternador y el ATS normalmente no son el origen: trace interruptores posteriores, terminales y cableado.

Las cargas de motor requieren atención especial. Un motor puede consumir varias veces su corriente de marcha durante el arranque. Si el interruptor aguanta sin motores, pero dispara al arrancar uno, revise método de arranque, sección de cable, caída de tensión, ajuste de protección del controlador y si la capacidad del generador cubre el kVA de arranque, no solo el kW de marcha.

## 9. Comprobaciones preventivas que reducen fallos de transferencia

Muchos fallos de transferencia se detectan en una prueba programada, no durante un corte real. La prueba debe cubrir todo el camino eléctrico, no solo si el motor arranca.

- **Ejercicio mensual sin carga:** haga funcionar el grupo 10–15 minutos para cargar la batería, circular combustible y aceite, y comprobar alarmas. Registre frecuencia, tensión, presión de aceite y temperatura del refrigerante.
- **Ejercicio trimestral con carga:** cuando las condiciones lo permitan, trabaje unos 60 minutos al menos al 50% de carga para quemar depósitos y secar humedad del bobinado. Evite trabajar de forma prolongada por debajo de aproximadamente 30% de carga, porque puede causar carbonización, consumo de aceite y acumulación húmeda.
- **Prueba de transferencia del ATS:** verifique detección de red, retardo de arranque, cierre del interruptor del generador, transferencia del contactor, indicación de carga y retorno. Confirme que el interbloqueo impide la alimentación paralela de red y generador.
- **Batería y circuito de control:** mantenga la batería en carga flotante permanente, limpie terminales, revise fusibles de control y confirme que la alimentación auxiliar del ATS no depende solo del circuito de red interrumpido.
- **Inspección anual:** revise conexiones de excitación, comportamiento del AVR, escobillas si las hay, terminales de cable, protección de tierra y equilibrio trifásico. Evalúe combustible y refrigerante según el programa de mantenimiento.

Estas comprobaciones son especialmente importantes para grupos de respaldo que permanecen parados la mayor parte del año. Un ejercicio periódico revela una batería débil, un filtro de combustible obstruido, un AVR con desgaste o un contacto de ATS flojo antes de que el cliente dependa del grupo en un corte.

## 10. Qué preparar antes de llamar a un técnico

Un paquete de diagnóstico claro reduce el tiempo de reparación. Reúna:

- Código de alarma e historial del controlador.
- Tensión en bornes del alternador, entrada y salida del ATS y cuadro afectado.
- Frecuencia, velocidad del motor y horas de funcionamiento.
- Tensión de batería o alimentación de control.
- Esquema unifilar, modelo de ATS y ajustes del interruptor.
- Fotos de la pantalla del controlador, armario del ATS y terminaciones de cables.
- Si el fallo aparece en el primer arranque, tras largo reposo o solo al arrancar motores.

Nuestra fábrica de Yangzhou prueba cada grupo de exportación bajo carga antes del envío en un banco de carga digital de 2 MW, revisando tensión, frecuencia, presión de aceite, temperatura del refrigerante y funciones de protección en todo el rango de carga. La garantía estándar de fábrica cubre un año o 1000 horas de funcionamiento, lo que ocurra primero; las condiciones de motor, alternador y controlador se rigen por el contrato de compra y el documento de garantía. En obra, la instalación, ajustes del ATS, sección de cables y equilibrio de carga deben seguir el diseño del proyecto.

## Comprobaciones relacionadas y siguiente paso

Si el generador no arranca en absoluto, revise las causas comunes en nuestra [guía de diagnóstico de generador diésel](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/). Para prevención rutinaria, siga la [lista mensual de mantenimiento del generador](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). Los equipos abiertos como el [generador diésel abierto Cummins de 200–290 kW](/products/cummins-200-290kw-open-diesel-generator/) se usan con frecuencia cuando el local del proyecto aporta su propio capó, ventilación y cuadro de ATS.

Envíe su lista de cargas, esquema unifilar, código de alarma del controlador y las lecturas de tensión medidas. Nuestro equipo de ingeniería puede ayudar a identificar si el problema es una falla de excitación del alternador, un problema de transferencia del ATS, un disparo de protección o un defecto de cableado en la carga antes de organizar el servicio en sitio.
