# Wiki Computo de alto desempeño.
### Equipo Lania 1.
### Mayo - Agosto 2017.

## Integrantes
__Jácome Delgao Joan Arturo<br>
Parra del Campo Brenda<br>
Viveros Martínez Yair<br>
Súarez Ramírez Rubén Alberto<br>
Zavaleta Ibarra Luis Abraham<br>__

#### Elementos requeridos para crear la supercomputadora. 
<li> Tarjeta Raspberry PI (para está práctica se utiliza la tipo PI 2)</li>
<li> Tarjeta MicroSD (para está practica se utiliza una de 32 GB)</li>
<li> Monitor con entrada HDMI</li>
<li> Cable HDMI <font color='red'> (Se recomienda no hacer uso de adaptadores HDMI debido al consumo de energía)</font></li>
<li> Teclado y mouse (conexión USB)</li>
<li> Cable UTP</li>
<li> Cargador de 5V</li>

## Etapa 1. Instalación del Sistema Operativo.
* Requieres descargar la imagen del sistema operativo Raspbien desde la siguiente URL: https://www.raspberrypi.org/downloads/
2. Al momento de realizar esta práctica se hace uso de la versión RASPBIAN JESSIE WITH PIXEL. Descarga el archivo .zip
3. Una vez que descargaste el archivo, se debe descomprimir y utilizar un programa generador de imágenes de disco. La opción más conocida para Windows es Win32 DIsk Imager.
4. Ejecutar el programa Win32 DIsk Imager en modo administrador.
5. Seleccionar el archivo .ISO que se obtuvo de descomprimir el archivo .zip
6. Seleccionar la tarjeta MicroSD donde se instalará la imagen.
7. Una vez que el sistema está cargado en la tarjeta, se puede proceder a insertarla cuidadosamente en la RaspPi

## Etapa 2. Conexión.
* Asegurate que el cargador cubre con los requisitos de voltaje, para que no causes un daño en la tarjeta.
2. Conecta todos los periféricos a la tarjeta RaspPi antes de conectar el cargador.
3. Una vez conectada la tarjeta se comienza a cargar el sistema operativo es sumamente importante no desconectar de la corriente durante esté paso de carga ya que se pueden provocar daños a la imagen.

## Etapa 3. Configuración. 
* Ingresar a una terminal de sistema operativo y ejecutar el comando :

**$ sudo raspi-config**

* Se mostrará una lista de opciones donde se selecciona ampliar la imagen
3. Dentro de la misma ventana de configuración del sistema se puede realizar el cambio de contraseña de acceso. Para este ejercicio se hace uso de la contraseña : **lania1**
4. Cambiar el hostname de la tarjeta para poder identificarla en la red, para este ejercicio se utiliza el comando: 