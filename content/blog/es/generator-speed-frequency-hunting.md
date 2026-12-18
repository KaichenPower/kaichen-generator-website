---
title: "Por qué la velocidad o la frecuencia de un generador diésel fluctúa (caza de régimen): comprobaciones de alimentación de combustible, regulador y actuador"
date: "2026-12-18"
excerpt: "Cuando la aguja de frecuencia sube y baja y el motor oscila o busca régimen, el problema suele estar en el lado del control de velocidad del motor, no en el alternador. Esta guía separa las fallas de alimentación de combustible de las fallas del regulador y el actuador, lista las comprobaciones en orden de sitio y explica cómo la velocidad inestable afecta a la carga conectada."
image: "/images/blog/generator-speed-frequency-hunting.jpg"
---

![Grupo electrógeno diésel abierto Cummins en el patio de una fábrica: se ven el motor, el radiador, el alternador y el panel de control](/images/blog/generator-speed-frequency-hunting.jpg)

En un generador de reserva sano, la frecuencia se mantiene estable a 50 Hz (1500 rpm para un equipo de cuatro polos), y las agujas de voltaje y corriente se mueven con calma. Otra imagen aparece cuando la frecuencia oscila arriba y abajo, el motor da tirones y el equipo empieza a cazar o ciclar: la aguja se mueve de un lado a otro, el humo del escape cambia con el pulso y los contactores o relés pueden chasquear con la fluctuación. Esta guía sigue las preguntas de posventa y la práctica de banco de carga registradas en nuestra fábrica de Yangzhou. Se centra en el lado del control de velocidad del motor y separa las fallas de alimentación de combustible de las fallas del regulador y el actuador, en lugar de tratar todo el grupo como una sola incógnita.

## 1. Cómo se ve una velocidad o frecuencia inestable

La inestabilidad de velocidad aparece primero en el indicador de frecuencia del controlador y luego en la carga conectada.

- **Oscilación de frecuencia:** la aguja de frecuencia se sitúa por encima y por debajo del punto de consigna repetidamente, en lugar de mantener 50 Hz. La velocidad del motor correspondiente oscila alrededor de 1500 rpm. En un equipo de 60 Hz, la velocidad de referencia es 1800 rpm.
- **Caza y humo:** el motor pulsa, el color del escape cambia con cada impulso y el grupo no se asienta en un régimen de ralentí o carga estable.
- **Signos de la carga:** las luces parpadean, los motores y contactores reaccionan a la fluctuación, y el voltaje y la frecuencia se mueven juntos cuando al motor le falta control de velocidad.

Conviene separar los dos lados pronto. Un voltaje que cae o se derrumba bajo carga apunta al alternador o al AVR, revisados en la [guía: arranca pero no transfiere potencia](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/). Una frecuencia que oscila mientras el voltaje está más o menos presente apunta al lado del control de velocidad del motor que se trata aquí. Si el motor no gira en absoluto, la comprobación independiente de fallas de arranque está en la [guía: no arranca](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/).

## 2. Primera comprobación: la alimentación de combustible

Un suministro de combustible irregular es un punto de partida frecuente de la caza, porque el motor solo puede mantener una velocidad constante cuando el combustible llega a los cilindros a un ritmo uniforme.

