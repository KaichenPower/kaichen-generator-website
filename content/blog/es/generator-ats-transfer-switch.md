---
title: "Interruptor de transferencia automática (ATS) para generadores de reserva: por qué el equipo no se transfiere al generador cuando falla la red y las comprobaciones que hacer en el sitio"
date: "2026-12-16"
excerpt: "El armario ATS es el eslabón que lleva su carga desde la red pública hasta el generador de reserva. Esta guía explica cómo funciona la cadena de transferencia automática, cómo distinguir un fallo del circuito de detección de red de un fallo del actuador, qué ajustes del controlador y retardos revisar, y por qué el equipo puede no volver a la red cuando se restablece el suministro."
image: "/images/blog/generator-ats-transfer-switch.jpg"
---

![Grupo electrógeno diésel de bastidor abierto instalado en un taller; se ven el motor, el radiador, el alternador y el panel de control](/images/blog/generator-ats-transfer-switch.jpg)

Cuando un generador de reserva protege un edificio, una fábrica o una clínica, el cliente suele notar solo dos cosas durante un corte: se apagan las luces y después vuelven a encenderse. Detrás de ese traspaso está el armario ATS, el interruptor de transferencia automática que lleva la carga protegida desde la red pública al generador, y de nuevo cuando la red se restablece. Una consulta frecuente del servicio posventa describe un fallo frustrante: el generador arranca y funciona, pero el local sigue sin alimentación, o el equipo no se transfiere al generador aunque produce electricidad.

Esta guía recoge las comprobaciones del lado del armario ATS registradas en nuestro registro de preguntas del posventa de exportación y en la práctica de puesta en marcha en nuestra fábrica de Yangzhou. Se centra en el armario de transferencia y su cadena de control, aparte de los fallos de arranque del motor y los fallos de salida del alternador. Los fallos de arranque del motor se tratan en la [guía de averías por las que el generador no arranca](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/), y el equipo que funciona pero no envía tensión a la carga se revisa en la [guía: arranca pero no transfiere energía](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/).

## 1. Dónde está el ATS en la cadena de suministro automático

En una instalación de reserva automática, la transferencia sigue una secuencia fija:

- **Detección de red:** el controlador del ATS monitoriza la tensión de la red entrante y el estado de las fases.
- **Detección de fallo de red:** cuando la tensión sale del margen aceptado durante el retardo fijado, el controlador envía la orden de arranque al generador.
- **Estabilización del generador:** el controlador espera a que el régimen del motor y la tensión del generador se estabilicen dentro del rango permitido.
- **Transferencia:** los contactos o el interruptor del ATS abren el camino de la red y cierran el camino del generador hacia la carga.
- **Retorno tras la recuperación:** cuando la red se mantiene estable el retardo de retorno, el controlador devuelve la carga a la red y deja que el equipo se enfríe antes de parar.

El armario cumple así dos funciones: detectar si la red está sana y realizar el cambio físico bajo un enclavamiento eléctrico y mecánico que impide conectar las dos fuentes a la vez.

## 2. Primera separación: ¿fallo de señal o de actuador?

Antes de tocar ajustes, el primer paso útil es decidir qué lado del ATS ha fallado.

- **Confirme que la red está realmente caída:** verifique la entrada en los terminales del ATS con un tester o un indicador aparte, sin depender solo de las luces del local. Un corte parcial, una fase ausente o una tensión muy baja pueden confundir a un controlador que espera una señal de red limpia.
- **Revise el circuito de detección de red:** siga el cableado de detección buscando conductor roto, terminal suelto, fusible fundido o fase abierta que impida al controlador leer el estado real de la red.
- **Observe qué hace el controlador:** anote si el equipo recibe alguna orden de arranque. Si el motor arranca pero los contactos no se mueven, la cadena de detección y arranque puede estar bien y el fallo queda más cerca del actuador de cambio. Si el equipo nunca recibe orden de arranque, sospeche primero del circuito de detección de red o de la entrada del controlador.

Separar el problema así evita revisar el motor, el alternador y el armario cuando solo ha fallado un eslabón.

## 3. Ajustes del controlador y retardos que verificar

Muchos fallos aparentes del ATS son cuestiones de parámetros o de modo, no de hardware roto.

- **Modo automático activado:** el armario debe estar en modo automático (remoto). Un controlador dejado en modo manual o un selector local no reaccionan ante el fallo de red aunque el equipo esté mecánicamente listo.
- **Retardo de arranque:** confirme que el retardo de fallo de red está fijado para la instalación; un retardo demasiado corto cambia ante una caída momentánea, mientras que uno excesivo retrasa la orden de arranque tras un corte real.
- **Retardo de preparación del generador:** compruebe que el controlador espera a que tensión y frecuencia sean estables antes de ordenar la transferencia. Si intenta cambiar mientras el equipo todavía toma régimen, la transferencia puede abortar o perder la carga.
- **Límites de tensión y frecuencia:** verifique que los umbrales aceptados de red y generador coinciden con las cargas protegidas; unos límites desajustados pueden rechazar una transferencia válida o aceptar una alimentación débil.

