Aprovisionamiento de servicio manualmente a nuevos usuarios de la red

1. deshabilitar la conexión automática de dispositivos a la red

unconfig Control.LUR.OpenRegistration

2. intentar conectar el teléfono a la red, obviamente la conexión no va a ser exitosa.

3. capturar el número IMSI de la simcard desde openbts

tmsis

En la tabla mostrada aparece el IMSI, el IMEI y una casilla que dice AUTH, debe aparecer un 0 (cero), indicando que el número no tiene permitido conectarse a la red.

4. crear el abonado manualmente en la red, otorgando un número telefónico 

Desde una terminal, en la carpeta ~/NodeManager

./nmcli.py sipauthserve subscribers create name imsi msisdn

- es importante, para que quede agregado correctamente la sim a la red

 -- donde dice name, se puede colocar un nombre al abonado entre comillas dobles.
 -- en donde dice imsi, se debe colocar el numero obtenido en (3), y con las letras IMSI en mayúscula antecediendo el numero
 -- donde dice msisdn, se coloca el número telefónico que se va asignar al abonado

Ejemplo completo con unos valores arbitrarios

./nmcli.py sipauthserve subscribers create "LUIS" IMSI732123623601780 32323232

Luego, y si realizó correctamente los pasos anteriores, ya puede conectar el teléfono a la red, inténtelo, de lo contrario repita los pasos anteriores.

Nuevamente, en la interfaz de configuración openbts, ejecutar

tmsis

Y el valor de AUTH debió cambiar de 0 (cero) a 1 (uno), esto significa que el abonado ya está aprovisionado dentro de la red y puede usar los servicios.


Al conectarse, envíe un SMS al número 411, con un texto cualquiera, en seguida recibirá una respuesta de la red indicando su IMSI, número telefónico otorgado y el texto que envió originalmente.

Ahora, con este mismo método, proceda a conectar varios teléfonos, con el fin de probar el módulo de llamadas entre abonados de la red.

# Prueba de llamadas a través de Asterisk entre usuarios de la red

1. abra una terminal nueva, (no cierre la terminal donde está la interfaz de configuración de openbts, ni la terminal desde donde esta creando los abonados a la red)

2. garantice que el servicio de asterisk esta ejecutándose, para ello verifique según el sistema operativo que está usando la configuración correcta.

3. ejecute en la terminal el comando

  sudo asterisk -vvvvvr

-- que se pretende ver en este ejercicio
  asterisk es un sistema de aprovisionamiento PBX sobre IP, en este caso se usa el protocolo SIP, al ejecutar la interfaz de asterisk con verbose (modo detallado) aparece el estado de la llamada, el IMSI que establece la llamada, el IMSI que recibe la llamada, el identificador completo de red (MCC MNC LAC CI) donde

MCC, Mobile Country Code, codigo del país
MNC, Mobile Network Code, código de la red
LAC, Location Area Code, código del área de localización de la celda de transmisión
CI, Cell ID, codigo de identificación de la celda que está transmitiendo

(Como recomendación no modificar estos valores, ya que se está trabajando con una red de prueba y colocar valores comerciales puede acarrear multas y as sanciones que determinen las leyes vigentes).




