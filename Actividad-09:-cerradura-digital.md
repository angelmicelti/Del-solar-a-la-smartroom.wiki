## ¿Cómo funciona una cerradura?
Habrás tenido muchas llaves en la mano, y las habrás usado sin darte cuenta de cuál es el principio de funcionamiento. No es excesivamente complejo: unos dientes y huecos se insertan en la cerradura y producen el desplazamiento de unos pequeños cilindros que, en la combinación adecuada, provocan la apertura de un pestillo y, posteriormente, de la puerta en cuestión.

## ¿Qué sería una "cerradura digital"?  
Cada saliente y cada hueco nos están proporcionando cierta información. Por ejemplo, en nuestra imagen, "saliente", "hueco", "saliente", "hueco", "saliente".  
Cada saliente o diente y cada hueco se pueden asimilar a un bit (información).


Parece lógico pensar que, a más dientes y más huecos, más difícil será abrir la puerta y, por tanto, más **seguridad**. En el ejemplo que tenemos, la llave tiene **cinco bits de seguridad**.  

Sí hiciéramos la llave más larga (con más bits), tendría un mayor nivel de seguridad. 

![Llave](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/llave.jpg "Llave con posibles bits")


Aunque se podrá construir de muchas otras formas, podríamos hacer una **cerradura digital** con un circuito lógico que, teniendo una combinación de entrada (o más de una, según se estime oportuno), nos dé una salida "ON" si la combinación que introducimos por los botones es la correcta, y "OFF" si no lo es.  

Una clave única se puede conseguir a partir de una combinación de puertas AND.  
Por ejemplo, si tenemos cuatro pulsadores, una **clave** puede ser: primer pulsador, pulsado (1); segundo pulsador, sin pulsar (0); tercer pulsador, pulsado (1); cuarto pulsador, pulsado (1). Si agrupamos estos cuatro pulsadores formando un _nibble_, tendremos que la **clave de apertura** será 1011.  

Lo vemos implementado en la siguiente figura:  

![Clave única con puertas AND](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/CerraduraNibble.gif)


Una clave doble se puede conseguir a partir de una combinación de puertas AND y puertas OR. Esto tiene sentido en un montaje como el que vamos a crear, porque podemos poner nuestra "llave digital" de dos formas (hacia arriba o hacia abajo).
Por ejemplo, si queremos que nuestra llave abra en las dos posiciones, tendrán que valer las claves "1011" y "1101". Para ello basta con montar un circuito como éste:
![Clave única con puertas AND](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/CerraduraNibbleDoble.gif)  

Todo el conjunto de puertas lógicas podría ser introducido en una "caja" opaca, a la que sólo llegaran cuatro cables (los que vienen de los pulsadores) y de la que saliera sólo uno (el que va al LED, que está simulando el estado de la cerradura). El resultado sería el siguiente:  

CLAVE ÚNICA:  

![Cerradura "opaca"](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/CerraduraNibbleCaja.gif)  

CLAVE DOBLE:  

![Cerradura doble "opaca"](https://github.com/angelmicelti/Del-solar-a-la-smartroom/blob/master/wiki/Tarea09/CerraduraNibbleCaja2.gif). 

La implementación de esto se realizará a partir de puertas lógicas, con circuitos integrados de la familia [74xx (TTL)](https://es.wikipedia.org/wiki/Serie_7400) ó [40xx (CMOS)](https://es.wikipedia.org/wiki/Serie_4000).  

También podríamos implementar esto con una FPGA como la [Icezum Alhambra](https://github.com/fpgawars/icezum/wiki) o la [Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki). Estos dispositivos nos permiten generar circuitos digitales fácilmente y modificarlos con un sencillo editor cómo es [IceStudio](https://github.com/fpgawars/icestudio). Además, podemos conectar directamente a ellos sensores y actuadores sin necesidad de drivers.  

## Manos a la obra

Implementa una **cerradura digital que tenga entre cuatro y ocho bits**, y que responda a **dos claves diferentes** que se podrían asignar, por ejemplo, a **dos usuarios distintos**.  

Construye tu circuito utilizando el simulador [Digital](https://github.com/hneemann/Digital).
