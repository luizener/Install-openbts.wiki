#Introducción

Una red GSM 
## Materiales necesarios  

* Computador con OpenBTS instalado, o live USB configurada con OpenBTS.
* tarjeta USRP B210.
* Analizador de espectro.
* Telefono celular con SIM card y bandas abiertas.

## Actividad de laboratorio  

Se va a verificár que la red BTS funcione adecuadamente y que los parametros de configuración concuerden con la teoría, para ello es necesario verificar en esta practica cada uno de los canales de la red BTS en uso.

1. Verificación de la operatividad de la red BTS  
  
Es necesario Verificar que los servicios de la BTS se esten ejecutando normalmente, es decir, especificamente los led del transceiver de la USRP deben estar encendidos.

desde una terminal iniciar el sistema 

`cd /home/openbts`  
`./CLI`  

desde aqui se va a poder interactuar con todos los parametros de la red.

En dado caso que los servicios no estén inicializados, verificár en la guia de instalación que se uso, (ubuntu 14.04 y ubuntu 16.04) ya que para cada sistema se debe inicializar cada servicio de manera diferente.

2. Calibracion de la USRP para usar en OpenBTS  

Primero y los mas importante para que el radio de la USRP usada funcione es necesario realizar una calibracion que recomienda Range Networks, desde la interfaz de configuracion:

`devconfig GSM.Radio.RxGain 10`  

Se reinicia el servicio usando

`restart`  
esperar unos segundos y en seguida ejecutar otar vez la interfaz de configuración de OpenBTS, se recomienda detener el servicio openbts y ejecutarlo de nuevo de acuerdo al sistema operativo usado.

2. Nombrar la red

Desde la interfaz de configuracion es posible cambiar el nombre de la red par diferenciarla de las otras cuando se busque manualmente la red, para ello primero se verifica el nombre actual de la red usando:

`config GSM.Identity.ShortName`

Para asignar un nombre de red solamente se vuelve a ingresar el comando anterior pero al final se coloca el nombre a elección del programador.
`config GSM.Identity.ShortName "nombre"`  

3. Asignar la banda de operacion base GSM

Se sabe que el estandar GSM esta dividido en bandas segun la frecuencia, por ejemplo se tiene GSM 850, 900, 1800, 1900. Para la configuracion que se esta realizando se va a dejar en 850, para ello, desde la interfaz de configuracion se ejecuta el siguiente comando:  

`config GSM.Radio.Band 850`  
con esto la red BTS montada estara en la banda de 850 Mhz.

4. Asignar el canal C0  

La estacion base necesita un canal central para estar monitoreando la red y propagando señal de configuracion y estado, se puede apreciar desde la interfaz de configuracion los posibles canales que se pueden usar con el siguiente comando   

`config GSM.Radio.C0`

para la banda seleccionada, en este caso GSM 850, verificar que los canales de UpLink y DownLink sean los establecidos por la norma y que se puede calcular con la siguiente formula:

para Uplink

`Fup=824.2 + 0.2×(n-128) `  
donde n el el numero de canal a seleccionar en la red BTS con el parametro `config GSM.Radio.C0`

para downlink

`fdow=fup(n) + 45 `



