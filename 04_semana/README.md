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

## 2. Desglose de la clase en vivo

**Denominación:** Estrategias Técnicas: APIs, OAuth2 y Webhooks en la Práctica (Sesión en Vivo: Dominando la Infraestructura Técnica de la IA).

**Objetivos pedagógicos:**
- Integrar servicios externos de extremo a extremo con APIs y autenticación segura.
- Diagnosticar fallos leyendo códigos de estado HTTP y estructuras JSON.
- Diferenciar cuándo usar Webhooks y cuándo Polling.
- Distinguir API Keys frente a OAuth2 en el ecosistema de Google.

**Temas cubiertos:**
- Repaso del flujo cliente-servidor y el rol del nodo HTTP Request.
- Laboratorio de autenticación: API Keys y OAuth2 con Google.
- Arquitectura de eventos: configuración, testeo y diferencia entre Test URL y Production URL.
- Debug de respuestas: payloads JSON y códigos 200, 400, 401, 403, 404, 429 y 500.

**Tabla de apoyo: objetivo y práctica asociada**

| Objetivo pedagógico | Dónde lo practicás |
|---|---|
| Integrar servicios con autenticación segura | Problema 2 (OAuth2) y Problema 3 (HTTP Request autenticado) |
| Diagnosticar fallos con códigos HTTP y JSON | Problema 1 (Detective de Errores) |
| Elegir entre Webhook y Polling | Problema 3 y ejercicio E7 |
| Distinguir API Key de OAuth2 | Problema 2 |

**Datos no presentes en las fuentes:** No constan la clave de anfitrión desofuscada (figura como Host key******) ni la URL directa a la grabación o las diapositivas.

### 2.a Enunciado y soluciones de los ejercicios presentados

#### Problema 1: Desafío Detective de Errores HTTP

**Enunciado resumido:** Analizar cinco respuestas de error (401, 403, 404, 429 y 500), identificar la causa raíz de cada una y definir la acción correctiva en n8n.

**Objetivo:** Leer códigos de estado para distinguir fallos de autenticación, permisos, rutas, límites de tasa y errores del servidor.

**Decisiones de diseño y resolución:**
- **401 Unauthorized (Unauthenticated):** Faltan credenciales válidas, la API Key es errónea o el token OAuth2 expiró. Solución: reautenticar la credencial o verificar el header `Authorization`.
- **403 Forbidden:** El cliente está autenticado, pero la cuenta o el token no tiene permisos sobre ese recurso. Solución: ampliar los scopes en el proveedor OAuth2 o habilitar permisos en la API Key.
- **404 Not Found:** El endpoint es incorrecto o el ID no existe. Solución: validar la ruta en la documentación y revisar las expresiones dinámicas de la URL.
- **429 Too Many Requests:** Se excedió el rate limit. Solución: espaciar el Polling, procesar por lotes o intercalar un nodo Wait.
- **500 Internal Server Error:** Falla interna del servidor externo. Solución: activar Retry On Fail en HTTP Request y registrar el incidente.

**Tabla resumen del Detective de Errores**

| Código | Pista del enunciado | Causa raíz | Quién debe actuar | Acción correctiva en n8n |
|---|---|---|---|---|
| 401 | "No sé quién sos" | Credencial faltante, errónea o vencida | Vos (cliente) | Reautenticar o revisar `Authorization` |
| 403 | "Sé quién sos, pero no podés pasar" | Permisos o scopes insuficientes | Vos / el administrador de la API | Ampliar scopes o permisos |
| 404 | "No encuentro eso" | Ruta incorrecta o ID inexistente | Vos (cliente) | Validar URL y expresiones |
| 429 | "Estás pidiendo demasiado" | Rate limit excedido | Vos (cliente) | Espaciar, procesar por lotes o usar Wait |
| 500 | "Me falló algo a mí" | Error interno del servidor externo | El proveedor de la API | Retry On Fail y registrar |

**Criterio de aceptación:** Distinguir con precisión 401 (identidad/credencial) de 403 (permisos sobre el recurso) y aplicar la corrección correspondiente.

**Refuerzo:** En el nodo HTTP Request, la opción **On Error** en Settings, configurada como *Continue* o *Continue (using error output)*, devuelve un ítem con un campo `error` por cada petición fallida en lugar de detener el workflow. Retry on Fail se habilita en Settings del nodo. [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest)

