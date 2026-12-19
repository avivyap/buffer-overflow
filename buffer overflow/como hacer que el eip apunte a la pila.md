-----

Para poder conseguir que el EIP apunte a la pila que es donde esta nuestro shell code tenemos que hacer lo siguiente, lo primero de todo es ver que módulos podemos utilizar por lo que si estamos utilizando el Immunity Debugger con mona importado lo que vamos a hacer es poner 

	!mona modules

Y de los que nos salgan tendremos que escoger uno que tenga las 4 primeras protecciones deshabilitadas

![[Pasted image 20260222190720.png]]
![[Pasted image 20260222190747.png]]

Cuando elijamos a uno que tenga estas cuatro protecciones en False, vamos a buscar si dentro de ese modulo hay alguna instrucción JMP ESP

JMP ESP es un opcode que nos permite que el registro EIP apunte a la dirección de memoria donde se encuentra el shellcode (el ESP)

JMP ESP -> FFE4

Ahora con mona vamos a buscar por el opcode que queremos ver y el modulo en el que queremos saber si se contempla

![[Pasted image 20260222192119.png]]

Si contempla este opcode lo que vamos a hacer es coger alguna de las direcciones que nos salen

![[Pasted image 20260222192250.png]]

Y no contenga los badchars que hemos detectado anteriormente

 [32 bytes]

Si el sistema es de 32 bytes tiene que estar dado la vuelta por lo que habría que utilizar la siguiente librería

![[Pasted image 20260222192701.png]]





