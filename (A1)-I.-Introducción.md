
**Objetivo:** La realización de un _Solindar (Sonar/Lidar) 2D_, a través de una tarjeta de desarrollo de bajo costo y de alto rendimiento (*DEMOQE128*), y una interfaz amigable para el usuario realizada en el programa Processing. Como indica el nombre del proyecto, las señales provendrán de un sensor de ultrasonido y un sensor infrarrojo. 

## I.	Requerimientos técnicos, y especificaciones:

#### A.	Requerimientos técnicos:
  
* El proyecto consistirá en la fabricación de un SONAR LIDAR 2D 
* Rango de 30mm a 80mm (Determinados por el sensor infrarrojo)
* Resolución angular (dependerá del cono de emisión de ambos sensores y el paso del motor)
* Frecuencia de actualización más rápida permitida por el hardware.
* Deben obligatoriamente calcular los errores en las mediciones: cuantización, muestreo, tolerancia de los sensores. Indicar cómo se propagan los errores hacia la lectura final
* Protocolo de comunicaciones: Entre todos los grupos deben acordar un protocolo común para la transmisión de datos desde el microcontrolador a la PC. Grupos con proyectos similares deberán intercambiar datos.
* Modo con filtrado de datos incluido en microcontrolador
* Interfaz de usuario donde se pueda:
   1.	Seleccionar la vista SONAR / LIDAR / FUSIÓN en cualquier combinación. 
      
   2.	Saber la posición actual del sistema
      
   3.	Observar el mapa 2D
      
   4.	Guardar los datos en un log
      
       
#### B.	Equipos que se emplearán:
  
* Sensor ultrasónico de distancia.
* Sensor infrarrojo de distancia.
* Motor de pasos.
* Posición cero (opto-switch).
* Microcontrolador.
* Comunicación via bluetooth.
      
 
## II.	Propuesta: 

   A través de un motor _stepper _ que girará en un ángulo mayor o igual a 180º y menor o igual a 270°, esto debido a la restricción mecánica de los cables que alimentan el sistema, con los sensores colocados sobre este motor para tomar la medida mientras gira. Luego de esto, estos datos se procesarán por el _DEMOQE128_ y se enviarán por comunicación serial (siguiendo un protocolo para organizar los bits de la información), para ser interpretados y graficados. A continuación se presenta un diagrama del funcionamiento general del proyecto:

![Diagrama General](https://github.com/mhurtado12/EC3883-G02/blob/master/docs/Diagrama%20de%20bloques%20general.png?raw=true)

_*Figura 1.*_ Diagrama general de funcionamiento.

  