**Tabla de apoyo: opciones de manejo de errores en Settings del nodo**

| Opción | Qué hace | Cuándo conviene |
|---|---|---|
| Retry On Fail | Reintenta la petición automáticamente | Errores pasajeros (500, 502, 503) |
| On Error: Stop Workflow | Detiene todo el flujo (comportamiento por defecto) | Cuando un fallo no debe pasar desapercibido |
| On Error: Continue | Sigue adelante y devuelve un ítem con el campo `error` | Cuando el flujo puede tolerar el fallo |
| On Error: Continue (using error output) | Envía el fallo por una salida de error separada | Cuando querés una rama propia para manejar el problema |

#### Problema 2: Laboratorio El Laberinto de OAuth2

**Enunciado resumido:** Conectar n8n con Google Sheets o Google Calendar mediante OAuth2 y resolver el error *Redirect URI mismatch*.

**Objetivo:** Configurar credenciales OAuth2 en Google Cloud Console y n8n entendiendo Client ID, Redirect URI y scopes.

**Decisiones de diseño:**
- Centralizar la credencial en el gestor cifrado de n8n para no exponer secretos y permitir la renovación automática de tokens.
- Copiar de forma exacta la OAuth Redirect URL de n8n en Google Cloud Console para evitar rechazos en el handshake.

**Solución:** Abrir Google Cloud Console y n8n en paralelo, crear el Client ID, registrar la Redirect URI exacta de n8n en los URI autorizados, seleccionar los scopes necesarios y completar la pantalla de consentimiento en n8n.

**Tabla de apoyo: piezas de OAuth2 en este laboratorio**

| Pieza | Qué es | Dónde se configura | Error típico |
|---|---|---|---|
| Client ID | Identificador de tu aplicación ante Google | Google Cloud Console | Copiarlo incompleto |
| Redirect URI | Dirección a la que Google devuelve al usuario tras autorizar | Se copia desde n8n y se pega en Google Cloud Console | *Redirect URI mismatch* si no es idéntica |
| Scopes | Permisos concretos que se solicitan (leer, editar, etc.) | Google Cloud Console / pantalla de consentimiento | Pedir pocos scopes y recibir 403 |
| Pantalla de consentimiento | Donde el usuario autoriza | Se completa al conectar en n8n | Cerrarla antes de terminar el handshake |

**Tip:** si ves *Redirect URI mismatch*, casi siempre es una diferencia mínima (una barra final, `http` en lugar de `https`). Copiá y pegá, no tipees.

**Criterio de aceptación:** El handshake termina con estado conectado (verde) y los nodos de Google leen sin devolver 401 ni 403.

#### Problema 3: Tu primer Webhook receptivo e integración con HTTP Request

**Enunciado resumido:** Crear un nodo Webhook que reciba un JSON por POST, validar que el identificador no esté vacío, consultar datos externos con HTTP Request (GET) autenticado y estructurar un JSON limpio.

**Objetivo:** Probar la captura de eventos en Test URL, diferenciarla de Production URL y encadenar una consulta externa autenticada.

**Decisiones de diseño:**
- POST en el Webhook para recibir un Body JSON estructurado.
- Un nodo Filter antes del HTTP Request para no gastar llamadas cuando `user_id` llega vacío.
- Edit Fields (Set) al final para exponer solo las llaves necesarias.

**Tabla de apoyo: rol de cada nodo en el Problema 3**

| Nodo | Rol | Entra | Sale |
|---|---|---|---|
| Webhook (POST) | Recibe el evento | JSON externo | Ítem con `body.user_id` |
| Filter | Valida que `user_id` no esté vacío | Ítem del Webhook | Solo ítems válidos |
| HTTP Request (GET) | Consulta la API externa con credencial | `user_id` | Datos del usuario (JSON) |
| Edit Fields (Set) | Deja solo las llaves necesarias | JSON completo de la API | JSON limpio |

**Solución:** Ver el ejercicio E3 en la sección de ejercicios y ejemplos.

**Criterio de aceptación:** Con el nodo en *Listen for test event*, el Webhook captura el `user_id`, el Filter deja pasar el ítem, HTTP Request responde 200 OK y Edit Fields entrega el JSON limpio. Para uso continuo fuera del editor, hay que activar el workflow y usar la Production URL.

