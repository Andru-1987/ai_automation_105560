## 1. Resumen Temático del Módulo: Implementación del AI Agent

### Arquitectura y Paradigmas de IA

#### AI Agent vs. Basic LLM Chain
- **Definición breve:** Un **AI Agent** es un sistema autónomo que recibe una entrada, razona de forma iterativa y decide dinámicamente qué herramientas (*tools*) invocar para cumplir un objetivo. En contraste, una **Basic LLM Chain** ejecuta una secuencia lineal y fija de operaciones (prompt -> LLM -> salida de texto) sin autonomía de decisión sobre herramientas externas.
- **Para qué sirve:** El AI Agent permite resolver problemas variables donde la ruta de ejecución no está predeterminada; la Basic LLM Chain resuelve transformaciones de texto predecibles y estáticas con menor latencia y costo.
- **Cómo funciona (pasos numerados):**
  1. **Recepción de entrada:** El disparador entrega la solicitud o evento al nodo de IA.
  2. **Evaluación de ruta:** En una *Basic LLM Chain*, el texto pasa directo al modelo y devuelve la respuesta. En un *AI Agent*, el *Chat Model* analiza el objetivo frente al catálogo de *tools* conectadas.
  3. **Ejecución iterativa (solo AI Agent):** El agente invoca una herramienta, inspecciona la respuesta obtenida y decide si necesita otro paso o si ya puede emitir la salida final.
- **Ejemplo mínimo:** Mientras una *Basic LLM Chain* clasifica un correo en una categoría fija, un *AI Agent* lee el correo, decide consultar disponibilidad en Google Calendar y luego redacta la respuesta con los horarios libres reales.
- **Relación con los demás conceptos:** Define la decisión arquitectónica inicial antes de configurar el *System Prompt*, la memoria y las herramientas en n8n.

#### Flujo Cognitivo (Entrada -> Plan -> Acción -> Verificación)
- **Definición breve:** Ciclo operativo mediante el cual un agente transforma una petición externa en una secuencia controlada de razonamiento y ejecución sobre un entorno.
- **Para qué sirve:** Evita tratar al agente como una caja negra y permite diseñar puntos de control y validación en cada etapa del procesamiento.
- **Cómo funciona (pasos numerados):**
  1. **Entrada:** Captura del mensaje o evento que inicia el workflow.
  2. **Plan:** El *Chat Model* interpreta el objetivo y determina los pasos necesarios.
  3. **Acción:** Invocación de la *Tool* correspondiente con los parámetros extraídos.
  4. **Verificación:** Análisis del resultado devuelto por la API para confirmar éxito, corregir un error o responder al usuario.
- **Ejemplo mínimo:** Ante el pedido de registrar una incidencia, el agente verifica si cuenta con el correo y el detalle (Plan), invoca Google Sheets para agregar la fila (Acción) y comprueba la respuesta de la hoja antes de confirmar (Verificación).
- **Relación con los demás conceptos:** Es el motor lógico que coordina el uso del *Chat Model*, las *Tools* y la *Memory*.

#### Arquitectura del Agente en n8n: Chat Model, Tools y Memory
- **Definición breve:** Estructura modular del nodo **AI Agent** en n8n basada en tres subnodos conectados: **Chat Model** (capacidad de razonamiento), **Tools** (capacidad de acción en servicios externos) y **Memory** (conservación de contexto entre turnos).
- **Para qué sirve:** Desacopla el razonamiento de la ejecución técnica, permitiendo cambiar el modelo de lenguaje o sumar conectores de Google Workspace sin reconstruir toda la lógica.
- **Cómo funciona (pasos numerados):**
  1. El puerto de **Chat Model** aporta el LLM encargado de interpretar instrucciones y seleccionar herramientas.
  2. El puerto de **Memory** inyecta el historial relevante de la sesión en la ventana de contexto actual.
  3. El puerto de **Tools** expone las acciones permitidas (ej. Gmail, Google Sheets, Calendar) junto con su descripción operativa.
