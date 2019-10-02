## I.	Funcionamiento general del Proyecto
  
  #### A.	Motor "Paso a Paso": 
 
![Diagrama Básico Motor](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/dieagrama%20de%20flujo%20zero.png?raw=true)

**Figura 1:** Diagrama Básico Motor
  
   En la figura 1 podemos observar que el control del motor consistirá simplemente en mover este hasta que se llegue a la posición "cero" en su sistema coordenado.       

  #### B.  Sensor Ultrasónico: 

   El proceso de medición de distancia con el sensor consistirá en lo siguiente: 

![Medición del Sensor Ultrasónico](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/Distancia%20ultrasonido.png?raw=true)

**Figura 2:** Diagrama de Medición del Sensor Ultrasónico.

  #### C.  Sensor Infrarrojo: 

   El proceso de medición de distancia con el sensor consistirá en lo siguiente: 

![Medición del Sensor Infrarrojo](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/Distancia%20Sharp.png?raw=true)

**Figura 3:** Diagrama de Medición del Sensor Infrarrojo.

Por el _datasheet _del fabricante, sabemos que el sensor tiene una curva potencial de la forma:

![](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/sharp_ecuacion.png)

donde D es la distancia leída y X el valor de voltaje entregado por el sensor. Con tomar 2 valores de X con su correspondencia en D respectivamente se pueden despejar los valores de las constantes a y b mediante un sistema de ecuaciones.

Se comprueba con 5 medidas mas para hacer algún ajuste pertinente.

  #### D.  Comunicación Serial: 

   La comunicación Serial será la siguiente: 

![Trama de Comunicación](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/Trama%20de%20comunicacion.png?raw=true)

**Figura 4:** Trama de Comunicación.

  #### E.  Código Microcontrolador: 

   El funcionamiento del código del DEMOQE128 sería el siguiente: 

![Código DEMOQE128](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/Diagrama%20general%20programa%20demoque.png?raw=true)

**Figura 5:** Diagrama General DEMOQE128.