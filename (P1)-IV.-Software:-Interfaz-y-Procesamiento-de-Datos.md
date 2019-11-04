Todo el software se realizó en el programa Processing. A continuación, se describirá la forma en que se realizaron la interfaz, el proceso de graficar los datos, el filtro, y la fusión.

## I.	Interfaz gráfica

La interfaz gráfica se encuentra compuesta por los siguientes elementos: el dibujo del radar, el texto, y los botones; como se puede observar en la siguiente figura:

![Interfaz gráfica](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/interfaz.png)

**Figura 1:** Interfaz gráfica.

En el caso del dibujo del radar, se creó el "_void_" _drawRadar_, que comienza verificando el valor de la posición (el paso en el cual se encuentra el motor) para así determinar si se debe limpiar la pantalla o no:

 ` if(0 < posicion && posicion < 63){
    noFill();
  } `

Luego de esto, procede a dibujar los arcos correspondientes a la distancia a la cual se encuentra el objeto, con la siguiente función:  

  `arc(0,0,(width-width*0.0625),(width-width*0.0625),5*PI/6,13*PI/6);`

Esta función se repite el número de veces que sea necesario. Luego, se proceden a dibujar las líneas correspondientes al ángulo al cual está apuntando el motor.

  `line(0,0,(-width/2)*cos(radians(-30)),(-width/2)*sin(radians(-30)));`
 
Esta nuevamente se repite cuantas veces sea necesario. Finalmente, se hace el llamado a la función creada para dibujar los botones:
 
 ` botnuevo(310, 580, 60, 25, "Sonar");`

Esta función consiste únicamente en formar las figuras correspondientes a los botones. Para que estos funcionaran, se creó la función _boolean boton(){}_, y se empleó el _void mousePressed(){}_ para obtener una variable que cambie de valor dependiendo de dónde se "presionó" el _mouse_. A continuación, se muestra el código correspondiente:

![Código para los botones](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/botones%20processing.png)

**Figura 2:** Código para los botones.

## II.	Procesamiento de Datos

El proceso general para graficar las distancias medidas por el sonar y el lidar es el siguiente: 

![Proceso para graficar](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/diagrama%20de%20graficar.png)

**Figura 3:** Proceso para graficar.

La adquisición de los datos se realiza con la función _"void serialEvent(){}"_ la cual funciona como una interrupción que se activa cada vez que entra un byte por el puerto serial.

En el arreglo de los datos, además de determinar el valor que entra por serial, se determina la distancia que dicho valor implica. Esto se determina gracias a que se realizó una caracterización de la curva de cada sensor, con las formulas siendo en el caso del sonar, y del lidar respectivamente:

`dsonar[i] = 0.517*sonar[i]+2.34;`

`dlidar[i] = 73.5*exp(-0.0011*lidar[i]);`

Luego de esto, el programa verifica que botón se encuentra activo (si el sonar, el lidar, o la fusión de ambos), e independientemente de cuál lo está, entra en el _filtrar()_.

Una vez en la función "filtrar", se verifica si este se encuentra activo o no. Si no lo está, guarda un valor del vector de muestras tomado en el arreglo en una variable que más tarde se graficará; y si lo está, se realiza un promedio sencillo, sumando los valores presentes en el vector de muestras, y dividiéndolo entre el número de muestras.

Finalmente, luego de realizar la operación requerida, se procede a graficar la variable guardada en filtro. La función para graficar el sonar, por ejemplo, está estructurada de la siguiente manera:

![Función para graficar el Sonar](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/drawsonar.png)

**Figura 4:** Función para graficar el Sonar.

Finalmente, para realizar la fusión de los datos obtenidos por el sensor, se implementó la siguiente ecuación: 

![Formula para la fusión](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/formula%20de%20fusion.png)

**Figura 5:** Fórmula para la fusión.

Donde la tercera varianza se calcula de la siguiente manera:

![Formula para la tercera varianza](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/formula%20de%20la%20varianza%203.png)

**Figura 6:** Fórmula para la tercera varianza.

De manera que la fórmula empleada en el código es:

`dffus = 6690.57603 * ((0.000074403264 * dfsonar)+(0.000075060697*dflidar));`