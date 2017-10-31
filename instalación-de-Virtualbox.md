# Necesario  

* Primero se debe instalar virtualBox en el sistema operativo nativo (en esta guia se instala sobre una maquina con WIndows 7 Professional de 64 bits)
Descargar el instalador de: [Descarga VirtualBox](http://download.virtualbox.org/virtualbox/5.2.0/VirtualBox-5.2.0-118431-Win.exe)

1. Al iniciar la descarga, verificar la carpeta de destino, para saber donde queda en instaldador guardado, por lo general queda almacenado en la carpeta descargas.

2. Ejecutar el instalador, seguir los pasos del asistente y finalizar.

* Se debe instalar tambien el VirtualBox 5.2.0 Oracle VM VirtualBox Extension Pack de [enlace web](http://download.virtualbox.org/virtualbox/5.2.0/Oracle_VM_VirtualBox_Extension_Pack-5.2.0-118431.vbox-extpack)

Al terminar la descarga, dar doble clic sobre el archivo descargado, este abrira una ventana de VirtualBox, Solamente debe dar clic al boton instalar.

3. Instalación del sistema operativo  

Para la configuración que se esta realizando, se debe tener una imagen de Ubuntu 14.04.5 64 bits, se puede descargar desde [aqui](http://releases.ubuntu.com/14.04/ubuntu-14.04.5-desktop-amd64.iso)

* Seguir el siguiente tutorial para [instalar ubuntu en la maquina virtual](https://www.youtube.com/watch?v=eKUH3p4pxuA)  
* Despues de instalado, el sistema debe iniciar con normalidad.

* Instalar las Guest Additions en Virtualbox 

1. Con la maquina encendida, en la parte superior se encuentra el menu de opciones de VirtualBox, dar clic en dispositivos, allí escoger la opción Insertar la imagen de CD  de las Guest Additions.

2. Una vez montada la imagen, abrir una terminal (ctrl + alt + t), y digitar los siguientes comandos:  
`cd /media/openbts/VBox_GAs_5.2.1`  
`sudo ./VBoxLinuxAdditions.run`

esperar que el asistente termine de instalar e reiniciar la maquina



