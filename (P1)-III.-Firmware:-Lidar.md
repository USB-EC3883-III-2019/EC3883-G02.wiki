## I.	Funcionamiento general del Lidar

De igual manera que en el caso del Sonar, el Lidar al encontrarse sobre el motor, cubre un angulo de 220º. La medición de distancia del sensor infrarrojo se basa en medir la radiación electromagnética infrarroja de los cuerpos en su campo de visión. 

Para la lectura del lidar se utilizó el conversor análogo-digital disponible en el DEMOQE, se configuraron dos canales y se conectó al PTA 1 por presentar menos ruido en la lectura y tener una ganancia interna la configuración se muestra en la figura siguiente:

![Configuración del PTA1](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/codewarrior/Lidar_config.PNG)

**Figura 2:** Configuración del PTA1.

Con la siguiente secuencia de comandos se realiza la lectura del lidar y se almacena en una variable de 16 bits

![Adquisición del Lidar.](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/codewarrior/Lidar_adquisicion.PNG)

**Figura 3:** Adquisición del Lidar.
