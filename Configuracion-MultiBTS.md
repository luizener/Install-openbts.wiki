# ***Instalacion de varios modulos OpenBTS, como un sistema MultiBTS***

El sistema OpenBTS funciona en un entorno de laboratorio, debido al corto alcance que se logre a traves de las antenas instaladas, pero en un entorno real es necesario tener una mayor cobertura de la red, la forma de hacerlo es interconectando varios sistemas, configurados a una sola central de servicios (entiendase central de servicio como el conjunto de servicios de registro de usuarios sipauthserve, servicio de mensajeria smqueue y servicio de llamadas Asterisk) que va a manejar toda la informacion que generen las torres, teniendo un solo punto de control y mayor cobertura de acceso a la red. En las torres no es necesario tener instalado los servicios de llamada, mensajes y registro, debido a que estos procesos los va a llevar a cabo la central de servicios. Si se instalo OpenBTS tal y como se explico en el apartado anterior, solamente es necesario ejecutar las siguientes instrucciones:

_$ sudo apt-get remove sipauthserve    
$ sudo apt-get remove sipauthserve    
$ sudo apt-get remove asterisk_    

Si hasta ahora se esta instalando OpenBTS, se recomienda en el momento de realizar la compilacion, cambiar el comando de la terminal por el que se muestra a continuacion

_$ ./build.sh B210 openbts_    

Asi solo se compila el paquete necesario, y luego se instala tal y como va la guia anterior 

A partir de aqui es necesario entender que cada servicio se comunica con OpenBTS a traves de SIP (Session Initiation Protocol), por lo que es necesario que, fisicamente, cada equipo a conectar este en la misma red , en este caso se usa una red WIFI para pruebas, la seleccion de cada IP se muestra a continuacion

para el equipo central y torre 1 de servicios se designa la IP ***10.17.7.176***     
para la torre 2 se designa la IP ***10.17.6.117***,      
  
De debe verificar que exista ping entre las maquinas, de lo contrario no se va a poder configurar adecuadamente cada uno de los sistemas independientes.

Por defecto , la instalacion inicial de OPenBTS, conlleva intrinsecamente la conexion por ***127.0.0.1***, (localhost) indicando que los servicios van dentro del mismo equipos, es necesario cambiar esta configuracion por la de la central de servicios, asi, a traves de la red, cada OpenBTS independiente sabra hacia que IP migrar el trafico que se genere, la configuracion se muestra a continuacion:

Para la torre 1, primero se asigna manualmente la IP indicada  e iniciar el servicio OpenBTS (necesario tener conectado la USRP y activado el servicio OpenBTS), se ingresa a la interfaz de configuracion de OpenBTS

_$ sudo start openbts_     
_$ ./OpenBTSCLI_     

Seleccionar los parametros de configuracion para la red deseados, los cuales son previamente seleccionados, sabiendo que para cada torre OpenBTS debe haber parametros identicos y parametros diferentes, segun criterios que se muestran a continuacion:

Los parametros iguales para la red son

_GSM.Identity.MCC_     
_GSM.Identity.MNC_     
_GSM.Identity.BSIC.NCC_      
_GSM.CellSelection.NCCsPermitted_     
_GSM.Identity.ShortName_         

Los parametros diferentes se muestran a continuacion    
para la torre 1 se tiene

_GSM.Identity.LAC_    
_GSM.Identity.CI_    
_GSM.Identity.BSIC.BCC_       
_GSM.Radio.C0_    

se va a cambiar la IP de OpenBTS, por la IP asignada al equipo

_> config SIP.Local.IP 10.17.7.176_         
_> config SIP.Proxy.Registration 10.17.7.176:5064_    
_> config SIP.Proxy.SMS 10.17.7.176:5063_    
_> config SIP.Proxy.Speech 10.17.7.176:5060_    
_> config SIP.Port 5062_    

Es muy importante que los puertos sean correctamente asignados, ya que asi se sabe a que servicio pertenece el trafico generado, de lo contrario se presentara perdida de datos o errores de conectividad.

Como se esta cambiando la IP de conexion, es necesario que Asterisk conozca esta nueva configuracion, editando el archivo sip-custom-context.conf que se encuentra en /etc/asterisk, con la siguente informacion

_[00101100010]\(optionsBTS,CodecBTS\); el dato en llaves es [MCC MNC LAC CI], preconfigurados de cada torre OpenBTS     
                host=10.17.7.176   ; IP de la torre a configurar     
                port=5062         ; siempre debe ser puerto 5062_     

Esta configuracion se repite para cada torre OpenBTS a incluir en la red.

Los parametros de la torre 2 se muestran a continuacion

_> config SIP.Local.IP 10.17.6.117_     
_> config SIP.Proxy.Registration 10.17.7.176:5064_     
_> config SIP.Proxy.SMS 10.17.7.176:5063_     
_> config SIP.Proxy.Speech 10.17.7.176:5060_     
_> config SIP.Port 5062_     

Acto seguido, cada torre debe conocer las torres adyacentes, con el fin de que automaticamente un elefono que se encuentra en la red pase de la cobertura de una torre a la otra (haya handover)

En la interfaz de Cada openbts se agregan los vecinos como se muestra a continuacion
en la torre 1    
\> config GSM.Neighbors 10.17.6.117    
y en la torre 2    
\> config GSM.Neighbors 10.17.7.176    

Se verifica que las torres adyacentes esten configuradas usando el comando    
\> neighbors    

En una llamada se verifica a traves de que torre se esta llamando, al usar el comando

\> chans -l    

El comando anterior tambien indica si el telefono esta al alcance de la torre, el RSSI, la ganancia en dB, si hay otras torres en cobertura al telefono, el sistema automaticamente transfiere la informacion de conexion hacia la torre que mejor cobertura de en el instante dado al telefono, (de acuerdo a los parametros mencionados anteriormente) es en ese momento, en que el telefono deja de ser aprovisionado por una torre y empieza a intrcambiar dos con otra torre, que hay handver.

Cabe mencionar que la verificacion de aprovisionamiento de cada torre BTS se hace aproximadamente cada 0.6 segundos, mientras que el tiempo (en segundos) entre una torre BTS y otra para handover puede ser configurado usando el comando

\> GSM.Handover.FailureHoldoff    

OpenBTS presenta otros valores preestablecidos para la configuracion de Handover, pero advierte al intentar cambiar un valor que solamente se haga para una red establecida y que requiera de configuraciones particulares.


## Problemas de conexion al hacer Handover    

Se encontro que la conexion de handover funciona con las configuraciones realizadas para cada torre BTS incluida en la topologia (pruebas de laboratorio), pero presenta inconsistencias al momento de realizar el cambio de torre ya que en algunos casos una torre no deja de aprovisionar los telefonos no importa que tan lejos de ella se encuentre y asi se este cerca de la ortra torre, para ello es necesario comenzar a cambiar los valores por defecto de cada configuracion de handover, adicionalmente en algunos casos, aunque aparece el handover exitoso, se pierde la comunicacion torre-telefono (no hay voz), al parecer por lentitud de Asterisk en cambiar la IP que tiene como enlace el telefono, (pendiente por instalar y configurar freeswitch para hacer pruebas, segun el foro tiene una mayor velocidad de repuesta ante estos casos).

# ----