A continuación se describe de manera general el procedimiento a seguir para instalar el Sistema Operativo [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) en la Raspberry Pi:

1.	Adquirir una memoria Micro SD clase 4 de 8 GB, como mínimo. Nuestro equipo utilizó una tarjeta microSDHC de 32 GB marca [Kingston](http://www.kingston.com/latam/flash/microsd_cards/sdc4).
2.	Preparar la memoria Micro SD para copiar la imagen del Sistema Operativo.
- Descargar e instalar [SD Card Formatter](https://www.sdcard.org/downloads/formatter_4/index.html).
- Conectar la memoria Micro SD a la computadora `Unidad D:`.
- Ejecutar el programa `SDFormatter`.
- Seleccionar la unidad que corresponda a la memoria Micro SD recién conectada `Drive: D:`.
- Seleccionar la opción de borrado completo para el tipo de formato `FORMAT TYPE: FULL (Erase)`.
- Habilitar la opción de ajuste de tamaño de formato `FORMAT SIZE ADJUSTMENT: ON`.
- Iniciar el proceso borrado y formato.
- Listo.
<p align="center">
<img src="https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/sdformatter.gif" alt="Instalación-Paso-2">
</p>

3.	Entrar a la página https://www.raspberrypi.org/downloads/raspbian/ y descargar la imagen del Sistema Operativo Raspbian  *RASPBIAN JESSIE WITH PIXEL* abril 2017, kernel 4.4, la cual corresponde a la versión estable más reciente al momento de redactar este documento. El nombre del archivo es `2017-04-10-raspbian-jessie.zip`.
<p align="center">
<img src="https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/raspbian.png" width="462" alt="Instalación-Paso-3">
</p>

4. Copiar la imagen del Sistema Operativo a la memoria Micro SD.
- Descargar e instalar [Etcher](https://etcher.io/).
- Conectar la memoria Micro SD a la computadora.
- Ejecutar el programa `Etcher`.
- Seleccionar el archivo `2017-04-10-raspbian-jessie.zip` descargado.
- Seleccionar la tarjeta Micro SD a la que se va a copiar la imagen.
- Click en *Flash!* para iniciar la copia de la imagen a la tarjeta Micro SD.
- Al terminar la copia, inicia un proceso de validación para verificar que no haya errores.
- Listo.
<p align="center">
<img src="https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/etcher.gif" alt="Instalación-Paso-4">
</p>
