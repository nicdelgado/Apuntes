[[docker]] [[contenedores]]

Una vez ya tengamos definido nuestro archivo Dockerfile vamos a poder crear nuestro contenedor, para ello **hacemos uso del comando `docker run`** y también haremos uso de los siguientes parámetros:
- `-d` -> Dejar en segundo plano el contenedor, ya que vamos a querer ingresar a este.
- `-i` -> Es para que sea interactivo para conectarnos.
- `-t` -> Para disponer de una consola virtual.
- `--name` -> Para indicar un nombre a nuestro contenedor.
Dejando el comando de la siguiente manera:
```bash
docker run -dit --name myContainer <<image_name>>
```
 
Para mirar los contenedores que tenemos, hacemos uso del comando `docker ps`:
![[Pasted image 20261218133208.png]]

Ahora para conectarnos a este contenedor, usamos el comando `docker exec -it`, los parámetros que ponemos aquí tienen el mismo significado que en `docker run`:
```bash
docker exec -it myContainer bash
```
Acá le estamos diciendo que queremos que se ejecute el comando `bash` para así ya obtener una consola interactiva. Y de esta forma logramos entrar a nuestro contenedor:
![[Pasted image 20261218133546.png]]
Como nos damos cuenta, el **hostname** del contenedor es el mismo ID que habíamos visto anteriormente. **Debemos tener en cuenta, que al momento de desplegar nuestro contenedor sin ningún tipo de configuración previa, este nos vendrá sin ningún programa instalado**, para eso que venga ya con algunos programas tuvimos que haber configurado previamente nuestra sección *RUN* del Dockerfile.
