#enumeracion #cms #drupal

El gestor de contenidos **Drupal**, un CMS libre y de código abierto utilizado para crear sitios y aplicaciones web.

Drupal ofrece un alto grado de personalización y escalabilidad, lo que lo convierte en una opción popular para sitios web grandes y complejos. Se utiliza en todo tipo de proyectos, desde blogs personales hasta webs gubernamentales y empresariales, y cuenta con una gran variedad de módulos que permiten adaptarlo a cada necesidad.
### Herramienta Droopescan
Una de las herramientas que vemos en esta clase es `dropescan`, un escáner especializado en identificar la versión de Drupal y sus módulos, **así como en detectar vulnerabilidades conocidas en ellos**.

Realiza un escaneo exhaustivo del sitio web para localizar la versión instalada, los módulos activos y las vulnerabilidades conocidas:
```bash
droopescan scan drupal --url dominio.com
```
- `scan` -> Es para especificar que vamos a realizar un escaneo.
- `drupal` -> Especificamos que el gestor de contenidos es Drupal.
- `--url` -> Para especificar la URL del dominio que queremos escanear.