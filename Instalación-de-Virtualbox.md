# Necesario  

1. Primero se debe instalar VirtualBox en el sistema operativo nativo (en esta guía se instala sobre una maquina con Windows 7 Professional de 64 bits)
Descargar el instalador de [aqui:](http://download.virtualbox.org/virtualbox/5.2.0/VirtualBox-5.2.0-118431-Win.exe)

* Al iniciar la descarga, verificar la carpeta de destino, para saber dónde queda en instalador guardado, por lo general queda almacenado en la carpeta descargas.

* Ejecutar el instalador, seguir los pasos del asistente y finalizar.

* Se debe instalar también el VirtualBox 5.2.0 Oracle VM VirtualBox Extension Pack de [aqui:](http://download.virtualbox.org/virtualbox/5.2.0/Oracle_VM_VirtualBox_Extension_Pack-5.2.0-118431.vbox-extpack)

Al terminar la descarga, dar doble clic sobre el archivo descargado, este abrirá una ventana de VirtualBox, Solamente debe dar clic al botón instalar.

2. Instalación del sistema operativo  

Para la configuración que se está realizando, se debe tener una imagen de Ubuntu 14.04.5 64 bits, se puede descargar desde [aqui](http://releases.ubuntu.com/14.04/ubuntu-14.04.5-desktop-amd64.iso)

* Seguir el siguiente tutorial para [instalar Ubuntu en la máquina virtual](https://www.youtube.com/watch?v=eKUH3p4pxuA)  
* Después de instalado, el sistema debe iniciar con normalidad.

3. Instalar las Guest Additions en Virtualbox 

* Con la maquina encendida, en la parte superior se encuentra el menú de opciones de VirtualBox, dar clic en dispositivos, allí escoger la opción Insertar la imagen de CD de las Guest Additions.

* Una vez montada la imagen, abrir una terminal (ctrl + alt + t), y digitar los siguientes comandos:  
`cd /media/openbts/VBox_GAs_5.2.1`  
`sudo ./VBoxLinuxAdditions.run`

*Esperar que el asistente termine de instalar y reiniciar la maquina.

4. Instalar el driver de la USRP en el sistema anfitrion.  
Para que la tarjeta USRP B210 funcione en la máquina virtual, primero se debe instalar el driver correspondiente en el sistema operativo del equipo, (en este caso Windows).

* Descargar e instalar el driver UHD [aqui.](http://files.ettus.com/binaries/uhd/uhd_003.009.007-release/uhd_3.9.7-release_Win64_VS2015.exe)   
* Conectar la USRP al computador en un puerto USB libre, este debe reconocer el dispositivo cómo WestBrige device ó Ettus Research LLC USRP B200.  
* Abrir VirtualBox, en configuración elegir USB y allí, seleccionar la compatibilidad con USB 3.0 y agregar el dispositivo a la lista.  

4. De aquí en adelante, la configuración de OpenBTS la encuentras en [el siguiente enlace](https://github.com/luizener/Install-openbts/wiki/Instalar-OpenBTS-en-Ubuntu-14.04)
