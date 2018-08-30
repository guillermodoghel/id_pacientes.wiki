## PASOS PARA CORRER LA WEBAPP ##


* [Instalar dependencias en el servidor](https://bitbucket.org/estoussel/id_pacientes/wiki/SETUP%20SERVER)

* [Configurar el certificado de HTTPS](https://bitbucket.org/estoussel/id_pacientes/wiki/Configurar%20HTTPS)

* [Crear la base de datos con el SCRIPT SQL](https://bitbucket.org/estoussel/id_pacientes/wiki/Script%20de%20la%20base%20de%20datos)

* [Deploy de la webapp](https://bitbucket.org/estoussel/id_pacientes/wiki/Deploy%20WebAPP)

* Opcional segun el caso, [Parametrizar WEBAPP](https://bitbucket.org/estoussel/id_pacientes/wiki/Parametrizar%20WEBAPP)

* Verificar el correcto funcionamiento entrando con el browser a ipdelservidor:8080/identificacionPacientes/TestDBCon
deberia redirigirse al puerto :8443 y verse un mensaje con la siguiente pinta:


```
#!console

TEST TIMESTAMP:Sun Aug 06 17:48:17 UTC 2017
========================= APP SETUP  =============================
config.properties status: Ok
Biometrics mode: true
Photo mode: true
========================= DB DIAGNOSTIC ==========================
DB Host: localhost
DB Port: 3306
DB Name: paciente
DB User: paciente
DB Conection: OK
-----BEGIN SHA-256 CHECKSUM-----
04fcf3f25629825946c05307b8624643084979ec4e3f4db11c2c24d0ec817ddb
-----END SHA-256 CHECKSUM-----
```