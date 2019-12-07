
**Objetivo:** La implementación de un modelo de comunicación entre torres por medio de infrarrojo. La dinámica entre las torres es de Maestro - Esclavo, y cada torre cuenta con una unidad receptora y una unidad emisora.  

## I.	Requerimientos técnicos, y especificaciones:

#### A.	Requerimientos técnicos:
  
El proyecto consistirá en la fabricación de una Torre de Comunicación Infrarroja. Los requerimientos generales son:

* Resolución angular (dependerá del cono de emisión de ambos sensores y el paso del motor)
* Frecuencia de actualización más rápida permitida por el hardware.
* Protocolo de comunicaciones: Entre todos los grupos deben acordar un protocolo común para la transmisión de datos desde el microcontrolador a microcontrolador. 
* Interfaz de usuario donde se pueda:

   1.	Seleccionar el modo Maestro / Esclavo.
      
   2.	Escoger el mensaje a enviar (un valor entre 0 y 255), si esta en modo Maestro.
      
   3.	Escoger el numero de torres por las que pasara el mensaje, si esta en modo Maestro (máximo 5 torres).

   4.   Escoger las zonas por las que pasar el mensaje, si esta en modo Maestro.

Debe contar un un modo Maestro y un modo Esclavo, en estos:

*Modo Maestro:*

* Escoger la cantidad de torres por las que debe pasar el mensaje (máximo 5 torres).
* Direcciones de las Torres.
* Recibir el mensaje de vuelta.
* Escoger el mensaje que se enviará.

*Modo Esclavo:*

* Escucha esperando el mensaje.
* Muestra el mensaje recibido.
* Reenvía a la torre correspondiente el mensaje de vuelta.

       
#### B.	Equipos que se emplearán:
  
* Sensor ultrasónico de distancia.
* Sensor infrarrojo de distancia.
* Motor de pasos.
* Posición cero (opto-switch).
* Microcontrolador.
* Emisor infrarrojo.
* Receptor infrarrojo (36kHz).
      
 
## II.	Propuesta: 

   A través de un motor _stepper_ que girará en un ángulo de 270°, el cual se dividirá en 6 zonas de 45º cada una. Se le debe indicar a la torre la zona en la que debe encontrar el receptor (fijo en el protoboard) de la siguiente torre, y esta enviará la señal con el emisor, el cual se encontrará sobre el motor. Este procedimiento se repite hasta que se finalice el envío y la recepción del mensaje. La siguiente figura demuestra un diagrama de cómo se verían las torres con sus zonas:

![Diagrama General](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/Torres.png)

_*Figura 1.*_ Diagrama general de las torres y sus zonas.

  En el ejemplo anterior, la zona por la que envía el maestro es la zona 3, el primer esclavo recibe en la zona 5, y manda en la zona 4, y el último recibe en la zona 1 y envía en la zona 3.