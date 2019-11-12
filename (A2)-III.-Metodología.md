**Nota:** Para información acerca del motor empleado, el sensor infrarrojo o el sensor de ultrasonido, redirigirse a: [Metodología - Anteproyecto 1.](https://github.com/USB-EC3883-III-2019/EC3883-G02/wiki/(A1)-III.-Metodolog%C3%ADa)

## I.	Funcionamiento general del Proyecto
  
  #### A.  Emisor: Diodo LED IR 
 
   El circuito de protección para el emisor de la comunicación infrarroja es el siguiente:

![Circuito de protección del diodo IR.](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/Acondicionamiento%20diodo.png)

**Figura 1:** Circuito de protección del diodo IR.
  
  #### B.  Receptor: TSOP1136 

   El circuito de protección para el receptor de la comunicación infrarroja es el siguiente:

![Circuito de protección del receptor TSOP1136](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/Acondicionamiento%20receptor.png)

**Figura 2:** Circuito de protección del receptor TSOP1136.

  #### C.  Código del Microprocesador

   Se activará la recepción de datos por serial y para ello se configura el buffer de RX del componente serial asíncrono. Además, se planea activar una interrupción de buffer lleno para limpiar el mismo y así evitar que se pierda la comunicación. Adicionalmente, se planea hacer el programa con las siguientes funciones:

1.  Mover a cuadrante: una función que moverá el motor de forma rápida al cuadrante donde se ubica la torre.

2.  Mover paso a paso: esta función permitirá controlar con precisión de un paso el motor desde la interfaz de processing.

3.  Leer sensores: en esta función se leerán los dos sensores y se hará el filtrado y la fusión de los mismos.

4.  Mask: esta función hará el enmascarado para enviar la información al PC por puerto  serial, en esta función se agrega un byte adicional la información que se tenía para la primera parte de la materia, en la cual se enviará cuadrante actual y confirmaciones de acciones

Se tomarán del proyecto anterior los componentes con la misma configuración para leer el valor de los sensores, así como parte del entramado para ser enviado al PC.

Se utilizarán los siguientes pines para los componentes:

![Configuración de pines para los componentes](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/configuracion%20demoqe.png)

**Figura 3:** Configuración de pines para los componentes.

   #### D.  Código de Processing

   A continuación, se expresa en el siguiente diagrama el funcionamiento de la máquina de estados que se plantea realizar en Processing:

![Máquina de estados de las torres](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/maquina%20de%20estados%20torres.png)

**Figura 4:** Máquina de estados de las torres.