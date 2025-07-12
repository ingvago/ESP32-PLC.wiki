# Descripción del sistema 

Presenta tres categorías: entradas, unidad de procesamiento y salidas.
+ Entradas: hay tres tipos de entradas: 8 digitales, una analógica y dos entradas de alimentación. 
Las entradas digitales son enviadas a la unidad de procesamiento empleando opto-acopladores; con 
la finalidad de reducir ruido. Las entradas de alimentación tiene referencias eléctricas diferentes, 
esto con el fin de reducir ruido.
+ Unidad de procesamiento: compuesto por un SoC de Expressif llamado ESP32. Este procesa entradas 
digitales y envía salidas digitales. También tiene la capacidad de procesar señales analógicas.
+ Salidas: 8 digitales y una analógica. Las señales digitales son empleadas para conmutar el estado 
de un relé asociado.

<img src="img/tarjeta-sistema.jpg" width="800">

Además, el sistema cuenta con un conjunto de 5 LEDs. Estos son controlados por 5 de las salidas 
digitales del sistema. Esto sirven de indicadores para las diferentes rutinas implementadas en 
este sistema. Cada uno de los LEDs funciona con 120 Volts RMS y requieren 1 Watt de potencia.

<img src="img/contactores-protecciones.jpg" width="800">

Por otra parte el sistema posee dos contactores. Estos permiten el flujo de corriente AC a los 
indicadores anteriormente mencionados. Cada uno de ellos funciona con 110 Volts a 60 Hz.

<img src="img/semaforo-indicadores.jpg" width="800">

## Alimentación del sistema

### Fuentes DC
El sistema cuenta con dos fuentes de corriente directa, las cuales son denominadas como *Fuente DC 
No. 1* y *Fuente DC No.2*. Ambas fuentes son implementadas empleando fuentes reguladas de 12 Volts 
y 12 Watts. Las funciones de cada una son descritas a continuación:
* Fuente DC No.1: alimenta el sistema de conmutación y es empleada como nodo común para las 
establecer los valores lógicos de las entradas digitales.
* Fuente DC No.2: alimenta una etapa de regulación de tensión con salida de 5 Volts. La cual a 
su vez provee potencia al SoC ESP32.

<img src="img/fuentes-DC.jpg" width="800">

### Fuentes AC
El sistema cuenta con dos entradas de alimentación empleando corriente alterna. Dicha fuentes son 
denominadas *Fuente AC No. 1* y *Fuente Alterna No.2*.
* Fuente AC No. 1: Su función es proveer potencia a las cargas eléctricas que serán controladas 
por el sistema. Su implementación consisten en una clavija de dos contactos y un par de 
conductores calibre 14. Dichos conductores serán los nodos de fase y neutro para las cargas que 
sean controladas por el sistema. La clavija debe ir conectada a un toma-corriente que brinde una 
tensión regulada de 120 Volts RMS.
* Fuente AC No. 2: Su función es alimentar dos contactores. Esta conformada por una clavija 
y un par de conductores calibre 14. Esta clavija debe ir conectada a un toma-corriente que 
brinde tensión regulada 120 Volts RMS. 

<img src="img/fuente-AC.jpg" width="800">

## Entradas del sistema
El sistema cuenta con dos entradas lógicas y dos entradas de alimentación. Las entradas de 
alimentación reciben la potencia provista por ambas fuentes DC. Por otra parte, las entradas 
lógicas son provistas por un nodo común entre la *Fuente DC No.1*. Esta señal es modulada 
a través de botones.
* Entradas de alimentación: son conectadas por medio de un interruptor, el cual cuenta con 
dos contactos normalmente abiertos. De esta manera el sistema puede ser encendido y apagado 
de forma conveniente por el usuario.
* Entradas lógicas: por diseño el sistema posee 8 entradas lógicas, sin embargo solo se han 
implementado dos. Dichas entradas son moduladas a través de un botón (uno por entrada),el 
cual es un contacto normalmente abierto. El sistema procesa las entradas digitales empleando 
una resistencia *pull up*. Esto implica que la lógica del sistema esta verificando o *buscando* 
ceros lógicos.

<img src="img/control.jpg" width="800">

### Entrada analógica
Este sistema cuenta por diseño una entrada analógica. Sin embargo, no ha sido implementada aun.

## Salidas del sistema
Este sistema cuenta con 7 salidas digitales, las cuales son empleadas para conmutar un relé; el cual 
esta asociado por cada salida. Esta salidas se pueden organizar como:
* Indicadores [0-4]: estas salidas conmutan el estado de un grupo de 5 LEDs, los cuales funcionan como 
indicadores o señales para las diferentes rutinas implementadas sobre el sistema.
* Seguridad [5-6]: estas salidas conmutan el estado de los contactores presentes en el sistema. Estos 
permiten e interrumpen la alimentación de los indicadores anteriormente nombrados.

Cabe resaltar que, por diseño, el sistema tiene 8 salidas digitales. Sin embargo, solo se han 
implementado 7 de ellas.

### Salida analógica
Este sistema cuenta por diseño una salida analógica. Sin embargo, no ha sido implementada aun.
