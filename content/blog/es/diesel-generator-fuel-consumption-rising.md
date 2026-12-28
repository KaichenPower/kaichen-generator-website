---
title: "El generador diésel consume más combustible que antes: cómo calcular desde los litros por hora"
date: "2026-12-28"
excerpt: "Una factura de combustible que sube un 15 o 20 por ciento rara vez significa que el motor esté desgastado. Esta guía parte de los litros por hora que el grupo debería consumir con su carga real y revisa después la carga, el ralentí sin carga, la restricción de admisión, las fugas de sobrealimentación, el retorno de los inyectores, la temperatura del refrigerante, la densidad del gasóleo y las fugas, con las mediciones que separan un cambio normal de una avería real."
image: "/images/blog/diesel-generator-fuel-consumption-rising.jpg"
---

![Grupo electrógeno diésel insonorizado con panel de control en el frontal, sobre el suelo pintado de un taller](/images/blog/diesel-generator-fuel-consumption-rising.jpg)

La queja llega casi idéntica de todos los emplazamientos: el depósito se llena más veces que el año pasado, el registro de combustible muestra un salto del 15, 20, a veces 30 por ciento, y por lo demás el grupo arranca y aguanta la carga como siempre. A partir de ahí el debate toma uno de dos caminos: o se declara el motor «agotado» y se presupuesta una reparación general, o alguien «sube» la bomba de inyección «para que funcione mejor», que es el único ajuste que con certeza empeora el consumo.

Vemos ambos extremos en grupos fabricados en nuestra planta de Yangzhou, y la mayoría de las reclamaciones de consumo alto acaba en algo mucho más barato: una carga que de verdad creció, un horómetro que fue sumando horas en vacío, un filtro de aire obstruido, un manguito de admisión agrietado, un inyector que devuelve el triple de su fuga normal, o un termostato que quedó abierto desde el último cambio de refrigerante. El consumo de combustible es uno de los pocos síntomas de un generador que se puede cerrar con aritmética antes de coger una llave.

## Empiece por la cifra que el grupo debería dar

Todo diésel tiene un consumo específico, normalmente en gramos por kilovatio-hora a plena carga. Para motores de generación industriales de la clase que se usa en grupos de 50 a 1000 kW, una banda realista es de unos 200–215 g/kWh a plena carga, que sube a 230–260 g/kWh a un cuarto de carga, porque las pérdidas fijas — ventilador, bomba de aceite, bomba de agua, excitación — no disminuyen con la carga.

Pase a litros con una densidad de unos 0,84 kg/L, habitual en el gasóleo de invierno de la mayoría de los mercados:

| Carga (% de la potencia nominal) | Consumo específico (g/kWh) | Litros por hora, grupo de 200 kW | Litros por hora, grupo de 500 kW |
|---|---|---|---|
| 100 % | ~205 | ~49 | ~122 |
| 75 % | ~210 | ~38 | ~94 |
| 50 % | ~220 | ~26 | ~66 |
| 25 % | ~245 | ~15 | ~37 |
| Sin carga | — | ~6–9 | ~12–18 |

Dos filas de esa tabla explican casi todos los aumentos «repentinos». Primero, un grupo que trabajaba al 80 % de carga y ahora trabaja al 40 % consume bastante más por kilovatio-hora, aunque los litros por hora bajen; muchos emplazamientos comparan litros por hora entre años en los que la carga cambió y concluyen que el motor se ha vuelto tragón. Segundo, funcionar sin carga no es gratis: un grupo de 500 kW al ralentí durante una hora sigue quemando 12 a 18 litros, y un grupo de reserva que se prueba cada semana en vacío añade cientos de litros al año sin hacer trabajo útil.

Si el contador dice que el grupo produjo 42 000 kWh el mes pasado y el depósito absorbió 9 800 litros, eso son 233 g/kWh con una carga media muy por debajo de la nominal: normal para un grupo poco cargado. Si ese mismo grupo marca 260 g/kWh con una carga media del 70 %, algo va mal y el resto de este artículo es para usted.

## Mida el combustible, no el indicador

El indicador de nivel de la mayoría de los depósitos de bancada es un flotador en un depósito poco profundo, no un instrumento de medida. Dos métodos dan cifras fiables:

- **Llenado entre marcas.** Llene hasta la misma marca, trabaje un periodo definido — al menos 30 a 50 horas de marcha, o una semana completa en potencia continua — y vuelva a llenar hasta la misma marca en la misma surtidora, leyendo los litros en la surtidora y no en el depósito. Anote el horómetro y el contador de kWh al principio y al final.
- **Un depósito diario pequeño o un recipiente calibrado.** Donde el depósito principal se comparte con otros equipos, un depósito diario de 200 litros con varilla graduada es más fiable que cualquier totalizador.

