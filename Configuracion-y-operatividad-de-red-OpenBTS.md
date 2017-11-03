# Introducción

Una red GSM 

## Materiales necesarios  

* Computador con OpenBTS instalado, o live USB configurada con OpenBTS.
* tarjeta USRP B210.
* Analizador de espectro.
* Teléfono celular con SIM card y bandas abiertas.

## Documentación de consulta

* []()
* [Libro Instalación y configuración OpenBTS](http://openbts.org/site/wp-content/uploads/ebook/Getting_Started_with_OpenBTS_Range_Networks.pdf) 
* []()


## Actividad de laboratorio  

Se va a verificar que la red BTS funcione adecuadamente y que los parámetros de configuración concuerden con la teoría, para ello es necesario verificar en esta práctica cada uno de los canales de la red BTS en uso.

1. Verificación de la operatividad de la red BTS  
  
Es necesario verificar que los servicios de la BTS se estén ejecutando normalmente, es decir, observar que los LED del transceiver de la USRP estén encendidos. Si todo está listo para iniciar el entorno de configuración abrir una terminal y ejecutar: 

`cd /home/openbts`  
`./CLI`  

desde aqui se va a poder interactuar con todos los parámetros de la red.

En dado caso que los servicios no estén inicializados, verificar en la guía de instalación que se usó, (ubuntu 14.04 ó ubuntu 16.04) ya que para cada sistema se debe inicializar los servicios de manera diferente.

2. Calibración de la USRP para usar en OpenBTS  

Primero y los más importante para que el radio de la USRP usada funcione es necesario realizar una calibración que recomienda Range Networks, desde la interfaz de configuración:

`devconfig GSM.Radio.RxGain 10`  

Luego se reinicia el servicio usando

`restart`  

Se recomienda detener el servicio openbts y ejecutarlo de nuevo de acuerdo al sistema operativo usado. Esperar unos segundos y en seguida ejecutar otra vez la interfaz de configuración de OpenBTS. 

2. Nombrar la red

Desde la interfaz de configuración es posible cambiar el nombre de la red para diferenciarla de las otras cuando se busque manualmente, para ello primero se verifica el nombre actual usando:

`config GSM.Identity.ShortName`

Para asignar un nombre de red solamente se vuelve a ingresar el comando anterior pero al final se coloca el nombre de red que se prefiera.  

`config GSM.Identity.ShortName "nombre"`  

3. Asignar la banda de operación base GSM  

Se sabe que el estándar GSM está dividido en bandas según la frecuencia, por ejemplo se tiene GSM 850, 900, 1800, 1900. Para la configuración que se está realizando se va a dejar en GSM850, para ello, desde la interfaz de configuración se ejecuta el siguiente comando:  

`config GSM.Radio.Band 850`  

Con esto la red BTS montada estará en la banda de 850 MHz.

4. Asignar ARFCN  

La estación base necesita un canal central para estar monitoreando la red y propagando señal de configuración y estado, se puede apreciar desde la interfaz de configuración los posibles canales que se pueden usar con el siguiente comando   

`config GSM.Radio.C0`

Para la banda seleccionada, en este caso GSM850, verificar que los canales de UpLink y DownLink sean los establecidos por la norma y que se puede calcular con la siguiente formula:

Para Uplink

`Fup=824.2 + 0.2×(n-128) `  
Donde n el el número de canal a seleccionar en la red BTS con el parámetro `config GSM.Radio.C0`

Para downlink

`fdow=fup(n) + 45 `
En seguida cambiar el ARFCN por uno indicado durante la prueba de laboratorio, ya que todas las BTS van a estar en la misma banda, pero en diferente canal.

los valores validos para el estandar GSM850 son de 128 hasta 251, teniendo como precaución que se debe garantizar una separación en frecuencia de minimo 3 valores, para evitar interferencia entre las señales.  

Luego se reinicia el servicio usando

`restart`  

Se recomienda detener el servicio openbts y ejecutarlo de nuevo de acuerdo al sistema operativo usado. Esperar unos segundos y en seguida ejecutar otra vez la interfaz de configuración de OpenBTS  

4. Verificación de la señal en frecuencia  

Con la red BTS operando con normalidad, conectar la salida de tarjeta Tx al analizador de espectro configurado para recibir la señal en la frecuencia configurada



