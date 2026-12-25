#explotación #burpsuite

Burpsuite es una herramienta de prueba de penetración utilizada para encontrar vulnerabilidades en aplicaciones web. Es una aplicación bastante popular para la seguridad web *y esta se compone de múltiples herramientas que se pueden utilizar juntas para encontrar las vulnerabilidades en el aplicativo*.
## Herramienta Proxy
Es la herramienta principal de Burpsuite y actúa como intermediario entre el navegador web y el servidor web. Esto permite **interceptar y modificar solicitudes y respuestas HTTP y HTTPS** enviadas entre el navegador y el servidor. El proxy también es útil para la identificación de vulnerabilidades, *ya que permite analizar el trafico y analizar solicitudes y respuestas*.

Esta herramienta, tiene múltiples pestañas, quizás la mas importante sea la de **Intercept** que es donde vamos a ver todas las solicitudes que hemos interceptado, además, también veremos la opción de interceptar o no.
![[Pasted image 20261223095234.png]]

---
## Herramienta Repeater
Es una herramienta que permite a los usuarios reenviar y repetir solicitudes HTTP y HTTPS. Esto es útil para probar diferentes entradas y respuestas del servidor. También es útil para la identificación de vulnerabilidades, *ya que permite probar diferentes valores y detectar respuestas inesperadas*.

En esta herramienta tendríamos la solicitud que vamos a tramitar y la respuesta del servidor justo al lado:
![[Pasted image 20261223095733.png]]

---
## Herramienta Intruder
Es una herramienta que se utiliza para automatizar ataques de fuerza bruta. Los usuarios pueden definir diferentes payloads para diferentes partes de la solicitud, como la URL, el cuerpo de la solicitud y las cabeceras. Posteriormente, Intruder automatiza la ejecución de las solicitudes utilizando diferentes payloads y los usuarios pueden examinar las respuestas para identificar vulnerabilidades.

---
## Herramienta Comparer 
Es una herramienta que se utiliza para comparar dos solicitudes HTTP o HTTPS. Esto es útil para detectar diferencias entre las solicitudes y respuestas y analizar la seguridad de la aplicación.

---
## Herramienta Scanner
 Es una herramienta de prueba de vulnerabilidades automatizada que se utiliza para identificar vulnerabilidades en aplicaciones web. El Scanner utiliza técnicas de exploración avanzadas para detectar vulnerabilidades en la aplicación web, como inyecciones SQL, cross-site scripting (XSS), vulnerabilidades de seguridad de la capa de aplicación (OSWAP Top 10) y más.