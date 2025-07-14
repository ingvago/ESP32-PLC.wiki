# Rutina: Conexiones (arduino)

Esta rutina tiene como objetivo conmutar el estado 
del los contactores. Esto para simular el cambio de 
una conexión estrella a una conexión delta y 
viceversa. El cambio de estado de los contactores se 
hace de forma rutinaria, de acuerdo a un tiempo 
determinado. El usuario puede solicitar el cambio 
antes del tiempo establecido a través del botón 
verde. El sistema también cuenta con una parada de 
emergencia, la cual apaga todas las salidas y deja 
el sistema en un bucle hasta nueva orden. Esta 
parada es solicitada empleando el botón rojo.


## Funcionamiento

### Ciclo Principal
1. Todas las salidas son apagadas.
2. Se notifica el inicio del sistema. El sistema 
enciende el contactor correspondiente a la conexión 
delta.
    1. Se habilita la interrupción de parada.
3. Se habilita la interrupción de cambio.
4. Se apaga el contactar anterior y se enciende el 
correspondiente a la conexión estrella.
5. Se habilita nuevamente la interrupción de cambio.
6. Se apaga el contactar anterior y se enciende el 
correspondiente a la conexión delta.
7. Se repite el ciclo desde el numeral 2.1.
    1. En caso de parada, se inicia un bucle que 
    solamente sera roto con la solicitud del usuario.
    2. Se habilita una interrupción para romper la 
    parada. De hacerlo, se repite el ciclo desde el 
    numeral 2.


### Interrupciones

El sistema presenta dos interrupciones. La primera 
determina el cambio solicitado por el usuario. Ya sea 
un cambio de conexión o el termino de una secuencia de 
parada. La segunda interrupción determina una parada 
solicitada por el usuario. La solicitud de cambio es 
asociada al botón verde (entrada digital no. 7). La 
interrupción de parada esta asignada al botón rojo 
(entrada digital no. 0). La funciones asociadas a las 
interrupciones son las siguientes.

+ `change()`: determina una solicitud del usuario para 
cambiar la conexión o para romper el ciclo de parada.
+ `parada()`: determina una solicitud de parada. Se 
rompen todos los ciclos y se inicia un bucle con 
las salidas en ceros.

## [Ver una demostración](https://www.youtube.com/shorts/ghtQTj0g0_4)
