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

![Información Escogida](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/Torre%20-%20Interfaz/6.png)

**Figura 6:** Información escogida, y espera de mensaje recibido.


## II.  Interfaz gráfica: Modo Esclavo

   Una vez que se escoge el modo esclavo en la pantalla que se muestra incialmente (figura 1), aparece el siguiente mensaje en la pantalla:

![Escuchando](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/Torre%20-%20Interfaz/7.png)

**Figura 7:** Modo esclavo escuchando.

## III.  Funcionamiento general

   Un diagrama que explica el funcionamiento general del programa es el siguiente:

![Funcionamiento general](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/maquina%20de%20estados%20torres.png)

**Figura 7:** Diagrama del funcionamiento general.

## IV.  Comunicación con el Microcontrolador

   La trama que se envía desde Processing hasta el microcontrolador es la siguiente:

![Comuncación con Microprocesador](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/Torre%20-%20Interfaz/8.PNG)

**Figura 8:** Comunicación con Microprocesador.

   Mientras la trama que envía el microcontrolador por infrarrojo es la siguiente:

![Comuncación con Microprocesador](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/Torre%20-%20Interfaz/9.PNG.jpg)

**Figura 9:** Comunicación por Infrarrojo.

   Como se puede observar, la trama que se envía por Processing incluye un aviso al micro que le indica a este el modo en que se encuentra, y además, se le indica en caso de ser maestro, la posición a la que se debe mover este para comenzar a enviar el mensaje.


