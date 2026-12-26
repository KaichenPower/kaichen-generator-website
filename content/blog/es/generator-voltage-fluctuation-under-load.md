---
title: "Generador diésel: la tensión oscila o cae bajo carga — un orden de diagnóstico práctico"
date: "2026-12-26"
excerpt: "Cuando la tensión de un generador diésel no es estable, casi siempre se culpa al regulador AVR, pero el AVR es solo una de siete causas posibles. Esta guía fija un orden de medición: los dos puntos correctos de medida, la «prueba de frecuencia», la rama del motor, la rama de excitación, la rama de carga y la forma de onda, con las tolerancias que deciden si el equipo tiene realmente una avería."
image: "/images/blog/generator-voltage-fluctuation.jpg"
---

![Grupo electrógeno diésel de tipo abierto con motor, alternador y armario de control sobre la bancada en un taller de montaje](/images/blog/generator-voltage-fluctuation.jpg)

La queja se repite cada semana con las mismas palabras, pero describe dos fallos distintos. A veces es movimiento: las lámparas del taller suben y bajan a lo largo del día, la aguja del voltímetro nunca se queda quieta y un registrador muestra una oscilación lenta entre 388 y 412 V en un equipo de 400 V. A veces es una caída: la tensión se mantiene exactamente en 400 V hasta que arranca un compresor o un equipo de soldadura, y entonces baja durante uno o dos segundos antes de recuperarse. La primera queja es un problema de regulación. La segunda suele ser un problema de carga o de reserva de excitación. Se confunden porque ambas se describen como «la tensión no es estable» y porque a ambas se responde a menudo cambiando el AVR.

Nosotros cambiamos menos AVR de lo que los clientes esperan. En los informes de posventa de equipos montados en nuestra fábrica de Yangzhou, la tensión inestable termina casi siempre en un borne de medida flojo, una escobilla desgastada, una línea de combustible que aspira aire, una fase sobrecargada o un cable que siempre fue demasiado fino para la distancia. Cambiar el AVR tapa el síntoma durante unos días cuando la causa real es un borne intermitente, y por eso la misma queja vuelve después de la siguiente temporada de lluvias.

Lo que sigue es el orden que usamos en obra, en la secuencia que elimina el mayor número de causas con el menor trabajo. Supone un equipo trifásico de 400/230 V y 50 Hz, pero la lógica vale para máquinas de 380 V, 415 V y 60 Hz.

## Cómo se comporta realmente un equipo sano

Antes de llamar avería a algo, conviene acordar las cifras que produce un equipo sano. Con un regulador de velocidad electrónico y un AVR en buen estado:

- **Régimen permanente con carga constante:** tensión de línea dentro de aproximadamente ±1–2 % del valor nominal, y holgadamente dentro del ±5 % que aceptan la mayoría de los contratos de suministro.
- **Frecuencia:** dentro de ±0,5 % del nominal, es decir 49,75–50,25 Hz en un equipo de 50 Hz. Un regulador mecánico puede admitir algo más ante un escalón de carga, pero debe estabilizarse en pocos segundos.
- **Caída momentánea en el arranque directo de un motor:** una bajada de aproximadamente 10–25 % de la tensión nominal, recuperada en uno o dos segundos. Una caída en ese rango es física normal, no un defecto.
- **Equilibrio entre fases:** tensiones de fase dentro de aproximadamente 1–2 % entre sí con corrientes de fase parecidas.

Si la planta no puede enunciar estos umbrales, la discusión sobre si el equipo está averiado nunca termina. Un registro de puesta en marcha con estas cuatro lecturas bajo una carga conocida vale más que cualquier opinión posterior.

## Paso 1 — Medir en dos puntos, no en uno

La tarde que más se pierde es la que se dedica a probar un generador que nunca fue el problema. Mida la tensión en los bornes del generador y otra vez en la carga, en el mismo momento y con la misma carga.

Si la tensión en bornes es estable y la de la carga cae, el generador regula correctamente y el fallo está en el transporte de energía: sección de cable frente a longitud, terminales insuficientes, conductores de aluminio sobre barras de cobre sin interfaz bimetálica, o una tirada larga con corriente alta donde una caída del dos o tres por ciento se convierte en un parpadeo visible. La caída en la línea de alimentación debe mantenerse por debajo de aproximadamente 3 % a plena carga, y por debajo de 5 % incluso en tiradas largas. Mida la caída, no la estime, y mídala con carga real en lugar de en vacío.

Si ambas lecturas se mueven juntas, el generador o su excitación están implicados, y se aplican los pasos siguientes.

