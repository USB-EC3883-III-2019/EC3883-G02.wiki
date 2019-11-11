
**Nota:** Para información acerca del motor empleado, el sensor infrarrojo o el sensor de ultrasonido, redirigirse a: [Bases Teóricas - Anteproyecto 1](https://github.com/USB-EC3883-III-2019/EC3883-G02/wiki/(A1)-II.-Bases-Te%C3%B3ricas)


## I. Emisor: Diodo LED IR

El Led infrarrojo (IR) funciona convirtiendo la corriente eléctrica en luz infrarroja; mientras que los detectores infrarrojos hacen lo opuesto al detectar luz infrarroja y convertirla en una corriente eléctrica. La corriente generada por un detector infrarrojo es una señal que indica que existe ese tipo de luz. Esto hace al infrarrojo una herramienta excelente para aplicaciones donde se requiere la luz, pero donde la luz visible podría ser una distracción o de otra forma no deseada. El uso de diodos infrarrojos emisores de luz, o LEDs, hace posibles a los sistemas de control remoto en varios proyectos. 

![Motor Paso a Paso](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/visual%20del%20solindar.png?raw=true)

**Figura 1:** Motor Paso a Paso.

El motor a utilizar en este proyecto es un motor unipolar, este tipo de motor cuenta con bobinas parees con un punto medio del cual están conectados los cables que se utilizan para gobernar el motor, estos se conectan a la fuente de alimentación normalmente, mientras que los extremos de las bobinas se conectan a tierra para cerrar el circuito en cada paso, dependiendo del tipo de motor las bobinas pueden ser independientes o no.

Por otra parte, el diagrama eléctrico del dispositivo lo tenemos a continuación:

![Diagrama Eléctrico](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/stepper_unipolar.png?raw=true)

**Figura 2:** Diagrama Eléctrico.