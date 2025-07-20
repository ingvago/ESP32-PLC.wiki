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

# Desarrollo en OpenPLC

Se emplea el lenguaje LADDER para replicar la rutina implementada en 
Arduino. Para ello se establece un sistema en base a temporizadores. 
Estos determinaran cuando se deben conmutar las salidas de forma tal 
que se cambie de conexión  estrella a delta y viceversa.

<img src="img/conexiones.png" width="500">

El sistema cuenta con dos temporizadores principales y dos auxiliares. 
Los temporizadores principales determinar la operación normal del sistema. 
Los temporizadores auxiliares su empleados cuando el usuario solicita el 
cambio de conexión. Es decir, por fuera del tiempo previamente 
programado. En la entrada de todos los temporizadores se cuenta con una 
lógica combinacional en base de contactos normalmente abiertos y 
cerrados. Estos determinar en que momento se debe accionar el 
respectivo temporizador.

<img src="img/conexiones-4.png" width="500">

Los temporizadores auxiliares cuentan con tiempos cortos. De esta 
forma, el sistema puede cambiar con respecto a la orden del 
usuario rápidamente.

<img src="img/conexiones-5.png" width="500">

La orden de cambio y parada son establecidas por dos botones, los 
cuales actúan como entrada del sistema. Para sostener la entrada 
se emplean dos enclavamientos diferentes.

<img src="img/conexiones-2.png" width="500">

<img src="img/conexiones-3.png" width="500">
