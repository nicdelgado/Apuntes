[[reconocimiento]] [[dominios]] [[subdominios]] [[gobuster]] [[wfuzz]] [[CRFR]] [[sublist3r]] [[fuzzing]]
## Herramientas pasivas
#### Herramienta CTFR
Algo que podemos hacer nosotros es abusar de la transparencia del certificado SSL, ya que hay veces en las que podemos sacar información que puede llegar a ser de provecho, para esto nos sirve la siguiente herramienta: [https://github.com/UnaPibaGeek/ctfr](https://github.com/UnaPibaGeek/ctfr) y a través del parámetro `-d` de la herramienta vamos a indicar el dominio el cual queremos enumerar.
```bash
python ctfr.py -d dominio.com
```
#### Herramienta Sublist3r
Esta herramienta se aprovecha del OSINT, que es aprovecharse de la información que hay publica; para usar esta herramienta vamos a tener que acudir al siguiente repositorio: [https://github.com/huntergregal/Sublist3r](https://github.com/huntergregal/Sublist3r), y a través del parámetro `-d` le vamos a indicar el dominio que queremos enumerar:
```bash
python sublist3r.py -d dominio.com
```
> **OSINT** (_Open Source Intelligence_, o inteligencia de fuentes abiertas) es la metodología de recopilar, filtrar y analizar información disponible públicamente para responder preguntas, evaluar riesgos o apoyar decisiones
## Herramientas Activas
#### Herramienta Gobuster
Con esta herramienta tenemos múltiples comando, entre ellos esta el **vhost** el cual nos sirve para la enumeración de subdominios; para usarlo tenemos que usar parámetro como `-u` para indicar el dominio y también `-w` para indicar el diccionario que contiene todas las direcciones a probar:
```bash
gobuster -u dominio.com -w SecList/Discovery/DNS/subdomains --append-domain -t 20 | grep -v "403"
```
- El `--append-domain` es para que añada el dominio en la solicitud a enviar.
- Con el parámetro `-w` indicamos el diccionario.
- Con `-u` indicamos el dominio.
#### Herramienta Wfuzz
Con esta herramienta solo hará falta indicar parámetros para especificar que queremos enumerar subdominios, para esto vamos a usar el parámetro `-w` para indicar el diccionario y por último indicamos el dominio, *con esta herramienta no hace falta usar un parámetro para especificar un dominio, simplemente lo ponemos al final*.
Ahora, algo que caracteriza a esta herramienta es que interpreta la palabra clave **FUZZ** para indicar en donde queremos sustituir nuestro payload, es decir, los valores del diccionario. En este caso para enumerar subdominios usaríamos el parámetro `-H` que sirve para indicar una cabecera, en este caso sera una que indique la ruta que queremos enumerar:
```bash
wfuzz -c -t 20 -w SecList/Discovery/DNS/subdomains -H "Host: FUZZ.dominio.com" dominio.com
```
- Con `-c` indicamos que queremos que use colores al reportarnos información.
- Con `-w` indicamos el diccionario.
- Con `-H` indicamos alguna cabecera que queramos enviar al momento de realizar la enumeración.
- `FUZZ` es la palabra clave que utiliza para reemplazar el payload.
- Con `--hc=estado` le indicamos que queremos un código de estado dado.
- Con `--sc=estado` le indicamos que queremos únicamente que nos muestre un código de estado dado.