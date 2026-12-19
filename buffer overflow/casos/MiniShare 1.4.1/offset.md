-----

Después de ejecutar el script vemos que con 1800 bytes el programa peta, pero no sabemos exactamente cuando es que peta es decir hay una diferencia de 100 bytes, por lo que ahora vamos a intentar sacar el offset (que es el punto en el que el programa peta)

Podemos ver que al enviarle el script con el payload generado por el script en ruby, vemos que EIP tiene un valor 

![[Pasted image 20260223123930.png]]

Si este valor se lo pasamos al script pattern_offset.rb vemos que nos dice que el offset esta en 1788 bytes

![[Pasted image 20260223124004.png]]

Ahora ajustamos el script para sobrescribir el eip de la siguiente manera

![[Pasted image 20260223124702.png]]

Y en el EIP deberíamos de ver 42424242 que son "BBBB"

![[Pasted image 20260223124742.png]]