- **Ejemplo mínimo:** Un nodo *AI Agent* conectado a un *Chat Model*, una *Simple Memory* acotada a la sesión actual y una *Tool* de Google Sheets para lectura y escritura de registros.
- **Relación con los demás conceptos:** Materializa técnicamente el *Flujo Cognitivo* dentro de n8n y exige un *System Prompt* riguroso para gobernar los tres componentes.

### Gobernanza, Seguridad y Diagnóstico

#### System Prompt y Límites Operativos (Guardrails)
- **Definición breve:** Conjunto estructurado de instrucciones base que define la identidad del agente (*Rol*), sus criterios de decisión (*Reglas*), sus prohibiciones explícitas (*Guardrails*) y el formato de salida esperado.
- **Para qué sirve:** Acota el espacio de decisión del LLM para evitar alucinaciones, llamadas innecesarias a herramientas o acciones destructivas sobre datos reales.
- **Cómo funciona (pasos numerados):**
  1. Se carga en el campo *System Message* del nodo *AI Agent* (admitiendo expresiones dinámicas `{{ }}`).
  2. El modelo contrasta cada petición del usuario contra las reglas y los límites prohibidos antes de invocar cualquier *Tool*.
  3. Si la solicitud viola un guardrail o carece de datos críticos, el agente se detiene y solicita aclaración o confirmación.
- **Ejemplo mínimo:** Instrucción explícita que autoriza leer y agregar filas en Google Sheets pero prohíbe eliminar registros existentes o enviar correos externos ante datos ambiguos.
- **Relación con los demás conceptos:** Es el principal mecanismo de control preventivo que habilita el uso seguro de *Tools* y se complementa con *Human-in-the-loop*.

#### Human-in-the-loop (Supervisión Humana)
- **Definición breve:** Patrón arquitectónico que intercala la aprobación explícita de una persona antes de que el agente ejecute acciones críticas o irreversibles.
- **Para qué sirve:** Mitiga el riesgo operativo cuando un error de interpretación del LLM puede afectar clientes externos, finanzas o infraestructura productiva.
- **Cómo funciona (pasos numerados):**
  1. El agente analiza el caso y prepara la propuesta de acción (ej. borrador de correo o comando de reinicio).
  2. En lugar de ejecutar la acción definitiva, deriva el estado a un punto de pausa o notificación para un operador.
  3. Solo tras la validación humana se completa la operación final.
- **Ejemplo mínimo:** Un agente de soporte que consulta manuales y propone un reinicio de servidor en producción, pero exige aprobación humana antes de ejecutar la llamada HTTP de reinicio.
- **Relación con los demás conceptos:** Actúa como última barrera de seguridad cuando los *Guardrails* del *System Prompt* no son suficientes para cubrir escenarios de alto impacto.

## 2. Desglose de la Clase en vivo:

La sesión en vivo del Módulo 6 aborda la transición desde la teoría hacia el diseño operativo en n8n bajo estos ejes temáticos:
- **Diferenciación Crítica (Chatbot vs. Agente):** Contraste entre responder texto en una cadena lineal (*Basic LLM Chain*) y ejecutar acciones en un entorno real mediante *AI Agent* siguiendo el ciclo Entrada -> Plan -> Acción -> Verificación.
- **Orquestación del Flujo Cognitivo:** Simulación participativa de cómo interactúan Usuario, *Chat Model*, *System Prompt*, *Memory* y *Tools* frente a solicitudes ambiguas.
- **Arquitectura Real en n8n:** Configuración guiada de un *Trigger*, el nodo *AI Agent*, credenciales del *Chat Model*, memoria de sesión y conexión con servicios de Google Workspace, incorporando *Human-in-the-loop*.
- **Debugging de Agentes:** Diagnóstico de fallos típicos en ejecución, como sobrecarga de herramientas, instrucciones contradictorias y bucles infinitos.

### 2.a Enunciado y soluciones posibles de los ejercicios y problemas presentados

