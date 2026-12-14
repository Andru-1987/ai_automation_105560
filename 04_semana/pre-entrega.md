## 3. Desglose de la Pre-Entrega

**Denominación oficial:** Preentrega 2: Infraestructura de Integración Técnica.

**Objetivo:** Construir un workflow en n8n que reciba o consulte datos externos (API o Webhook), los procese con nodos de control o transformación y entregue un resultado estructurado.

**Consigna**: 
## 1. Definición del flujo

Elegí un caso de uso real y justificalo brevemente. Opciones sugeridas:

- **Precio de una criptomoneda** (API pública, ej. CoinGecko).
- **Clima de una ciudad** (API pública, ej. OpenWeatherMap).
- **Recepción de datos de un formulario vía Webhook**.

> Ejemplo: consultar el precio actual de Bitcoin en USD mediante la API pública de CoinGecko (`https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd`).

---

## 2. Construcción en n8n

### 2.1 Trigger
- Configurá un nodo **Webhook** o un nodo **HTTP Request** para obtener los datos crudos.
- Verificá que la respuesta llegue correctamente y guardá un ejemplo del JSON recibido.

### 2.2 Lógica (mínimo dos nodos de control o transformación)
Implementá al menos dos de los siguientes:
- **If**: validar que los datos existen (ej. que el campo `bitcoin.usd` no esté vacío).
- **Edit Fields (Set)**: renombrar claves del JSON (ej. `usd` → `precio_usd`).
- **Merge**: combinar fuentes (ej. precio + datos de contexto).

### 2.3 Consumo
- Asegurate de que los nodos utilicen **expresiones** para mapear los datos del nodo anterior (ej. `{{ $json.bitcoin.usd }}`).
- Confirmá que el JSON de salida final sea el esperado.

---

## 3. Documentación técnica (PDF único)

El PDF debe contener:

### 3.1 Diagrama de arquitectura
- Esquema simple (podés usar **Excalidraw**, draw.io o similar).
- Mostrar el camino del dato: **Origen → Transformación → Destino**.

### 3.2 Capturas de pantalla
- Imagen del **canvas de n8n** con el workflow completo.
- Imagen del **panel de ejecución** donde se vea el JSON de salida final.

### 3.3 Reflexión crítica
Respondé en un párrafo:
> ¿En qué parte del flujo añadirías un nodo **If** o un **Error Trigger** para gestionar un fallo en la API externa y por qué?

**Guía de respuesta:** ubicaría un **Error Trigger** conectado al nodo HTTP Request (o al flujo principal) para capturar fallos de red, timeouts o respuestas 4xx/5xx de la API, y un **If** inmediatamente después de la consulta para validar que la respuesta contiene los campos esperados (ej. `bitcoin.usd`). Así se evita que datos inválidos o ausentes propaguen errores hacia los nodos de transformación y consumo, y se puede derivar el flujo a una rama de notificación o reintento.

---

## 4. Exportación

- Reuní todo el contenido anterior (diagrama, capturas y reflexión) en **un único archivo PDF claro y profesional**.
- Verificá que las imágenes se vean legibles y que el texto esté bien formateado antes de exportar.

---

## 5. Entregable

> **Un único archivo PDF** que incluya:
> - Diagrama de arquitectura.
> - Capturas de pantalla del workflow en n8n (canvas + ejecución).
> - Reflexión técnica sobre el manejo de errores.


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

