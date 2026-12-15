# Módulo 4: Conceptos técnicos (versión reforzada)


> En este módulo vas a aprender el "idioma" con el que hablan los sistemas entre sí: APIs, HTTP, credenciales y webhooks. No hace falta memorizar todo. Lo importante es entender **qué pasa en cada paso** para poder diagnosticar cuando algo falla. Vamos de a poco.

## 1. Resumen temático del módulo

### A. API, modelo cliente-servidor y endpoints

**Definición breve:** Una API (Application Programming Interface) es la interfaz que permite que dos programas intercambien información sin intervención humana. Opera bajo el modelo cliente-servidor: el cliente envía un Request a un endpoint y el servidor lo procesa y devuelve un Response.

**Para qué sirve:** Permite que un flujo de n8n interactúe con plataformas externas que no se pueden operar con clics en una interfaz gráfica.

**Cómo funciona:**
- El cliente (por ejemplo, un workflow de n8n) indica qué acción quiere, a qué endpoint va, con qué datos y quién es.
- El endpoint es el punto de entrada específico que la API acepta.
- El servidor ejecuta la operación y responde si funcionó, con los datos pedidos o con un mensaje de error.

**Analogía para recordarlo:** pensá en un restaurante. Vos (cliente) le pedís algo al mozo (la API), el mozo lleva el pedido a la cocina (el servidor) y vuelve con el plato (el Response) o con un "hoy no tenemos eso" (un error).

**Refuerzo:**
- Un endpoint se compone de una *base URL* (`https://api.ejemplo.com`), un *path* (`/v1/customers`) y, opcionalmente, *query parameters* (`?limit=10`).
- El número de versión en la ruta (`/v1/`) permite que la API evolucione sin romper a los clientes existentes.
- Los datos viajan casi siempre en JSON, con estructuras de objetos `{}` y arreglos `[]`. Distinguirlos es clave para mapear bien las expresiones.

**Tabla de apoyo: partes de un endpoint**

| Parte | Ejemplo | Qué indica | Obligatoria |
|---|---|---|---|
| Base URL | `https://api.ejemplo.com` | A qué servidor hablamos | Sí |
| Path | `/v1/customers` | Qué recurso queremos (y la versión de la API) | Sí |
| Query parameters | `?limit=10` | Filtros u opciones de la consulta | No |

**Tabla de apoyo: objeto vs. arreglo en JSON**

| Estructura | Símbolo | Qué representa | Cómo se accede en n8n |
|---|---|---|---|
| Objeto | `{}` | Una cosa con propiedades (clave: valor) | `{{ $json.cliente.nombre }}` |
| Arreglo | `[]` | Una lista de elementos | `{{ $json.items[0] }}` |

**Ejemplo mínimo:** Un flujo en n8n (cliente) consulta `/v1/customers` de un CRM (servidor) y recibe los datos de un cliente en JSON.

**Relación con los demás conceptos:** Es la base sobre la que viajan las peticiones HTTP y las credenciales. Incluso los nodos dedicados de n8n (Gmail, Slack) usan APIs internamente.

### B. Protocolo HTTP: petición, respuesta, métodos y códigos de estado

**Definición breve:** HTTP (HyperText Transfer Protocol) es el protocolo estándar que define cómo se estructuran las peticiones y respuestas en la web, con métodos de acción y códigos numéricos de estado.

**Para qué sirve:** Garantiza que dos sistemas hechos en lenguajes distintos compartan un idioma común para leer, crear, modificar o eliminar recursos, generalmente en JSON.

**Cómo funciona:**
- **Construcción del Request:** URL (endpoint), método, Headers (metadatos como `Content-Type: application/json` o credenciales) y, cuando corresponde, Body.
- **Selección del método:**
  - `GET` lee sin modificar.
  - `POST` crea.
  - `PUT` reemplaza un recurso completo.
  - `PATCH` actualiza parcialmente.
  - `DELETE` elimina.
- **Lectura del Response:** Status Code de tres cifras, Headers y Body.
  - 200–299: éxito (200 OK, 201 Created).
  - 300–399: redirección.
  - 400–499: error del cliente (400, 401, 403, 404, 429).
  - 500–599: error del servidor externo (500).

**Tabla de apoyo: métodos HTTP**

| Método | Acción | Lleva Body | Analogía | Ejemplo |
|---|---|---|---|---|
| `GET` | Leer | No | Consultar un catálogo | `GET /v1/customers?limit=5` |
| `POST` | Crear | Sí | Completar un formulario nuevo | `POST /v1/customers` |
| `PUT` | Reemplazar todo el recurso | Sí | Cambiar el documento entero | `PUT /v1/customers/7` |
| `PATCH` | Actualizar una parte | Sí | Corregir solo un campo | `PATCH /v1/customers/7` |
| `DELETE` | Eliminar | Normalmente no | Tirar el documento | `DELETE /v1/customers/7` |

