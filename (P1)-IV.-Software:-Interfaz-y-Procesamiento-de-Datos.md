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

Esta función consiste únicamente en formar las figuras correspondientes a los botones. Para que estos funcionaran, se creó la función _boolean boton{}_, y se empleó el _void mousePressed{}_ para obtener una variable que cambie de valor dependiendo de dónde se "presionó" el _mouse_. A continuación, se muestra el código correspondiente:

![Código para los botones](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/botones%20processing.png)

**Figura 2:** Código para los botones.