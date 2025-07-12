# ESP32 - PLC

# Descripción del sistema 

## Alimentación del sistema

### Fuentes DC
El sistema cuenta con dos fuentes de corriente directa, las cuales son denominadas como *Fuente DC 
No. 1* y *Fuente DC No.2*. Ambas fuentes son implementadas empleando fuentes reguladas de 12 Volts 
y 12 Watts. Las funciones de cada una son descritas a continuación:
    * Fuente DC No.1: alimenta el sistema de conmutación y es empleada como nodo común para las 
      establecer los valores lógicos de las entradas digitales.
    * Fuente DC No.2: alimenta una etapa de regulación de tensión con salida de 5 Volts. La cual a 
      su vez provee potencia al SoC ESP32.

### Fuentes AC
El sistema cuenta con dos entradas de alimentación empleando corriente alterna. Dicha fuentes son 
denominadas *Fuente AC No. 1* y *Fuente Alterna No.2*.
    * Fuente AC No. 1: Su función es proveer potencia a las cargas eléctricas que serán 
      controladas por el sistema. Su implementación consisten en una clavija de dos 
      contactos y un par de conductores calibre 14. Dichos conductores serán los nodos de fase 
      y neutro para las cargas que sean controladas por el sistema. 
      La clavija debe ir conectada a un toma-corriente que brinde una tensión regulada de 
      120 Volts RMS.
    * Fuente AC No. 2: Su función es alimentar dos contactores. Esta conformada por una clavija 
      y un par de conductores calibre 14. Esta clavija debe ir conectada a un toma-corriente que 
      brinde tensión regulada 120 Volts RMS. 

## Entradas del sistema
El sistema cuenta con dos entradas lógicas y dos entradas de alimentación. Las entradas de 
alimentación reciben la potencia provista por ambas fuentes DC. Por otra parte, las entradas 
lógicas son provistas por un nodo común entre la *Fuente DC No.1*. Esta señal es modulada 
a través de botones.
    * Entradas de alimentación: son conectadas por medio de un interruptor, el cual cuenta con 
      dos contactos normalmente abiertos. De esta manera el sistema puede ser encendido y 
      apagado de forma conveniente por el usuario.
    * Entradas lógicas: por diseño el sistema posee 8 entradas lógicas, sin embargo solo se 
      han implementado dos. Dichas entradas son moduladas a través de un botón (uno por entrada), 
      el cual es un contacto normalmente abierto. El sistema procesa las entradas digitales 
      empleando una resistencia *pull up*. Esto implica que la lógica del sistema esta 
      verificando o *buscando* ceros lógicos.

### Entrada analógica
Este sistema cuenta por diseño una salida analógica. Sin embargo, no ha sido implementada aun. Esto 
se debe a la necesidad de un DAC (Digital Analog Converter), el cual no se ha adquirido todavía.

## Salidas digitales 

### Salida analógica

