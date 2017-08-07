Objetivo
---
El proyecto final de la materia de Cómputo de Alto Desempeño consiste en crear un clúster usando 5 placas Raspberry Pi y establecer la comunicación en paralelo entre los dispositivos conectados. A continuación se describen los archivos y detalles necesarios para su implementación y ejecución.

Requisitos
---
- 5 placas Raspberry Pi funcionando correctamente y conectadas a una red local.
- 5 dispositivos (4 sensores y 1 cámara) conectados a su respectiva Raspberry Pi y funcionando correctamente.
- Acceso a las Raspberry Pi por SSH.
- Comunicación en paralelo, haciendo uso de la librería MPI.
- Un script para su ejecución.

Sensores
---
Para este proyecto se usaron 4 sensores y una cámara para estimular la comunicación entre todos los procesos conectados al clúster de 5 Raspberry Pi. La distribución de los dispositivos quedó de la siguiente forma:
- __Raspberry Pi 1__. Hostname: `rpi-lania1`. Sensor de movimiento.
- __Raspberry Pi 2__. Hostname: `rpi-lania2`. Sensor de temperatura y humedad.
- __Raspberry Pi 3__. Hostname: `rpi-lania3`. Sensor de distancia.
- __Raspberry Pi 4__. Hostname: `rpi-lania4`. Cámara.
- __Raspberry Pi 5__. Hostname: `rpi-lania5`. Sensor de intensidad luminosa.

Implementación
---
Como ya se mencionó, el objetivo de este proyecto es establecer la comunicación en paralelo entre las 5 Raspberry Pi. Cada dispositivo tiene asociado un sensor (o la cámara en el caso de la Raspberry Pi 4). Lo que se determinó para este proyecto es lo siguiente:
- Cada Raspberry Pi va a tener asociado 2 _slots_ (o subprocesos), a excepción de las Raspberry Pi 1 y 4. Cada subproceso va a realizar una tarea específica:
    * Monitorear (realizar lecturas) del sensor, o
    * Esperar las peticiones que solicite algún otro proceso.
- Los subprocesos que se encarguen de monitorear su respectivo sensor, van a reaccionar ante una situación en particular (dependiendo de cada sensor):
    * Para el caso del sensor de movimiento, reaccionará en caso de que detecte algún movimiento.
    * Para el caso del sensor de temperatura y humedad, reaccionará en caso de que la temperatura detectada sea mayor que 25°.
    * Para el caso del sensor de distancia, reaccionará en caso de que la distancia detectada sea menor o igual a 2m (200 cm).
    * Para el caso del sensor de intensidad luminosa, reaccionará en caso de que la intensidad luminosa detectada sea menor a 3 (oscuridad).
- Cuando alguno de los subprocesos mencionados en el punto anterior reaccione, enviará una petición a los subprocesos que se encargan de esperar peticiones.
- Los subprocesos que esperan peticiones realizarán lo siguiente:
    * Determinar el proceso que realiza la petición.
    * Hacer una única lectura de su respectivo sensor o, en el caso de la cámara, tomar una foto y guardarla como imagen en blanco y negro.
    * Envíar una respuesta con los datos leídos o comunicarle al proceso que hizo la petición que la tarea se realizó con éxito.
- Cuando el subproceso que espera peticiones termina su labor y se lo comunica al proceso que hizo la solicitud, se muestran en pantalla los datos recibidos.
- Para el caso de la Raspberry Pi 1, se tomó la determinación de que solamente tendrá 1 subproceso encargado de monitorear su respectivo sensor, puesto que no tiene sentido que espere peticiones para comunicar si hubo o no movimiento en el momento de la petición.
- Para el caso de la Raspberry Pi 4, al no ser un sensor como tal, no tendría 1 subproceso que se encargue de estar monitoreando, pero sí tendría 1 subproceso encargado de esperar las peticiones de los demás.
- Para el caso de las Raspberry Pi 2, 3 y 5, se van a ejecutar en paralelo los 2 subprocesos mencionados previamente.
- Lo cual da un total de 8 subprocesos distribuidos de la siguiente forma:

    * __(1) Raspberry Pi 1 / Subproceso 1__. Sensor de movimiento : monitoreando sensor.
    * __(2) Raspberry Pi 2 / Subproceso 1__. Sensor de temperatura y humedad : monitoreando sensor.
    * __(3) Raspberry Pi 2 / Subproceso 2__. Sensor de temperatura y humedad : esperando peticiones.
    * __(4) Raspberry Pi 3 / Subproceso 1__. Sensor de distancia : monitoreando sensor.
    * __(5) Raspberry Pi 3 / Subproceso 2__. Sensor de distancia : esperando peticiones.
    * __(6) Raspberry Pi 4 / Subproceso 1__. Cámara : esperando peticiones.
    * __(7) Raspberry Pi 5 / Subproceso 1__. Sensor de intensidad luminosa : monitoreando sensor.
    * __(8) Raspberry Pi 5 / Subproceso 2__. Sensor de intensidad luminosa : esperando peticiones.

