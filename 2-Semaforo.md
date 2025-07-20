# Rutina: Semáforo (arduino)

En esta rutina el sistema funciona de forma semejante a 
un semáforo. Se lleva a cabo una secuencia de luces 
de encendido y apagado, de forma que se indica vía 
libre para los peatones por un tiempo determinado. Luego, 
se da vía libre para los vehículos por un tiempo 
determinado. El usuario puede parar el funcionamiento 
del semáforo completamente, interrumpiendo la 
alimentación de los LEDs y rompiendo la secuencia. De 
forma similar el usuario también puede pedir un cambio 
en la secuencia, dando vía a los peatones por encima 
de la vía a los vehículos.

## Funcionamiento

### Ciclo Principal

1. Se establecen ceros en todas las salidas.
    1. Se habilita una interrupción para la parada 
    de emergencia.
2. Se empieza un ciclo intermitente. Se enciende 
y apagan dos LEDs durante un tiempo determinado.
    1. Se encienden los contactores.
3. La secuencia del semáforo entra en funcionamiento.
    1. Durante la secuencia que da vía libre a los 
    vehículos, se habilita una interrupción para el 
    usuario. Esta dará vía al peatón, en caso de usarse
4. Se repite la secuencia desde el numeral 3.
    1. Si se presenta parada de emergencia, se 
    entra en un bucle hasta nueva orden del usuario.
    2. Se habilita una interrupción para romper la 
    parada de emergencia.
    3. Se repite el ciclo hasta desde el numeral 1.1.

### Interrupciones

El sistema cuenta con dos interrupciones. Una para la 
parada de emergencia y otra para la solicitud de vía 
libre para peatones. La primera esta asociada con el 
botón verde (entrada digital no. 7), mientras la 
segunda esta asociada al botón rojo (entrada digital 
no. 0). Estas interrupciones emplean tres funciones 
para cumplir sus tareas:

+ `peaton()`: determina la solicitud de un peatón para 
cruzar la calle. Pide cambio de secuencia.
+ `interr()`: determina parada del sistema. Pide romper 
todos los ciclos y quedar atrapado en un bucle hasta 
nueva orden. Todas las salidas son ceros lógicos.
+ `siga()`: determina el fin de la parada de emergencia. 
Se reinicia el ciclo principal.

## [Ver una desmostración](https://youtube.com/shorts/jbv3Lwuf5VY)

# Desarrollo en OpenPLC

Se emplea el LADDER para desarrollar una rutina similar 
al semáforo expuesto anteriormente. Primero es establece 
una table de verdad. Esta esta en función de varios 
temporizadores. Esta tabla de verdad cambia el estado del 
semáforo cada vez que un temporizador se enciende. Para 
completar la secuencia inicial se deben encender 3 
temporizadores.

<img src="img/semaforo-v3-1.png" width="500">

Para establecer un orden de parada, se introduce un contacto 
normalmente cerrado. Este esta en función de un botón, el 
cual actúa como entrada. Para sostener la orden proveniente 
del botón se emplea un enclavamiento.

<img src="img/semaforo-v3-2.png" width="500">

Con un enclavamiento similar, se determina la orden para cambiar 
el semáforo, de sus estado de vía libre para vehículos a su estado 
de vía libre peatones. Al recibir la orden de cambio se emplea un 
temporizador auxiliar con un tiempo menor al establecido en el 
ciclo principal; orden de magnitud menor. Este temporizador 
remplaza al temporizador responsable de conmutar el estado 
del semáforo. Al contar con un tiempo de espera menor que todos los 
otros, da la percepción que el sistema actúa al momento de 
presionar el botón.

<img src="img/semaforo-v3-3.png" width="500">

El semáforo continua su trabajo en forma de ciclo infinito empleando 
un temporizador adicional, el cual se encarga de reiniciar todos los 
temporizadores incluido él mismo.
