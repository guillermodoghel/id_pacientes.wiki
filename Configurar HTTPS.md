crear el keystore en el servidor

```
#!bash

keytool -genkey -alias tomcat -keyalg RSA
```

Editar el server.xml

```
#!bash

sudo nano /var/lib/tomcat7/conf/server.xml 
```

y setear el siguiente conector con el PATH al .keystore y la contraseña definida en el primer paso.
```
#!xml

    <Connector port="8443" protocol="org.apache.coyote.http11.Http11Protocol"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               clientAuth="false" sslProtocol="TLS" 
               keystoreFile="/home/ubuntu/.keystore"
               keystorePass="changeit" />
```


Por este metodo se crea un certificado AUTOFIRMADO, y los navegadores lo van a detectar como inseguro. Ignorar dicha advertencia, o adquirir un certificado emitido por autoridad certificante (verizon, godaddy, etc)
Al usar SSL, la comunicacion ya se encuentra SEGURA y ENCRIPTADA. La adquisicion de dicho certificado, seria simplemente a fines de ocultar la advertencia, ya que el navegador desconoce como se genero el certificado en este paso.