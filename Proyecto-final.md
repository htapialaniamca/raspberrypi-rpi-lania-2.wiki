Objetivo
---
El proyecto final de la materia de Cómputo de Alto Desempeño consiste en crear un clúster usando 5 placas Raspberry Pi y establecer la comunicación en paralelo entre los dispositivos conectados. A continuación se describen los archivos y detalles necesarios para su implementación y ejecución.

Requisitos
---
- 5 placas Raspberry Pi funcionando correctamente y conectadas una red local.
- 5 dispositivos (4 sensores y 1 cámara) conectados a su respectiva Raspberry Pi y funcionando correctamente.
- Acceso a las Raspberry PI por SSH.
- Comunicación en paralelo, haciendo uso de la librería MPI.
- Un script para su ejecución.

Sensores
---
Para este proyecto se usaron 4 sensores y una cámara para estimular la comunicación entre todos los procesos conectados al clúster de Raspberry Pi. La distribución de los dispositivos quedó de la siguiente forma:
- __Raspberry Pi 1__. Hostname: `rpi-lania1`. Sensor de movimiento.
- __Raspberry Pi 2__. Hostname: `rpi-lania2`. Sensor de temperatura y humedad.
- __Raspberry Pi 3__. Hostname: `rpi-lania3`. Sensor de distancia.
- __Raspberry Pi 4__. Hostname: `rpi-lania4`. Cámara.
- __Raspberry Pi 5__. Hostname: `rpi-lania5`. Sensor de intensidad luminosa.

Implementación
---
Como ya se mencionó, el objetivo de este proyecto es establecer la comunicación en paralelo entre las 5 Raspberry Pi. Cada dispositivo tiene asociado un sensor (o la cámara en el caso de la Raspberry Pi 4). Lo que se determinó para este proyecto es lo siguiente:
- Cada Raspberry Pi va a tener asociado 2 _slots_ (o subprocesos), a excepción de las Raspberry Pi 1 y 4. Cada subproceso va a realizar una tarea específica:
    * Monitorear (realizar lecturas) del sensor.
    * Esperar las peticiones que solicite algún otro proceso.
- Los subprocesos que se encarguen de monitorear su respectivo sensor, van a reaccionar ante una situación en particular (dependiendo de cada sensor):
    * Para el caso del sensor de movimiento, reaccionará en caso de que detecte algún movimiento.
    * Para el caso del sensor de temperatura y humedad, reaccionará en caso de que la temperatura detectada sea mayor que 25 °.
    * Para el caso del sensor de distancia, reaccionará en caso de que la distancia detectada sea menor o igual a 2m (200 cm).
    * Para el caso del sensor de intensidad luminosa, reaccionará en caso de que la intensidad luminosa detectada sea menor a 3 (oscuridad).
- Cuando alguno de los subprocesos mencionados en el punto anterior reaccioné, enviará una petición a los subprocesos que se encargan de esperar peticiones.
- Los subprocesos que esperan peticiones realizarán lo siguiente:
    * Determinar el proceso que realiza la petición.
    * Hacer una única lectura de su respectivo sensor o, en el caso de la cámara, tomar una foto en blanco y negro.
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

Como se puede apreciar, cada Raspberry Pi tiene asociada un `slot` y un `rank` en particular. Los slots definen el subproceso en cuestión. Para que sea posible hacer uso de slots para la ejecución del script en paralelo, es necesario definir en un archivo denominado `hostfile` la distribución de slots por cada host, de la siguiente manera:

```
rpi-lania1.local slots=1
rpi-lania2.local slots=2
rpi-lania3.local slots=2
rpi-lania4.local slots=1
rpi-lania5.local slots=2
```
