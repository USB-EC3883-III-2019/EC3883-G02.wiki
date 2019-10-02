
## I. Motor "Paso a Paso"

Es un dispositivo electromecánico que traduce una combinación de impulsos eléctricos a desplazamientos angulares. A continuación se muestra una imagen con el motor que se empleará, y los sensores colocados sobre este: 

![Motor Paso a Paso](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/visual%20del%20solindar.png?raw=true)

**Figura 1:** Motor Paso a Paso.

El motor a utilizar en este proyecto es un motor unipolar, este tipo de motor cuenta con bobinas parees con un punto medio del cual están conectados los cables que se utilizan para gobernar el motor, estos se conectan a la fuente de alimentación normalmente, mientras que los extremos de las bobinas se conectan a tierra para cerrar el circuito en cada paso, dependiendo del tipo de motor las bobinas pueden ser independientes o no.

Por otra parte, el diagrama eléctrico del dispositivo lo tenemos a continuación:

![Diagrama Eléctrico](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/stepper_unipolar.png?raw=true)

**Figura 2:** Diagrama Eléctrico.

Finalmente, la tabla de las posibles entradas de control para el motor sería:

![Tabla de Entradas](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/stepper_secuencia.png?raw=true)

**Figura 3:** Tabla de Entradas.

## II. Sensor Ultrasonido

Es un sensor que mide distancia a través de la emisión de una onda ultrasónica, y la recepción de la onda reflejada. A continuación se presentan dos diagramas de funcionamiento:

![Funcionamiento del Sensor Ultrasónico](http://www.techmake.com/media/wysiwyg/Tutoriales/HC-SR04/comofunciona.png)

**Figura 4:** Funcionamiento del Sensor Ultrasónico.


![Tiempos del Sensor Ultrasónico](http://www.superrobotica.com/Images/s320110c.GIF)

**Figura 5:** Diagrama de tiempos del Sensor Ultrasónico.

Este sensor funciona de la siguiente manera, se conecta al pin de trigger un pulso de mínimo 10useg y el sensor emite una onda acusica de 8 ciclos a 40KHz, a cuando la onda rebota en una superficie y regresa al receptor, el pin echo emite un pulso de un ancho proporcional a la distancia medida, si el pulso resultante es de 36ms el objeto esta fuera de rango.

## III. Sensor Infrarrojo

Es un dispositivo optoelectrónico capaz de medir la radiación electromagnética infrarroja de los cuerpos en su campo de visión. A continuación, se presentan dos diagramas de fucionamiento:

![Curva del Sensor Infrarrojo](http://zuff.info/images/GP2D12OutputPattern.gif)

**Figura 6:** Curva del Sensor Infrarrojo.

En la hoja de caracteristicas del fabricante del sensor sharp se indica que la curva caracteristica es exponencial, de esta manera 

![Tiempos del Sensor Infrarrojo](http://zuff.info/images/GP2D12FromDataSheet.jpg)

**Figura 7:** Tiempos del Sensor Infrarrojo.