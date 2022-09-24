### Breve descripción del problema
Se debe crear un servidor y un cliente, la información que se va a trabajar serán imagenes en formato jpg, durante el envio de información al volver la imagen deberá tener un filtro aplicado a la imagen, así lo desee el usuario.

### Diagrama de Clases


### Descripción del funcionamiento del algoritmo de paginación


### Protocolo de comunicación entre cliente y servidor
El protocolo a utilizar para este proyecto es el protocolo de control de transmisión TCP/IP, el cual funciona mediante una conexión mutua entre cliente y servidor, a través de la red permite que se envíen y reciban flujos de datos de forma simultánea entre ambas partes. Lo que resulta en una comunicación ideal, pues se necesita que el flujo de información sea lo más inmediato posible.
Se opera mediante sockets, de acuerdo con  Crespo y Candelas (1998) cada segmento TCP contiene los números de puerto fuente y destino con el fin de identificar la aplicación emisora y la receptora. Estos dos valores, combinados con las direcciones IP fuente y destino, identifican cada conexión de forma única. La combinación de un número de puerto y una dirección IP se conoce como socket. Por tanto, el cuarteto compuesto por la dirección IP del Cliente, el número de puerto del Cliente, la dirección IP del Servidor y el número de puerto del Servidor; forma la pareja de sockets que identifican cada conexión TCP (p.57). Finalmente, se considera confiable, ya que en caso de pérdida de datos se detecta en el momento, permitiendo que la solución pueda realizarse más rápidamente. 