#### Ejercicio 1: Mini-Lab - Arquitectura de Agente Express (Soporte Técnico)
- **Enunciado resumido:** Diseñar en equipo la arquitectura de un "Agente de Soporte Técnico que puede reiniciar servidores y leer manuales", definiendo objetivo, *tools* necesarias, tipo de memoria y un límite de seguridad (*guardrail*).
- **Objetivo:** Aplicar criterios de selección mínima de herramientas, dimensionamiento de memoria y diseño de seguridad operativa antes de implementar en n8n.
- **Decisiones de diseño y su porqué:**
  - **Restricción de herramientas:** Se conectan únicamente dos *tools* (lectura de documentación y reinicio vía API) para evitar sobrecargar al modelo y reducir la probabilidad de elegir el conector equivocado.
  - **Memoria acotada por ticket:** Se usa memoria de ventana conversacional limitada a la sesión actual para recordar los pasos de diagnóstico ya ejecutados sin mezclar ruido de otros incidentes.
  - **Guardrail con Human-in-the-loop:** Como reiniciar un servidor productivo es una acción de alto impacto, se prohíbe la ejecución autónoma directa en producción y se exige aprobación humana previa.
- **Solución:**
  1. **Objetivo:** Diagnosticar incidencias técnicas reportadas consultando manuales internos y ejecutar reinicios controlados de servidores únicamente cuando el procedimiento técnico lo avale.
  2. **Tools necesarias:** Una herramienta de lectura de documentación (Google Docs o Google Drive) y una herramienta de ejecución de reinicio de servidor (HTTP Request / API).
  3. **Tipo de memoria:** Memoria de ventana conversacional acotada por sesión de ticket.
  4. **Límite de seguridad (Guardrail):** Prohibición explícita de reiniciar servidores de producción sin confirmación previa bajo esquema *Human-in-the-loop*.
- **Criterio de aceptación:** El diseño cubre exactamente las dos capacidades pedidas, mantiene coherencia de contexto dentro del mismo ticket y bloquea reinicios no autorizados en entornos productivos.

#### Puntos de verificación conceptual de la clase
- **Diferencia entre Basic LLM Chain y AI Agent:** La *Basic LLM Chain* sigue una secuencia fija predeterminada; el *AI Agent* decide dinámicamente en tiempo de ejecución qué *Tools* invocar y en qué orden según el objetivo.
- **Problema de sobrecarga de Tools:** Conectar herramientas innecesarias "por si acaso" degrada la precisión del modelo, aumenta el consumo de tokens y puede provocar bucles infinitos de razonamiento.
- **Valor de los límites explícitos:** Los *guardrails* en el *System Prompt* acotan el margen de acción sobre datos reales y convierten al agente en un sistema confiable para entornos operativos.

## 3. Desglose de la Pre-Entrega

La **Preentrega 3: Implementación del AI Agent** exige planificar un flujo bajo la lógica entrada-proceso-salida e implementar en n8n un **AI Agent** o una **Basic LLM Chain** funcional conectado con al menos un servicio de Google Workspace (Google Sheets, Gmail, Calendar, Drive, etc.), gobernado por un *System Prompt* estructurado.

Requisitos y orden obligatorio del único archivo **PDF** entregable:
1. **Planificación del flujo (Entrada, Proceso, Salida) y justificación arquitectónica** entre *AI Agent* y *Basic LLM Chain*.
2. **System Prompt completo** con los cuatro componentes obligatorios: Rol, Reglas de comportamiento, Límites (qué NO hacer) y Formato de salida.
3. **Captura de pantalla legible del workflow en n8n** mostrando el nodo de IA elegido y el servicio de Google conectado.
4. **Captura de pantalla de una ejecución de prueba** reflejando el resultado en el nodo de salida o en el servicio de Google.
5. **Reflexión sobre seguridad / análisis de riesgos** explicando el mecanismo de control o instrucción adicional agregada para evitar acciones erróneas sobre datos reales.

### 3.a Resolución Paso a Paso de Ejercicios Prácticos