## 3. Desglose de la Pre-Entrega

**Denominación oficial:** Preentrega 2: Infraestructura de Integración Técnica.

**Objetivo:** Construir un workflow en n8n que reciba o consulte datos externos (API o Webhook), los procese con nodos de control o transformación y entregue un resultado estructurado.

**Requisitos funcionales y formato de entrega:**
- **Ingesta externa:** Webhook o consulta con HTTP Request. Si requiere autenticación, basta con una API Key configurada de forma segura cuando la API no exige OAuth2.
- **Lógica de control y transformación:** Al menos dos nodos (If, Filter, Switch, Edit Fields, Merge, Aggregate o Wait), conectados con expresiones que consuman datos del nodo anterior.
- **Documentación de arquitectura:** Diagrama o lista de pasos (Trigger -> nodos intermedios -> output) que muestre qué entra y qué sale de cada estación.
- **Salida clara:** Respuesta HTTP, archivo o JSON final visible en la última ejecución.
- **Reflexión técnica:** 3 a 4 líneas sobre dónde ubicar un If (validar el status code) o un Error Trigger ante la caída de la API.
- **Formato obligatorio:** Un único PDF con el diagrama, las capturas del canvas completo y del JSON de salida, más la reflexión.

**Tabla de apoyo: checklist de entrega**

| Requisito | Qué tenés que mostrar | Cómo sabés que está listo |
|---|---|---|
| Ingesta externa | Webhook o HTTP Request configurado | Recibe o consulta datos reales |
| Lógica de control y transformación | Al menos 2 nodos con expresiones dinámicas | Las expresiones usan datos del nodo anterior |
| Documentación de arquitectura | Diagrama o lista de pasos | Se ve qué entra y qué sale de cada nodo |
| Salida clara | JSON, archivo o respuesta HTTP | Visible en la última ejecución |
| Reflexión técnica | 3 a 4 líneas | Explica dónde va el If o el Error Trigger |
| Formato | Un único PDF | Incluye diagrama, capturas del canvas y del JSON, y la reflexión |

**Aclaración sobre las fuentes:** No constan la rúbrica numérica oficial ni el enlace de subida. Hay una contradicción documental: una nota menciona que no hay entrega hasta el Módulo 6, pero la consigna oficial ubica la Preentrega 2 en la Semana 4 (Módulo 4).

### 3.a Resolución paso a paso: consulta de clima vía Webhook y HTTP Request

**Enunciado resumido:** Recibir por Webhook el nombre o código de una ciudad, validar que exista, consultar una API externa con API Key por HTTP Request, normalizar las llaves con Edit Fields y devolver el JSON.

**Objetivo:** Cumplir con la ingesta externa, dos o más nodos de lógica/transformación con expresiones dinámicas, salida estructurada y análisis de errores.

**Decisiones de diseño:**
- Webhook (POST) como disparador, para pruebas controladas con datos dinámicos.
- Un If justo después del Webhook valida que `ciudad` no sea nula ni vacía antes de consumir la API (ahorra cuota y previene errores 400/404).
- La API Key va en Credentials, no en texto plano en los Headers.
- Edit Fields (Set) sin copiar campos crudos innecesarios, para una salida limpia.

**Esquema de arquitectura:**

```
[Webhook (POST)] -> [IF: ciudad existe?]
                          |-- true  --> [HTTP Request (GET + API Key en Credencial)] -> [Edit Fields (Set)] -> [JSON Final]
                          |-- false --> [Edit Fields: error_validacion = "Falta campo ciudad"]
```

**Tabla de apoyo: estaciones del flujo**

| Estación | Qué recibe | Qué hace | Qué entrega |
|---|---|---|---|
| Webhook (POST) | `{"ciudad": "Buenos Aires"}` | Captura el evento | Ítem con `body.ciudad` |
| IF | Ítem del Webhook | Verifica que `ciudad` no esté vacía | Rama `true` o rama `false` |
| HTTP Request (rama true) | Ciudad válida | Consulta la API con credencial cifrada | JSON del clima |
| Edit Fields (rama true) | JSON completo de la API | Conserva solo ciudad, temperatura y estado | JSON final limpio |
| Edit Fields (rama false) | Ítem sin ciudad | Crea el mensaje de error | `error_validacion` |

