# Problemáticas en OpenPLC

Al emplear el software *OpenPLC*, fue imposible concretar las soluciones diseñadas. Esto se debe a error en 
la forma que dicho programa ordena y etiqueta los pines del SoC ESP32. A pesar de configura los mismos pines 
de digitales para entradas y salidas, además de emplear la documentación provista por *OpenPLC*, el 
sistema no se comportaba de forma esperada.

En primera instancia, los pines de entrada nunca funcionaron. Ninguna señal de entrada fue procesada por las 
diferentes rutinas en LADDER.

En segunda instancia, los pines de salida no eran asignados correctamente. Los únicos pines que presentaban 
un comportamiento consistente eran los pines 2 y 4. Estos fueron empleados para la rutina de conexiones 
delta y estrella. En el caso del semáforo, se logro establecer la secuencia correctamente a excepción de 
la luz verde para vehículos y la luz verde para peatones. Cuando la luz verde para peatones debía ser 
encendida, se encendía la luz verde para vehículos. La luz verde para peatones nunca encendió. En un intento 
por corregir el programa se intercambio las etiquetas entre ambas luces verde. El resultado fue que ninguna 
luz verde encendió. Es decir, el sistema empeoro.

<img src="img/semaforo-v2-1.png" width="500">

Con el fin de verificar la lógica LADDER se empleo la simulación provista por *OpenPLC*. Los resultado 
demuestran que no hay errores lógicos. Esto se puede verificar con los archivos presentes en este 
repositorio. Además, se diseño otra rutina de semáforo, con una lógica diferente. La simulación valido 
la lógica empleada. Sin embargo, los resultados prácticos fueron peores. En la primera versión del 
semáforo se tenia, al menos, el funcionamiento de las luces rojas y la amarilla. En la segunda versión del 
sistema se encendían completamente diferentes a las previstas. Esto a pesar de emplear el mismo orden de los 
pines de salida y la misma configuración de etiquetas en *OpenPLC*.

Con las pruebas anteriores, se puede confirmar un error en el orden y etiquetas de los pines por parte del 
software *OpenPLC*. Este problema es imposible de corregir por medio de asignaciones de etiquetas, puesto 
que su comportamiento es inconsistente.
