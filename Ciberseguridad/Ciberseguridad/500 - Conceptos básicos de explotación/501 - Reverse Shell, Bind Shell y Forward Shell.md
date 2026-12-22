#explotación #reverse-shell #bind-shell #forward-shell #shell 

Lo que vamos a ver ahora, son las diferentes formas que tenemos de establecer una consola interactiva al vulnerar alguna máquina. Algo que debemos de tener en cuenta es que **al momento de conectarnos a la máquina victima vamos a acceder como un usuario del sistema**, este usuario corresponde al que ejecuto el proceso que nosotros vulneramos.

Por ejemplo, si logramos establecer una ejecución de comandos desde un servidor HTTP con Apache, **vamos a ejecutar los comandos como el usuario a nivel de sistema de la máquina victima que ejecuto el servicio de Apache**, por tanto, al establecer una conexión vamos a acceder como dicho usuario *(normalmente en servicios web, es `www-data`)*.

---
Una de las herramientas que utilizamos en `nc` o netcat que es **es una utilidad clásica de línea de comandos para leer y escribir datos en red usando TCP o UDP**, tanto en modo cliente como en modo servidor.

Otro concepto que tocamos es FIFO, un **FIFO** (_First-In, First-Out_, o tubería con nombre) es un archivo especial en Linux que funciona como un túnel temporal en memoria para que dos programas independientes se pasen datos en tiempo real: lo primero que un programa escribe en él es lo primero que el otro lee, sin que nada se guarde realmente en el disco duro. Por su parte, **`mkfifo`** es el comando que utilizas en la terminal para fabricar ese "túnel" con un nombre y una ruta específica (como `/tmp/mi_tuberia`), permitiendo que cualquier proceso lo abra para enviar o recibir información como si fuera un archivo normal.

---
### Reverse Shell
Es un técnica que permite a un atacante *conectarse a una máquina remota desde una máquina de su propiedad*, es decir, **se establece una conexión desde la máquina comprometida hacía la máquina del atacante**. Esto se puede lograr mediante una ejecución de un programa malicioso o un comando que ejecuta una instrucción que hace que se establezca esta conexión, permitiendo tomar así el control de la máquina.

Para hacer esto, lo que haríamos es usar la herramienta `nc` para ponernos en escucha por un puerto, y posteriormente ejecutar un comando desde la máquina victima que nos envíe una consola interactiva a nosotros a través del puerto en el que estamos en escucha.
```bash
nc -nlvp 443
```
- `-n` -> Para que no aplique resolución DNS.
- `-l` -> Para indicar que queremos ponernos en escucha.
- `-v` -> De verbose, ver mas información a la hora de ejecución.
- `-p` -> Indicar el puerto.
De esta forma estamos indicando que queremos ponernos en escucha a través del puerto 443, **ya solo quedaría desde la máquina victima ejecutar el programa malicioso o el comando que nos envíe una consola interactiva a través de este puerto**.
### Bind Shell
Esta técnica es el opuesto de la reverse shell, ya que en lugar de que la máquina victima se conecte a la máquina del atacante, **es el atacante quien se conecta a la máquina victima**. El atacante escucha en un puerto determinado y la máquina comprometida acepta la conexión entrante en ese puerto. El atacante luego tiene acceso por consola a la máquina comprometida.

En este caso, lo que haríamos con `nc` es *ponernos en escucha a través de un puerto ofreciendo una bash como consola*, pero esto lo haríamos en la máquina victima, es decir, **el comando de `nc` lo ejecutaríamos desde la máquina que hemos comprometido**:
```bash
nc -nlvp 4646 -e /bin/bash
```
- `-e` -> ejecuta un programa o comando especificado una vez que se establece la conexión.
Posteriormente desde nuestra máquina vamos a ejecutar un comando para conectarnos a la máquina victima:
```bash
nc ipVictima 4646
```
### Forward Shell
Esta técnica se utiliza cuando no podemos ejecutar una reverse o bind shell *debido a reglas de firewall en la red*. En este caso hacemos uso de **mkfifo**, que crea un archivo FIFO (named pipe), *que se utiliza como una "consola simulada" que interactiva a través de la cual el atacante puede operar a la máquina de manera remota*. En lugar de establecer una conexión directa, el atacante redirige el tráfico a través del archivo **FIFO**, lo que permite la comunicación bidireccional con la máquina remota.

Un script que puede ser útil para usar una forward shell es el siguiente: https://github.com/s4vitar/ttyoverhttp aunque es posible que tendríamos que realizar cambios en el script, esto depende de la máquina victima, pero sirve como base.