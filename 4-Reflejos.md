# Rutina: Reflejos (arduino)

Esta rutina funciona como un juego con dos participantes.
Consiste en presionar uno de los dos botones los 
mas pronto posible, cuando el sistema indica el la 
largada o inicio. El primero en pulsar el botón es el 
ganador.

## Funcionamiento

### Ciclo Principal
1. Se informa al usuario que debe oprimir el botón 
verde para iniciar la actividad.
2. Se empieza a encender uno a uno los primeros dos 
LEDs.
3. Se determina un tiempo aleatorio entre uno y cinco 
segundos.
4. Se habilitan dos interrupciones, una para cada 
jugador. Estas detectaran el primero en actuar en el 
momento de la partida.
5. Se enciende el tercer y ultimo LED, luego que el 
tiempo aleatorio se ha cumplido.
6. Por medio de las variables de interrupción se 
determina el ganador.
7. Se espera cinco segundos para reiniciar el ciclo 
principal.

### Interrupciones
El sistema presenta 3 interrupciones. La primera 
determina el inicio de la actividad. La segunda 
determina el estado del jugador representado por el 
botón verde. La tercera determina el estado del 
jugador representado por el botón rojo.

+ `cverde()`: determina el momento que el jugador verde
actua.
+ `crojo()`: determinar el momento que el jugador rojo 
actua.
+ `begin()`: determina el momento que la actividad 
empieza.

## [Ver una demostración](https://youtube.com/shorts/ZFOjKiI9lhg)

# Desarrollo en OpenPLC

Esta rutina no es posible realizar empleando LADDER u 
otro estándar de programación en PLC. Esto se debe la 
inexistencia de funciones aleatorias o pseudo-aleatorias. 
Particularmente una función que retorne un valor aleatorio 
empleando un intervalo definido de posibles valores. Una 
alternativa puede ser el uso de entradas analógicas. Sin 
embargo, el sistema en su estado actual no ha implementado 
entradas digitales.
