----

Para poder encontrar un modulo que contemple un salto del esp al stack vamos a utilizar la herramienta objdump, filtrando por el JMP ESP

![[Pasted image 20260309195941.png]]

Ahora escogemos en este caso la primera dirección y la ponemos en el script de python de la siguiente manera 

![[Pasted image 20260309200138.png]]

Ahora lo único que queda es la construcción del payload y la ejecución del mismo

