Dotamos de una **llave digital** a la puerta de la habitación.  


[Partimos de esta propuesta de trabajo]().  

¿Qué es una **llave digital**?  

Aunque se podrán construir de múltiples otras formas, podemos hacer una **llave digital** con un circuito lógico que, teniendo una combinación de entrada (o más de una, según se estime oportuno), nos dé una salida "ON".

Esto se puede hacer a partir de puertas lógicas, con circuitos integrados de la familia [74xx (TTL)](https://es.wikipedia.org/wiki/Serie_7400) ó [40xx (CMOS)](https://es.wikipedia.org/wiki/Serie_4000).  

Una clave única se puede conseguir a partir de una combinación de puertas AND.  
Por ejemplo, si tenemos cuatro pulsadores, una **clave** puede ser: primer pulsador, pulsado (1); segundo pulsador, sin pulsar (0); tercer pulsador, pulsado (1); cuarto pulsador, pulsado (1). Si agrupamos estos cuatro pulsadores formando un _nibble_, tendremos que las clave de apertura será 1011.  
Varias claves se pueden conseguir a partir de una combinación de puertas AND y puertas OR.