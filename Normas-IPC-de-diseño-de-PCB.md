# Características Eléctricas
Funciones eléctricas a tener en consideración:
* Resistencias de pull-up o pull-down para pines lógicos en desuso (para reducción de ruido).
* Añadir condensadores de desacople en ubicaciones en las que sea necesario.
* Separación de áreas por voltage, capacitancia, inductancia, entre otros.

Respecto a la última, es una buena práctica separar la tarjeta en áreas de alta, media y baja frecuencia, como se muestra en la siguiente imagen:

<img src="https://user-images.githubusercontent.com/42346349/165010593-6b71edb5-b15d-46cc-8ae8-05ce7c647e70.png" width="400">

* Todos los caminos que llevan señales digitales o análogas deben estar separados entre ellos, incluyendo conductores y planos de tierra.

* Los conductores de señal deben estar emparejados con sus buses respectivos de vuelta, o colocarse encima o debajo de estos. Por ejemplo, el camino de una fuente de 3.3 V debe estar cerca o encima/debajo del camino/plano de tierra de esta fuente. Si se usan diferentes caminos de retorno, deben estar lo más alejado posible uno del otro.

* La parte de alta frecuencia debe estar cerca del conector para minimizar la longitud del conductor. 

* Los condensadores de filtrado se ubican usualmente cerca de la fuente de potencia (pines vcc y gnd). Sin embargo, ningún elemento debe colocarse sobre las rutas de los conectores puestad en los bordes de la placa. 