## Paso 2 — La frecuencia divide el fallo en dos

Un instrumento que muestre tensión y frecuencia a la vez resuelve rápido la siguiente pregunta, y es la pregunta que decide si hay que llamar a un mecánico o a un electricista.

| Lo que muestra el instrumento | Dónde está casi siempre el fallo |
|---|---|
| Tensión y frecuencia se mueven juntas | Velocidad del motor: suministro de combustible, regulador, actuador |
| Frecuencia estable, tensión en movimiento | Excitación: AVR, escobillas, excitatriz, cableado de medida |
| La tensión cae solo en el instante de aplicar carga | Corriente de arranque, cable, reserva del alternador |
| Una fase baja y las otras dos estables | Reparto de carga, devanado o conexión de fase |
| Tensión alta en vacío y correcta con carga | Ajuste de medida o estatismo, a veces un AVR que falla |

La tensión y la frecuencia están ligadas a la velocidad del motor, así que si ambas oscilan, el alternador está informando fielmente de un problema de velocidad. Si la frecuencia está firme mientras el voltímetro deriva, el motor mantiene el régimen y al alternador simplemente no se le dice qué hacer.

## Paso 3 — La rama del motor: oscilación, aire y combustible

Un equipo que oscila con poca carga y se estabiliza al aumentar la carga suele estar aspirando aire en el sistema de combustible. Recorra el lado de aspiración: líneas de combustible, portafiltros previos, sellos de la bomba manual de cebado y la junta tórica de la cabeza del filtro que se reutilizó una vez de más. Un filtro parcialmente obstruido se comporta igual con caudal bajo y peor con caudal alto, así que compruebe ambos regímenes.

Más allá del combustible, revise el regulador. Un regulador electrónico con captador de velocidad sucio, varillaje del actuador flojo o ganancia demasiado alta oscila con poca carga y se suaviza a medida que la carga sube. En reguladores mecánicos, compruebe el juego del varillaje y el nivel de aceite en el cuerpo del regulador. En equipos en paralelo, un estatismo que nunca se igualó con las otras máquinas se manifiesta como un lento intercambio de tensión y frecuencia entre equipos que parece exactamente un problema de AVR hasta que se observa el reparto de carga.

## Paso 4 — La rama de excitación, por orden de probabilidad

Cuando la frecuencia es estable y la tensión no, la causa está en la cadena de excitación: cables de medida, AVR, escobillas, excitatriz, puente rectificador rotativo y, por último, los devanados.

**El cableado de medida** es donde encontramos más fallos que en ningún otro sitio. El AVR mide la salida del alternador en un par de conductores que a menudo van dentro de la caja de bornes, y un terminal mal engastado o un tornillo que lleva dos años caliente produce exactamente el síntoma que el cliente describe como «el AVR se ha estropeado»: horas estable, luego un escalón, luego estable otra vez. Revise los cables de medida en ambos extremos, compruebe que están en los bornes correctos para la tensión a la que está conectado el equipo y verifique la caída de tensión a lo largo del propio circuito de medida.

**El AVR** es el siguiente. Sus potenciómetros de estabilidad y estatismo sí fallan, y un potenciómetro que se ha desplazado hace que la tensión tarde en asentarse tras un cambio de carga. Sustituirlo por una unidad en buen estado es una prueba legítima, pero solo después de revisar el cableado de medida y las escobillas; de lo contrario, la unidad nueva heredará el mismo fallo.

**Las escobillas**, en alternadores con escobillas, son un consumible que se comporta como un fallo de regulación. Escobillas desgastadas hasta la mitad de su longitud original, un muelle que perdió tensión, un anillo colector con película irregular o una escobilla que no asienta en toda su cara producen una tensión correcta con una carga y errónea con otra. Observe los anillos con el equipo parado y las caras de las escobillas en busca de desprendimientos o de un brillo de espejo en un solo punto.

**La excitatriz y el puente rectificador rotativo** vienen después. Un diodo que falla en el rectificador rotativo suele mostrarse como una tensión baja y cada vez más inestable a medida que sube la carga, y se detecta probando los diodos, no cambiando el regulador.

**Los devanados** son lo último porque son lo menos probable y lo más caro de condenar. Un ensayo de resistencia de aislamiento con el equipo parado, comparado con el registro de puesta en marcha, indica si ha entrado humedad en la máquina. Un devanado que ha absorbido humedad tras una parada larga regula mal y puede perder por completo su magnetismo residual.

## Paso 5 — Ninguna tensión después de una parada larga