Comunicación en paralelo
---
Como ya se mencionó anteriormente, la comunicación en paralelo se hace mediante la librería MPI. Se requiere ejecutar un script desde un proceso definido como `master` que iniciará la comunicación hacia el resto de los procesos, denominados `slave`.
Para lograr este propósito es necesario asociar a cada uno de los subprocesos definidos en la sección anterior con un `rank` en particular, es decir, definir un identificador para cada subproceso involucrado en la comunicación en paralelo.
Esto se logra con un archivo denominado `rankfile` de la siguiente manera:

```
rank 0=rpi-lania1.local slot=0
rank 1=rpi-lania2.local slot=0
rank 2=rpi-lania2.local slot=1
rank 3=rpi-lania3.local slot=0
rank 4=rpi-lania3.local slot=1
rank 5=rpi-lania4.local slot=0
rank 6=rpi-lania5.local slot=0
rank 7=rpi-lania5.local slot=1
```
[Descargar rankfile](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/Proyecto/rankfileproyecto)

Como se puede apreciar, cada Raspberry Pi tiene asociada un `slot` y un `rank` en particular. Por conveniencia, se determinó que la Raspberry Pi 1 servirá como el host `master`.

Para que sea posible hacer uso de slots para la ejecución del script en paralelo, es necesario definir en un archivo denominado `hostfile`, la distribución de slots por cada host, de la siguiente manera:

```
rpi-lania1.local slots=1
rpi-lania2.local slots=2
rpi-lania3.local slots=2
rpi-lania4.local slots=1
rpi-lania5.local slots=2
```
[Descargar hostfile](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/Proyecto/hostfileproyecto)

En el script que se mostrará en la siguiente sección, se identifica claramente la labor de cada subproceso, según el `rank` que tiene asociado.

Script
---
El script que permite la comunicación en paralelo entre las 5 Raspberry Pi quedó implementado de la siguiente manera:

