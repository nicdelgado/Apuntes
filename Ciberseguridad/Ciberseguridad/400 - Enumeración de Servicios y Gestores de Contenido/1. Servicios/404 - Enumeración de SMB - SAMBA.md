#enumeracion #servicio #smb #samba

- **SMB** -> significa *Server Message Block*, es un protocolo de comunicación de red utilizado para compartir archivos, impresoras y otros recursos entre dispositivos de red. Es un protocolo que creo Microsoft **que se utiliza en sistemas operativos Windows**.
-----
- **Samba** -> **es una implementación libre y de código abierto del protocolo SMB**, que se utiliza en sistemas operativos basados en Unix o en Linux. **Este protocolo proporciona una manera de compartir archivos y recursos entre dispositivos de red que ejecutan sistemas operativos diferentes**, como Windows y Linux.

> Aunque SMB y Samba comparten una funcionalidad similar, existen algunas diferencias notables. SMB es un protocolo propietario de Microsoft, mientras que Samba es un proyecto de software libre y de código abierto. Además, SMB es una implementación más completa y compleja del protocolo, mientras que Samba es una implementación más ligera y limitada.
### Herramienta smbclient
Con esta herramienta lo que podemos hacer es listar los recursos compartidos a nivel de red para el equipo que queramos escanear, esto lo hacemos a través del parámetro `-L`, **en caso tal de no disponer de credenciales, podemos hacer uso de un Null Sesion con el parámetro `-N` para realizar dicha conexión y listar los recursos**
```bash
smbclient -L 10.10.10.32 -N
```
- `-L` -> Listar los recursos compartidos a nivel de red.
- `-N` -> Acceder a través de una sesión nula.
----
En el caso tal de que nos queramos conectar al servidor, podemos hacer uso de esta misma herramienta, *tan solo tendríamos que especificar a que recurso compartido nos queremos conectar*, estos recursos ya los tuvimos que haber listado con anterioridad:
```bash
smbclient //10.10.10.32/recurso -N
```
Acá nos podemos descargar archivos para que estén ahora en nuestra máquina, o también podemos subir archivos al servidor desde nuestra máquina:
- Para subir archivos, haríamos uso del comando `put` dentro del servidor smb: `put archivo`.
- Para descargar archivos, usamos el comando `get` dentro del servidor smb: `get archivo`.
#### Parámetros
- **-L**: Este parámetro se utiliza para enumerar los recursos compartidos disponibles en el servidor SMB o Samba.
- **-U**: Este parámetro se utiliza para especificar el nombre de usuario y la contraseña utilizados para la autenticación con el servidor SMB o Samba.
- **-N**: Este se utiliza para intentar acceder mediante una sesión nula.
- **-c**: Este parámetro se utiliza para especificar un comando que se ejecutará en el servidor SMB o Samba.
### Herramienta smbmap
Esta es una herramienta de linea de comandos utilizada para enumerar los recursos compartidos y permisos en un servidor SMB, *útil para la enumeración de redes y para la identificación de posibles vulnerabilidades de seguridad*.
Ademas, `smbmap` permite verificar rápidamente la configuración de permisos en los recursos compartidos en un servidor SMB, lo que ayuda a identificar posibles vulnerabilidades de seguridad.
```bash
smbmap -H 10.10.10.32
```
#### Parámetros
- **-H**: Este parámetro se utiliza para especificar la dirección IP o el nombre de host del servidor SMB al que se quiere conectarse.
- **-P**: Este parámetro se utiliza para especificar el puerto TCP utilizado para la conexión SMB. El puerto predeterminado para SMB es el 445, pero si el servidor SMB está configurado para utilizar un puerto diferente, este parámetro debe ser utilizado para especificar el puerto correcto.
- **-u**: Este parámetro se utiliza para especificar el nombre de usuario para la conexión SMB.
- **-p**: Este parámetro se utiliza para especificar la contraseña para la conexión SMB.
- **-d**: Este parámetro se utiliza para especificar el dominio al que pertenece el usuario que se está utilizando para la conexión SMB.
- **-s**: Este parámetro se utiliza para especificar el recurso compartido específico que se quiere enumerar. Si no se especifica, smbmap intentará enumerar todos los recursos compartidos en el servidor SMB.
### Uso de monturas
Hay casos en las que el servidor smb contiene múltiples carpetas y archivos, así que para poder organizarnos toda la información que encontremos, **podríamos hacer uso de monturas a través del comando `mount`**, con el parámetro `-t` le indicaríamos que la montura va a ser de tipo *cifs*, y lo que haríamos es **traernos un recurso en cuestión del servidor smb a una ruta de nuestro equipo**:
```bash
mount -t cifs //10.10.10.32/recurso /ruta/nuestroequipo
```
- `-t` -> Para indicar el tipo de montura.
- **CIFS** -> Common Internet File System, **es un protocolo de red creado por Microsoft para acceder y compartir archivos, carpetas e impresoras en red como si estuvieran en nuestro mismo equipo.** 

Una montura de tipo CIFS es el proceso de conectar una carpeta compartida a nivel de red *a nuestro sistema de archivos Linux*. Para poder usarla tenemos que tener instalado el paquete `cifs-utils`.

Tenemos que tener en cuenta que al realiza la montura, se nos va a pedir una contraseña, así que algo que podemos hacer es darle unos parámetros para que no nos la pida, *y además podemos dar otros para que nos configure los permisos con los que queremos crear la montura.*
```bash
mount -t //10.10.10.32/recurso /ruta/nuestroequipo -o username=null,password=null,domain=,rw
```
- El parámetro `-o` sirve para indicar opciones de montaje que separamos por comas que **controlan como el sistema de archivos interactúa con el sistema operativo**.