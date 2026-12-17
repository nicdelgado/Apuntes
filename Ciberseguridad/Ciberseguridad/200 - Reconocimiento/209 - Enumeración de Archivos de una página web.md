[[reconocimiento]] [[fuzzing]] [[wfuzz]] [[gobuster]] [[ffuf]]
### Herramienta Gobuster
En este caso vamos a hacer uso del comando **dir** que tiene la herramienta, para esto usamos el parámetro `-u` para indicar la URL y con `-w` vamos a indicar el diccionario para probar las rutas:
```bash
gobuster dir -u dominio.com -w SecList/Discovery/Web-Content/directory-list -t 200 --appende-domain --add-slash -b 403,404
```
- El `--append-domain` es para que añada el dominio en la solicitud a enviar.
- Con el parámetro `-w` indicamos el diccionario.
- Con `-u` indicamos el dominio.
- Con `--add-slash` indicamos que queremos añadir una "/" al final para el escaneo.
- Con `-b` indicamos los códigos de estado que no queremos que nos muestre.
Ademas, otra cosa que podemos hacer es que busque por extensiones que nosotros indiquemos, esto lo haríamos a través del parámetro `-x` al cual le vamos a pasar una lista con las extensiones a probar **(acá lo mejor es no usar el parámetro `--add-slash`)**:
```bash
gobuster dir -u dominio.com SecList/Dicovery/Web-Content/directory-list -t 200 --append-domain -s 200 -b '' -x php,html,txt
```
- Con `-x` indicamos extensiones a probar.
- Con `-s` indicamos el código de estado que queremos que nos muestre.
#### Parámetros usados
- El `--append-domain` es para que añada el dominio en la solicitud a enviar.
- Con el parámetro `-w` indicamos el diccionario.
- Con `-u` indicamos el dominio.
- Con `--add-slash` indicamos que queremos añadir una "/" al final para el escaneo.
- Con `-b` indicamos los códigos de estado que no queremos que nos muestre.
- Con `-s` indicamos los códigos de estado que queremos que si nos muestre *(para usarlo tenemos que hacer que el parámetro `-b` tenga una cadena vacia)*.
- Con `-x` indicamos extensiones a probar.
-----
### Herramienta Wfuzz
Con esta herramienta es mas fácil indicar que queremos hacer una enumeración, usaremos el parámetro `-w` vamos a indicar el diccionario a usar, y por último vamos a indicar la URL con la palabra clave **FUZZ** para indicar donde sustituir el payload:
```bash
wfuzz -c -t 50 -w SecList/Discovery/Web-Content/directory-list dominio/FUZZ
```
Ahora, una cosa que tiene esta herramienta es que nos muestra mas información aparte del código de estado, **también muestra: la cantidad de caracteres, la cantidad de palabras y la cantidad de lineas que haya**, por tanto lo que podemos hacer es filtrar por cada una de estas.
**Códigos de Estado**:
- `--hc=` -> Con este ocultamos los resultados con el código de estado dado
- `--sc=` -> Con este mostramos los resultados con el código de estado dado
**Cantidad de caracteres**:
- `--hh=` -> Ocultamos los resultados con la cantidad de caracteres dada
- `--sh=` -> Mostramos los resultados con la cantidad de caracteres dada
**Cantidad de lineas**:
- `--hl=` -> Ocultamos los resultados con la cantidad de lineas dada
- `--sl=` -> Mostramos los resultados con la cantidad de lineas dada
**Cantidad de palabras**:
- `--hw=` -> Ocultamos los resultados con la cantidad de palabras dada
- `--sw=` -> Mostramos los resultados con la cantidad de palabras dada

Otra cosa que podemos hacer es enumerar los archivos por unas extensiones que nosotros demos, para esto tenemos que hacer uso de otro payload, **así que tendremos que hacer uso nuevamente de la palabra clave FUZZ pero esta vez como FUZ2Z** para indicar que es un nuevo payload.
También haremos uso del parámetro `-z` para indicar la lista de las extensiones que vamos a querer probar:
```bash
wfuzz -c -t 50  -w SecList/Discovery/Web-Content/directory-list -z list,html-php-txt dominio/FUZZ.FUZ2Z
```
- `-z` -> Es para indicar una serie de datos para probar como un nuevo payload
Con este parámetro `-z` nos solo sirve para indicar listas, sino también payloads como un rango de números o diccionarios.
#### Parámetros usados
- `-c` -> Indicamos que queremos que nos muestre los resultados con colores
- `-w` -> Indicamos la ruta de diccionario a usar
- `-z` -> Es para indicar una serie de datos para probar como un nuevo payload

- `--hc=` -> Con este ocultamos los resultados con el código de estado dado
- `--sc=` -> Con este mostramos los resultados con el código de estado dado

- `--hh=` -> Ocultamos los resultados con la cantidad de caracteres dada
- `--sh=` -> Mostramos los resultados con la cantidad de caracteres dada

- `--hl=` -> Ocultamos los resultados con la cantidad de lineas dada
- `--sl=` -> Mostramos los resultados con la cantidad de lineas dada

- `--hw=` -> Ocultamos los resultados con la cantidad de palabras dada
- `--sw=` -> Mostramos los resultados con la cantidad de palabras dada
