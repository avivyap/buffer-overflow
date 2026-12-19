----

Ahora que tenemos el offset vamos a pasar a descubrir que badchars no le gustan al programa, así que vamos a enviar múltiples "C" para descubrir a donde van si al ESP o a donde

![[Pasted image 20260223125105.png]]

Vemos que se envían a la pila (ESP) por lo que ahora vamos a ir comprobando que badchars no le gusta a este programa 

![[Pasted image 20260223125703.png]]

Enviamos la lista de badchars y ahora comparamos el ESP con la lista que contempla todos los badchars

![[Pasted image 20260223130144.png]]

Podemos ver que los que no les gusta es 00 y 0d

