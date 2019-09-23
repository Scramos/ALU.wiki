# **ALU**
# Introducción:
Se desarrolló una ALU que cuenta con los siguientes módulos: sumador, complemento, comparador de dos números, corrimiento a la izquierda, corrimiento a la derecha, load y save. Además tiene también un decodificador, un multiplexor y un banco de registros.

Las entradas que se utilizan para desarrollar todas estas operaciones son: el opcode con 3 bits,  1 bit de la posición donde se va a guardar el dato, 2 bits que contienen la información del registro que se está tomando, 8 bits de datos y una señal de reloj.  
#  Diagrama de flujo:
![](https://github.com/Scramos/ALU/blob/master/m%C3%B3dulos/diagrama_flujo.PNG)
#  Descripción de la caja funcional: 
 ![](https://github.com/Scramos/ALU/blob/master/m%C3%B3dulos/diagrama_estructural1.PNG) 
#  Descripción estructural: 
### Sumador:
Este módulo recibe dos señales de entrada (active y data_in) y entrega dos salidas (result_suma y done_suma). 

En este caso en data_in se guardan los valores de los dos números y active indica cuando se activa el módulo suma. 

Los valores de data_in se separa en dos variables, guardando los primeros 4 bits en una variable y los otros 4 en la otra, se hace la suma de ellos y se guarda en la variable result_suma. Y en done_suma se guarda 1. 

En caso de no hacer la suma en done_suma se guarda 0.
### Complemento (complemento):
Este módulo cuenta con parámetro que indica el tamaño de la entrada (inputsize), además cuenta con dos entradas (data y enable) y dos salidas (result y done_complemento).
### Comparador de mayor (compn): 
Se define un parámetro que determina el tamaño de la entrada; además tiene dos variables de entrada (data_in y enable) y dos dos de salida (ab_out y done_compn).
La entrada data_in tiene un tamaño de 8 bits y la salida ab_out tiene un tamaño de 4 bits. 

Los datos que entran se guardan en dos variables A y B que se comparan entre ellas. Si A es mayor a B se guarda en la salida de ab_out el valor de 1 de lo contrario se guarda el valor de 0. 

Además existe una variable de salida (done_comp) cuya función es indicar que la comparación ya está hecha. 
### Comparador de igualdad (compc):
Funciona de la misma manera que el comparador de mayor sin embargo la operación de comparación de mayor sin embargo, lo que los distingue es que la comparación entre los números se realiza es si son iguales o no. 

En caso de que sean iguales se entregará un 1, en el caso contrario se entregará un 0.

### Corrimiento a la derecha (shift_R; r_shift):
Se tienen las siguientes variables, un parámetro que indica el tamaño de la entrada, en este caso es de 8 bits. Cuenta también con dos entradas (data y  enable) y dos salidas (result y done_shiftR). 

Se ha creado una cadena de caracteres con una tamaño de 8 bits, de los cuales se van a tomar los primeros 4 bits; sin embargo, al final de esos cuatro se escogerán los 3 últimos y se concatenará con un dígito en la posición más significativa, para realizar el corrimiento.
### Corrimiento a la izquierda (shift_l; l_shift): 
Se tienen exactamente las mismas variables que en el corrimiento a la derecha pero se toman los primeros tres bits y se concatena en el bit menos significativo el dígito, para realizar el corrimiento. 
### Load:
Se tienen dos variables de entrada (datos, enable) y dos de salida (dato_out y done_load), un parámetro que define el tamaño de la entrada; tamaño de dato_out es de 4 bits.

En dato_out se guarda el valor que se necesita y con done_load se indica que ya se realizó la operación. 
### Save:
En el módulo save se tienen 6 entradas (pos_save, active, done, data_AB, data_result) donde data_AB es de 8 bits y data_result es de 4 bits. 

Data_AB es la entrada en la que se conectan los switch de la nexys para la entrada de los dígitos y data_result que recibe los resultados de la operación que se haya hecho.

El módulo save se activará en dos ocaciones: cuando se de la orden externa (active) y después de terminar una operación (done).

Si la entrada son los valores entregados por medio de los switch se guardarán en las salidas (data_outA y data_outB); si se obtiene el resultado de una operación se guardará en cualquiera de las dos anteriores.
### Multiplexor (mux_ALU):
Para el multiplexor se tienen 8 entradas (opcode, sol_suma, sol_complemento, sol_shift_R, sol_shift_l, sol_load, sol_compc, sol_compn) y dos salidas ( final_result y done); exceptuando por la entrada opcode que tiene 3 bits, todas son de 4 bits. En cuanto a las salidas final_result tiene 3 bits.
### Decoder (Decoder_ALU):
A este módulo le ingresan dos entredas, un clock y una dirección de 3 bits y entrega una salida de 8 bits.
### Banco de registros (Register_ALU): 
Se tiene dos parámetros (Tamdata y Tamrow) que definen los tamaños de las filas y columnas del banco de registros. También cinco entradas (rd, wr, instr, data_inA, data_inB), data_inA y data_inB son las entradas de los switch y tienen un tamaño de 4 bits, instr indica la operación que se va a realizar y tiene un tamaño de 3 bits.

Las entradas rd y wr indican si en el banco de registros se va a escribir o a leer. En el caso de rd se tiene que en una posición del banco se van a guardar los datos de las variables de entrada data_inA y data_inB y en el caso de wr se tiene que en una variable memory se guarda el valor del dato en la posición indicada.
### Controlador de la ALU (alu_controler):
Se tienen las entradas done_compc, done_complemento, done_compn, done_load, done_shiftR, done_shiftl, done_suma, data_in, opcode; de las cuales data_in cuenta con 8 bits y por salidas se tiene data_suma, data_complemento, data_compn, data_compc, data_shiftl, data_shiftR, data_load, rd, wr, done, de las cuales exceptuando por rd, wr, y done todas son de 8 bits. 

Su función es definir a través de los valores que recibe de opcode, el dato a mostrar.
### ALU:
En este módulo se genera la unión de todos los módulos mencionados anteriormente para permitir un correcto funcionamiento del diseño que se va a implementar. Como entradas tiene clock, datos, opcode, registro y posicion. No posee salidas, solo contiene cables que permiten realizar la conexión de todo el sistema. 