#### Implementación de referencia: AI Agent de Soporte con Google Workspace en n8n
- **Enunciado resumido:** Construir en n8n un flujo capaz de recibir una solicitud, razonar sobre ella usando un modelo de lenguaje, interactuar con un servicio de Google Workspace respetando límites operativos y devolver un estado verificable.
- **Objetivo:** Demostrar integración funcional entre un nodo *AI Agent*, un *Chat Model*, *Memory*, una *Tool* de Google y un *System Prompt* con *guardrails*.
- **Decisiones de diseño y su porqué:**
  - **Elección de AI Agent:** Se elige *AI Agent* sobre *Basic LLM Chain* porque el flujo debe evaluar si la entrada contiene los datos mínimos requeridos antes de decidir si consulta/registra información en la herramienta de Google o solicita los datos faltantes al usuario.
  - **Aislamiento de la Tool:** Se expone únicamente la acción requerida (ej. lectura/agregado en Google Sheets o borrador en Gmail) con una descripción clara para que el LLM no confunda cuándo invocarla.
  - **Guardrail explícito:** Se prohíbe eliminar registros y se exige confirmación humana ante datos ambiguos para proteger los datos reales en Google Workspace.
- **Solución paso a paso:**
  1. **Planificar Entrada, Proceso y Salida:** Definir el disparador (ej. mensaje en Chat Trigger o Webhook), el proceso cognitivo del agente (validación de datos y selección de herramienta) y la salida esperada (registro actualizado o respuesta informativa).
  2. **Configurar el Trigger:** Agregar un nodo disparador en n8n que entregue el texto de la solicitud.
  3. **Añadir y conectar el nodo AI Agent:** Incorporar el nodo **AI Agent** y vincular en sus puertos inferiores el **Chat Model** con credenciales activas y el nodo de **Memory** para sostener el contexto de la sesión.
  4. **Conectar la Tool de Google:** Enlazar al puerto de herramientas del agente el servicio de Google Workspace requerido (ej. Google Sheets o Gmail) con credenciales OAuth2 válidas y una descripción precisa de uso.
  5. **Configurar el System Prompt:** Cargar la siguiente plantilla en el campo *System Message* del nodo *AI Agent*:

```markdown
# ROL
# Define una única responsabilidad operativa para reducir ambigüedad en las decisiones del modelo.
Eres un asistente operativo encargado de gestionar consultas y registros de soporte utilizando únicamente las herramientas de Google conectadas.

# REGLAS DE COMPORTAMIENTO
# Establece el orden de evaluación para evitar invocaciones prematuras de herramientas.
1. Analiza la solicitud del usuario e identifica si requiere consultar o registrar información.
2. Utiliza exclusivamente las herramientas disponibles para obtener datos verificables antes de responder.
3. Si falta información crítica para ejecutar una acción (como correo o identificador), pídela antes de invocar cualquier herramienta.

# LÍMITES (GUARDRAILS - QUÉ NO HACER)
# Bloquea acciones destructivas o irreversibles sobre datos reales de Google Workspace.
- NUNCA elimines filas, correos ni eventos existentes en Google Workspace.
- NUNCA envíes comunicaciones externas a clientes si el pedido contiene datos ambiguos o incompletos; en ese caso, solicita confirmación humana.
- NUNCA inventes información que no provenga de las herramientas consultadas.

# FORMATO DE SALIDA
# Garantiza respuestas concisas, auditables y consistentes en cada ejecución.
Responde de manera concisa en español indicando:
- Acción realizada o dato consultado.
- Estado final de la operación.
```

  6. **Ejecutar prueba y verificar trazabilidad:** Ejecutar una prueba real en n8n, inspeccionar el log paso a paso para confirmar qué herramienta invocó el agente y verificar que el cambio o consulta se refleje correctamente en Google Workspace.
  7. **Documentar el análisis de riesgos:** Redactar brevemente qué pasaría ante una instrucción ambigua sobre datos reales y cómo el guardrail agregado (prohibición de borrado y pedido de confirmación humana ante datos incompletos) mitiga el riesgo.
- **Criterio de aceptación:** El workflow ejecuta de punta a punta sin errores, invoca la herramienta de Google únicamente cuando los datos son válidos, refleja el resultado real en Google Workspace y se abstiene de ejecutar acciones prohibidas ante una prueba ambigua.

## 4. Análisis de Casos Límite y Errores Comunes

