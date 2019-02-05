## Definición WebSockets:

"Permite a las aplicaciones web mantener una comunicación bidireccional con procesos en el lado del servidor". Esta tecnología venía a sustituir en buena medida a XMLHttpRequest como forma de comunicación con el servidor, prometiendo simplificar el actual modelo.

![Comunicación](https://github.com/corquin/SocrativeServer/blob/master/imagenes/co.PNG)

### Características:
Entre las características que hacen interesante a WebSockets se encuentra la promesa de ofrecer una API simple para comunicar con el servidor así como la posibilidad de que estas comunicaciones sean bidireccionales, es decir, que puedan iniciarse en el lado del servidor; todo ello con una mejora en la latencia que actualmente soportan esta clase de comunicaciones.


## Riesgos:

Los WebSockets no están restringidos por políticas, un atacante puede iniciar fácilmente una solicitud WebSocket de una página web maliciosa dirigida al ws:// de una URL de la aplicación atacada. Debido al hecho de que esta solicitud es una solicitud regular de HTTP(S), los navegadores envían las cookies y las cabeceras HTTP de autenticación junto, incluso entre distintos sitios.

Esto permite al atacante obtener las cookies o autentificación HTTP enviadas desde el navegador durante la fase de actualización handshake/upgrade del WebSocket.


## Seguridad WebSockets y Soluciones:

* Compruebe el encabezado de origen de la solicitud handshake de WebSocket en el servidor.
* Utilice Tokens individuales aleatorios para las sesiones (como CSRF-Tokens) sobre la solicitud handshake y verifica en el servidor.
* Estas protecciones simples pero eficaces deben utilizarse tan pronto como se utilicen WebSockets dentro de una aplicación web.
* Si puede deje de integrar la autenticación en el protocolo WebSocket.

Para conocer más acerca de las vulnerabilidades de los WebSockets visitar este enlace: https://thehackerway.com/2014/11/11/vulnerabilidades-comunes-en-html5-conociendo-el-funcionamiento-de-los-websockets-parte-3/

