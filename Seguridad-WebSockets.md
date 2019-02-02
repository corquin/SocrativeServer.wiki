## Riesgos:

El protocolo WebSocket es una tecnología joven y conlleva algunos riesgos. Décadas de experiencia han enseñado a la comunidad web algunas de las mejores prácticas en materia de seguridad HTTP, pero las mejores prácticas de seguridad en el mundo de WebSocket no están firmemente establecidas y continúan evolucionando.

HTML5 WebSockets cuenta con riesgos de red como proxies y firewalls, lo que hace posible la transmisión a través de cualquier conexión, y con la capacidad de soportar comunicaciones ascendentes y descendentes a través de una sola conexión. 

## Seguridad WebSockets:

### WS:
Este protocolo se lo considera como protocolo de transporte inseguro

### WSS:
WSS (WebSockets sobre SSL / TLS) está encriptado, protegiendo así contra ataques de intermediario. Una variedad de ataques contra WebSockets se vuelven imposibles si el transporte está asegurado.

### Evitar la tunelización:
Se recomienda evitar la tunelización si es posible. En su lugar, desarrollar protocolos más seguros y comprobados sobre WebSockets.

**Ejemplo si se realiza la tunelización:**
Canalizar una conexión de base de datos directamente a través del navegador, afecta en lo siguiente:
Se habilita el acceso a estos servicios a un atacante en el navegador en el caso de un ataque de **scripts entre sitios** , lo que permitiría una escalada de un ataque **XSS** en una brecha remota completa.

### Validar la entrada del cliente:
Se enfoca en validar cuidadosamente las entrada antes de procesarlas:

**Ejemplo de no aplicar la validación:**
Los ataques de Inyección de SQL son tan posibles como son posibles en WebSockets que en HTTP.

### Validar datos del servidor:
Se de aplicar la misma validación a los datos devueltos por el servidor,se recomienda procesar siempre los mensajes recibidos en el lado del cliente. En caso si por ejemplo la respuesta es un JSON, es recomendable utilizar JSON.parse() para analizar de forma segura los datos.

### Implementar la limitación de velocidad:
Se implementa el algoritmo **leaky bucket**, el cual permite la limitación de velocidad en los websockets.

El algoritmo **leaky bucket** se enfoca en lo sguiente:
1. verificar la actividad de tu websocket.
2. determinar los números de conexión.
3. asignar un cubo a cada usuario.
4. Decidir qué tan grande debe ser el depósito (tráfico que un solo usuario podría enviar durante un período fijo). 