A continuación se detallan los errores habituales al diseñar y entregar la Preentrega 3, indicando su origen (**Fuente** cuando surge explícitamente del material del módulo o **Derivado** cuando se deduce técnicamente de la implementación en n8n):

- **Sobrecargar al agente con demasiadas Tools** [Fuente]
  - **Síntoma:** El agente duda, invoca herramientas incorrectas o entra en bucles infinitos de razonamiento.
  - **Causa:** Conectar múltiples herramientas innecesarias "por si acaso" al mismo nodo *AI Agent*.
  - **Corrección:** Dejar conectadas únicamente las herramientas estrictamente necesarias para el objetivo del flujo y redactar descripciones claras en cada *Tool*.

- **Usar un AI Agent cuando alcanza con una Basic LLM Chain** [Fuente]
  - **Síntoma:** Mayor latencia, consumo innecesario de tokens y complejidad injustificada en un flujo lineal.
  - **Causa:** Implementar autonomía de decisión sobre herramientas en tareas secuenciales y predecibles (como clasificar un texto fijo).
  - **Corrección:** Evaluar en la fase de planificación si el sistema realmente necesita elegir entre varias acciones o mantener contexto dinámico; si no, utilizar *Basic LLM Chain* y justificarlo.

- **Redactar System Prompts ambiguos sin límites explícitos (Guardrails)** [Fuente]
  - **Síntoma:** El agente inventa datos, ejecuta acciones no deseadas o intenta modificar registros reales de Google Workspace ante entradas dudosas.
  - **Causa:** Omitir la sección de "qué NO hacer" y no definir cómo actuar frente a solicitudes incompletas o fuera de alcance.
  - **Corrección:** Incluir los cuatro bloques obligatorios (Rol, Reglas, Límites y Formato de salida) y prohibir explícitamente acciones destructivas o envíos sin validación.

- **Confiar en la memoria sin filtrar ruido** [Fuente]
  - **Síntoma:** Degradación en la precisión de las decisiones del agente y aumento del consumo de la ventana de contexto.
  - **Causa:** Acumular historial irrelevante o de distintas tareas dentro de la misma sesión de memoria.
  - **Corrección:** Dimensionar una memoria de ventana acotada por sesión/ticket para conservar únicamente el contexto necesario.

- **Omitir credenciales OAuth2 o descripciones claras en la Tool de Google** [Derivado]
  - **Síntoma:** Fallos de ejecución al invocar el servicio de Google (errores de permisos o parámetros vacíos enviados por el modelo).
  - **Causa:** Credenciales de Google Workspace vencidas/sin permisos suficientes o falta de descripción semántica de los campos que espera la herramienta.
  - **Corrección:** Verificar la autenticación OAuth2 antes de la prueba final y validar en el log de ejecución qué parámetros exactos envió el *AI Agent* a la *Tool*.

- **Entregar capturas ilegibles o fuera del orden obligatorio en el PDF** [Derivado]
  - **Síntoma:** Dificultad para auditar la conexión entre el nodo de IA y el servicio de Google o incumplimiento de la consigna.
  - **Causa:** No seguir la secuencia de los cinco pasos exigidos (Planificación y justificación -> System Prompt -> Captura del workflow -> Captura de ejecución -> Reflexión de riesgos).
  - **Corrección:** Verificar el orden del PDF antes de subirlo y comprobar que los nombres de los nodos y el resultado de la prueba sean legibles.

## 5. Bibliografia

- Cuaderno *CoderHouse AI Automation* — Semana 6: *MÓDULO 6: Implementación del AI Agent* (documento *¿Qué es un AI Agent? Diferencias con un nodo de IA simple*; evaluación *Evaluación de Implementación de AI Agents*; podcast *MÓDULO 6: Implementación del AI Agent - PODCAST*; guion *Sesión en Vivo: Implementación Práctica de AI Agents*; y consigna oficial *Preentrega 3: Implementación del AI Agent*).
- Cuaderno *CoderHouse AI Automation* — Referencias previas de prerrequisitos: *MÓDULO 1* (Prompt Engineering), *MÓDULO 2 y 3* (n8n, JSON y nodos) y *MÓDULO 5* (integración con Google Workspace).