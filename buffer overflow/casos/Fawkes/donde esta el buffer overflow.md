-----

El BoF se acontece cuando al conectarnos al puerto 9898 de nuestra maquina se nos permite meter todo el input que queramos  

![[Pasted image 20260309190858.png]]

Vemos que tenemos esto, por lo que ahora vamos a determinar con cuantas "A" peta el programa, para ello vamos a utilizar la herramienta gdb

Lo primero que vamos a ver es cuantos caracteres hacen falta hasta llenar el buffer 

![[5.png]]

Para ello vamos a proporcionar toda esta cadena en el input en el que nos piden elegir una opción y una vez que peta vemos esto 

![[7.png]]

Si ahora la memoria que indica el eip se la pasamos a pattern offset nos dice cuanto es el offset antes de llenar el buffer

![[8.png]]