**Tabla de apoyo: familias de códigos de estado**

| Rango | Significado | Quién tiene el "problema" | Qué hacer primero |
|---|---|---|---|
| 2xx | Éxito | Nadie | Seguir con el flujo |
| 3xx | Redirección | Nadie, hay que ir a otra ruta | Seguir la redirección |
| 4xx | Error del cliente | Tu petición (datos, permisos, ruta, ritmo) | Revisar lo que enviaste |
| 5xx | Error del servidor | El sistema externo | Reintentar y registrar el incidente |

**Refuerzo:**
- `GET` es de solo lectura. Por eso los filtros se pasan por Query Parameters y no por Body.
- El código 403 significa que el servidor se niega a entregar el recurso porque el cliente no tiene derechos de acceso sobre él. [developer.mozilla](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- El código 429 indica que se enviaron demasiadas peticiones en un lapso de tiempo (rate limiting). El servidor puede incluir un header `Retry-After` que indica cuánto esperar. [developer.mozilla](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

**Tabla de apoyo: códigos más frecuentes en el módulo**

| Código | Nombre | Causa típica | Acción en n8n |
|---|---|---|---|
| 200 / 201 | OK / Created | Todo salió bien | Continuar |
| 400 | Bad Request | Falta un campo obligatorio o el Body es inválido | Revisar el Body y los campos |
| 401 | Unauthorized | Credencial faltante, errónea o vencida | Reautenticar o revisar `Authorization` |
| 403 | Forbidden | Identidad válida, pero sin permisos | Ampliar scopes o permisos de la clave |
| 404 | Not Found | Ruta incorrecta o ID inexistente | Validar la URL y las expresiones |
| 429 | Too Many Requests | Superaste el rate limit | Espaciar peticiones o usar Wait |
| 500 | Internal Server Error | Falla interna del servidor externo | Retry On Fail y registrar |

**Ejemplo mínimo:** Un POST con un JSON válido devuelve 200 o 201. Si omitís un campo obligatorio, devuelve 400 Bad Request.

**Relación con los demás conceptos:** Es el lenguaje que ejecuta el nodo HTTP Request y el criterio para diagnosticar si un fallo viene de los datos, los permisos o el servidor destino.

### C. Credenciales y autenticación: API Keys, Basic Auth, Bearer Token y OAuth2

**Definición breve:** La autenticación es el mecanismo de control de acceso por el cual una API verifica la identidad y los permisos del cliente antes de responder. Los esquemas más habituales son API Key, Basic Auth, Bearer Token y OAuth2.

**Para qué sirve:** Impide que usuarios no autorizados lean o alteren datos privados.

**Cómo funciona:**
- **API Key / Bearer Token:** Una clave o token que el cliente envía en cada petición, habitualmente en los Headers (por ejemplo, `Authorization: Bearer <token>`). Funciona como una llave física: quien la tiene, entra hasta que se revoque.
- **Basic Auth:** Usuario y contraseña codificados en el header `Authorization`. Conviene usarlo solo sobre HTTPS. Ojo: "codificado" no es "cifrado". Cualquiera que intercepte la petición podría decodificarlo, por eso HTTPS es indispensable.
- **OAuth2:** Autorización delegada. El usuario otorga permisos acotados (*scopes*) en una pantalla de consentimiento, y el servidor emite tokens temporales y renovables sin exponer la contraseña real.
- **Gestión en n8n:** Las credenciales se configuran de forma centralizada en Credentials, donde se guardan cifradas y se reutilizan entre nodos y workflows.

**Tabla de apoyo: comparación de esquemas de autenticación**

| Esquema | Cómo viaja | Duración | Nivel de seguridad | Cuándo se usa |
|---|---|---|---|---|
| API Key | Header (o query) en cada petición | Hasta que se revoque | Básico | APIs simples (ej.: OpenAI, clima) |
| Basic Auth | `Authorization: Basic <usuario:clave en base64>` | Mientras no cambies la clave | Bajo (solo con HTTPS) | Sistemas internos o antiguos |
| Bearer Token | `Authorization: Bearer <token>` | Depende del emisor | Medio | APIs que entregan un token tras el login |
| OAuth2 | Token temporal tras pantalla de consentimiento | Corta, con renovación automática | Alto | Servicios de usuarios (Google, Slack) |

**Refuerzo:** En el nodo HTTP Request, n8n recomienda usar la opción *Predefined Credential Type* cuando existe. Es más simple de configurar y gestionar que las credenciales genéricas. [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest)

**Tabla de apoyo: credencial predefinida vs. genérica en HTTP Request**

| Criterio | Predefined Credential Type | Generic Credential Type |
|---|---|---|
| Configuración | Más simple, ya viene armada para el servicio | Hay que definir a mano dónde va la clave |
| Gestión | Más fácil de mantener | Más flexible, pero más trabajo |
| Cuándo elegirla | Si el servicio aparece en la lista | Si la API no tiene credencial predefinida |

**Ejemplo mínimo:** OpenAI se conecta con una API Key. Google Drive o Gmail exigen completar el flujo OAuth2.

**Relación con los demás conceptos:** Sin credenciales válidas, las peticiones contra APIs protegidas fallan con 401 o 403.

### D. El nodo HTTP Request y estrategias de recepción: Webhooks vs. Polling

**Definición breve:** HTTP Request es el conector universal de n8n para armar peticiones HTTP contra cualquier API. Para ingresar datos externos hay dos estrategias: Webhook (recepción pasiva por eventos) y Polling (consulta periódica con GET).

**Para qué sirve:** HTTP Request conecta servicios sin nodo nativo. Elegir entre Webhook y Polling determina la eficiencia, la latencia y el consumo de peticiones.

**Cómo funciona:**
- **HTTP Request:** Se configuran método, URL, credencial, Headers y Body si hace falta.
- **Webhook:** El workflow expone una URL y espera a que el sistema externo envíe los datos cuando ocurre el evento.
- **Polling:** Un Schedule Trigger ejecuta cada cierto tiempo un HTTP Request GET para ver si hay novedades.

**Analogía:** el Polling es como asomarte a la puerta cada 5 minutos para ver si llegó el cartero. El Webhook es dejar el timbre instalado y que él te avise cuando llega.

**Refuerzo:**
- n8n genera dos URLs por cada nodo Webhook: Test URL y Production URL. [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook)
- La Test URL se registra al usar *Listen for Test Event* (o *Execute workflow*) con el workflow inactivo, y muestra los datos entrantes en el editor. [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook)
- La Production URL se registra al publicar o activar el workflow y no muestra los datos en el editor, sino en el listado de ejecuciones. [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook)
- Las rutas son distintas: `/webhook-test/...` y `/webhook/...`. [wotai](https://wotai.co/blog/n8n-webhook-debugging-cheat-sheet)
- Comparación práctica:

| Criterio | Webhook | Polling |
|---|---|---|
| Latencia | Inmediata | Depende del intervalo |
| Consumo de peticiones | Solo cuando hay evento | Constante, haya o no novedades |
| Requisito | El sistema externo debe poder emitir notificaciones | Solo requiere un endpoint GET |
| Riesgo típico | URL equivocada (Test vs Production) | Error 429 por intervalos agresivos |

**Tabla de apoyo: Test URL vs. Production URL**

| Criterio | Test URL | Production URL |
|---|---|---|
| Ruta | `/webhook-test/...` | `/webhook/...` |
| Cuándo se registra | Al usar *Listen for Test Event* con el workflow inactivo | Al activar o publicar el workflow |
| Dónde ves los datos | En el editor, en el canvas | En el listado de Executions |
| Duración | Escucha temporal (unos 120 segundos) | Permanente mientras el workflow esté activo |
| Para qué sirve | Probar y construir el flujo | Uso real con sistemas externos |

**Ejemplo mínimo:** Un Webhook recibe al instante la confirmación de un pago. Un sistema sin notificaciones se consulta con Schedule Trigger + HTTP Request.

**Relación con los demás conceptos:** Integra todo el módulo: dispara o consulta endpoints por HTTP con credenciales seguras y entrega JSON a los nodos lógicos de la semana anterior.


## Bibliografia

- ai_automation.md (Semana 4: Módulo 4: Conceptos técnicos).
- Generación Clase 4 (contenido teórico, guion de clase, ejercicios guiados y guía de Preentrega 2).
- Key concept glossary | n8n Docs.
- [Webhook | Nodes | n8n Docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook)  [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook)
- [Webhook Common issues | n8n Docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/common-issues)  [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/common-issues)
- [HTTP Request | Nodes | n8n Docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest)  [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest)
- [HTTP Request Common Issues | n8n Docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/common-issues)  [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/common-issues)
- [HTTP response status codes | MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)  [developer.mozilla](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [n8n Webhook Debugging Cheat Sheet | WotAI](https://wotai.co/blog/n8n-webhook-debugging-cheat-sheet)  [wotai](https://wotai.co/blog/n8n-webhook-debugging-cheat-sheet)
