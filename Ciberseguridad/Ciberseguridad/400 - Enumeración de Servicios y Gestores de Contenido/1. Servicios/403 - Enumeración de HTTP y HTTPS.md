#enumeracion #servicio #http #https

HTTP (HyperText Transfer Protocol) **es un protocolo que se utiliza para la transferencia de datos en la World Wide Web.** Se utiliza para la transferencia de contenido de texto, imágenes, vídeos, hipervinculos, etc. Su puerto común es el 80.

HTTPS (HyperText Transfer Protocolo Secure) **es una versión "segura" de HTTP** la cual utiliza *SSL - TLS* para cifrar la comunicación entre el cliente y el servidor. Utiliza por defecto el puerto 443; su principal diferencia con HTTP es que HTTPS utiliza una capa mas de seguridad par cifrar los datos, lo que los hace mas seguro para la transferencia.
### Biblioteca OpenSSL
Es una herramienta que empleamos para inspeccionar el certificado SSL, OpenSSL es una biblioteca de código abierto que se **utiliza para implementar protocolos de seguridad en linea**, como TLS (Transport Layer Security), SSL (Secure Sockets Layer). La biblioteca OpenSSL proporciona una implementación de estos protocolos para permitir que las **aplicaciones se comuniquen de manera segura y encriptada a través de la red.** 
```bash
openssl s_client -connect dominio.com:443
```
- Con `s_client` indicamos que queremos estar como cliente.
- Con `-connect` indicamos que nos queremos conectar a un dominio, para inspeccionar su certificado.
**Hay casos que al inspeccionar el certificado SSL de algún dominio logramos ver subdominios en CN o correos electronicos.**
### Herramienta sslyze
Esta es otra herramienta que nos permite llegar a inspeccionar el certificado SSL para buscar vulnerabilidades que hayan en este, se utiliza para evaluar la configuración SSL de un servidor. **Proporciona información detallada sobre el cifrado utilizado, los protocolos admitidos y los certificados SSL**.
```bash
sslyze domino.com
```
### Herramienta sslscan
Es otra herramienta de análisis de seguridad SSL que se utiliza para evaluar la configuración SSL de un servidor. Proporciona información detallada sobre los protocolos SSL / TLS admitidos, el cifrado utilizado y los certificados SSL.
```bash
sslscan domino.com
```
> La principal diferencia entre sslyze y sslscan es que sslyze se enfoca en la **evaluación** de la seguridad SSL/TLS de un servidor web mediante una exploración exhaustiva de los protocolos y configuraciones SSL/TLS, mientras que sslscan se enfoca en la **identificación** de los **protocolos** SSL/TLS admitidos por el servidor y los cifrados utilizados.

# Vulnerabilidad Heartbleed
Es una vulnerabilidad de seguridad que afecta a la biblioteca OpenSSL y permite a los atacantes acceder a la memoria de un servidor vulnerable. Si un servidor web es vulnerable a heartbleed y lo detectamos a través de las herramientas, **esto significa que un atacante podría potencialmente acceder a información confidencial, como claves privadas, nombres de usuario y contraseñas.**
