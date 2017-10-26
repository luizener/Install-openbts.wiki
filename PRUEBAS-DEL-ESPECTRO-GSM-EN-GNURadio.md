# Introducción  

# Descripción de la actividad

# Materiales necesarios

# Otra documentación

# Procedimiento

## 1. Ejecutar el script para pruebas

En una terminal, ejecutar el siguiente comando 
 
`uhd_fft --freq 850M -s 25M`

Tener en cuenta que `--freq` es la frecuencia a analizar y `-s` es el sampling rate, cambiar de acuerdo al operador de telefonía con el que van a realizár las pruebas.

Se abre una ventana desde la cuál se puede observar el espectro en la frecuencia y rango seleccionado, desde esta se encuentran las opciones de cambio de frecuencia ( RX Tune Frequency), ganancia (RX gain) y Sampling rate.


## 2. Identificar en que canal esta operando el telefono, tanto en uplink cómo en downlink  
Se sabe que un dispositivo movil debe funcionar en dos canales diferentes, uno para uplink y otro para downlink, aqui sencillamente deben usar el movil para ver un video, con esto se garantiza operatividad del canal de downlink o pueden realizar una videollamada 