[[reconocimiento]] [[nmap]] [[puertos]]
Al momento de querer vulnerar un sistema, *una de las cosas que tenemos que hacer es verificar que puertos están abiertos*. En total, existen 65535 puertos, para escanear estos puertos haremos uso de la herramienta **nmap**, por defecto esta herramienta hace el escaneo mediante el protocolo TCP, aunque si no encontramos puertos por este protocolo, lo podemos cambiar mediante los parámetros.

Cabe destacar, que los puertos pueden llegar a tener diferentes estados, **abierto, filtrado o cerrado**; de los puertos filtrados, corresponde a puertos que por diferentes reglas de firewall o de diferentes técnicas **nmap no es capaz de determinar si el puerto esta abierto**.

**Parámetros de la herramienta nmap:**
- **`-p`**: Le indicamos los puertos que queremos escanear, ya sea un único puerto o escanear los 65535 puertos: `-p22`, `-p-`.
- **`--top-ports <numero>`**: Este parámetro es en caso de no querer escanear todos los puertos, sino de querer aumentar la agilidad escaneando una cantidad de puertos comunes  que nosotros especifiquemos: `--top-ports 500` *-> escanea los 500 puertos mas comunes*.
- `--open`: Le indicamos que únicamente queremos que nos muestre puertos que estén abiertos.
- `-v`: Para que nos vaya información en tiempo de ejecución.
- `-n`: Sirve para que nmap no aplique resolución DNS.
- `-T<1-5>`: Este parámetro es para indicar la plantilla de temporizado del escaneo, es para decir que tan rápido queremos que vaya este escaneo, **tener en cuenta que entre mas rápido se el escaneo mas "ruido" hacemos y menos sigilosos seremos**.
- `-sT`: Es para centrar el escaneo a través del protocolo TCP, en donde se va a a establecer el Three-Way Handshake, este el que por defecto usa nmap.
- `-Pn`: Por defecto, nmap, lo que hace es verificar si el host o los múltiples hosts están activos antes de proceder con el escaneo y en caso de que detecte de que este apagado no llega a proceder con el escaneo, **con este parámetro nmap da por hecho de que el host está activo.**
- `-sU`: Para centrar el escaneo a través del protocolo UDP.