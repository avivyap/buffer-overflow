-----

Primer comando necesario es este, ya que te permite iniciar el debugger

	gdb ./binario -q

-q <- modo silencioso

Para poder correr el binario 

	r

(Una vez que esta cargado con el comando de arriba)

-----

Si queremos conocer las protecciones de seguridad del binario 

	checksec

Nos mostrará algo como esto 

![[Pasted image 20260305181640.png]]

Canary <- Protección contra buffer overflow en el stack

NX <- Impide ejecutar código en la pila, que esto este desactivado nos viene de puta madre por que nos va a permitir que podamos meter shellcodes en la pila (stack) y sea interpretado

PIE <- Hace que las direcciones cambien con cada ejecución

RELRO <- Protege la GOT sobre escritura

Fortify <- Protecciones extra del compilador contra funciones inseguras

------

Esta herramienta contempla `pattern create` y `pattern offset`


-----

Para ver el contenido de la pila 

	x/50wx $esp

Te muestra los 50 registros que hay en el esp 


