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

## Análisis de casos límite y errores comunes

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
