Todo el software se realizó en el programa Processing. A continuación, se describirá la forma en que se realizaron la interfaz, el proceso de graficar los datos, el filtro, y la fusión.

## I.	Interfaz gráfica

La interfaz gráfica se encuentra compuesta por los siguientes elementos: el dibujo del radar, el texto, y los botones.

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

  

Este sensor funciona de la siguiente manera, se conecta al pin de trigger un pulso de mínimo 10useg y el sensor emite una onda acusica de 8 ciclos a 40KHz, a cuando la onda rebota en una superficie y regresa al receptor, el pin echo emite un pulso de un ancho proporcional a la distancia medida, si el pulso resultante es de 36ms el objeto esta fuera de rango.

Para ejecutarlo se implementó un componente de PWM para generar el pulso requerido para iniciar la medición, el componente PWM1 se configuró de la siguiente manera para obtener un valor de sonar cada 30 ms máximo: debido a que el PWM funciona como interrupción se ejecuta con un periodo constante sin importar las instancias del programa.

![Configuración del PWM](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/codewarrior/pwm_config.PNG?raw=true)

**Figura 2:** Configuración del PWM.