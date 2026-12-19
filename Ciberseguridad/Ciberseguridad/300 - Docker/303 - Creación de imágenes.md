[[docker]] [[images]]

Una vez tengamos definido nuestro archivo Dockerfile **podemos hacer uso del comando `docker build` poder crear nuestra imagen**, para ello vamos a tener que hacer de los siguientes parámetros:
- `-t` -> Para poner un nombre identificativo (todo en minusculas)
- Por último vamos a indicar la ruta en la que tiene que buscar el archivo Dockerfile
```bash
docker build -t my_first_image .
```
Ahora cuando nosotros ejecutemos el comando `docker images` veremos nuestra imagen ahí:
![[Pasted image 20261218131431.png]]
Esta es la imagen que posteriormente vamos a usar para desplegar un contenedor. Tenemos que tener en cuenta que por cada cambio que hagamos en nuestro archivo Dockerfile vamos a tener que volver a ejecutar el comando `docker build`.

### Docker pull
Existe un comando que es `docker pull` el cual nos permite descargar una imagen de docker, de un registro que ya existe, por ejemplo, podríamos crear una imagen de la última versión de Debian:
```bash
docker pull debian:latest
```