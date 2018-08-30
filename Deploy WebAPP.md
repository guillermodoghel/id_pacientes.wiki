```
#!bash

git clone https://teknotech:developer@bitbucket.org/estoussel/id_pacientes.git
cd id_pacientes/identificacionPacientes/
sudo mvn clean install
sudo cp target/identificacionPacientes.war /var/lib/tomcat7/webapps/
service tomcat restart
```