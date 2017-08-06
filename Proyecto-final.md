Objetivo
---
El proyecto final de la materia de Cómputo de Alto Desempeño consiste en crear un clúster usando 5 placas Raspberry Pi. A continuación se describen los archivos y detalles necesarios para su implementación y ejecución.

1. Requisitos
- 5 placas Raspberry Pi funcionando correctamente y conectadas una red local.
- 5 dispositivos (4 sensores y 1 cámara) conectados a su respectiva Raspberry Pi y funcionando correctamente.
- Acceso a las Raspberry PI por SSH.
- Comunicación en paralelo, haciendo uso de la librería MPI.
- Un script para su ejecución.

2. Sensores
- Para este proyecto se usaron 4 sensores y una cámara para estimular la comunicación entre todos los procesos conectados al clúster de Raspberry Pi. La distribución de los dispositivos quedó de la siguiente forma:
    * __Raspberry Pi 1__. Hostname: `rpi-lania1`. Sensor de movimiento.
    * __Raspberry Pi 2__. Hostname: `rpi-lania2`. Sensor de temperatura y humedad.
    * __Raspberry Pi 3__. Hostname: `rpi-lania3`. Sensor de distancia.
    * __Raspberry Pi 4__. Hostname: `rpi-lania4`. Cámara.
    * __Raspberry Pi 5__. Hostname: `rpi-lania5`. Sensor de intensidad luminosa.
