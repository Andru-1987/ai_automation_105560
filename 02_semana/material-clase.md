# Clase Módulo 2: n8n, JSON y Priorización de Procesos (Resuelto)

## Bloque 1: Apertura y Desafío de Priorización (Warm-up)

**Objetivo:** validar criterios de selección de procesos automatizables según ROI, frecuencia y complejidad técnica.

**Resolución:**

| Escenario | Frecuencia | Juicio humano | Complejidad técnica | Prioridad |
|---|---|---|---|---|
| Contestar comentarios repetitivos en redes | Alta (diaria) | Bajo | Baja | 1 - Automatizar primero |
| Conciliación bancaria mensual | Baja (mensual) | Alto | Alta | 2 - Evaluar más adelante |
| Preparar café | Diaria | Bajo | Física, no digital | 3 - Fuera de alcance |

**Justificación:**

- **Comentarios en redes** es la "fruta madura": se repite todos los días, las respuestas siguen patrones y un flujo con IA lo resuelve con baja inversión. El retorno es inmediato.
- **Conciliación bancaria** ocurre una vez al mes, exige validación crítica y tiene alto costo de armado. El break-even tarda demasiado.
- **Preparar café** es una tarea física: n8n automatiza flujos de datos, no acciones del mundo real (salvo con hardware IoT, que no justifica la inversión).

---

## Bloque 2: Arquitectura de n8n, JSON y Mapeo de Datos

**Objetivo:** entender cómo viaja la información en JSON desde un Trigger hacia un nodo Action y cómo configurar credenciales.

**Resolución:**

**1. Cómo viaja el dato.** Cada nodo recibe una lista de items en JSON, los procesa y entrega otra lista al nodo siguiente.

    Trigger  ->  [ { "json": { ... } } ]  ->  Action

**2. Ejemplo de entrada y salida.**

Entrada que llega del Trigger (Webhook):

```json
{
  "nombre_cliente": "Ana Perez",
  "id": "CLI-9942"
}
```

Salida del nodo Edit Fields, con llaves normalizadas:

```json
{
  "cliente_id": "CLI-9942",
  "cliente_nombre": "Ana Pérez",
  "estado_procesamiento": "pendiente"
}
```

**3. Input/Output Mapping.** Para usar un dato del nodo anterior se escribe una expresión:

- Del nodo inmediatamente anterior: `{{ $json.cliente_id }}`
- De un nodo específico: `{{ $('Edit Fields (Set)').item.json.cliente_id }}`
- También se puede arrastrar el campo desde el panel INPUT al parámetro del nodo.

**4. Credenciales.** Se crean una sola vez en el menú **Credentials** (API key, OAuth2, etc.) y se seleccionan desde cada nodo. Nunca se escriben dentro del JSON del workflow ni en un nodo Set.

```bash
curl -X POST https://<tu-n8n>/webhook-test/clientes \
  -H "Content-Type: application/json" \
  -d '{"nombre_cliente": "Ana Perez", "id": "CLI-9942"}'
```


---

## Bloque 3: Construcción Guiada - Mi Primer Flujo de Datos

**Objetivo:** armar un workflow funcional manipulando campos JSON y provocar un error controlado para aprender a leer la consola.

**Resolución:**

1. Agregar un **Manual Trigger** (para pruebas) o **Schedule Trigger**.
2. Conectar un nodo **Edit Fields (Set)**.
3. Crear dos campos:
   - `cliente_id` = `CLI-9942`
   - `estado_procesamiento` = `pendiente`
4. Ejecutar con **Test workflow** y revisar la pestaña **JSON** del panel de salida.

**Error controlado:**

- Agregar un segundo nodo Edit Fields con la expresión `{{ $json.cliente_ID }}` (mayúsculas mal escritas).
- Resultado: el campo sale vacío o n8n marca la expresión en rojo, porque la llave `cliente_ID` no existe en el JSON de entrada.
- **Corrección:** cambiar a `{{ $json.cliente_id }}`. Las llaves en JSON distinguen mayúsculas y minúsculas.

---

## Bloque 4: Forense de Automatizaciones (Debugging) y Templates

**Objetivo:** diagnosticar fallos típicos y aprender a importar y adaptar templates.

**Resolución - Fallos típicos:**

| Síntoma | Causa | Solución |
|---|---|---|
| Error 401 / 403 en un nodo | Credencial vencida, incorrecta o sin permisos | Revisar y reconectar la credencial en el nodo |
| Campo vacío o "undefined" | Llave JSON mal escrita en la expresión | Comparar la expresión con la pestaña INPUT del nodo |
| Un nodo nunca se ejecuta | Nodo desconectado del flujo | Verificar que la flecha de conexión exista |

**Checklist de tres pasos:**

1. **Credenciales:** ¿cada nodo tiene una credencial válida seleccionada?
2. **Datos:** ¿las llaves usadas en las expresiones existen en el JSON de entrada?
3. **Conexiones:** ¿todos los nodos están unidos y el Trigger está activo?

**Importar un template:**

1. Buscar un flujo en la galería de templates de n8n o copiar su JSON.
2. Pegarlo en el lienzo (Ctrl+V) o usar **Import from File**.
3. Reemplazar las credenciales por las propias.
4. Ajustar nombres de campos y probar con **Test workflow** antes de activarlo.

---

## Bloque 5: Clínica de Procesos y Cierre hacia la Preentrega 1

**Objetivo:** validar la viabilidad de los casos propuestos y estructurar el entregable.

**Resolución - Preguntas para validar un caso:**

- ¿Ocurre con frecuencia alta (diaria o semanal)?
- ¿Las reglas son claras y requieren poco juicio humano?
- ¿Los datos son digitales y accesibles (correo, formulario, planilla, API)?
- ¿El trigger puede ser automático (Webhook o Schedule) y no manual?

Si la respuesta es "sí" en las cuatro, el caso es viable.

**Estructura del entregable:**

1. Identificación del proceso y justificación del ROI.
2. Diagrama o descripción del flujo (Trigger, transformación, acción).
3. Workflow exportado en JSON.
4. Evidencia de ejecución (captura del JSON de salida).

---

## Demostración paso a paso: flujo de datos en n8n

1. **Crear el workflow y agregar el Trigger:** agregar un **Schedule Trigger** (o **Manual Trigger** en pruebas).
2. **Incorporar un nodo de transformación:** conectar un **Edit Fields (Set)** para crear, limpiar o renombrar llaves.
3. **Definir llaves estandarizadas:** usar nombres en minúsculas, por ejemplo `cliente_id` y `estado_procesamiento`.
4. **Ejecutar y verificar:** hacer clic en **Test workflow** y revisar la pestaña **JSON** del nodo Edit Fields.
5. **Probar un fallo controlado:** cambiar el nombre de una variable en un nodo posterior y leer el error para identificar qué llave falta.

---

## Código de referencia (corregido)

Workflow básico con disparador semanal y nodo de transformación:

```json
{
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "weeks",
              "weeksInterval": 1
            }
          ]
        }
      },
      "name": "Schedule Trigger",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.1,
      "position": [250, 300]
    },
    {
      "parameters": {
        "fields": {
          "values": [
            {
              "name": "cliente_id",
              "stringValue": "CLI-9942"
            },
            {
              "name": "estado_procesamiento",
              "stringValue": "pendiente"
            }
          ]
        },
        "options": {}
      },
      "name": "Edit Fields (Set)",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.2,
      "position": [470, 300]
    }
  ],
  "connections": {
    "Schedule Trigger": {
      "main": [
        [
          {
            "node": "Edit Fields (Set)",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```
