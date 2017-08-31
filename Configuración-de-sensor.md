A continuación, se describen los pasos realizados para configurar el sensor de humedad y temperatura y prueba de su funcionamiento.

1 . Conexión del sensor

2 . Instalación de librería

En primer lugar, se debe contar con la herramienta Git, en caso de no tener esta herramienta instalada en la Raspberry Pi, ejecutar el siguiente comando:

`sudo apt-get install git-core`

>Nota: En caso de que la instalación algún error, ejecutar `sudo apt-get update` e intentar nuevamente.

Para instalar la librería Adafruit DHT11 Python library

- Posicionarse en la carpeta `~/comades/python` mediante el comando `cd`.
- Ingresar el comando `git clone https://github.com/adafruit/Adafruit_Python_DHT.git` para descargar la librería.
- Cambiar al directorio `Adafruit_Python_DHT ` mediante el comando `cd`.
- Ingresar el comando `sudo apt-get install build-essential python-dev`.
- Después instalar la librería con el comando `sudo python setup.py install`.

