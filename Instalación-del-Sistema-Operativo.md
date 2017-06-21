A continuación se describe de manera general el procedimiento a seguir para instalar el Sistema Operativo [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) en la Raspberry Pi:

1.	Adquirir una memoria SD clase 4 de 8 GB, como mínimo. Nuestro equipo utilizó una tarjeta microSDHC de 32 GB marca [Kingston](http://www.kingston.com/latam/flash/microsd_cards/sdc4).
2.	Preparar la memoria SD para copiar la imagen del Sistema Operativo.
> - Descargar e instalar [SD Card Formatter](https://www.sdcard.org/downloads/formatter_4/index.html).
> - Conectar la memoria SD a la computadora [*Unidad D:*]
> - Ejecutar el programa *SDFormatter*.
> - Seleccionar la unidad que corresponda a la memoria SD recién conectada [*Drive: D:*].
> - Seleccionar la opción de borrado completo para el tipo de formato [*FORMAT TYPE: FULL (Erase)*].
> - Habilitar la opción de ajuste de tamaño de formato [*FORMAT SIZE ADJUSTMENT: ON*].
> - Iniciar el proceso borrado y formato y esperar a que concluya.
<p align="center">
<img src="https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/sdformatter.gif" alt="Instalación-Paso-2">
</p>

3.	Entrar a la página https://www.raspberrypi.org/downloads/raspbian/ y descargar *RASPBIAN JESSIE WITH PIXEL* abril 2017, kernel 4.4, la cual corresponde a la versión estable más reciente al momento de redactar este documento.
<p align="center">
<img src="https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/raspbian.png" width="462" alt="Instalación-Paso-3">
</p>

4.	Descargar e instalar *Win32 Disk Imager*, de la página https://sourceforge.net/projects/win32diskimager/.
5.	Ejecutar el programa *Win32 Disk Imager* en modo administrador.
<p align="center">
<img src="https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/ejecución%20Win32_1.png" width="300" alt="Instalación-Paso-5">
</p>

6.	Utilizando *Win32 Disk Imager*, instalar en la memoria SD la imagen (archivo _.img_) descargada en el paso 3, como se observa a continuación:
<p align="center">
<img src="https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/ejecución%20Win32_2.png" width="300" alt="Instalación-Paso-6">
</p>

![](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/ejecución%20Win32_3.png)

![](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/ejecución%20Win32_4.png)

![](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/ejecución%20Win32_5.png)

![](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/ejecución%20Win32_6.png)

![](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/ejecución%20Win32_7.png)
