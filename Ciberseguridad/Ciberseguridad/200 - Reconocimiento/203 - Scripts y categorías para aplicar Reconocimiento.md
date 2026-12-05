[[nmap]] [[reconocimiento]] [[scripts]]

La herramienta de nmap contiene múltiples scripts hechos en lua para aplicar reconocimiento, para esto lo que podemos hacer es usar el parámetro `-sC` **para lanzar un conjunto de scripts básicos de reconocimiento** y poder saber a que es a los que nos estamos enfrentando. Este parámetro no ejecuta todos los scripts, únicamente los mas relevantes e importantes.

Los scripts que utiliza nmap tienen una o múltiples categorías, estas categorías lo que nos permiten es saber *de que es lo que se encarga de descubrir cada script*, para lanzar una categoría o un categorías, haremos uso del parámetro `--script="categories"` al cual le vamos a especificar las categorías de los scripts que queremos ejecutar.
- `--script="vuln and safe"`: acá le estamos diciendo que queremos que ejecute los scripts que pertenezcan a la categoría "vuln" y también a la categoría "safe", si hubiéramos querido que sean scripts que pertenezcan a una u otra categoría colocamos `--script="vuln or safe"`
Existen diferentes categorías de scripts disponibles en Nmap, cada una diseñada para realizar una tarea específica. Algunas de las categorías más comunes incluyen:

- **default**: Esta es la categoría predeterminada en Nmap, que incluye una gran cantidad de scripts de reconocimiento básicos y útiles para la mayoría de los escaneos.
- **discovery**: Esta categoría se enfoca en descubrir información sobre la red, como la detección de hosts y dispositivos activos, y la resolución de nombres de dominio.
- **safe**: Esta categoría incluye scripts que son considerados seguros y que no realizan actividades invasivas que puedan desencadenar una alerta de seguridad en la red.
- **intrusive**: Esta categoría incluye scripts más invasivos que pueden ser detectados fácilmente por un sistema de detección de intrusos o un Firewall, pero que pueden proporcionar información valiosa sobre vulnerabilidades y debilidades en la red.
- **vuln**: Esta categoría se enfoca específicamente en la detección de vulnerabilidades y debilidades en los sistemas y servicios que se están ejecutando en la red.