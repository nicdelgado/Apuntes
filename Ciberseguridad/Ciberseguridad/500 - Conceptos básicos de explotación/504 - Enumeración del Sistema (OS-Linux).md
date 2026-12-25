#explotación #enumeracion #OS

La enumeración es un proceso importante para encontrar vías potenciales para escalar privilegios, comprender la estructura del sistema objetivo y encontrar información útil para los siguiente pasos del ataque, *esta enumeración la podemos hacer manual o también podemos usar herramientas que nos pueden ayudar a automatizar esta enumeración*.
### Herramienta LSE
Esta es una herramienta de enumeración *para sistemas Linux* que recopila información detallada sobre la configuración del sistema, los servicios en ejecución y los permisos de archivos, y presenta esta información en una forma sencilla de entender. **Permite detectar fácilmente posibles vectores para poder escalar privilegios**.
- Enlace de descarga -> [LSE Herramienta](https://github.com/diego-treitos/linux-smart-enumeration)
### Herramienta PsPy
Es una herramienta que permite observar los procesos y los comandos que se ejecutan en el sistema, **incluidos los que se lanzan en intervalos regulares de tiempo (como las tareas CRON)** sin necesidad del privilegio del usuario root.
- Enlace de descarga -> [PsPy Herramienta](https://github.com/DominicBreuker/psp)
### Desarrollo de Script
Otra cosa que podemos hacer es **crear un script en Bash que se base en el comando `ps -eo user,command` para detectar tareas o comandos que se ejecuten periódicamente**:
```bash
#!/usr/bin/bash

function ctrl_c() {
  echo -n "\n[!] Saliendo..."
  exit 1
}

# Ctrl + c
trap ctrl_c SIGINT

old_process=$(ps -eo user,command)

while true; do
  new_process=$(ps -eo user,command)
  diff <(echo "$old_process") <(echo "$new_process") | grep "[\>\<]" | grep -vE "command|kworker|procmon"
  old_process=$new_process
done
```