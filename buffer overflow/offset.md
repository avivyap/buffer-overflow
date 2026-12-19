----

El objetivo de averiguar el offset es determinar el número exacto de caracteres que se deben introducir en el campo de entrada para sobrescribir el valor del registro EIP y apuntar a la dirección de memoria controlada por el atacante. 

Una vez que se conoce el offset, el atacante puede diseñar un exploit personalizado para el programa objetivo que permita tomar control del registro EIP y ejecutar código malicioso.

------
Para poder encontrar este offset podemos utilizar la herramienta pattern_create.rb el cual nos devuelve una lista de bytes y nos permite identificar en que punto se corrompe la aplicación, si sabemos que al meter mas de 1800 se corrompe lo suyo es poner 2000 bytes para que te genere este script y solamente mandar la solicitud con estos, las "A" las quitamos

	patter_create.rb -l bytes_que_queremos

Una vez que vemos el EIP podemos ver en que parte del payload que le hemos mandado se corrompe el servicio 

![[Pasted image 20260222162817.png]]

Ahora lo que hacemos para saber en que parte del payload ha petado es pasarle esa cadena a otro script de ruby llamado pattern_offsec y nos lo devuelve

![[Pasted image 20260222163019.png]]

En este caso 4657 caracteres tengo que poner para que se corrompa el programa 

