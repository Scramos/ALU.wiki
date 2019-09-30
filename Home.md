# **ALU**
# Introducción:
Se desarrolló una ALU que cuenta con los siguientes módulos: sumador, complemento, comparador de dos números, corrimiento a la izquierda, corrimiento a la derecha, load y save. Además tiene también un multiplexor y un banco de registros.

 
#  Diagrama de flujo:
![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/diagrama_de_flujo.png)
#  Descripción de la caja funcional: 
 ![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/ALU.png) 
# Datapath:
![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/DATAPATH1.png)
#  Descripción estructural: 
### Operador:

![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/Operaciones.png?raw=true)

Este módulo contiene todas las operaciones que se van a realizar y un multiplexor que se encarga de escoger la señal a guardar. Se accede a estas operaciones por medio de un case que se encarga de leer el opcode que le entrega la instrucción de 8 bits y realiza las operaciones con los datos recibidos del Banco de Registros (A y B), cada uno de 4 bits; además se tiene una entrada de reloj (clk) que coordina el funcionamiento de el case, un rd, un init y el multiplexor y tres salidas, done, dato_mux y dato_outlo.

En el case se tienen las siguientes operaciones:

**Sumador:**

![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/instrucciones/ins_suma.png?raw=true)

Este módulo recibe dos señales de entrada A y B que se guardan en un registro cada uno y entrega una entrada de salida. 

En este caso se guardan los valores en dato1 y dato 2, con estos se realiza la operación y se guarda el valor en el registro dato_outsum y es una entrada en el multiplexor.

Para este caso, los bits de la instrucción se distribuyen así:

* bits [7:5]: opcode.
* bit [4]: define el registro en donde se va a guardar el resultado.
* bits [3:2]: escoge los registros con cuyos datos se va a hacer la operación.
* bits [1:0]: bits despreciables.


**Complemento:**

![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/instrucciones/inverter.png?raw=true)

A esta operación sólo le entra un dato, que se guarda en un registro; a este registro se le realiza un corrimiento y luego se guarda en el registro de salida data_outcomp y es una entrada en el multiplexor.

Para este caso, los bits de la instrucción se distribuyen así:

* bits [7:5]: opcode.
* bit [4]: define el registro en donde se va a guardar el resultado.
* bits [3]: escoge el registro al cuál se le va a aplicar el complemento.
* bits [2:0]: bits despreciables.

**Corrimiento a la izquierda (sl):**
![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/instrucciones/l_shift.png?raw=true)


Se tiene un dato de entrada que se guarda en un registro, a este registro de cuatro bits se le concatena en el bit menos significativo un cero. Y esto se guarda en el registro dato_outsl que es una entrada en el multiplexor.

Para este caso, los bits de la instrucción se distribuyen así:

* bits [7:5]: opcode.
* bit [4]: define el registro en donde se va a guardar el resultado.
* bits [3]: escoge el registro al cual se le va a hacer el corrimiento.
* bits [2:0]: bits despreciables.

**Corrimiento a la derecha: (sr)** 

![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/instrucciones/r_shift.png?raw=true)

Funciona exactamente igual que el corrimiento a la izquierda pero la concatenación se hace en el bit más significativo; y se guarda en al salida dato_outsr que es un entrada en el multiplexor.

Para este caso, los bits de la instrucción se distribuyen así:

* bits [7:5]: opcode.
* bit [4]: define el registro en donde se va a guardar el resultado.
* bits [3]: escoge el registro al cual se le va a hacer el corrimiento.
* bits [2:0]: bits despreciables.

**Comparador de igualdad (cmi):**

![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/instrucciones/ins_a_igual_b.png?raw=true)

Funciona de la misma manera que el comparador de mayor sin embargo, lo que los distingue es que la comparación entre los números se realiza es si son iguales o no. 

En caso de que sean iguales se guardará en la salida dato_outcmi 1, en el caso contrario se entregará un 0 y es una entrada en el multiplexor.

Para este caso, los bits de la instrucción se distribuyen así:

* bits [7:5]: opcode.
* bit [4]: define el registro en donde se va a guardar el resultado.
* bits [3:2]: escoge los registros con cuyos datos se va a hacer la comparación.
* bits [1:0]: bits despreciables.


**Comparador de mayor (cmm):** 

![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/instrucciones/ins_a_mayor_b.png?raw=true)

A este operación le entran dos datos A y B que se guardan en los registros dato1 y dato2, se realiza la comparación; en caso de que A sea mayor a B se guarda en la salida dato_outcmm un 1, en caso contrario se guarda 0 y es una entrada en el multiplexor.

Para este caso, los bits de la instrucción se distribuyen así:

* bits [7:5]: opcode.
* bit [4]: define el registro en donde se va a guardar el resultado.
* bits [3:2]: escoge los registros con cuyos datos se va a hacer la comparación.
* bits [1:0]: bits despreciables.


**Save:**
A este operador le entran directamente los datos de la instrucción (los últimos 4 bits) y lo guarda en una variablede salida de 4 bits.
![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/instrucciones/save.png?raw=true)

Para este caso, los bits de la instrucción se distribuyen así:

* bits [7:5]: opcode.
* bit [4]: define el registro en donde se va a guardar el resultado.
* bits [3:0]: en estos bits está el dato que se requiere guardar.

**Load:**

![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/instrucciones/load.png?raw=true)

Se tiene una entrada, que es el dato a cargar y se guarda en una salida que se conecta a los LEDS de la FPGA.

Para este caso, los bits de la instrucción se distribuyen así:

* bits [7:5]: opcode.
* bit [4]: define el registro con el dato a mostrar.
* bits [3:0]: bits despreciables.

**Multiplexor (mux_ALU):**
Para el multiplexor se tienen 8 entradas, 6 registros y el clk. El multiplexor verifica en opcode de la instrucción y con eso guarda el dato se salida de la operación en una salida (dato_mux), que posteriormente va al banco de registros.
Además guarda un uno en done, cuando ya se ha hecho la multiplexación.  

### Banco de registros (Register_ALU): 

![](https://github.com/Scramos/ALU/blob/master/Segunda%20entrega/banco_reg.png?raw=true)

El banco de registros tiene la función de, dependiendo de qué operación se esté ejecutando, guardar datos entrantes o enviar datos ya guardados. para esto utiliza una señal de lectura (rd), y unos registros internos cuya tarea es recibir la información de posiciones de memoria y asignar estas posiciones a las salidas (data_A, data_B) o en el caso de lectura, al registro en el cula se va a guardar la información.
