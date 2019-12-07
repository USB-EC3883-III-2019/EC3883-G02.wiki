Todo el software se realizó en el programa Processing. A continuación, se describirá la forma en que se realizó la interfaz que interactúa con el usuario, y la comunicación con el microcontrolador.

## I.	Interfaz gráfica: Modo Maestro

La interfaz gráfica se actualiza cada vez que recibe la información requerida, de la siguiente manera: 

![Selección de Modo](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/Torre%20-%20Interfaz/1.png)

**Figura 1:** Selección de Modo.

![Selección de Mensaje](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/Torre%20-%20Interfaz/2.png)

**Figura 2:** Selección de Mensaje.

![Selección del número de esclavos](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/Torre%20-%20Interfaz/3.png)

**Figura 3:** Selección del número de esclavos.

![Selección de la zona del maestro](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/Torre%20-%20Interfaz/4.png)

**Figura 4:** Selección de la zona del maestro.

![Selección de la zona del esclavo](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/Torre%20-%20Interfaz/5.png)

**Figura 5:** Selección de la zona del esclavo.



## II.  Interfaz gráfica: Modo Esclavo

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