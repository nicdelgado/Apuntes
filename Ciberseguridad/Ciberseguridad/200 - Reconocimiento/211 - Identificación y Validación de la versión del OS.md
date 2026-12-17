[[reconocimiento]] [[sistema-operativo]] [[nmap]]
### Herramienta nmap
Esta herramienta contiene un parámetro que es el `-O` el cual nos permite identificar el sistema operativo y su versión:
```bash
nmap -O 10.10.10.123
```
Sin embargo, esta opción es muy agresiva y lanza muchos paquetes para realizar este simple reconocimiento.
### Herramienta ping
Nosotros al enviar un paquete a una dirección IP esta nos va a responder con varios datos, entre ellos un TTL **(Time To Life)** con el cual podemos saber ante que sistema operativo nos estamos enfrentando:
**TTL: >= 64** -> Linux
**TTL: >= 128** -> Windows
```bash
ping -c 1 10.10.23.42
```
> El TTL no es mas que el tiempo de vida del paquete, es decir, si tiene un valor de 64 significa que **puede viajar a través de 64 hosts únicamente**. Aunque estos valores se pueden manipular.
