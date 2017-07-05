A continuación se describe de manera general el procedimiento a seguir para configurar la Raspberry Pi por primera vez:

1. Conectar la memoria Micro SD con la imagen del Sistema Operativo a la Raspberry Pi.
2. Conectar un teclado USB a la Raspberry Pi.
3. Conectar un mouse USB a la Raspberry Pi.
4. Conectar la Raspberry Pi a un monitor con entrada HDMI.
5. Conectar la Raspberry Pi a una red local, usando un cable Ethernet.
6. Conectar la Raspberry Pi a la corriente eléctrica, usando un cargador micro-USB.
> Nota: Se recomienda alimentar la Raspberry Pi con voltaje de 5V y corriente de 2A.

<p align="center">
<img src="https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/alimentacion.jpg" width="450" alt="Configuración-Paso-5">
</p>

6. Esperar a que la Raspberry Pi realice la configuración necesaria.
7. Una vez concluida la configuración, se debe mostrar una pantalla como la siguiente:

![Configuración-Paso-7](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/inicio.jpg)

8. Habilitar interfaces SSH y VNC.
- Seleccionar la opción `Raspberry Pi Configuration`, ubicada en el menú `Preferences` del menú inicial.
- Seleccionar la pestaña `Interfaces`.
- Habilitar la interfaz SSH (seleccionar la opción `Enabled`).
- Habilitar la interfaz VNC (seleccionar la opción `Enabled`).

<p align="center">
<img src="https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/interfaces.png" alt="Configuración-Paso-7">
</p>

9. Obtener la dirección IP del dispositivo.
- Abrir una `Terminal`.
- Ejecutar el comando `ifconfig eth0`.
- Ubicar la dirección IP del dispositivo.
> En nuestro caso, la dirección asignada al dispositivo fue **192.168.100.71**.

- Cerrar la terminal, ejecutando el comando `exit`.

10. Apagar el sistema.
- Seleccionar la opción `Shutdown...` del menú inicial.
