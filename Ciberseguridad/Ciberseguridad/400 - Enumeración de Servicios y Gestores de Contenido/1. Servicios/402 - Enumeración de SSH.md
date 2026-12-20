#enumeracion #ssh #servicio #hydra

SSH (Secure Shell) es un mecanismo de administración remota que permite controlar y modificar servidores remotos a través de Internet mediante un mecanismo de autenticación seguro. Es un alternativa al protocolo Telnet, ya que SSH si transmite la información cifrada **ya que utiliza técnicas criptográficas** para garantizar que todas la conexiones que hagamos estén cifradas.

SSH proporciona un mecanismo para autenticar un usuario remoto, transferir entradas desde el cliente al host y retransmitir la salida de vuelta al cliente. Esto es especialmente útil para administrar sistemas remotos de manera segura y eficiente, sin tener que estar físicamente presentes en el sitio.

La forma que tenemos para conectarnos por SSH es con su comando `ssh` al cual le vamos a indicar un usuario, la dirección IP del servidor al cual nos queremos conectar y si hace falta, indicamos el puerto:
```ssh
ssh 4t0micx@127.0.0.1 -p 2222
```
### Descubrir la contraseña
Algo que podemos hacer para realizar un ataque de fuerza bruta para descubrir la contraseña es usar la herramienta de `hydra` (Se explican los parámetros en [[401 - Enumeración de FTP]]):
```bash
hydra -l 4t0micx -P /usr/share/wordlist/rockyou.txt ssh://127.0.0.1 -s 2222 -t 4
```
- Con el parámetro `-s` **indicamos el source port (puerto de origen)** que es básicamente el puerto por el cual nos queremos conectar.