**Solución:** Las expresiones, el código y el payload están en el ejercicio E4.

**Reflexión sobre manejo de errores (modelo para la sección 5 del PDF):** Si la API cae o devuelve 4xx o 5xx, se puede habilitar *Continue (using error output)* en HTTP Request, o colocar un If inmediatamente después que evalúe si el `statusCode` es distinto de 200. Ante errores 500 se usa Retry On Fail. El flujo se deriva a una respuesta de contingencia o a un Error Trigger, en lugar de propagar valores `undefined`.

**Tabla de apoyo: opciones ante la caída de la API**

| Estrategia | Dónde se ubica | Qué resuelve | Limitación |
|---|---|---|---|
| If sobre `statusCode` distinto de 200 | Justo después del HTTP Request | Desvía el flujo a una respuesta de contingencia | Hay que configurar el nodo para que no detenga el flujo ante el error |
| Continue (using error output) | Settings del HTTP Request | Separa los fallos en una salida propia | Requiere armar la rama de error |
| Retry On Fail | Settings del HTTP Request | Absorbe fallos pasajeros (500) | Si el fallo persiste, igual hay que manejarlo |
| Error Trigger | Workflow aparte | Avisa o registra cuando un workflow falla | No corrige el flujo original, solo reacciona |

**Criterio de aceptación:** El workflow corre de punta a punta con 200 OK al enviar `{"ciudad": "Buenos Aires"}`, se desvía por la rama false si falta el campo, y el PDF reúne el diagrama, ambas capturas legibles y la reflexión.

## 4. Análisis de casos límite y errores comunes

> Equivocarse es parte del proceso. Estos son los tropiezos más frecuentes, y todos tienen arreglo.

**Tabla resumen de casos límite**

| Caso | Síntoma | Causa | Corrección rápida |
|---|---|---|---|
| 1. Test URL en lugar de Production URL | Funciona en el editor, no recibe peticiones externas | La Test URL solo escucha mientras el editor está en modo prueba | Activar el workflow y usar la Production URL |
| 2. Confusión entre 401 y 403 | Se cambia la clave una y otra vez y sigue fallando | Se tratan como el mismo error | 401: reautenticar. 403: ampliar permisos |
| 3. API Key en texto plano | La clave aparece al exportar el JSON | Se pegó en un Header manual | Usar una credencial cifrada |
| 4. Body JSON en GET | 400 Bad Request o datos ignorados | GET no está pensado para llevar Body | Usar POST/PUT/PATCH o mover filtros a Query Parameters |
| 5. Rate limit (429) o JSON sin inspeccionar | Fallos intermitentes o `undefined` | Intervalos agresivos y mapeo a ciegas | Espaciar, usar Wait y revisar el JSON real |

### Caso límite 1: Test URL en lugar de Production URL

**Síntoma:** El flujo responde bien en las pruebas del editor, pero no recibe peticiones externas cuando se cierra la ventana de edición.

**Causa:** La Test URL (`/webhook-test/...`) solo funciona mientras el editor está en modo escucha (*Listen for test event*). Esa escucha dura unos 120 segundos. [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/common-issues)

**Corrección:** Activar o publicar el workflow y configurar en el sistema emisor la Production URL (`/webhook/...`), que queda registrada hasta que se despublique. [docs.n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/common-issues)

### Caso límite 2: Confusión entre 401 y 403

**Síntoma:** La petición se detiene con un error de acceso y se cambia la API Key o el usuario una y otra vez, aunque el código recibido es 403.

**Causa:** Se asume que ambos son iguales. 401 significa identidad inválida o token expirado (Unauthenticated). 403 significa identidad válida pero sin permisos sobre el recurso (Forbidden / scopes insuficientes).

**Corrección:** Ante 401, reautenticar o revisar el header `Authorization`. Ante 403, ampliar los scopes en el proveedor (Google Cloud Console) o en la consola de la API Key.

**Tabla de apoyo: 401 vs. 403**

| Criterio | 401 Unauthorized | 403 Forbidden |
|---|---|---|
| Pregunta que responde | "¿Quién sos?" | "¿Te corresponde entrar acá?" |
| Identidad | No reconocida o vencida | Reconocida y válida |
| Causas típicas | Clave errónea, token expirado, falta de header | Scopes insuficientes, cuenta sin permisos |
| Dónde se corrige | En la credencial o el header `Authorization` | En scopes o permisos del proveedor |
| Cambiar la clave ayuda | Sí, suele ayudar | No, el problema son los permisos |

