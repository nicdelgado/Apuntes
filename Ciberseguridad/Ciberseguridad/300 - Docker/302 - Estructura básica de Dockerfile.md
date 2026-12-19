[[docker]] [[estructura]] [[dockerfile]] [[images]]
Una imagen de docker no es mas que **un archivo que contiene todo lo necesario para que una aplicación se pueda ejecutar en un contenedor**, para esto se crea un archivo llamado *Dockerfile* que contiene todas las instrucciones para poder crear la imagen.

**Las secciones mas comunes que debe contener este archivo son:**
**FROM** -> Se utiliza para especificar la imagen base desde la cual se construirá la nueva imagen.
**RUN**: se utiliza para ejecutar comandos en el interior del contenedor, como la instalación de paquetes o la configuración del entorno.
**COPY**: se utiliza para copiar archivos desde el sistema host al interior del contenedor.
**CMD**: se utiliza para especificar el comando que se ejecutará cuando se arranque el contenedor.

Además de estas secciones, también se pueden incluir otras instrucciones para configurar el entorno, instalar paquetes adicionales, exponer puertos de red y más.
```Dockerfile
FROM ubuntu:latest

LABEL org.opencontainers.image.authors="Nicolas Delgado aka 4t0micx"

RUN apt update && apt install -y net-tools \
  iputils-ping \
  git \
  nano \
  curl
```
En este caso, decimos que queremos que se base en una última versión de Ubuntu, con **LABEL** indicamos quien es el que construyo este Dockerfile y por último, estamos diciendo que ejecute un comando para instalar una serie de herramientas.