------

Ahora vamos a buscar un modulo en el que se contemple un JMP ESP, buscando de la siguiente manera, primero vamos a seleccionar el modulo que tenga las cuatro protecciones en "False"

![[Pasted image 20260223150818.png]]

Ahora que lo tenemos vamos a jugar con mona para poder ver en que parte de la memoria esta ese JMP ESP

![[Pasted image 20260223150918.png]]

Y ahora vamos a seleccionar cualquiera que no contemple los badchars que hemos sacado anteriormente

![[Pasted image 20260223151011.png]]

Por ejemplo esa que aunque no se vea en la foto es una cualquiera, lo añadimos en nuestro script 

![[Pasted image 20260223151108.png]]

Y ahora poniéndonos en escucha vamos a ver si ha funcionado (que no se nos olvide a la hora de crear el payload añadir los NOPs)

![[Pasted image 20260223151240.png]]

NOTA: Si lo tiras y no te funciona prueba por otra zona de la memoria en la que se contemple un JMP ESP

Ahora nos ponemos en escucha y ejecutamos el script y obtenemos lo siguiente

![[Pasted image 20260223152207.png]]