- **Filtro de combustible o separador de agua obstruidos:** un filtro restringido deja al motor sin combustible de forma intermitente, y un separador con agua acumulada hace que el combustible llegue de forma desigual. Si el separador debe drenarse cada día o se ve agua en el combustible, los síntomas y pasos de limpieza se tratan en la [guía: agua en el combustible diésel](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
- **Combustible de mala calidad:** combustible fuera de especificación, contaminación o mezcla de grados provocan una combustión irregular y una velocidad inestable.
- **Aire o agua en el conducto de combustible:** una burbuja de aire o humedad atrapada hace intermitente el suministro, de modo que la velocidad afloja y aprieta con cada pulso.

Comprobaciones en orden: sustituya el filtro de combustible, drene e inspeccione el separador de agua, purgue el aire del conducto y rastree cualquier conector o junta suelta, y confirme que el combustible en uso coincide con la especificación del motor.

## 3. Comprobaciones del regulador y del sistema de control de velocidad

Descartado el lado del combustible, el sistema de control de velocidad es el siguiente lugar a inspeccionar.

- **Bielas del regulador mecánico:** en un control mecánico, una varilla del acelerador suelta, una biela desgastada o un juego excesivo impiden que el regulador siga la carga del motor con rapidez.
- **Ajustes del regulador electrónico:** un controlador electrónico de velocidad mal configurado, desajustado o que pierde el control puede producir una señal de velocidad que sube y baja.
- **Actuador y biela de conexión:** el actuador del acelerador puede atascarse y su biela doblarse o desgastarse, de modo que la cremallera de combustible no se mueve con suavidad en todo su recorrido.

Inspeccione la varilla del acelerador y la biela en cuanto a apriete y juego, verifique los parámetros del regulador electrónico con el esquema de control suministrado con el equipo, y compruebe que el actuador se mueve con suavidad sin atasco ni escalón en su recorrido.

## 4. Influencia de la carga en la velocidad

La carga también influye en cómo debe trabajar el regulador.

- **Cambios bruscos de carga:** grandes arranques de motores y choques de carga repetidos bajan la velocidad y la dejan recuperar, obligando al regulador a corregir una y otra vez. Si el equipo dispara o pierde potencia solo después de conectar la carga, las comprobaciones de capacidad y arranque de motor se revisan en la [guía: disparos y pérdida de potencia](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/).
- **Marcha prolongada a baja carga:** el carbón y la acumulación húmeda por carga ligada prolongada pueden hacer inestable la combustión, que se manifiesta en un funcionamiento rugoso y una velocidad desigual. Las causas y la práctica de banco de carga se tratan en la [guía: subcarga y acumulación húmeda](/blog/why-a-diesel-generator-should-not-run-on-very-low-load-underloading-wet-stacking-and-load-bank-practice/).

## 5. Secuencia recomendada de comprobaciones en sitio

De las más frecuentes y accesibles hacia el control del motor:

1. **Registre la observación:** anote el rango de oscilación de frecuencia y velocidad, si la falla aparece con carga o en ralentí, y cualquier código de alarma del controlador en pantalla.
2. **Alimentación de combustible:** cambie el filtro, drene el separador, purgue el conducto y revise la calidad del combustible.
3. **Biela mecánica:** apriete y revise la varilla del acelerador y la biela del regulador por desgaste y juego.
4. **Regulador y actuador:** verifique los parámetros del regulador electrónico e inspeccione el actuador por atasco, biela doblada o recorrido desigual.
5. **Carga y régimen:** revise el perfil de carga y si el equipo lleva demasiado tiempo funcionando muy ligero.

## 6. Verificación del lado de fábrica

Nuestra fábrica de Yangzhou prueba cada equipo de exportación bajo carga en un banco de carga digital de 2 MW, comprobando voltaje, frecuencia, presión de aceite, temperatura del refrigerante y funciones de protección en todo el rango de carga antes del envío. Los parámetros del regulador se ajustan al esquema de control acordado durante la prueba de fábrica. En sitio, el ingeniero de puesta en marcha debe verificar la frecuencia en régimen estable y la recuperación tras un escalón de carga donde las condiciones lo permitan, en lugar de juzgar el equipo solo por el ralentí. Las comprobaciones rutinarias del motor para cada visita mensual se listan en nuestra [lista de mantenimiento](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/).

## Envíenos sus observaciones de velocidad y frecuencia

Si la frecuencia de su generador oscila arriba y abajo, el motor da tirones o caza, o el controlador activa una alarma de velocidad o frecuencia, envíenos la lectura del cuentahoras, el modelo del controlador y el mensaje mostrado, el rango de oscilación de frecuencia y velocidad, el estado del filtro de combustible y el separador, y si la falla aparece solo bajo carga. Nuestro equipo de ingeniería puede ayudar a determinar si el problema está en la alimentación de combustible, el regulador o el actuador, y confirmar los ajustes correctos y las piezas de repuesto para su instalación.

[Solicitar presupuesto](/contact)
