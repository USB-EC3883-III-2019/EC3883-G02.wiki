
**Nota:** Para información acerca del motor empleado, el sensor infrarrojo o el sensor de ultrasonido, redirigirse a: [Bases Teóricas - Anteproyecto 1](https://github.com/USB-EC3883-III-2019/EC3883-G02/wiki/(A1)-II.-Bases-Te%C3%B3ricas)


## I. Emisor: Diodo LED IR

El Led infrarrojo (IR) funciona convirtiendo la corriente eléctrica en luz infrarroja; mientras que los detectores infrarrojos hacen lo opuesto al detectar luz infrarroja y convertirla en una corriente eléctrica. La corriente generada por un detector infrarrojo es una señal que indica que existe ese tipo de luz. Esto hace al infrarrojo una herramienta excelente para aplicaciones donde se requiere la luz, pero donde la luz visible podría ser una distracción o de otra forma no deseada. El uso de diodos infrarrojos emisores de luz, o LEDs, hace posibles a los sistemas de control remoto en varios proyectos. En la siguiente figura se puede observar el diodo:

![NTE30047](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/Diodo%20IR.png)

**Figura 1:** Diodo NTE30047.

## II. Receptor: TSOP1136

Los receptores de la serie TSOP11.. son receptores minimizados para el control remoto de sistemas infrarrojos. Contiene un diodo PIN y un pre-amplificador, con un paquete diseñado para actuar como un filtro de infrarrojo. La salida de-modulada puede ser decodificada directamente por un microprocesador. El que se empleará en este proyecto es el TSOP1136, el cual funciona a una frecuencia de 36kHz. Entre sus características, se encuentran:

 • Foto detector y pre-amplificador en un paquete

 • Filtro interno para la frecuencia PCM. 

 • Consumo de poder bajo. 

 • Alta inmunidad contra luz ambiental.

![Receptor TSOP1136](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/Receptor%20TSOP.png)

**Figura 2:** Receptor TSOP1136.

A continuación, se puede observar el circuito interno:

![Circuito interno del receptor TSOP1136](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/Circuito%20interno%20receptor.png)

**Figura 3:** Circuito interno del receptor TSOP1136.

Finalmente, en la siguiente figura se puede apreciar el funcionamiento de la onda de 36kHz para producir la salida requerida:

![Función de salida](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/funcion%20salida%20receptor.png)

**Figura 4:** Función de salida del receptor TSOP1136.