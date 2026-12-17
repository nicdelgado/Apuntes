[[reconocimiento]] [[puertos]] [[scripting]]

Existe una alternativa para realizar un escaneo de puertos, la cual es **crear un script en Bash el cual emple descriptores de archivos para poder realizar un escaneo de todos los puertos de una IP dada**, este script se vería de la siguiente manera:
```bash
#!/bin/bash

#ctrl + c

function ctrl_c() {
  echo -e "\n[!] Saliendo..."
  exit 1
}

trap ctrl_c SIGINT

declare -a ports=($(seq 1 65535))

function checkPorts() {
  (exec 3<>/dev/tcp/$1/$2) 2>/dev/null

  if [ $? -eq 0 ]; then
    echo -e "[+] Host $1 - Port $2 (OPEN)"
  fi

  exec 3>&-
  exec 3<&-
}

if [ $1 ]; then

  for port in ${ports[@]}; do
    checkPorts $1 $port &
  done

else
  echo -e "\n[?] Uso: $0 <ip-address>"
fi

wait
```
> Los descriptores de archivo son una forma de acceder y manipular archivos y dispositivos en sistemas Unix. En particular, la utilización de **/dev/tcp** permite la conexión a un host y puerto específicos como si se tratara de un archivo en el sistema.