### Caso límite 3: Exposición de API Keys en texto plano (hardcoding)

**Síntoma:** Al exportar el workflow en JSON, la clave queda visible en los parámetros del nodo HTTP Request.

**Causa:** Se pegó la API Key en un Header manual en lugar de usar el gestor de credenciales.

**Corrección:** Crear una credencial cifrada en Credentials y seleccionarla en el menú de autenticación del nodo.

**Tabla de apoyo: clave en el Header vs. en Credentials**

| Criterio | Header manual | Credencial cifrada |
|---|---|---|
| Visible al exportar el workflow | Sí | No |
| Reutilizable entre nodos | No | Sí |
| Facilidad para rotar la clave | Hay que editar cada nodo | Se cambia en un solo lugar |
| Recomendado | No | Sí |

### Caso límite 4: Body JSON en peticiones GET

**Síntoma:** La API devuelve 400 Bad Request o ignora los datos enviados.

**Causa:** GET está pensado solo para lectura mediante URL y Query Parameters, y se intentó adjuntar un Body JSON.

**Corrección:** Cambiar a POST (o PUT/PATCH según la documentación) cuando haya que enviar un Body, o mover los filtros a Query Parameters.

### Caso límite 5: Rate limit (429) o falta de inspección del JSON

**Síntoma:** El flujo falla de forma intermitente con 429 en Polling frecuente, o los nodos posteriores muestran `undefined`.

**Causa:** Intervalos de consulta demasiado agresivos y mapeo de expresiones sin inspeccionar la estructura real (objetos `{}` vs arreglos `[]`).

**Corrección:** Espaciar la frecuencia o migrar a Webhook, intercalar nodos Wait y ejecutar primero el HTTP Request aislado para ver las llaves exactas en la pestaña JSON.

## 5. Ejercicios y ejemplos

**Tabla de apoyo: mapa de ejercicios**

| Ejercicio | Lenguaje / herramienta | Concepto que practica | Relacionado con |
|---|---|---|---|
| E1 | Python | Leer códigos de estado | Problema 1 |
| E2 | Python | Enviar una API Key en el Header | Sección 1.C |
| E3 | curl + expresiones n8n | Webhook, Filter y HTTP Request | Problema 3 |
| E4 | Expresiones n8n + JSON | Consulta de clima | Preentrega 2 |
| E5 | TypeScript | Lógica del If y del Edit Fields | Preentrega 2 |
| E6 | Python | Reintentos ante 429 y 500 | Casos límite 5 |
| E7 | Para pensar | Webhook vs. Polling | Sección 1.D |

### E1. Leer un Response y decidir qué hacer (Python)

Objetivo: practicar la lectura de códigos de estado, como en el Problema 1.

```python
def diagnosticar(status: int) -> str:
    if 200 <= status < 300:
        return "Exito: seguir con el flujo"
    if status == 401:
        return "Identidad invalida: reautenticar la credencial o revisar Authorization"
    if status == 403:
        return "Sin permisos: ampliar scopes o permisos de la API Key"
    if status == 404:
        return "Ruta o ID inexistente: revisar la URL y las expresiones"
    if status == 429:
        return "Rate limit: espaciar peticiones o usar Wait"
    if 500 <= status < 600:
        return "Error del servidor: activar Retry On Fail y registrar"
    if 400 <= status < 500:
        return "Error del cliente: revisar el Body y los campos obligatorios"
    return "Codigo no contemplado"

for codigo in [200, 201, 400, 401, 403, 404, 429, 500]:
    print(codigo, "->", diagnosticar(codigo))
```

### E2. Hacer un GET con API Key en el Header (Python)

Objetivo: ver cómo viaja una credencial en una petición. La URL y la clave son de ejemplo.

```python
import os
import requests

API_KEY = os.getenv("API_KEY", "clave-de-ejemplo")  # nunca hardcodear en el codigo real
url = "https://api.ejemplo.com/v1/customers"

respuesta = requests.get(
    url,
    headers={"Authorization": f"Bearer {API_KEY}", "Accept": "application/json"},
    params={"limit": 5},  # filtros de un GET van como query parameters
    timeout=10,
)

print(respuesta.status_code)
if respuesta.ok:
    print(respuesta.json())
else:
    print("Error:", respuesta.text)
```

