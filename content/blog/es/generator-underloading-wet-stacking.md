---
title: "Por qué no conviene hacer funcionar un generador diésel con muy poca carga: subcarga, acumulación de humedad en el escape y prueba con banco de carga"
date: "2026-12-04"
excerpt: "Un grupo de reserva que arranca y permanece al ralentí durante años con una carga mínima puede desarrollar depósitos de carbonilla, paso de aceite y humedad en el escape, aunque nunca haya estado sobrecargado. Esta guía explica la banda de carga segura, qué provoca la subcarga prolongada en el motor y el alternador, y cómo una prueba de carga periódica o un banco de carga mantiene el grupo en buen estado."
image: "/images/blog/generator-underloading-wet-stacking.jpg"
---

![Un gran grupo electrógeno diésel cerrado con cabina silenciosa aparcado junto al taller](/images/blog/generator-underloading-wet-stacking.jpg)

Muchos compradores suponen que un generador diésel está protegido siempre que se mantenga por debajo de su potencia nominal. En la práctica, mantener el motor durante largos periodos con muy poca carga no es lo mismo que trabajar con suavidad. Un grupo de reserva que entra en servicio solo durante cortos apagados ligeros, o un grupo de potencia continua que atiende una carga muy inferior a su nominal, puede pasar la mayor parte de sus horas con subcarga, y esa condición genera sus propios fallos: carbonilla en los inyectores y la cámara de combustión, paso de aceite por los segmentos, escape húmedo y humedad atrapada en los devanados del alternador.

Esta guía separa cuál es la banda real de carga segura, qué hace la subcarga prolongada dentro del motor y el alternador, por qué el ejercicio solo al ralentí no sustituye una prueba de carga real, y qué puede hacer el operador del sitio para que un grupo que lleva tiempo en reserva siga listo. Los principios aplican tanto a grupos de reserva que cubren cortas interrupciones del suministro como a grupos de potencia continua que llevan una carga variable durante largas horas de trabajo; la diferencia entre ambos regímenes se revisa en nuestra guía sobre [potencia de reserva y potencia continua a 550 kW](/blog/standby-vs-prime-at-550kw-choosing-the-duty-that-matches/).

## 1. Cómo se manifiesta la subcarga en un grupo de reserva

La subcarga pasa desapercibida con facilidad porque el controlador sigue mostrando luces verdes. El grupo arranca, alcanza velocidad y tensión nominales y atiende la pequeña carga que consume el sitio, mientras el motor trabaja muy por debajo de la salida para la que fue diseñado.

Situaciones típicas:

- Un grupo de reserva dimensionado para una gran ampliación futura que hoy solo atiende iluminación, controles y unos pocos motores pequeños.
- Un sitio cuya carga conectada real resultó mucho menor de lo que estimaba la lista de equipos original.
- Un grupo de alquiler o para eventos que funciona durante largos periodos atendiendo equipos de baja demanda entre usos puntuales.
- Un grupo de reserva que se arranca cada mes solo para cargar la batería y se apaga antes de aplicar carga real.

En cada caso la máquina no está sobrecargada, pero tampoco trabaja en la banda que su sistema de combustión necesita.

## 2. La banda de carga para la que está diseñado un grupo diésel industrial

Los motores diésel están construidos para quemar el combustible a una temperatura y presión que se ajustan a un nivel de carga saludable. Trabajar cerca de la parte alta del nominal durante un periodo breve es normal, pero mantener el grupo cerca del 100% de salida durante muchas horas eleva el desgaste, la temperatura del cilindro y la tensión de los componentes. La banda de funcionamiento prolongado cómoda para la mayoría de grupos industriales se sitúa en la parte media-alta de su nominal, aproximadamente entre el 70% y el 80% de la potencia continua.

Los dos límites de régimen habituales que conviene tener presentes:

- **Sobrecarga de reserva:** un grupo de reserva admite una sobrecarga breve por encima del nominal, habitualmente hasta un 110% como máximo durante una hora, pero no se permite una sobrecarga sostenida por encima de eso.
- **Nivel de carga prolongado:** ni una marcha estable cerca de plena carga durante muchas horas, ni una permanencia prolongada por debajo del 30% de carga, son buenas para el motor.

