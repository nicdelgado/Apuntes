[[redes]] [[TCP]] [[UDP]] [[three-way-handshake]]
- TCP, es un protocolo orientado a conexiones, la gran mayoría de dispositivos lo utiliza para comunicarse por vía Internet, este protocolo **proporciona verificación de errores, además de garantizar la entregada de datos y de que lleguen en el orden en el que fueron enviados**.
- UDP, es un protocolo sin conexión, a diferencia de TCP **no garantiza la entrega de datos, ni verifica los errores**, este protocolo envía datos constantemente al destinatario pero sin comprobar que este los reciba.

Al momento de hablar sobre el protocolo TCP, tenemos que nombrar el *Three-Way Handshake* que es básicamente una conexión entre diferentes máquinas, consta de tres pasos: **SYN > SYN/ACK > ACK**, el paquete SYN es el que nosotros enviamos para comenzar la conexión, el SYN/ACK es la respuesta de la máquina y el ACK es para decir que se logro establecer una conexión.
![[Pasted image 20261128081104.png]]
#### Puertos TCP comunes:
- 21: **FTP (File Transfer Protocol)** - permite la transferencia de archivos entre sistemas.
- 22: **SSH (Secure Shell)** - un protocolo de red seguro que permite a los usuarios conectarse y administrar sistemas de forma remota.
- 23: **Telnet** - un protocolo utilizado para la conexión remota a dispositivos de red.
- 80: **HTTP (HyperText Transfer Protocol)** - el protocolo que se utiliza para la transferencia de datos en la World Wide Web (www).
- 443: **HTTPS (HyperText Transfer Protocol Secure)** - la versión segura de HTTP, que utiliza encriptación SSL/TLS para proteger las comunicaciones web.
#### Puertos UDP comunes:
- 53: **DNS (Domain Name System)** - un sistema que traduce nombres de dominio en direcciones IP.
- 67/68: **DHCP (Dynamic Host Configuration Protocol)** - un protocolo utilizado para asignar direcciones IP y otro parámetros de configuración a los dispositivos en una red.
- 69: **TFTP (Trivial File Transfer Protocol)** - un protocolo simple utilizado para transferir archivos entre dispositivos en una red.
- 123: **NTP (Network Time Protocol)** - un protocolo utilizado para sincronizar los relojes de los dispositivos en una red.
- 161: **SNMP (Simple Network Management Protocol)** - un protocolo utilizado para administrar y supervisar dispositivos en una red.