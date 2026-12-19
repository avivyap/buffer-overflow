-----

Esta herramienta nos permite analizar binarios en linux, lo que nos va a permitir también ver en un binario dado en que momento se aplica un JMP ESP

	objdump -D binario | grep "ff e4"

![[Pasted image 20260305194317.png]]