| Nivel de carga | Condición del motor | Recomendación |
|---|---|---|
| Por debajo del 30% durante largo tiempo | Baja temperatura de combustión, mala atomización, humedad retenida | Evitar; aplicar carga real o realizar una prueba con banco de carga según el plan |
| Alrededor del 50%–70% | Cálido y estable, combustión completa | Banda aceptable para ejercicio de reserva y servicio ligero |
| Alrededor del 70%–80% | Cerca del punto óptimo de diseño, combustión limpia | Banda cómoda de funcionamiento prolongado para potencia continua |
| Cerca del 100% durante muchas horas | Desgaste y temperatura elevados, tensión mayor | Limitar la duración; dimensionar el grupo para que la carga normal quede más abajo |
| Breve hasta ~110% | Sobrecarga temporal, admitida en grupos de reserva | Respetar el límite de una hora indicado en el nominal |

Estos porcentajes son orientación de planificación, no sustituyen el nominal ni el manual de servicio del propio fabricante del motor.

## 3. Qué hace la carga baja prolongada: escape húmedo, carbonilla y paso de aceite

La cámara de combustión diésel necesita calor suficiente para quemar por completo el combustible inyectado. Con carga muy baja, el cilindro y el escape se mantienen más fríos, la atomización del combustible se debilita y parte del combustible y el aceite no se quema limpiamente.

Los resultados habituales son:

- **Depósitos de carbonilla:** el combustible no quemado se deposita en inyectores, válvulas, pistones y el sistema de escape. Los inyectores pulverizan de forma irregular, la combustión pierde eficiencia y el motor puede empezar a gastar más combustible del esperado.
- **Paso de aceite:** cuando la presión y el calor de la combustión se mantienen bajos, el aceite lubricante puede pasar por los segmentos hacia el escape en lugar de quemarse limpiamente, dejando depósitos aceitosos y humo.
- **Escape húmedo:** el combustible y el aceite no quemados se acumulan en el colector de escape, el turbocompresor y el silenciador hasta que la salida se ve húmeda o aceitosa. En casos graves cambia el color y el olor del escape y puede reducirse la capacidad del trazado de escape.
- **Humedad en el alternador:** un motor que nunca alcanza la temperatura de servicio mantiene también fríos los devanados del alternador, por lo que la condensación del aire húmedo puede permanecer sobre el aislamiento y los devanados en lugar de desaparecer por el calor.
- **Efectos secundarios en batería y control:** el ralentí prolongado a carga baja no carga la batería de arranque como lo hace una marcha con carga, y el regulador de velocidad y el sistema de combustible pasan la mayor parte del tiempo fuera de su rango normal de funcionamiento.

El escape húmedo y la carbonilla pesada son condiciones graduales; un grupo puede funcionar durante meses antes de que los síntomas resulten evidentes, por eso un equipo que ha estado ligero durante años debe inspeccionarse en lugar de darlo por sano.

## 4. Por qué el ejercicio solo al ralentí no mantiene la salud del motor

Arrancar un grupo de reserva una vez al mes y dejarlo al ralentí un tiempo ayuda de verdad a la batería de arranque a flotar en carga y confirma que el motor gira. Pero no reproduce el calor, la vibración y la carga de combustión que el motor necesita para mantenerse limpio.

Un ralentí corto deja:

- Las cámaras de combustión y el escape por debajo de la temperatura que elimina los ligeros depósitos de carbonilla.
- Los devanados del alternador lo bastante fríos para que la condensación permanezca.
- La batería solo parcialmente cargada, ya que la corriente de carga sube cuando el motor y el alternador trabajan bajo carga.
- Los sistemas de combustible y aire sin ejercitar en su rango normal de funcionamiento.

La práctica establecida en sitios con grupos que permanecen mucho en reserva es hacer funcionar el grupo con carga real de forma periódica: cerca de una hora a una carga de al menos el 50% una vez al mes, lo bastante para llevar el motor a temperatura de servicio, quemar la carbonilla ligera y secar la humedad de los devanados. El arranque trimestral debe seguir comprobando el nivel y estado del aceite, el refrigerante, el estado de la batería, filtros y fugas, y el servicio anual completo debe renovar los tres filtros y el aceite del motor en el intervalo programado. Cuando el grupo se almacena durante mucho tiempo, el combustible debe mantenerse lleno con estabilizador o vaciarse, instalarse aceite nuevo, desconectar el polo negativo de la batería y cubrir el equipo contra el polvo.

## 5. Práctica de gestión de carga para grupos de reserva y de continua