### E3. Solución del Problema 3: Webhook + Filter + HTTP Request (bash y expresiones n8n)

Prueba con curl, con el nodo Webhook en *Listen for test event*. Reemplazá el host por tu instancia.

```bash
# POST con Body JSON hacia la Test URL
curl -X POST "https://TU-N8N/webhook-test/mi-webhook" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1042}'
```

Expresiones en los nodos:

```js
// Nodo Filter: condicion "is not empty"
{{ $json.body.user_id }}

// Nodo HTTP Request (GET), con credencial cifrada seleccionada en el nodo
https://api.ejemplo.com/users/{{ $json.body.user_id }}
```

Para producción, el mismo curl apunta a `/webhook/mi-webhook` con el workflow activo.

### E4. Solución de la Preentrega 2: clima (expresiones n8n y JSON)

```js
// 1. Nodo IF: String -> is not empty
{{ $json.body.ciudad }}

// 2. Nodo HTTP Request (GET). La API Key va en la credencial, no en la URL.
https://api.ejemplo.com/current.json?q={{ $('Webhook').item.json.body.ciudad }}

// 3. Nodo Edit Fields (Set)
ciudad_consultada = {{ $json.location.name }}
temperatura_c     = {{ $json.current.temp_c }}
estado_clima      = {{ $json.current.condition.text }}
```

Payload de entrada y salida esperada:

```json
{ "ciudad": "Buenos Aires" }
```

```json
{
  "ciudad_consultada": "Buenos Aires",
  "temperatura_c": 24.5,
  "estado_clima": "Despejado"
}
```

### E5. Simular la validación y el mapeo del Preentrega 2 (TypeScript)

Objetivo: entender la lógica del If y del Edit Fields sin n8n.

```ts
type RespuestaClima = {
  location: { name: string };
  current: { temp_c: number; condition: { text: string } };
};

function validarCiudad(body: { ciudad?: string }) {
  if (!body.ciudad || body.ciudad.trim() === "") {
    return { error_validacion: "Falta campo ciudad" };
  }
  return null;
}

function normalizar(api: RespuestaClima) {
  return {
    ciudad_consultada: api.location.name,
    temperatura_c: api.current.temp_c,
    estado_clima: api.current.condition.text,
  };
}

console.log(validarCiudad({}));
console.log(
  normalizar({
    location: { name: "Buenos Aires" },
    current: { temp_c: 24.5, condition: { text: "Despejado" } },
  })
);
```

### E6. Reintentos ante 429 y 500 (Python)

Objetivo: entender qué hacen Retry On Fail y Wait.

```python
import time
import requests

def get_con_reintentos(url, intentos=3, espera=2):
    for n in range(1, intentos + 1):
        r = requests.get(url, timeout=10)
        if r.status_code not in (429, 500, 502, 503):
            return r
        retry_after = r.headers.get("Retry-After")
        pausa = int(retry_after) if retry_after and retry_after.isdigit() else espera * n
        print(f"Intento {n} fallo con {r.status_code}, espero {pausa}s")
        time.sleep(pausa)
    return r
```

### E7. Ejercicio propuesto: Webhook vs. Polling

Sin solución de código, para pensar: ¿qué estrategia elegirías en cada caso y por qué?
- Una pasarela de pagos que ofrece notificaciones por evento.
- Un sistema antiguo que solo expone `GET /pedidos?estado=nuevo`.
- Una API que limita a 60 peticiones por hora.

Primero intentalo por tu cuenta. Después, podés contrastar tu razonamiento con esta guía:

| Caso | Estrategia sugerida | Por qué |
|---|---|---|
| Pasarela de pagos con notificaciones | Webhook | Avisa al instante y no gasta peticiones cuando no hay eventos |
| Sistema antiguo con solo `GET` | Polling (Schedule Trigger + HTTP Request) | No puede emitir notificaciones, así que hay que consultarlo |
| API limitada a 60 peticiones por hora | Webhook si la API lo permite; si no, Polling espaciado (por ejemplo, cada 2 a 5 minutos) | Un intervalo agresivo agotaría el límite y causaría 429 |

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
