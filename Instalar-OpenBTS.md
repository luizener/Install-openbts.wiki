## 
# Instalación de openbts 5.0 en Ubuntu 14.04 y la tarjeta USRP B210 de ETTUS

Las nuevas versiones de openbts liberadas por Range Networks incluye mejoras en el código, pero requiere configuraciones adicionales respecto a las tarjetas B2x0 de ettus Research en Ubuntu 14.04, por ende se realizan modificaciones en la instalación de openbts, tal como se mencionan en la siguiente guía.

## 1. Preparación del sistema operativo

Necesario instalar Ubuntu Desktop 14.04 en instalación limpia (para este caso se usa Ubuntu GNOME 14.04.4 LTS 64 bits).

Luego se procede a actualizar paquetes y repositorios, con el fin de tener el sistema actualizado, no se recomienda actualizar a Ubuntu 16.04 LTS por problemas de compatibilidad debido al cambio del sistema de ficheros upstart por systemd (la inicialización de aplicaciones de openbts requiere upstart), al iniciar el sistema operativo recién instalado se ejecutan las instrucciones


`sudo apt-get update `    
`sudo apt-get upgrade`     

## 2. Instalar el driver UHD y paquetes adicionales 

Instalar los siguientes paquetes adicionales requeridos previamente a la instalación del driver UHD y de openbts

`sudo apt-get install g++ erlang libreadline6-dev bind9 ntp autoconf`      
`sudo apt-get install libboost-all-dev`      

Esta última en ocasiones presenta problemas de dependencias, las cuales se corrigen usando el comando

`sudo apt-get -f install`    

Luego es necesario descargar una versión de UHD que funcione con la tarjeta B210, desde https://sourceforge.net/p/openbts/mailman/message/35276776/ se recomienda la versión 003.007.003, la cual se descarga e instala (se debe tener presente que la versión UHD sea compatible para su sistema operativo x86_64 para arquitectura de 64 bits y i686 para arquitectura de 32 bits.

$ wget http://files.ettus.com/binaries/uhd_stable/uhd_003.007.003-release/uhd_003.007.003-release_Ubuntu-14.04-x86_64.deb        
$ sudo dpkg -i uhd_003.007.003-release_Ubuntu-14.04-x86_64.deb       

Así ya se tiene instalada la tarjeta USRP con la versión de UHD correcta, se recomienda conectar a un puerto USB 3.0 y verificar usando los comandos

$ uhd_find_devices      
$ uhd_usrp_probe     

## 3. Obtención del código fuente

A partir de aquí se pasa al instructivo indicado en el handbook Getting_Started_with_OpenBTS_Range_Networks.pdf  página 25,

Instalar git

$ sudo apt-get install git

Obtener la carpeta fuente y el código, preferiblemente en una carpeta de fácil acceso

$ git clone https://github.com/RangeNetworks/dev.git     
$ cd dev          
$./clone.sh     

Verificar que se vaya a compilar la versión 5.0

$ ./switchto.sh 5.0

