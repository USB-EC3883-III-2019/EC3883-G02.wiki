## I.	Funcionamiento general del Sonar

El motor, que realiza un total de 64 medios-pasos, permite cubrir un ángulo de 220º. Sobre este se encuentra ubicado el sensor de ultrasonido, el cual mide distancias a través de la emisión de una onda ultrasónica, y la recepción de la onda reflejada. A continuación se presentan dos diagramas de funcionamiento.

![Funcionamiento del Sensor Ultrasónico](http://www.techmake.com/media/wysiwyg/Tutoriales/HC-SR04/comofunciona.png)

**Figura 1:** Funcionamiento del Sensor Ultrasónico.

Este sensor funciona de la siguiente manera, se conecta al pin de trigger un pulso de mínimo 10useg y el sensor emite una onda acusica de 8 ciclos a 40KHz, a cuando la onda rebota en una superficie y regresa al receptor, el pin echo emite un pulso de un ancho proporcional a la distancia medida, si el pulso resultante es de 36ms el objeto esta fuera de rango.

Para ejecutarlo se implementó un componente de PWM para generar el pulso requerido para iniciar la medición, el componente PWM1 se configuró de la siguiente manera para obtener un valor de sonar cada 30 ms máximo: debido a que el PWM funciona como interrupción se ejecuta con un periodo constante sin importar las instancias del programa.

![Configuración del PWM](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/codewarrior/pwm_config.PNG?raw=true)

**Figura 2:** Configuración del PWM.

Para la medición de la distancia con el sonar, se implementó la interrupción capture, que consiste en un encapsulador de tiempo de eventos, en la figura se ve la configuración del mismo y se especifica que la interrupción se activa en ambos flancos de la señal cuadrada generada por el sonar producto de la medición.

![Configuración del Capture.](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/codewarrior/Capture_config.PNG?raw=true)

**Figura 3:** Configuración del Capture.

La figura siguiente muestra el código del capture que funciona de la siguiente manera: cuando el sonar emite el pulso cuadrado por el pin _echo_ se activa la la interrupción del capture y si fue un flanco de subida se realiza el _reset_ del contador y el programa principal continúa donde se detuvo, cuando se presenta un flanco de bajada se ingresa nuevamente a la interrupción y esta vez debido a que el valor del pin de captura está en bajo se confirma que se trata del flanco de bajada lo que implica la culminación del pulso, por lo que ingresa a la condición del _else_, donde se asigna a la variable _time_ el valor de tiempo entre el momento en que ocurre el flanco de subida y el de bajada. Con este valor se calculará la distancia medida por el sonar basados en las especificaciones provistas por el fabricante.

![Interrupción del Capture](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/codewarrior/capture_interrupcion.PNG?raw=true)

**Figura 4:** Interrupción del Capture.

En la figura siguiente se muestra el diagrama de flujo del funcionamiento de la interrupción cada vez que se ejecuta.

![Interrupción del Capture](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/codewarrior/capture_interrupcion.PNG?raw=true)

**Figura 4:** Interrupción del Capture.

En la figura siguiente se muestra el diagrama de flujo del funcionamiento de la interrupcion cada vez que se ejecuta.




## III. Sensor Infrarrojo

Es un dispositivo optoelectrónico capaz de medir la radiación electromagnética infrarroja de los cuerpos en su campo de visión. A continuación, se presentan dos diagramas de fucionamiento:

![Curva del Sensor Infrarrojo](http://zuff.info/images/GP2D12OutputPattern.gif)

**Figura 6:** Curva del Sensor Infrarrojo.

![Tiempos del Sensor Infrarrojo](http://zuff.info/images/GP2D12FromDataSheet.jpg)

**Figura 7:** Tiempos del Sensor Infrarrojo.