#enumeracion #servicio #ftp #hydra

FTP viene de File Transfer Protocol (Protocolo de transferencia de archivos), **este servicio normalmente corre a través del puerto 21**, y sirve para transferir archivos en redes. Enumerar este servicio consiste en recopilar información relevante, como la versión del servidor, la configuración de permiso de los archivos o los usuarios y contraseñas validos (mediante fuerza bruta).

Para usar este protocolo hacemos uso del comando `ftp` seguido de la dirección IP de la máquina a través de la cual queremos conectarnos:
```bash
ftp 10.10.34.32
```
#### Usuario anonymous
Normalmente al querer conectarnos, vamos a tener que disponer de un usuario y una contraseña, pero existe la posibilidad de que al momento de querer conectarnos *el servicio nos permite acceder como usuario invitado, que es el usuario anonymous*, y si llega a ser así, no hará falta que proporcionemos una contraseña para acceder al servicio.

Una forma en la que podemos averiguar si el servicio tiene el usuario anonymous habilitado es *realizando un escaneo con `nmap`* ya que al ejecutar una serie de scripts básicos de reconocimiento, hay uno que se encarga de averiguar si el usuario invitado esta habilitado para el servicio de ftp:
```bash
nmap -sCV -p21 10.10.34.32
```
### Acceso con usuario y contraseña
Suponiendo que nos queremos conectar a un servicio de FTP para el cual requerimos un usuario y una contraseña, **podemos hacer uso de la herramienta `hydra` para realizar un ataque de fuerza bruta y poder descubrir el usuario, la contraseña o ambas**:
- **En caso de que sepamos el usuario**:
	`hydra -l user -P /usr/share/wordlist/rockyou.txt ftp://10.10.34.32`
- **En caso de que sepamos la contraseña**:
	`hydra -L users.txt -p password ftp://10.10.34.32`
- **En caso de no saber ningún dato**:
	`hydra -L users.txt -P /usr/share/wordlist/rockyou.txt ftp://10.10.34.32`
Como vemos, los parámetros que usamos son `-l` o `-L` para indicar si sabemos o no el usuario, y `-p` o `-P` para indicar si sabemos o no una contraseña. 