El siguiente paso no está en el handbook, pero se recomienda realizar para garantizar enlaces simbólicos entre los diferentes elementos a instalar, (paso hallado en https://antonraharja.com/2016/03/16/instalasi-dan-konfigurasi-openbts-5-0/)

$ cd /liba53     
$ sudo make install      
$ sudo ldconfig       
$ cd ..     

Luego se incluye el repositorio encargado de que funcione correctamente smqueue

$ sudo apt-get install software-properties-common python-software-properties      
$ sudo add-apt-repository ppa:chris-lea/zeromq     
$ sudo apt-get update     

## 4. Modificaciones necesarias antes de compilar

Acto seguido, con un editor de texto se procede a editar el archivo build.sh, ya que hay una dependencia que no se cumple (Ubuntu 14.04 incluye el paquete libzmq3 y no permite instalar libzmq5) y tampoco se debe intentar instalar la versión por defecto en Ubuntu de UHD ya que previamente se ha instalado la versión correcta para la tarjeta usada (puede causar errores y abortar el proceso inesperadamente), las líneas a modificar son las siguientes

installIfMissing libzmq5 se reemplaza por installIfMissing libzmq3

se dejan como comentario o se eliminan las siguientes lineas

if [ "$MANUFACTURER" == "Ettus" ]; then    
    installIfMissing libuhd-dev     
    installIfMissing libuhd003     
    installIfMissing uhd-host      
fi     

Se guarda el archivo sin cambiar el nombre.

Luego se accede a la carpeta libcoredumper

$cd libcoredumper

y se edita también el archivo build.sh, buscando la línea en la que está el enlace de descarga y se reemplaza por este:

sayAndDo wget https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/google-coredumper/coredumper-$VERSION.tar.gz

se guarda el archivo

luego

$ cd ..

en seguida se ejecuta la instrucción

$ ./build.sh B210


B210 es la tarjeta que se está configurando, esta referencia se cambia si es otro el modelo de tarjeta USRP que se requiere configurar.



## 5. Instalacion de OpenBTS y servicios asociados

A continuación se instalan los paquetes *.deb generados en el paso anterior y que se encuentran almacenados en la carpeta

$ cd BUILDS/fecha-de-compilación

$ sudo dpkg -i *.deb

Terminando la instalación de los paquetes pedirá 2 veces confirmación de reemplazo de 2 configuraciones del sistema y ser reemplazados por configuraciones necesarias de openbts, a lo que se responde afirmativamente, (esto con el fin de que asterisk funcione correctamente).

Hasta aquí ya esta instalado openbts, se requiere reiniciar el sistema operativo para que todos los cambios realizados queden asignados correctamente.

## 6. Inicializacion de OpenBTS

Luego de reiniciar, se inician los servicios instalados

$ sudo start sipauthserve    
$ sudo start smqueue     
$ sudo start asterisk    
$ sudo start openbts    

Algunos segundos después (con la tarjeta USRP conectada al computador) se activa automáticamente el transceiver de la tarjeta, (los LED RX y TX de la USRP se encienden) indicando que todo está configurado correctamente. Acto seguido se inicia la interfaz de configuración de OpenBTS, simplemente abriendo una terminal (ctrl+alt+t) y ejecutando

$ ./CLI

si no funciona, dirigirse al directorio

$ cd ~/dev/openbts/apps

y ejecutar

$ ./OpenBTSCLI

## 7. Registro de suscriptores a OpenBTS    
Ya aquí se puede realizar todo el procedimiento indicado en el handbook para el registro de suscriptores, las configuraciones del transceiver, entre otros. 

buscar la red en cada celular que se desea registrar e intentar registrar, luego en OpenBTS digitar la siguiente instrucción para conocer el número IMSI de la simcard a registrar   

\> tmsis     

con este dato se procede a registrar el número de abonado deseado (MSIDSN)
 
$ cd ~/dev/Nodemanager     
$ ./nmcli.py sipauthserve subscribers create "name" IMSI#### MSIDSN

Para revisar los números de abonado agregados a la base de datos se usa     
$ ./nmcli.py sipauthserve subscribers read    

Las llamadas de prueba funcionan bien, pero no hay servicio de llamadas entre suscriptores, por lo que se realiza un paso adicional indicado a continuación.    

## 8. Configuración adicional de Asterisk para esta versión    
Es necesario, para que asterisk detecte los abonados agregados a sipauthserve a través de Nodemanager, modificar el siguiente archivo, debido a que no encuentra las rutas de lectura adecuados y genera un error al marcar un numero de suscriptor.


$ sudo nano /etc/odbcinst.ini

cambiando la ruta del archivo libsqlite3odbc.so, a la ruta en que se tenga almacenado en el sistema.

## 9. Por si el paso anterior no funciona adecuadamente     
Si el paso anterior no funciona adecuadamente, se deben agregar los números telefónicos (MSISDN) manualmente editando el archivo /etc/asterisk/extensions.conf, incluyendo la siguiente línea


\# include extensions-custom.conf 

acto seguido se crea el archivo 

$ sudo nano /etc/asterisk/extensions-custom.conf

y se pega la siguiente información

[from-openBTS]    
exten => _XXXX.,1,Verbose(Dialplan started)    
same = n,Set(CALLER_IMSI=${CALLERID(num)})    
same = n,Verbose(Get CID from CALLER_IMSI: ${CALLER_IMSI})    
same = n,Set(CID=${DB(IMSI/${CALLER_IMSI})})    
same = n,Set(CALLERID(num)=${CID})     
same = n,Verbose(Get IMSI from EXTEN: ${EXTEN})      
same = n,Set(IMSI=${DB(PHONENUMBER/${EXTEN})})      
same = n,Dial(SIP/00101100010/${IMSI})     

tener presente las X en la segunda línea, las cuales se deben reemplazar por los primeros números que se haya elegido (los mismos registrados en Nodemanager), y así asterisk sabrá que debe permitir aquellos números que empiecen por este número, ejemplo si usted elige 456-1234567 se recomienda que coloque en la parte resaltada los números 456.

despues de editar y guardar los archivos mencionados se agregan los IMSI junto al MSISDN asignado usando

$ sudo asterisk -rx "database put IMSI IMSI####### MSISDN"    
$ sudo asterisk -rx "database put PHONENUMBER MSISDN IMSI#######"    

Se debe realizar el paso anterior para cada suscriptor, es necesario realizar ambas instrucciones, aunque parezca redundante, ya que asi Asterisk entiende que para cada registro se va a tener entrada y salida de llamadas de manera correcta.

El siguiente paso es verificar que los números se hayan incluido correctamente, usando la instrucción

$ sudo asterisk -rx "database show"    

Luego se guardan los cambios de configuración realizados en asterisk usando

$ sudo asterisk -rx "dialplan reload"    

Recuerde que cada nuevo número a aprovisionar debe estar en el listado NodeManager y en Asterisk usando los procedimientos adecuados. (No es necesario volver a editar los archivos de asterisk, este procedimiento solamente debe realizarse una vez).

# Referencias

https://sourceforge.net/p/openbts/mailman/openbts-discuss/

https://antonraharja.com/2016/03/16/instalasi-dan-konfigurasi-openbts-5-0/

http://openbts.org/site/wp-content/uploads/ebook/Getting_Started_with_OpenBTS_Range_Networks.pdf

