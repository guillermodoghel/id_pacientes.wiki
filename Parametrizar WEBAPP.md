* Entrar al servidor por consola o SSH

```
#!bash

sudo nano /var/lib/tomcat7/webapps/identificacionPacientes/WEB-INF/classes/{env}.config.properties
```

* Configurar las propiedades de la WEBAPP y de la Base de Datos

```
#!properties


test.message=config.properties status: Ok

biometrics.mode=true
photo.mode=true

db.host=localhost
db.port=3306
db.name=paciente
db.user=paciente
db.pass=xxxxxxxxxxx

```

* Reiniciar el Tomcat para que los cambios tengan efecto


```
#!bash

sudo service tomcat7 restart
```