Corrija los litros por temperatura si la diferencia importa. El gasóleo se dilata aproximadamente 0,07–0,08 por ciento por grado Celsius, así que 20 °C entre una entrega nocturna y un llenado de mediodía son cerca del 1,5 % del volumen: suficiente para ocultar una avería real del 5 %, insuficiente para explicar una del 25 %.

## Después compruebe qué cambió alrededor del motor

Antes de tocar el sistema de combustible, confirme cuatro hechos externos. Cada uno puede mover el registro un 10–20 % con un motor perfectamente sano.

### La carga misma

Compare la lectura de kWh con el combustible usado, y la carga actual del emplazamiento con la del año pasado. Nuevos equipos de climatización, una línea de producción añadida, una segunda cámara frigorífica, un compresor mayor o una caldera eléctrica antes de gas suben la carga media, y a carga parcial el consumo específico sube con ella. Una pinza amperimétrica en cada fase, a la misma hora del día y registrada durante una semana, vale más que cualquier opinión sobre si el emplazamiento «parece» más ocupado.

Separe también kW de kVA. Un grupo de 500 kVA con factor de potencia 0,8 entrega 400 kW. Si el factor de potencia del emplazamiento ha bajado — más cargas electrónicas, motores en vacío, transformadores sobredimensionados — la corriente sube para el mismo trabajo útil, las pérdidas en cable y alternador crecen con el cuadrado de la corriente y el motor trabaja más para dar los mismos kW. Un equipo de compensación suele amortizarse solo con el ahorro de combustible en emplazamientos por debajo de 0,85.

### Horas de marcha y tiempo sin carga

Contraste el horómetro con el contador de kWh. Si las horas subieron un 30 % mientras los kWh subieron un 5 %, el grupo pasó ese tiempo extra a carga ligera o en vacío, y el consumo por kWh tiene que subir. Las pruebas semanales, los periodos de enfriamiento después de soltar carga y la costumbre de arrancar «por seguridad» una hora antes de que llegue la carga entran todos aquí.

### Temperatura ambiente y estación

El aire de admisión frío es más denso y la combustión algo mejor, pero el gasóleo frío es más viscoso, el lubricante frío cuesta más bombearlo y las mezclas de invierno llevan menos calorías por litro que las de verano. Un movimiento estacional del 5 % es normal. Un 20 % que empieza en la primera semana fría y no vuelve atrás no es estacional.

### Lo que el grupo hace realmente

El régimen importa. Un grupo de reserva con 200 horas al año al 60 % de carga y uno de potencia continua con 6 000 horas al 75 % tienen perfiles de consumo totalmente distintos, y un grupo que pasó silenciosamente de reserva a potencia continua porque la red se volvió poco fiable mostrará un gran aumento anual sin ninguna avería.

## Las cinco causas del lado del motor que conviene probar

Cuando la aritmética apunta al motor y no al emplazamiento, el orden siguiente elimina primero lo más barato y frecuente.

### 1. Restricción de admisión

Un filtro sucio eleva la depresión de admisión, enriquece la mezcla, sube la temperatura de escape y cuesta combustible. La mayoría de los motores admiten una restricción máxima de unos 6 kPa, y el indicador de obstrucción existe justamente para esto. Sustituya el elemento de papel en vez de soplarlo repetidamente: tras dos o tres limpiezas el medio deja pasar polvo y la lectura del indicador engaña. En grupos sobrealimentados, revise el conducto entre filtro y compresor por si hay un manguito colapsado o un trapo olvidado en el servicio; ambos aparecen más a menudo de lo esperado.

### 2. Fugas de sobrealimentación y contrapresión de escape

Un manguito de aire de carga agrietado, una abrazadera floja, un núcleo de intercooler con fuga o una junta de colector agrietada dejan escapar la sobrealimentación, y el motor trabaja rico bajo carga: humo negro, mayor temperatura de escape y más combustible para los mismos kW. La contrapresión de escape por encima del límite del fabricante — normalmente unos 6,7 kPa — produce el mismo efecto desde el otro lado, y suele deberse a un silenciador dimensionado para un grupo menor, a un tramo horizontal largo o a una tapa cortalluvia cerrada.

### 3. Estado de los inyectores y caudal de retorno

Las toberas desgastadas pulverizan mal, y el combustible mal pulverizado quema tarde. Dos mediciones lo resuelven:

- **Prueba de retorno.** Conecte manguitos transparentes a los racores de retorno de los inyectores y trabaje un tiempo fijo al ralentí y a plena carga. Un inyector desgastado devuelve varias veces el volumen de uno sano, y ese exceso es combustible pagado y no quemado.
- **Balance de cilindros.** Mida la temperatura de los puertos de escape o use la función de corte de cilindros del controlador: un cilindro débil muestra menor temperatura de escape y mayor ajuste de bomba.

