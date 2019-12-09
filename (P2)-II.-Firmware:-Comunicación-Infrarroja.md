## I.	Funcionamiento del programa completo

   En el siguiente diagrama, se demuestra el funcionamiento general del código empleado para el funcionamiento del proyecto: 

![Máquina de estados](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/resultados/MAquina%20de%20estados%20principal%20(1).jpeg)

**Figura 1:** Máquina de estados del programa.
    
    En el diagrama, se observa que se realizó la lectura y el envío del mensaje en instancias separadas, debido a que se presentaban problemas por el eco debido a la naturaleza de este tipo de comunicación.


## II.	Funcionamiento de la comunicación infrarroja

   En el siguiente diagrama, se demuestra el funcionamiento general del código empleado para el funcionamiento de la comunicación infrarroja: 

![Lectura IR](https://github.com/USB-EC3883-III-2019/EC3883-G02/blob/master/docs/2da%20parte/resultados/Lectura%20IR.jpeg)

**Figura 2:** Lectura IR.
    
    En el diagrama, se observa que una vez que se encuentra el buffer lleno, se guardan los bytes y se comparan con distintas condiciones que permiten reducir las probabilidades de recibir el byte equivocado en aproximadamente el 50%. Estas condiciones toman en cuenta el valor mínimo que puede tomar cada byte, y el valor máximo.