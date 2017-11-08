# Introducción

Una red GSM 

## Materiales necesarios  

* Computador con OpenBTS instalado, o live USB configurada con OpenBTS.
* Tarjeta USRP B210.
* Analizador de espectro.
* Teléfono celular con SIM card y bandas abiertas.

## Documentación de consulta

* [Estándar GSM](http://catarina.udlap.mx/u_dl_a/tales/documentos/lem/hernandez_c_a/capitulo3.pdf)
* [Libro Instalación y configuración OpenBTS](http://openbts.org/site/wp-content/uploads/ebook/Getting_Started_with_OpenBTS_Range_Networks.pdf) 

## Actividad de laboratorio  

Se va a verificar que la red BTS funciona adecuadamente y que los parámetros de configuración concuerden con la teoría, para ello es necesario verificar en esta práctica cada uno de los canales de la red BTS en uso.

1. Verificación de la operatividad de la red BTS  
  
Es necesario verificar que los servicios de la BTS se estén ejecutando normalmente, es decir, observar que los LED del transceiver de la USRP estén encendidos. Si todo está listo para iniciar el entorno de configuración abrir una terminal y ejecutar: 

`cd /home/openbts`  
`./CLI`  

Desde aquí se va a poder interactuar con todos los parámetros de la red.

En dado caso que los servicios no estén inicializados, verificar en la guía de instalación que se usó, (Ubuntu 14.04 o Ubuntu 16.04) ya que para cada sistema se debe inicializar los servicios de manera diferente.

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

4. Asignar ARFCN (Absolute radio-frequency channel number)  

La estación base necesita un canal central para estar monitoreando la red y propagando señal de configuración y estado, se puede apreciar desde la interfaz de configuración los posibles canales que se pueden usar con el siguiente comando   

`config GSM.Radio.C0`

Para la banda seleccionada, en este caso GSM850, verificar que los canales de UpLink y DownLink sean los esperados y que se puede calcular con la siguiente formula:

Para Uplink

`Fup=824.2 + 0.2×(n-128) `  
Donde n el el número de canal a seleccionar en la red BTS con el parámetro `config GSM.Radio.C0`  

Para downlink

`fdow=fup(n) + 45 `  
En seguida cambiar el ARFCN por uno indicado durante la prueba de laboratorio, ya que todas las BTS van a estar en la misma banda, pero en diferente canal.  

Los valores válidos para el estándar GSM850 son de 128 hasta 251, teniendo como precaución que se debe garantizar una separación en frecuencia de mínimo 3 valores, para evitar interferencia entre las señales.  

Luego se reinicia el servicio usando  

`restart`  

Se recomienda detener el servicio openbts y ejecutarlo de nuevo de acuerdo al sistema operativo usado. Esperar unos segundos y en seguida ejecutar otra vez la interfaz de configuración de OpenBTS  

4. Inclusión de un abonado a la red:  

Antes de continuar con las pruebas es necesario vincular un abonado (suscriptor) a la red BTS, para lo cual es necesario realizar el siguiente procedimiento:  

* Hacer la red pública, con el fin de que cualquier teléfono dentro del alcance pueda conectarse a la red  

Es tan fácil cómo digitar desde la interfaz de configuración de OpenBTS  

`config Control.LUR.OpenRegistration .*`  

Luego desde el móvil buscar las redes disponibles e intentar conectarse a la red BTS.  

* Verificar que la BTS detecte el teléfono   

La red tiene diversas bases de datos en las cuales almacena la información de la red, aquí se va a verificar que la red obtuvo los números [IMSI](http://www.fdewi.org/CJA/workshops_train/Electronic%20Surveillance/What%20Is%20IMSI%20Number.pdf) e [IMEI](http://www.fdewi.org/CJA/workshops_train/Electronic%20Surveillance/What%20is%20an%20IMEI%20number.pdf), esta operación se realiza con el siguiente comando desde la interfaz de configuración:

`tmsis`  

* Registrar el móvil a la red BTS  

Esta parte se realiza desde el teléfono, en este punto ya se debe estar conectado a la red, verificar que sea así y luego enviar un mensaje de texto al número 101 con el número que desea tener como abonado a la red, (este debe tener entre 7 y 10 números).  

Se pueden realizar pruebas de funcionamiento llamando al número 2600 (echo) o 2602 (tone).  

* Verificación de la señal en frecuencia  

Con la red BTS operando con normalidad, conectar la salida de tarjeta Tx al analizador de espectro configurado para recibir la señal en la frecuencia configurada  

Ajuste el centro de frecuencia del analizador en la frecuencia de UpLink configurada previamente, luego realice una llamada de prueba al 2600 o 2602, al conectar la llamada debe ver en el analizador de espectro la variación de la potencia en la frecuencia base configurada  


