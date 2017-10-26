# Introducción  

GSM son las siglas de Global System for Mobile communications (Sistema Global para las comunicaciones Móviles), es el sistema de teléfono móvil digital más utilizado y el estándar de facto para teléfonos móviles en Europa.

Definido originalmente como estándar Europeo abierto para que una red digital de teléfono móvil soporte voz, datos, mensajes de texto y roaming en varios paises. El GSM es ahora uno de los estándares digitales inalámbricos 2G más importantes del mundo. El GSM está presente en más de 160 países y según la asociación GSM, tienen el 70 por ciento del total del mercado móvil digital.

La interfaz de radio de GSM se ha implementado en diferentes bandas de frecuencia.
Banda 	Nombre 	Canales 	Uplink (MHz) 	Downlink (MHz) 	Notas
GSM 850 	GSM 850 	128 - 251 	824,0 - 849,0 	869,0 - 894,0 	Usada en los EE.UU., Sudamérica y Asia.
GSM 900 	P-GSM 900 	0-124 	890,0 - 915,0 	935,0 - 960,0 	La banda con que nació GSM en Europa y la más extendida
E-GSM 900 	974 - 1023 	880,0 - 890,0 	925,0 - 935,0 	E-GSM, extensión de GSM 900
R-GSM 900 	n/a 	876,0 - 880,0 	921,0 - 925,0 	GSM ferroviario (GSM-R).
GSM1800 	GSM 1800 	512 - 885 	1710,0 - 1785,0 	1805,0 - 1880,0 	
GSM1900 	GSM 1900 	512 - 810 	1850,0 - 1910,0 	1930,0 - 1990,0 	Usada en Norteamérica, incompatible
con GSM-1800 por solapamiento de bandas.

# Descripción de la actividad  

* 1. Averiguar en que frecuencia trabaja el operador de telefonía al que esta inscrito el telefono a usar en la práctica.  
* 2. Determinár por medio de la experimentación los canales de uplink y downlink que el operador asigna a la linea analizada  


# Materiales necesarios  
* 1. Ubuntu GNURADIO 16.04  
* 2. Tarjeta USRP con cable USB 3.0
* 3. Telefono célular con conectividad de datos  

# Otra documentación

* Estandar GSM

# Procedimiento

## 1. Ejecutár el script para pruebas

En una terminal, ejecutár el siguiente comando 
 
`uhd_fft --freq 850M -s 25M`

Tener en cuenta que `--freq` es la frecuencia a analizár y `-s` es el sampling rate, cambiar de acuerdo al operador de telefonía con el que van a realizár las pruebas.

Se abre una ventana desde la cuál se puede observar el espectro en la frecuencia y rango seleccionado, desde esta se encuentran las opciones de cambio de frecuencia ( RX Tune Frequency), ganancia (RX gain) y Sampling rate.


## 2. Identificar en que canal esta operando el telefono, tanto en uplink cómo en downlink  
Se sabe que un dispositivo movil debe funcionar en dos canales diferentes, uno para uplink y otro para downlink, aqui sencillamente deben usar el movil para ver un video, con esto se garantiza operatividad del canal de downlink o pueden realizar una videollamada 