```python
#!/usr/bin/env python
import sys, os
import time
import smbus
import RPi.GPIO as GPIO
from mpi4py import MPI

comm = MPI.COMM_WORLD
rank = comm.Get_rank()
size = comm.Get_size()
name = MPI.Get_processor_name()

# ranks:
# 0 = rpi-lania1.local slot=0 ~ Sensor de movimiento : monitoreando sensor
# 1 = rpi-lania2.local slot=0 ~ Sensor de temperatura y humedad : monitoreando sensor
# 2 = rpi-lania2.local slot=1 ~ Sensor de temperatura y humedad : esperando peticiones
# 3 = rpi-lania3.local slot=0 ~ Sensor de distancia : monitoreando sensor
# 4 = rpi-lania3.local slot=1 ~ Sensor de distancia : esperando peticiones
# 5 = rpi-lania4.local slot=0 ~ Camara : esperando peticiones
# 6 = rpi-lania5.local slot=0 ~ Sensor de intensidad luminosa : monitoreando sensor
# 7 = rpi-lania5.local slot=1 ~ Sensor de intensidad luminosa : esperando peticiones

GPIO.cleanup()
GPIO.setmode(GPIO.BCM)
GPIO.setup(26, GPIO.IN)

TRIG=23
ECHO=24
PINBUZZER=18
inicia_pulso=0
termina_pulso=0

GPIO.setup(PINBUZZER, GPIO.OUT)
GPIO.setup(TRIG, GPIO.OUT)
GPIO.setup(ECHO, GPIO.IN)

if rank == 0:
    # Sensor de movimiento : monitoreando sensor

    while True:
        if GPIO.input(26):
            print name, 'Lectura movimiento'

            # Proceso que hace la peticion
            data_peticion = rank

            comm.send(data_peticion, dest=2, tag=11)
            recv_data = comm.recv(source=2, tag=11)
            print name, 'Temperatura recibida: ', recv_data['temperatura']

            comm.send(data_peticion, dest=4, tag=12)
            recv_data = comm.recv(source=4, tag=12)
            print name, 'Distancia recibida: ', recv_data['distancia']

            comm.send(data_peticion, dest=5, tag=13)
            recv_data = comm.recv(source=5, tag=13)
            print name, 'Status de Operacion:', recv_data['imagen']

            comm.send(data_peticion, dest=7, tag=14)
            recv_data = comm.recv(source=7, tag=14)
            print name, 'Intensidad de Luz:', recv_data['intensidad']

            time.sleep(6)

elif rank == 1:
    # Sensor de temperatura y humedad : monitoreando sensor

    import Adafruit_DHT

    umbral_temperatura = 25.0

    while True:
        humidity, temperature = Adafruit_DHT.read_retry(11, 4)
        if temperature > umbral_temperatura:
            print name, 'Lectura temperatura y humedad'

            # Proceso que hace la peticion
            data_peticion = rank

            comm.send(data_peticion, dest=4, tag=12)
            recv_data = comm.recv(source=4, tag=12)
            print name, 'Distancia recibida: ', recv_data['distancia']

            comm.send(data_peticion, dest=5, tag=13)
            recv_data = comm.recv(source=5, tag=13)
            print name, 'Status de Operacion:', recv_data['imagen']

            comm.send(data_peticion, dest=7, tag=14)
            recv_data = comm.recv(source=7, tag=14)
            print name, 'Intensidad de Luz:', recv_data['intensidad']

elif rank == 2:
    # Sensor de temperatura y humedad : esperando peticiones

    import Adafruit_DHT

    while True:
        # Proceso que hizo la peticion
        data_peticion = comm.recv(source=MPI.ANY_SOURCE, tag=11)

        humidity, temperature = Adafruit_DHT.read_retry(11, 4)
        data_temp = {'temperatura': temperature, 'humedad': humidity}

        # Enviar respuesta al proceso que hizo la peticion
        comm.send(data_temp, dest=data_peticion, tag=11)

elif rank == 3:
    # Sensor de distancia : monitoreando sensor

    umbral_distancia = 200

    while True:
        #Trigger inicia el pulso
        GPIO.output(TRIG, True)
        #Duracion del pulso 10 micro segundos
        time.sleep(6)
        #Desactiva el pulso
        GPIO.output(TRIG, False)
        #Se guarda el tiempo en segundos
        inicia_pulso = time.time()

        #Muentras la recepcion (echo) este en 0,toma el tiempo del inicio del pulso
        while GPIO.input(ECHO)==0:
            inicia_pulso = time.time()

        #Cuando se reciba el rebote del pulso en echo, se toma el tiempo de final del pulso
        while GPIO.input(ECHO)==1:
            termina_pulso = time.time()
            #Calcular el tiempo que transcurrio
            duracion  = termina_pulso - inicia_pulso

        #Calculo de distancia (tiempo * velocidad del sonido cm/s)/2  **porque es ida y vuelta
        distancia = 0
        distancia = duracion*34300
        distancia= distancia/2

        if distancia <= umbral_distancia:
            print name, 'Lectura distancia'

            # Proceso que hace la peticion
            data_peticion = rank

            comm.send(data_peticion, dest=2, tag=11)
            recv_data = comm.recv(source=2, tag=11)
            print name, 'Temperatura recibida: ', recv_data['temperatura']

            comm.send(data_peticion, dest=5, tag=13)
            recv_data = comm.recv(source=5, tag=13)
            print name, 'Status de Operacion:', recv_data['imagen']

            comm.send(data_peticion, dest=7, tag=14)
            recv_data = comm.recv(source=7, tag=14)
            print name, 'Intensidad de Luz:', recv_data['intensidad']

elif rank == 4:
    # Sensor de distancia : esperando peticiones

    while True:
        # Proceso que hizo la peticion
        data_peticion = comm.recv(source=MPI.ANY_SOURCE, tag=12)

        #Trigger inicia el pulso
        GPIO.output(TRIG, True)
        #Duracion del pulso 10 micro segundos
        time.sleep(6)
        #Desactiva el pulso
        GPIO.output(TRIG, False)
        #Se guarda el tiempo en segundos
        inicia_pulso = time.time()

        #Muentras la recepcion (echo) este en 0,toma el tiempo del inicio del pulso
        while GPIO.input(ECHO)==0:
            inicia_pulso = time.time()

        #Cuando se reciba el rebote del pulso en echo, se toma el tiempo de final del pulso
        while GPIO.input(ECHO)==1:
            termina_pulso = time.time()
            #Calcular el tiempo que transcurrio
            duracion  = termina_pulso - inicia_pulso

        #Calculo de distancia (tiempo * velocidad del sonido cm/s)/2  **porque es ida y vuelta
        distancia = 0
        distancia = duracion*34300
        distancia= distancia/2
        data_temp = {'distancia': distancia}

        # Enviar respuesta al proceso que hizo la peticion
        comm.send(data_temp, dest=data_peticion, tag=12)

elif rank == 5:
    # Camara : esperando peticiones

    import picamera
    import cv2
    from datetime import datetime
    import numpy as np
    import pylab

    while True:
        # Proceso que hizo la peticion
        data_peticion = comm.recv(source=MPI.ANY_SOURCE, tag=13)

        hora = datetime.now().strftime('%H:%M:%S.%F')[:-3]
        camara = picamera.PiCamera()
        camara.capture(hora + ".jpg")
        camara.close()

        ruta = "/home/pi/comades/python/"+str(hora)+".jpg"
        foto = cv2.imread(ruta)
        imgGris = cv2.cvtColor(foto,cv2.COLOR_BGR2GRAY)
        cv2.imwrite("/home/pi/comades/python/gris.png",imgGris)
        data_img = {'imagen': "Foto " + str(hora) + ".jpg tomada con exito"}

        # Enviar respuesta al proceso que hizo la peticion
        comm.send(data_img, dest=data_peticion, tag=13)

elif rank == 6:
    # Sensor de intensidad luminosa : monitoreando sensor

    import smbus
    import time
    DEVICE = 0x23

    ONE_TIME_HIGH_RES_MODE_1 = 0X20
    bus = smbus.SMBus(1)

    def convertToNumber(data):
        return ((data[1] + (256 * data[0])) / 1.2)

    def readLight(addr=DEVICE):
        data = bus.read_i2c_block_data(addr,ONE_TIME_HIGH_RES_MODE_1)
        return convertToNumber(data)

    umbral_intensidad = 5.0 # modificar a conveniencia

    while True:
        medida = readLight()
        if medida < umbral_intensidad: # modificar a conveniencia
            print name, 'Lectura intensidad luminosa'

            # Proceso que hace la peticion
            data_peticion = rank

            comm.send(data_peticion, dest=2, tag=11)
            recv_data = comm.recv(source=2, tag=11)
            print name, 'Temperatura recibida: ', recv_data['temperatura']

            comm.send(data_peticion, dest=4, tag=12)
            recv_data = comm.recv(source=4, tag=12)
            print name, 'Distancia recibida: ', recv_data['distancia']

            comm.send(data_peticion, dest=5, tag=13)
            recv_data = comm.recv(source=5, tag=13)
            print name, 'Status de Operacion:', recv_data['imagen']
        else:
            readLight()

        time.sleep(0.5)

elif rank == 7:
    # Sensor de intensidad luminosa : esperando peticiones

    import smbus
    import time
    DEVICE = 0x23

    ONE_TIME_HIGH_RES_MODE_1 = 0X20
    bus = smbus.SMBus(1)

    def convertToNumber(data):
        return ((data[1] + (256 * data[0])) / 1.2)

    def readLight(addr=DEVICE):
        data = bus.read_i2c_block_data(addr,ONE_TIME_HIGH_RES_MODE_1)
        return convertToNumber(data)

    while True:
        # Proceso que hizo la peticion
        data_peticion = comm.recv(source=MPI.ANY_SOURCE, tag=14)

        medida = readLight()
        data = {'intensidad': medida}

        # Enviar respuesta al proceso que hizo la peticion
        comm.send(data, dest=data_peticion, tag=14)

    # time.sleep(6)

GPIO.cleanup()
```
[Descargar script](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/Proyecto/comadesproyecto.py)

Ejecución
---
Para ejecutar el script e iniciar la comunicación en paralelo, basta con correr el siguiente comando en la terminal del host `master`, es decir, en la Raspberry Pi con hostname `rpi-lania1`:

```
mpirun.openmpi -np 8 -hostfile hostfileproyecto --rankfile rankfileproyecto python comadesproyecto.py
```