El manual del controlador del modelo de ATS instalado define los valores correctos de parámetros, y estos deben seguir el panel de control suministrado con el equipo, no una tabla genérica.

## 4. Comprobaciones del actuador y de la alimentación de control

Cuando el controlador emite la orden correcta, el lado físico del cambio es el siguiente lugar donde mirar.

- **Actuador de cambio:** revise el contactor o el motor del interruptor y su bobina en busca de marcas de quemado, devanado abierto o atasco mecánico; una bobina que no puede atraerse no cerrará el camino del generador aunque se la ordene.
- **Alimentación del circuito de control:** confirme que el circuito de control del armario tiene una alimentación sana: transformador de control, fusible, alimentación de corriente continua o batería de respaldo según el equipamiento. Un circuito de control que pierde alimentación puede dejar el dispositivo de cambio en su última posición.
- **Enclavamiento y mecanismo:** revise el enclavamiento eléctrico y mecánico que impide cerrar red y generador a la vez, además del varillaje, los contactos y los auxiliares por desgaste, suciedad u obstrucción.
- **Retroalimentación de contactos auxiliares:** verifique que la retroalimentación de posición desde los auxiliares del controlador coincide con la posición real del contacto; una posición mal indicada puede hacer que el controlador rechace el siguiente movimiento.

Si el equipo pierde carga o dispara solo después de que llega la carga, las comprobaciones de capacidad y arranque de motor se revisan aparte en la [guía de disparos y pérdida de potencia bajo carga](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/). Un batería de arranque débil que impide un arranque fiable se trata en la [guía: por qué la batería del generador se descarga una y otra vez](/blog/why-does-a-diesel-generator-battery-keep-going-flat-starter-battery-and-charging-system-checks/).

## 5. Por qué el equipo puede no volver a la red después del restablecimiento

Un fallo de transferencia funciona en ambos sentidos. Tras volver la red, la carga debe regresar a la red y el generador debe enfriarse y parar. Motivos frecuentes por los que esto no ocurre:

- **Fallo de detección de red:** el controlador nunca reconoce que la tensión de red se ha recuperado dentro de su banda aceptada.
- **Retardo de retardo mal ajustado:** la red debe mantenerse estable el retardo de retorno antes de cambiar de vuelta; un retardo demasiado largo mantiene el equipo en carga, mientras que uno corto puede ciclar entre las dos fuentes.
- **Programa de retorno:** la lógica de retorno del controlador puede exigir una condición que no se cumple, como tensión estable, frecuencia estable o un periodo mínimo de enfriamiento.
- **Dispositivo de cambio del camino de red:** el contacto o interruptor del lado de red puede no volver a cerrarse tras un largo período en reserva.

Estas comprobaciones repiten la secuencia de transferencia de salida en orden inverso.

## 6. Puesta en marcha y verificación en fábrica

Nuestra fábrica de Yangzhou prueba cada equipo de exportación bajo carga en una bancada de carga digital de 2 MW, revisando tensión, frecuencia, presión de aceite, temperatura del refrigerante y funciones de protección en todo el rango de carga antes del envío. Los enclavamientos del ATS, los umbrales de detección y los retardos de cambio se ajustan al esquema de control acordado durante el ensayo de fábrica. En el sitio, el ingeniero de puesta en marcha debe verificar una transferencia real red-generador-red bajo carga cuando las condiciones lo permitan, y confirmar que el controlador registra la secuencia y cualquier alarma correctamente.

En las visitas mensuales de rutina conviene revisar el armario ATS junto a las comprobaciones del motor de nuestra [lista de mantenimiento](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/): mantenga el armario limpio y seco, revise la alimentación de control y los fusibles, escuche chirridos anómalos del contactor y confirme que el controlador muestra el estado de red sana entre cortes.

## Envíenos sus observaciones sobre el interruptor

Si su generador arranca pero la carga no se transfiere, el equipo no vuelve a la red después de que la red regresa, o el controlador eleva una alarma de ATS o de fallo de red, envíenos el contador de horas, el modelo del controlador y su mensaje mostrado, la tensión de red medida en los terminales del ATS, y si el dispositivo de cambio se mueve cuando se le ordena. Nuestro equipo de ingeniería puede ayudar a determinar si el problema está en el circuito de detección de red, los ajustes del controlador, el actuador de cambio o el enclavamiento, y confirmar la configuración y los recambios correctos para su instalación.

[Pedir presupuesto](/contact)