Los operadores del sitio pueden reducir el riesgo de subcarga sin cambiar el grupo instalado:

- **Reconciliar la carga conectada real:** listar motores, calefactores, iluminación y controles por kW, separar la carga continua de los kVA de arranque de los motores y comparar el total con el nominal de reserva y continua del grupo.
- **Programar ejercicio con carga:** añadir al plan de mantenimiento una prueba mensual con carga, no solo una revisión en ralentí; registrar porcentaje de carga, presión de aceite, temperatura del refrigerante y horas de trabajo.
- **Usar un banco de carga cuando la carga del sitio es demasiado pequeña:** un banco de carga resistivo aplica una carga en kW controlada al grupo bajo demanda, llevando el motor a temperatura y ejercitando el alternador sin depender del equipo propio del sitio.
- **Vigilar señales de carbonilla y aceite:** aumento del consumo de combustible, escape aceitoso o descolorido, marcha irregular y depósitos repetidos en los inyectores remiten a una marcha ligera que debe corregirse antes de que fallen los componentes.
- **Mantener limpios filtros y combustible:** combustible limpio conforme a requisitos, filtro de aire atendido e inyectores limpios reducen los depósitos que agrava la carga baja.

El mantenimiento rutinario que mantiene sanos los sistemas de combustible, aire y aceite se enumera en la [lista de comprobación mensual de mantenimiento](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/), y un motor que trabaja caliente bajo carga tiene su propio conjunto de causas en la [guía de diagnóstico del sobrecalentamiento](/blog/diesel-generator-overheating-8-causes-and-how-to-fix-them/).

## 6. Señales de que un grupo ha trabajado demasiado ligero

Si un grupo de reserva ha estado años con una carga mínima, inspecciónelo antes de pedirle que atienda un apagado real:

- La salida de escape o el silenciador muestran depósitos húmedos o aceitosos.
- Inyectores y cámara de combustión presentan carbonilla visible cuando un técnico los inspecciona.
- El nivel de aceite del motor parece subir o el aceite se diluye tras largos periodos de ralentí, lo que indica combustible pasado por los segmentos.
- El humo del escape se vuelve oscuro, azulado o desigual tras un periodo de marcha ligera.
- El alternador muestra signos de humedad o corrosión en devanados y terminales.
- La batería de arranque no mantiene la carga tras una marcha con carga.

Estas comprobaciones deben realizarlas un técnico cualificado siguiendo los procedimientos de bloqueo y aislamiento; la limpieza de inyectores, la descarbonización de la cámara de combustión y la calibración de la inyección son tareas de taller, no ajustes de campo.

## 7. Dimensionamiento y pruebas antes de la compra

La forma más segura de evitar una subcarga crónica es dimensionar el grupo según la carga continua real y los kVA de arranque de los motores, dejando margen para equipos futuros en lugar de sobredimensionar para una carga que nunca llega. Los grupos cerrados con cabina silenciosa, como el [generador diésel silencioso Cummins de 500 kW](/products/cummins-500kw-silent-diesel-generator/), se eligen habitualmente para sitios donde importan tanto el control de ruido como la capacidad de reserva estable; nuestro equipo de ingeniería puede ayudar a reconciliar la lista de carga conectada, los kVA de arranque y el régimen del nominal antes de cotizar el grupo.

Nuestra fábrica de Yangzhou prueba cada grupo de exportación bajo carga antes del envío en un banco de carga digital de 2 MW, comprobando tensión, frecuencia, presión de aceite, temperatura del refrigerante y funciones de protección en todo el rango de carga. La garantía estándar de fábrica cubre un año o 1000 horas de trabajo, lo que primero llegue; el motor, el alternador y el controlador se gestionan según el contrato de compra y el documento de garantía.

## Envíenos su lista de carga y las horas de servicio

Si su generador ha estado años con carga ligera, o está eligiendo un grupo de reserva y quiere evitar tanto el infradimensionado como el sobredimensionado, envíenos la lista de carga conectada, los kVA de arranque de los motores, las horas de trabajo, el último mantenimiento de aceite y filtros, y cualquier observación sobre escape y nivel de aceite. Nuestro equipo de ingeniería puede ayudar a determinar si el grupo se sitúa en una banda de carga saludable, si se necesita una prueba periódica con banco de carga y qué nominal se ajusta tanto a la carga de hoy como a cualquier ampliación prevista.
