#enumeracion #cms #joomla

Joomla es un CMS de código abierto que se utiliza para crear sitios web y aplicaciones en línea. Joomla es muy popular debido a su facilidad de uso y su flexibilidad. Joomla es altamente personalizable y cuenta con una gran cantidad de extensiones disponibles, lo que permite a los usuarios añadir funcionalidades adicionales a sus sitios web sin necesidad de conocimientos de programación avanzados. Joomla también cuenta con una comunidad activa de desarrolladores y usuarios que comparten sus conocimientos y recursos para mejorar el CMS.
### Herramienta joomscan
Esta es una herramienta de linea de comandos especialmente diseñada para escanear sitios web que utilicen Joomla como CMS, **nos sirve para buscar posibles vulnerabilidades y debilidades de seguridad**. Joomscan utiliza una variedad de técnicas de enumeración para identificar información sobre el sitio web de Joomla, **como la versión de Joomla utilizada, los plugins y módulos instalados y los usuarios registrados en el sitio**. También utiliza una base de datos de vulnerabilidades conocidas para buscar posibles vulnerabilidades en la instalación de Joomla.
```bash
jomscan -u <<url>>
```
- `-u` -> Es para indicar la dirección URL

> Es importante tener en cuenta que joomscan **no es una herramienta infalible** y puede generar **falsos positivos** o **falsos negativos**. Por lo tanto, es importante utilizar joomscan junto con otras herramientas y técnicas de seguridad para tener una imagen completa de la seguridad del sitio web de Joomla que estemos auditando.