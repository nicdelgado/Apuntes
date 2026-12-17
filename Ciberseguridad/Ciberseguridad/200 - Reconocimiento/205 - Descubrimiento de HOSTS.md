[[reconocimiento]] [[hosts]] [[arp]] [[icmp]]

#### Herramienta nmap
Una forma en la que podemos realizar el descubrimiento de hosts es haciendo uso de la herramienta `nmap` la cual a través del parámetro `-sn` le vamos a indicar una dirección IP junto a su mascara de red.
```bash
nmap -sn 192.168.0.0/24
```
Esto lo hace enviando un ping, que es a través del protocolo ICMP (El **protocolo ICMP** (_Internet Control Message Protocol_) es un protocolo de capa de red que sirve para enviar mensajes de error y de diagnóstico entre dispositivos como _routers_ y _hosts_)

#### Herramienta arp-scan
A través de la herramienta `arp-scan` vamos a poder realizar el mismo trabajo de poder identificar hosts de una red dada, solo que esta vez ya no sera a través del protocolo ICMP sino a través de ARP, con esta herramienta vamos a hacer uso de los siguiente parámetros:
- -I -> Para indicar nuestra interfaz de red.
- --localnet -> Para indicar que queremos realizar el escaneo a través de la red local.
- --ignoredups -> Es para que no salgan host duplicados.
```bash
arp-scan -I wlan0 --localnet
```

#### Herramienta masscan
Esta es una herramienta bastante rápida que nos sirve para escanear millones de hosts por minuto, además **es capaz de que en un simple paquete descubrir los puertos abiertos que pueda tener un único host**. Para usarla tenemos que especificar el rango de puertos, la dirección IP con el CIDR y el total de paquetes por segundo:
```bash
masscan -p- -Pn -192.168.111.0/24 --rate=10000
```

#### Script personalizado
Algo que podemos hacer en lugar de usar esta herramientas que vimos, es crear nuestro propio script en bash que utilice el comando `ping` para realizar el descubrimiento de hosts.
```bash
#!/bin/bash

#ctrl + c
function ctrl_c() {
  echo -e "\n[!] Saliendo..."
  exit 1
}

trap ctrl_c SIGINT

for i in $(seq 1 254); do
  timeout 1 bash -c "ping -c 1 192.168.0.$i" &>/dev/null && echo -e "\n[+] 192.168.0.$i - ACTIVE" &
done

wait
```
Este script sirve si las máquinas que vayamos a escanear aceptan traza ICMP, pero en el caso de que no la acepten tendríamos que cambiar el script, esta vez usando puertos comunes.
```bash
#!/bin/bash

#ctrl + c
function ctrl_c() {
  echo -e "\n[!] Saliendo..."
  exit 1
}

trap ctrl_c SIGINT

for i in $(seq 1 254); do
  for port in 21 22 443 80 139 8080; do
    timeout 1 bash -c "echo '' > /dev/tcp/192.168.0.$i/$port" 2>/dev/null && echo -e "\n[+] 192.168.0.$i - ACTIVE" &
  done
done

wait
```