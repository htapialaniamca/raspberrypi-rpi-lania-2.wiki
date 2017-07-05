A continuación se describe de manera general el procedimiento a seguir para realizar la configuración adicional de la Raspberry Pi a través de SSH:

1. Requisitos:
- Conectar la Raspberry Pi a una red local.
- Conectar la Raspberry Pi a la corriente eléctrica.
- Esperar alrededor de 1 minuto a que inicie el Sistema Operativo.
- Tener lista una computadora conectada a la red.
> Nota: La Raspberry Pi y la computadora deben estar conectadas a la misma red.

2. Instalar el software necesario.
- Para conectarse desde una computadora con Sistema Operativo Windows, se recomienda instalar [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) o [Git Bash](https://git-scm.com/download/win)
3. Conectarse a la Raspberry Pi por medio de SSH.
- Abrir una `Terminal` (para computadoras con Sistema Operativo Linux o Mac OS) o `Git Bash` (para Windows).
- Ejecutar el comando: `ssh pi@192.168.100.71`.
- Agregar la conexión a la lista de host conocidos. Escribir `yes` cuando aparezca la pregunta `Are you sure you want to continue connecting (yes/no)?`.
- Escribir el password solicitado.
> Nota: Por defecto, la Raspberry Pi tiene el password `raspberry`.

![Configuración-SSH-Paso-3](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/ssh.gif)

4. Cambiar la contraseña.
- Ejecutar el comando: `sudo raspi-config`.
- El comando solicita introducir nuevamente la contraseña de administrador: `raspberry`.
- Seleccionar la opción `1. Change User Password`.
- Seleccionar `Ok` y cuando lo solicite, introducir el nuevo password.
> Nota: El password de la Raspberry Pi de nuestro equipo es `lania2`.

- `Ok` para confirmar.

![Configuración-SSH-Paso-4](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/password.gif)

5. Cambiar el nombre de host.
- Seleccionar ahora la opción `2. Hostname`.
- Seleccionar `Ok` y cuando lo solicite, introducir el nuevo hostname.
> Nota: Por defecto, la Raspberry Pi tiene el hostname `raspberrypi`.

- El hostname se utilizará para conectarse al dispositivo sin necesidad de la dirección IP.
> El hostname de la Raspberry Pi de nuestro equipo es `rpi-lania2`.

- `Ok` para confirmar.

![Configuración-SSH-Paso-5](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/hostname.gif)

6. Finalizar configuración.
- Seleccionar la opción `<Finish>`.
- `Yes` para guardar cambios y reiniciar el dispositivo.

![Configuración-SSH-Paso-6](https://raw.githubusercontent.com/htapialaniamca/raspberrypi-rpi-lania-2/master/RPI_lania_2/finalizar.gif)
