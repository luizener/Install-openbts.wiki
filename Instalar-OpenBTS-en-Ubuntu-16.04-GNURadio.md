# Introducción

Este documento pretende dar una rápida vista sobre la solución OpenBTS, así como sus pasos de instalación, configuración y puesta en marcha exitosa con terminales GSM.

El objetivo principal es implementar una celda de telefonía GSM y presentar una interfaz a terminales del mismo tipo, el cual su vez usa el aplicativo de central telefónica Asterisk PBX para conectar las llamadas entre los usuarios de la red.

Una celda OpenBTS de telefonía GSM puede funcionar en las bandas de frecuencias de 850, 900, 1800 o 1900 MHz, así como dar servicios de mensajería corta SMS entre terminales (basado en SIP).

# Documentos de consulta

* [Documentación Asterisk](https://wiki.asterisk.org/wiki/display/AST/Home)
* [Libro Instalación y configuración OpenBTS](http://openbts.org/site/wp-content/uploads/ebook/Getting_Started_with_OpenBTS_Range_Networks.pdf) 
* [OpenBTS Mailing list](https://sourceforge.net/p/openbts/mailman/openbts-discuss/)
* [Explora Git](https://git-scm.com/)

## 1. Arquitectura de la red OpenBTS

El proyecto OpenBTS es un esfuerzo para construir una aplicación de código abierto y/o comercial licenciada de Unix que utiliza el software Universal Software Radio Peripheral (USRP) para presentar una interfaz GSM a la norma de teléfonos GSM utilizando el software de central telefónica Asterisk PBX para conectar las llamadas. OpenBTS utiliza el hardware denominado usrp para recibir y transmitir la señal GSM. Asterisk se utiliza para conectar las llamadas entre los teléfonos celulares GSM en la red OpenBTS.

OpenBTS requiere de varios módulos internos independientes pero interdependientes entre sí para funcionar adecuadamente, entre los que se encuentra el servicio PBX para voz asterisk, el servicio de autenticación a través de SIPAuthserve, y servicio de mensajería SMS denominado SMQueue, el tráfico de datos generados en la central OpenBTS fluye desde y hacia el exterior a través de la tarjeta USRP, en este caso se usa la ETTUS B210. En la siguiente figura se muestra el diagrama esquemático general para una red OpenBTS.

![OpenBTS_schematic](https://github.com/luizener/Install-openbts/blob/master/OpenBTS_schematic.JPG)

A continuación se dará una breve descripción de cada servicio que usa OpenBTS, para mayor información de estos servicios verificar los enlaces dejados en el numeral anterior.

### 1.1 Asterisk

Asterisk es un programa de software libre (bajo licencia GPL) que proporciona funcionalidades de una central telefónica (PBX). Como cualquier PBX, se puede conectar un número determinado de teléfonos para hacer llamadas entre sí dentro de una misma organización.

### 1.2 SIPAuthserve

SIP Authorization server es el servicio que procesa las solicitudes de registro de abonados que intentan conectarse a la red BTS, cuando se ha conectado satisfactoriamente el teléfono a la red, SIPAuthserve se encarga de actualizar el registro del abonado en la base de datos, permitiendo que los demás abonados conectados a la red puedan establecer comunicación con este, (ya sea por llamada de voz o mensajes de texto).

### 1.3 SMQeue

SIP Message Queue es el servicio que procesa la mensajería SIP que genera OpenBTS cuando un dispositivo conectado a la red envía un mensaje. Este almacena el mensaje, lo programa para la entrega en red al dispositivo destino, en caso de que el teléfono destino no esté disponible reprograma el envío.

Adicionalmente SMQueue se usa para que un nuevo dispositivo se pueda conectar a la red, por medio de auto aprovisionamiento, este tema será abordado más adelante.

## 2. Que se necesita para montar la red OpenBTS

* Computador con Ubuntu 16.04 instalado, para esta práctica se usa la imagen de Ubuntu con GNURadio. Distribuciones Linux basadas en Fedora, Mandrake, Suse o incluso Debian no son recomendables debido a la inexistencia de ciertos paquetes.

* Tarjeta USRP B210 de ETTUS
* Conexión a Internet para descargar todo lo necesario

## 3. Pre-requisitos para la instalación

* Se debe asegurar que los repositorios están actualizados, para lo cual se debe abrir una terminal, y desde esta ejecutar las instrucciones

`sudo apt-get update `

Esperar que termine el procedimiento, si se presenta algún error verificar la conexión a internet y ejecutar nuevamente.

* instalar paquetes necesarios, este procedimiento se demora mientras descarga e instala cada paquete

`sudo apt-get install g++ erlang libreadline6-dev bind9 ntp autoconf libboost-all-dev ntpdate`

Esperar que termine el procedimiento, si se presenta algún error verificar la conexión a internet y ejecutar nuevamente.

De presentarse algún problema de dependencias entre paquetes, o error donde se aborte inesperadamente el procedimiento, ejecutar la siguiente línea de comando

`sudo apt-get -f install`

* Incluir el repositorio que se menciona a continuación, ya que algunas dependencias de este repositorio son necesarias para la correcta configuración de SMQueue.

`sudo apt-get install software-properties-common python-software-properties`

`sudo add-apt-repository ppa:chris-lea/zeromq`

`sudo apt-get update`

* Verificar si el programa git está instalado, git es un software de control de versiones diseñado por Linus Torvalds, pensando en la eficiencia y la confiabilidad del mantenimiento de versiones de aplicaciones cuando éstas tienen un gran número de archivos de código fuente.

Para verificar si está instalado, ejecutar desde la terminal:

`git --version`

En caso de no tenerlo instalado, o la versión sea menor a 1.9.1 ejecutar:

`sudo apt-get install git` 

## 4. Obtención del código fuente

ya con el sistema operativo listo para instalar, crear una carpeta en un lugar de fácil acceso llamada OpenBTS, ya que allí se va a guardar todos los archivos requeridos para la compilación de los paquetes de OpenBTS. Se recomienda crear la carpeta en /Documents

Abrir una terminal o seguir usando la terminal ya abierta y crear la carpeta nueva

`cd /home/ubuntu/Documents`

`mkdir OpenBTS`

`cd OpenBTS`

Ya dentro de la carpeta, se va a obtener el código fuente de OpenBTS, ejecutar en la misma terminal:

`git clone https://github.com/RangeNetworks/dev.git`

`cd dev`

`./clone.sh`

`./switchto.sh master`

#### importante, hasta aquí se ha descargado todos los elementos necesarios para compilar, se debe verificar que no haya ocurrido ningún error, si algo ocurrió favor identificar y buscar en el mailing list la causa y solución.

En la misma terminal, y con la finalidad de garantizar funcionalidad entre todos los elementos, ejecutar

`cd liba53`

`sudo make install`

`sudo ldconfig`

`cd ..`

y proceder a compilar todo el proyecto, este procedimiento es demorado y depende de las características técnicas del equipo usado (hardware) y de la conexión a internet.

`./build.sh B210`

**B210** es la referencia de la tarjeta USRP que se va a usar  

## 5. Instalación de OpenBTS y servicios adicionales  

Ya se tienen todos los elementos necesarios para instalar OpenBTS en el equipo, solamente se deben instalar los paquetes compilados en el numeral anterior, de la siguiente manera:

En la misma terminal, buscar la carpeta BUILDS y dentro de ella ubicar la carpeta generada con todos los paquetes a instalar, el nombre de la carpeta es la fecha y hora de compilación.  
`cd BUILDS`  
`ls`    
y se ingresa a dicha carpeta indicando el nombre desde la terminal   
`cd "nombre de carpeta"`  
En esta ubicación se encuentran los archivos .deb a instalar, solamente se debe ejecutar desde la terminal    
`sudo dpkg -i *.deb`  
esperar y luego, si no aparecen errores, estara OpenBTS correctamente instalado.  


## 6. Inicialización de los servicios

Para inicializar los servicios Asterisk, SIPAuthserve, SMQeue y OpenBTS es necesario:

* Clonar el suguiente repositorio dentro de la carpeta creada de OpenBTS

`git clone https://github.com/nadiia-kotelnikova/openbts_systemd_scripts.git`  

entrar a la carpeta recien descargada y acceder a la carpeta systemd

`cd openbts_systemd_scripts/systemd      

copiar todos los archivos de que se encuentran dentro de la carpeta en /etc/systemd/system/

`sudo cp * /etc/systemd/system/`  
`cd ..`  

Recuerde reiniciar el sistema en este punto para que todas las configuraciones queden correctamente agregadas.

a continuación, ingresar nuevamente a la carpeta OpenBTS, entrar a la carpeta openbts_systemd_scripts  ejecutar el script 

`cd /home/ubuntu/Documents/OpenBTS/openbts_systemd_scripts/`  

`./openbts-start.sh` 

 ## Recomendación  

si algo no se ejecuta, desde la terminal ejecute las siguientes instrucciones.  

`systemctl start openbts`  
`systemctl start smqueue`  
`systemctl start sipauthserve`  
`systemctl start asterisk`  


## 7. Ejecutar OpenBTS

Ubicarse en la ruta 

`cd /home/ubuntu/Documents/OpenBTS/dev/openbts/apps/`

y ejecutar

`./OpenBTSCLI`



 
