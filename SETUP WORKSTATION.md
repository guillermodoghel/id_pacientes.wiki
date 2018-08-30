**Paso 1** Instalar Java https://www.java.com/es/download/

**Paso 1.1.** Configurar el JAVA_HOME en las variables de entorno de windows. 

**Paso 2.1** Instalar Drivers de la impresora Zebra HC100 (en el CD de la impresora)

**Paso 2.2** Instalar Drivers de la impresora Zebra GC420T (en el CD de la impresora)

**Paso 2.3** Conectar las impresoras

**Paso 3.1** Renombrar las impresoras de pulseras en la configuración de windows como  HC100 PULSERAS #1, #2, etc.
Numerando cada una de las impresoras para facilitar su identificación desde la aplicación. Poner una etiqueta autoadhesiva en cada impresora física para poder identificarlas fácilmente. es importante que el nombre contenga la cadena "HC100" ya que así las identificara el programa

**
Paso 3.2** Renombrar las impresoras de etiquetas en la configuración de windows como  GC420T ETIQUETAS #1, #2, etc.
Numerando cada una de las impresoras para facilitar su identificación desde la aplicación. Poner una etiqueta autoadhesiva en cada impresora física para poder identificarlas fácilmente. es importante que el nombre contenga la cadena "GC420T" ya que así las identificara el programa


**Paso 4** (en la terminal de admision)
Instalar los drivers del lector biometrico DIGITALPERSONA. Este se encuentra en **\Instaladores\digitalpersonal\SDK\Setup.exe**


**Paso 4** (en la terminal donde se tomaran las 10 huellas)
Instalar los driversl del lector biometrico Kojac. Este se encuentra en **\Instaladores\IBScanUltimateSDK Setup 1.9.3.exe**
o
**\Instaladores\IBScanUltimateSDK*(x64) Setup 1.9.3.exe** segun la version de SO.


**Paso 5** Copiar todos los archivos que se encuentran en  **C:\Program Files\Integrated Biometrics\IBScanUltimateSDK_x64\Lib**
al  **JAVA_HOME\bin**


**Paso 6** Copiar la carpeta **ID_PACIENTES / BrowserDriver / compilado/** a algun directorio con permisos de ejecucion, y copiar un acceso directo a **browserDriver.jar** Inicio\Programas\Inicio a   de modo que se ejecute cada vez que se inicie el pc. un acceso directo a BrowserDriver.jar en el escritorio