Este es un fallo distinto con el mismo nombre. Un alternador sin escobillas que ha estado parado meses puede perder su magnetismo residual y entonces no produce nada al arrancar el motor, haga lo que haga el AVR. Confirme que el equipo está a velocidad nominal, que el interruptor de salida está cerrado y que el AVR tiene alimentación; después cebe el campo según el procedimiento del fabricante del alternador. El cebado restaura el campo, pero si hay que repetirlo cada temporada, la tarea real es un procedimiento de secado y una revisión del aislamiento de la máquina, no otro cebado.

## Paso 6 — Tensión que solo cae cuando llega la carga

Un equipo que mantiene la tensión perfectamente en vacío y cae bajo carga, recuperándose al retirar la carga, está hablando de reserva y no de regulación.

Empiece por la carga. Un motor de arranque directo consume entre cinco y siete veces su corriente nominal durante una fracción de segundo, y un equipo dimensionado solo para la carga de régimen mostrará esa punta como una caída profunda. Arrancadores suaves, arranque estrella-triángulo y variadores de frecuencia reducen la punta y, con ella, la caída, y normalmente son más baratos que un alternador mayor.

Luego revise la línea, porque un cable que va justo con la corriente de régimen puede quedar muy por encima de sus límites durante un arranque. Después mire la máquina: un alternador cuyo tamaño se ajustó al límite de los kW del motor mantendrá la tensión con carga constante y tendrá dificultades en el arranque de motores, simplemente porque su potencia de cortocircuito y reactancia subtransitoria están dimensionadas para el régimen de trabajo. Un equipo con un alternador de bastidor mayor de lo que el motor estrictamente necesita arranca más suavemente con el mismo motor, y por eso algunos compradores especifican el bastidor del alternador por separado de la potencia del motor.

Por último, confirme la carga frente al régimen nominal. Un equipo de 400 V cargado por encima de su régimen principal cae porque se le pide más de lo que se vendió. Mida la corriente en las tres fases con pinza, sume los kW y compare con la placa de características, no con la cifra del pedido.

## Paso 7 — Forma de onda, armónicos y neutro

Las cargas modernas distorsionan la tensión sin que el equipo tenga avería. Variadores de frecuencia, rectificadores de SAI, drivers LED e inversores de soldadura toman corriente en impulsos cortos, y el aplanamiento resultante aparece en un instrumento corriente como una tensión que nunca llega del todo a su pico. Use un instrumento de verdadero valor eficaz y, si la onda está visiblemente distorsionada, trate la lectura como síntoma de la carga y no de la máquina.

En un sistema trifásico de cuatro hilos, las cargas electrónicas monofásicas pueden elevar la corriente de neutro por encima de lo que espera una comprobación superficial. Un neutro caliente, un borne decolorado o una tensión que difiere entre fases solo cuando funciona el equipo de oficina apuntan a la distribución y no a la generación. Reequilibre la carga monofásica entre fases antes de tocar el alternador.

## Una hoja de registro que termina la discusión

Cada una de estas ramas se cierra más fácilmente con datos tomados al mismo tiempo. La hoja que pedimos a los clientes tiene ocho líneas: fecha y horas de servicio; carga en kW y corriente por fase; tensión por fase en bornes; tensión al final de la carga; frecuencia; si la lectura se tomó en vacío, a carga parcial o a plena carga; temperatura ambiente; y cualquier reparación reciente. Dos conjuntos de lecturas, uno antes y otro después de un cambio, convierten una discusión de dos semanas en una sola visita.

## Reparar, ajustar o especificar de otra manera

El diagnóstico termina en una de tres respuestas. Es una avería, y se sustituye un borne, una escobilla, un filtro o un diodo. Es un ajuste, y la estabilidad del AVR, la ganancia del regulador o el estatismo se corrigen contra una carga resistiva de banco. O es una especificación que no corresponde al servicio, y la respuesta honesta es que la planta necesita un alternador de bastidor mayor, una línea de alimentación más corta o un arranque más suave, y no otro regulador.

Preferimos dar al cliente la tercera respuesta antes que venderle un cuarto AVR. Los equipos montados en nuestra fábrica de Yangzhou se entregan con un registro de tensión, frecuencia y carga tomado bajo una carga conocida, y ese registro es contra lo que se mide cualquier queja posterior. Si su equipo presenta un problema de tensión, envíenos la carga con la que aparece, las dos lecturas —bornes y final de carga— y la frecuencia en ese mismo momento; normalmente podemos decirle en qué rama de la secuencia hay que trabajar antes de que alguien viaje a la planta. [Get a Quote](/contact)
