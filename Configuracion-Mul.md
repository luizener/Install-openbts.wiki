Instalacion de varios modulos OpenBTS, como un sistema MultiBTS

El sistema OpenBTS funciona en un entorno de laboratorio, debido al corto alcance que se logre a traves de las antenas instaladas, pero en un entorno real es necesario tener una mayor cobertura de la red, la forma de hacerlo es interconectando varios sistemas, configurados a una sola central de servicios (entiendase central de servicio como el conjunto de servicios de registro de usuarios sipauthserve, servicio de mensajeria smqueue y servicio de llamadas Asterisk) que va a manejar toda la informacion que generen las torres, teniendo un solo punto de control y mayor cobertura de acceso a la red.

A partir de aqui es necesario entender que cada servicio se comunica con OPenBTS a traves de SIP (Session Initiation Protocol), por lo que es necesario que, fisicamente, cada equipo a conectar este en la misma red , en este caso se usa una red WIFI para pruebas, la seleccion de cada IP se muestra a continuacion

para el equipo central y torre 1 de servicios se designa la IP 10.17.7.176
para la torre 2 se designa la IP 10.17.6.117

De debe verificar que exista ping entre las maquinas, de lo contrario no se va a poder configurar adecuadamente cada uno de los sistemas independientes.

Por defecto , la instalacion inicial de OPenBTS, conlleva intrinsecamente la conexion por 127.0.0.1, (localhost) indicando que los servicios van dentro del mismo equipos, es necesario cambiar esta configuracion por la de la central de servicios, asi, a traves de la red, cada OpenBTS independiente sabra hacia que IP migrar el trafico que se genere, la configuracion se muestra a continuacion:

Para la torre 1, primero se asigna manualmente la IP indicada  e iniciar el servicio OpenBTS (necesario tener conectado la USRP y activado el servicio OpenBTS), se ingresa a la interfaz de configuracion de OpenBTS

$ sudo start openbts
$ ./OpenBTSCLI

se va a cambiar la IP de OpenBTS, por la IP asignada al equipo

> config SIP.Local.IP 10.17.7.176
> config SIP.Proxy.Registration 10.17.7.176:5064
> config SIP.Proxy.SMS 10.17.7.176:5062
> config SIP.Proxy.Speech 10.17.7.176:5060
> config SIP.Port 5062

Es muy importante que los puertos sean correctamente asignados, ya que asi se sabe a que servicio pertenece el trafico generado, de lo contrario se presentara perdida de datos o errores de conectividad.

Como se esta cambiando la IP de conexion , es necesario que Asterisk conozca esta nueva configuracion, editando el archivo sip-custom-context.conf que se encuentra en /etc/asterisk con la siguente informacion

[00101100010](optionsBTS,CodecBTS); el dato en llaves es [MCC MNS LAC CI], preconfigurados de cada torre OpenBTS
                host=10.17.7.56   ; IP de la central de servicios 
                port=5062         ; siempre debe ser puerto 5062