El síntoma compañero es la dilución del aceite con gasóleo: si el nivel de aceite sube entre cambios y huele a diésel, los inyectores o la bomba de transferencia están pasando combustible al cárter. Es a la vez un fallo de consumo y de desgaste, y debe resolverse antes del siguiente cambio de aceite.

### 4. Puesta a punto de la inyección y ajustes del regulador

Un avance retrasado sube la temperatura de escape, oscurece el humo y cuesta combustible; uno adelantado sube la presión en cilindro y el ruido. Ni uno ni otro deben ajustarse por intuición. Si la bomba se abrió para cambiar retenes o se tocó el acoplamiento de mando, la puesta a punto debe comprobarse con el procedimiento del fabricante. Igualmente, un regulador afinado para sostener la frecuencia a costa de enriquecer, o una caída (droop) modificada «para que tome carga más rápido», cuestan combustible de forma continua.

### 5. Temperatura de refrigeración

Un motor que trabaja por debajo de su banda normal de refrigerante — habitualmente 75–90 °C — consume más, se desgasta antes y forma depósitos. Un termostato atascado abierto, un termostato retirado «para el trópico», un radiador sobredimensionado o un sensor de temperatura defectuoso mantienen el motor frío. Compruebe la temperatura real del refrigerante con un termómetro infrarrojo en el manguito superior y compárela con el indicador: una discrepancia de 15 °C es frecuente y le dice a cuál creer.

## Calidad y densidad del combustible, y la fuga que no se ve

El combustible se vende por volumen pero trabaja por masa. Una mezcla de invierno, un gasóleo muy aditivado o un lote con más agua de la que el separador puede retirar cambian los litros necesarios para los mismos kWh. El agua además corroe el interior de los inyectores y reduce la energía entregada; un emplazamiento que acaba de cambiar de proveedor y ve subir el consumo debería tomar una muestra y comprobar densidad, contenido de agua y azufre antes de cualquier trabajo mecánico.

Las fugas merecen una nota aparte. Un goteo en un racor, un purgador de filtro que escupe, un manguito de retorno agrietado o una soldadura porosa del depósito pierden litros que nunca llegan al cilindro y, en el peor caso, son un riesgo de incendio cerca de un colector caliente. Recorra el circuito de combustible con una linterna después de una marcha con carga, busque zonas húmedas y olor a gasóleo y revise la bandeja. Una fuga que aparece como consumo creciente pero no deja charco suele estar en la línea de retorno, donde el combustible vuelve al depósito y el nivel parece correcto.

## Tabla de diagnóstico breve

| Lo que se observa | Qué medir | Causa más probable |
|---|---|---|
| Suben los litros por hora y los kWh en proporción | Contador de kWh, estudio de carga | La carga creció de verdad — no hay avería |
| Suben los litros por hora, kWh planos, muchas horas | Horómetro frente a kWh | Marcha en vacío o a carga ligera |
| Humo negro bajo carga, escape caliente | Presión de soplado, restricción de admisión | Fuga de soplado, filtro sucio, contrapresión de escape |
| Ralentí irregular, un cilindro frío, nivel de aceite sube | Prueba de retorno, temperaturas de escape | Desgaste de inyectores o retén de bomba de transferencia |
| Consumo alto tras reparar bomba o acoplamiento | Puesta a punto según fabricante | Puesta a punto no restaurada |
| El refrigerante nunca llega a 80 °C | Termómetro infrarrojo en manguito superior | Termostato abierto o sensor defectuoso |
| Consumo alto tras cambiar de proveedor | Muestra: densidad, agua, azufre | Calidad del combustible o mezcla de invierno |
| Olor a gasóleo, racores húmedos, sin charco | Línea de retorno y soldaduras del depósito | Fuga en el camino de retorno |

## Resuelva primero la seguridad, después persiga los porcentajes

Dos hallazgos detienen el diagnóstico de inmediato. Una fuga de combustible sobre un componente de escape caliente o cerca de él, y un depósito húmedo en una soldadura, son riesgo de incendio y deben tratarse antes de cualquier trabajo de eficiencia. Un motor con nivel de aceite creciente y dilución de gasóleo no debe hacer ciclos largos hasta probar los inyectores, porque el aceite diluido acelera el desgaste de cojinetes mucho más rápido de lo que cuesta el combustible.

Todo lo demás se recorre en el orden anterior, y la mayoría de los emplazamientos descubre que dos puntos — una carga que creció y un filtro de aire nunca sustituido según plan — explican todo el aumento. Un registro de una página con litros de llenado, horómetro, kWh y carga media convierte la queja del año siguiente en una comprobación de cinco minutos. La parte preventiva de esa rutina está en nuestra [lista mensual de mantenimiento](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/), y los fallos del lado del combustible que casi siempre empiezan con agua o aire en la línea se tratan en [agua en el gasóleo](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
