## I. Resultados

### i. Sonar

El sonar en general presentó una considerable estabilidad y buen comportamiento. Representado por el color blanco, a continuación se presenta el resultado del sonar sin la aplicación del filtro:

![Gráfica del Sonar sin filtro](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/resultados/sonar.PNG)

**Figura 1:** Gráfica del Sonar sin filtro.

Con el filtro, el resultado es el siguiente:

![Gráfica del Sonar con filtro](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/resultados/sonar_filtro.PNG)

**Figura 2:** Gráfica del Sonar con filtro.

Como se puede observar, el sonar efectivamente presenta una gran estabilidad, y el filtro suaviza los cambios repentinos en el mapa que se forma.

### ii. Lidar

El lidar es considerablemente menos estable que el sonar, dado que la naturaleza de la medida permite que se introduzca ruido a la lectura. Representado por el color azul, a continuación se presentan los resultados del lidar sin filtro, y con filtro:

![Gráfica del Lidar sin filtro](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/resultados/lidar.PNG)

**Figura 3:** Gráfica del Lidar sin filtro.

![Gráfica del Lidar con filtro](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/resultados/lidar_filtro.PNG)

**Figura 4:** Gráfica del Lidar con filtro.

De las figuras, se puede observar que el lidar sin el filtro presenta lecturas dispersas en lo que parece ser (a primera vista) una superficie equidistante a varios grados de la perspectiva del motor. Con el filtro activo, esta lectura se estabiliza considerablemente, permitiendo observar la superficie con mejor estabilidad.

### iii. Fusión

La fusión permite visualizar en el Solindar, una distancia que no se mide directamente, si no que se calcula estadísticamente con los valores medidos por el sonar y el lidar. Representado por el color morado, a continuación se presentan los resultados de la fusión sin filtro, y con filtro:

![Gráfica de la Fusión sin filtro](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/resultados/fusion.PNG)

**Figura 5:** Gráfica de la Fusión sin filtro.

![Gráfica de la Fusión con filtro](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/resultados/fusion_filtro.PNG)

**Figura 6:** Gráfica de la Fusión con filtro.

En las figuras, podemos observar que la aplicación del filtro permite ver la línea (que se forma con la medición de la distancia) suavizada, pues los valores que se encuentran evidentemente equidistantes a los sensores en distintos grados del Solindar se pueden ver como una línea que se forma uniformemente, permitiendo mayor estabilidad.

### iv. Sonar, Lidar y Fusión con Filtro

Al graficar ambas mediciones con el filtro activo, y la fusión de ambas; obtenemos la siguiente figura: 

![Gráfica del Sonar, Lidar y Fusión con filtro](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/resultados/todos.PNG)

**Figura 7:** Gráfica del Sonar, Lidar y Fusión con filtro.

La gráfica de todas las opciones encendidas se realizó con distintos tipos de objetos, para obtener diferentes casos en el mismo barrido del motor paso a paso. En la figura anterior se evidencia que para ciertos objetos, ambas mediciones concuerdan con la distancia a estos; mientras que en otros casos, estas difieren en gran medida, por lo que la fusión se encuentra en algún punto entre estas, ofreciendo una distancia aproximada al objeto.

## II. Conclusiones

La discrepancia entre ambos sensores permite cuestionarse con mayor cuidado en qué caso es mejor usar qué sensor. Existen aplicaciones para las que un sensor infrarrojo no es de ninguna utilidad, y viceversa. Además, es importante tomar en cuenta el rango de apertura que ofrece cada uno, dado que esta diferencia implica que (por ejemplo), las esquinas son mejor detectadas por los sensores infrarrojos. Por otra parte, los sensores de ultrasonido ofrecen una mejor sensibilidad.

Ambos sensores se desempeñaron de manera aceptable (considerando el tiempo que ambos llevan de uso), con el sensor ultrasónico siendo en general más estable. Y a pesar que el motor presentaba considerables vibraciones, estas no parecían influir en las medidas tomadas por los sensores.

El DEMOQE funcionó perfectamente para la aplicación, permitiendo una lectura rápida y precisa de los canales conectados. 

En general, fue un proyecto interesante que sirvió como aprendizaje considerable en el manejo de sensores, las lecturas que se pueden esperar de estos, y las discrepancias que pueden presentar basándose en distintos factores que alteran la medida.