# Introducción

asterisk es un sistema de aprovisionamiento PBX sobre IP, en este caso se usa el protocolo SIP, al ejecutar la interfaz de asterisk con verbose (modo detallado) aparece el estado de la llamada, el IMSI que establece la llamada, el IMSI que recibe la llamada, el identificador completo de red (MCC MNC LAC CI) donde

**MCC, Mobile Country Code, codigo del país**
**MNC, Mobile Network Code, código de la red**
**LAC, Location Area Code, código del área de localización de la celda de transmisión**
**CI, Cell ID, codigo de identificación de la celda que está transmitiendo**

(Como recomendación no modificar estos valores, ya que se está trabajando con una red de prueba y colocar valores comerciales puede acarrear multas y las sanciones que determinen las leyes vigentes).  


# Descripción de la actividad  

1. Agregar abonados a la red BTS de forma manual, con el fin de tener el control de las personas que pueden usar los servicios de red. (Seguridad de la red)  
2. Verificar opetatividad de la red, realizando llamadas y enviando mensajes entre los abonados. 


# Materiales necesarios  
1. Ubuntu con OpenBTS instalado
2. Tarjeta USRP con cable USB 3.0
3. Telefonos celulares con conectividad de datos  

# Otra documentación

* Estandar GSM

# Procedimiento  

Para esta actividad es necesario tener abiertas 3 terminales (por facilidad entre procedimientos), en una se debe lanzar la interfaz de configuración openbts, la segunda es para agregar nuevos abonados, la tercera para observar el comportamiento del servicio Asteris.  

Es recomendado, antes de empezar el procedimiento, verificar que la red BTS esté operando normalmente

## Aprovisionamiento de servicio manualmente a nuevos usuarios de la red

#### **1.**  Borrar los abonados que se configuraron automaticamente con anterioridad  

La idea es que los abonados a la red solamente sean los que se desean tener, es decir, se debe tener el control de quien puede y quien no, acceder a la red y usar los servicios de ésta, por lo que se debe garantizar el tener la base de datos limpia antes de comenzar.  

Buscar, en la carpeta donde se configuró OpenBTS, el folder llamado NodeManager, y desde la terminal ejecutar la siguiente instrucción

`./nmcli.py sipauthserve subscribers read` 

Si hay algun abonado, se muestra asi:  

`raw request: {"command":"subscribers","action":"read","key":"","value":""}`  
`raw response: {`  
	`"code" : 200,`  
	`"data" : [`  
		`{`
			`"imsi" : "IMSI732123623601780",`  
			`"msisdn" : "32323232",`  
			`"name" : "LUIS"`  
		`}`  
	`]`  
`}`  

Se debe tener en cuenta

 * --  name, nombre al abonado, entre comillas dobles.
 * --  imsi, número unico de la sim card, que se obtiene desde openbts
 * --  msisdn, el número telefónico que se va asignar al abonado  

Acto seguido se procede a borrar cada uno de los abonados suscritos, con la siguiente instrucción:

`./nmcli.py sipauthserve subscribers delete imsi`  

con esta instruccion se mostrara en pantalla los abonados que estan ya suscritos a la red.  


#### **1.**  deshabilitar la conexión automática de dispositivos a la red  

Desde la interfaz de configuración OpenBTS ejecutar  

`unconfig Control.LUR.OpenRegistration`  

#### **2.** intentar conectar el teléfono a la red, obviamente la conexión no va a ser exitosa.  

#### **3.** capturar el número IMSI de la simcard desde openbts  

`tmsis`  

En la tabla mostrada aparece el **IMSI**, el **IMEI** y una casilla que dice **AUTH**, debe aparecer un 0 (cero), indicando que el número no tiene permitido conectarse a la red.  

#### **4.** crear el abonado manualmente en la red, otorgando un número telefónico  

Desde la segunda terminal, en la carpeta ~/NodeManager, ejecutar  

`./nmcli.py sipauthserve subscribers create name imsi msisdn`  

Se debe tener en cuenta  

 * -- donde dice name, se coloca nombre al abonado, entre comillas dobles.  
 * -- en donde dice imsi, se debe colocar el numero obtenido en (3), y con las letras IMSI en mayúscula antecediendo el numero  
 * -- donde dice msisdn, se coloca el número telefónico que se va asignar al abonado  

Ejemplo completo con unos valores arbitrarios  

`./nmcli.py sipauthserve subscribers create "LUIS" IMSI732123623601780 32323232`  

Luego, y si realizó correctamente los pasos anteriores, ya puede conectar el teléfono a la red, inténtelo, de lo contrario repita los pasos anteriores.  

Nuevamente, en la interfaz de configuración openbts, ejecutar  

`tmsis`  

Y el valor de AUTH debió cambiar de 0 (cero) a 1 (uno), esto significa que el abonado ya está aprovisionado dentro de la red y puede usar los servicios.      

Al conectarse, envíe un SMS al número 411, con un texto cualquiera, en seguida recibirá una respuesta de la red indicando su IMSI, número telefónico otorgado y el texto que envió originalmente.      

Ahora, con este mismo método, proceda a conectar varios teléfonos, con el fin de probar el módulo de llamadas entre abonados de la red.    

## Prueba de llamadas a través de Asterisk entre usuarios de la red  

#### 1. abra una terminal nueva, (no cierre la terminal donde está la interfaz de configuración de openbts, ni la terminal desde donde esta creando los abonados a la red)  

#### 2. garantice que el servicio de asterisk esta ejecutándose, para ello verifique según el sistema operativo que está usando la configuración correcta.  

#### 3. ejecute en la terminal el comando  

`sudo asterisk -vvvvvr`  

asterisk es un sistema de aprovisionamiento PBX sobre IP, en este caso se usa el protocolo SIP, al ejecutar la interfaz de asterisk con verbose (modo detallado) aparece el estado de la llamada, el IMSI que establece la llamada, el IMSI que recibe la llamada, el identificador completo de red (MCC MNC LAC CI) donde

**MCC, Mobile Country Code, codigo del país**
**MNC, Mobile Network Code, código de la red**
**LAC, Location Area Code, código del área de localización de la celda de transmisión**
**CI, Cell ID, codigo de identificación de la celda que está transmitiendo**

(Como recomendación no modificar estos valores, ya que se está trabajando con una red de prueba y colocar valores comerciales puede acarrear multas y las sanciones que determinen las leyes vigentes).




