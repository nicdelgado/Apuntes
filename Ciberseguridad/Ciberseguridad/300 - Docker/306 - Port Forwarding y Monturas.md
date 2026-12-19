[[docker]] [[monturas]] [[port-forwarding]]
### Port Forwarding
El port forwarding que también es conocido como reenvío de puertos, nos permite **redirigir el trafico en la red** desde un puerto especifico en el host a un puerto especifico en el contenedor. Esto nos permitirá *acceder a los servicios que se ejecutan dentro del contenedor desde el exterior*. Para esto tenemos que definir en el archivo Dockerfile que se va a exponer un puerto del contenedor, por ejemplo, el 80; *eso lo hacemos con EXPOSE*:
```Dockerfile
FROM ubuntu:latest

LABEL org.opencontainers.image.authors="Nicolas Delgado aka 4t0micx"

ENV DEBIAN_FRONTEND nointeractive

RUN apt update && apt install -y net-tools \
  iputils-ping \
  git \
  nano \
  curl \
  apache2

EXPOSE 80

ENTRYPOINT service apache2 start && /bin/bash
```
Con este archivo Dockerfile vamos a crear nuestra imagen.

Una vez tengamos la imagen creada vamos a ejecutar el comando para crear nuestro contenedor, solo que ahora **vamos a usar el parámetro `-p` para indicar el port forwarding** en donde indicaremos que puerto de nuestra máquina queremos que se convierta en el puerto que expusimos en el contenedor:
```bash
docker run -dit -p 80:80 --name myWebServer webserver
```
- Acá decimos que queremos que nuestro puerto 80 se convierta en el puerto 80 del contenedor.
![[Pasted image 20261218171221.png]]
En este ejemplo, lo que hicimos fue configurar una web, entonces nosotros al acceder a nuestro localhost vamos a poder acceder a la página web que despliega el contenedor.

---
### Monturas
Las monturas **nos permiten compartir un directorio o un archivo entre el sistema host y el contenedor**. Esto nos permite persistir datos entre ejecuciones de contenedores y compartir información entre distintos contenedores.
Para crear una montura tenemos que hacer uso del parámetro `-v` al momento de crear el contenedor, **a la cual le vamos a indicar una ruta de nuestro equipo que queremos que este sincronizada con una ruta que nosotros digamos del contenedor**.
```bash
docker run -dit -v /home:/var/www/html --name myWebServer webserver
```
- Acá le decimos que nuestra ruta /home va a estar sincronizada con la ruta /var/www/html de nuestro contenedor.

