[[redes]] [[MAC]]
## ¿Qué es una dirección MAC?
Es un identificador de 48 bits que corresponde de forma única a una tarjeta o dispositivo de red, se le conoce también como dirección física y es única para cada dispositivo (aunque herramientas que la permiten modificar).
![[Pasted image 20261128073614.png]]
Si dividimos esta dirección MAC en dos partes, tendríamos que la primera parte es OUI **(Identificador Único Organizacional)** y la segunda parte vendría siendo el NIC **(Controlador de Interfaz de Red)**.

- El OUI **es el que nos permite mediante un escaneo identificar al fabricante y el proveedor de la red**, es decir, en caso tal de que tengamos de una máquina virtual de VMWare en nuestra red y hacemos un escaneo, podríamos identificar esta máquina fácilmente por su OUI:
![[Pasted image 20261128074703.png]]
- Permite identificar de forma única a cada tarjeta o interfaz de red individual dentro del bloque asignado al mismo fabricante (OUI).

----
Con el comando `arp-scan` **lo que hacemos es aplicar un escaneo a través de la red para verificar que equipos están activos.** Con el parámetro -I indicamos la interfaz de red por la que se enviarán las solicitudes a través del protocolo ARP **(un protocolo para conexiones)** y con `--localnet` indicamos que vamos a escanear todas las direcciones IP de la red local.