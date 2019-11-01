
**Objetivo:** La realización de un _Solindar (Sonar/Lidar) 2D_, a través de una tarjeta de desarrollo de bajo costo y de alto rendimiento (*DEMOQE128*), y una interfaz amigable para el usuario realizada en el programa Processing. Como indica el nombre del proyecto, las señales provendrán de un sensor de ultrasonido y un sensor infrarrojo. 

## I.	Requerimientos técnicos, y especificaciones:

#### A.	Requerimientos técnicos:
  
* El proyecto consistirá en la fabricación de un SONAR LIDAR 2D 
* Rango de 30cm a 80cm (Determinados por el sensor infrarrojo)
* Resolución angular (dependerá del cono de emisión de ambos sensores y el paso del motor)
* Frecuencia de actualización más rápida permitida por el hardware.
* Deben obligatoriamente calcular los errores en las mediciones: cuantización, muestreo, tolerancia de los sensores. Indicar cómo se propagan los errores hacia la lectura final
* Protocolo de comunicaciones: Entre todos los grupos deben acordar un protocolo común para la transmisión de datos desde el microcontrolador a la PC. Grupos con proyectos similares deberán intercambiar datos.
* Modo con filtrado de datos incluido en microcontrolador
* Interfaz de usuario donde se pueda:
   1.	Seleccionar la vista SONAR / LIDAR / FUSIÓN / FILTRO en cualquier combinación. 
      
   2.	Saber la posición actual del sistema
      
   3.	Observar el mapa 2D
      
   4.	Guardar los datos en un log
      
       
#### B.	Equipos que se empleados:
  
* Sensor ultrasónico de distancia.
* Sensor infrarrojo de distancia.
* Motor de pasos.
* Microcontrolador.
      
 
## II.	Funcionamiento general: 

   Se emplea un motor _stepper_ que se coloca a girar un ángulo de 220º, recorridos en 64 medio pasos (0 - 63); con los sensores colocados sobre este motor para tomar la medida mientras gira. Los datos obtenidos por comunicación serial del sensor ultrasonido y el sensor infrarrojo se transforman a centímetros (por medio de una transformación lineal), y se pueden graficar de esta manera (se toman 10 muestras por paso, se grafica una de estas), se puede filtrar (se realiza un promedio de las 10 muestras), o se puede realizar una fusión de las dos señales (usando una fórmula estadística descrita en la siguiente sección). 
