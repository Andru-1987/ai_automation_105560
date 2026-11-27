# Introduccion a las automatizaciones y n8n

## Objetivos de aprendizaje
Al finalizar este módulo serás capaz de:
* Comprender qué es una automatización y cómo rompe la linealidad entre el volumen de trabajo y el costo operativo.
* Evaluar la viabilidad económica de automatizar un proceso mediante el Retorno de Inversión (ROI) y detectar oportunidades de "fruta madura".
* Diferenciar la arquitectura de un workflow en n8n: modalidades de instancia (Cloud vs. Self-hosted), nodos Trigger frente a nodos Action, credenciales y transporte de datos en JSON.
* Reutilizar y adaptar templates existentes de n8n para acelerar el desarrollo de flujos.
* Diseñar lógicamente una primera solución de automatización con un paso de IA para la Preentrega 1.

## Conceptos clave

### Automatización y Escalabilidad Operativa
* **Definición:** Es el uso de tecnología para ejecutar tareas repetitivas sin intervención humana, transfiriendo datos entre sistemas según reglas predefinidas.
* **Por qué importa:** En un modelo manual tradicional, si se duplican los pedidos o consultas, se duplica la carga administrativa y hace falta contratar más personal. La automatización convierte el trabajo operativo en un costo fijo: un servidor procesa 100 o 10.000 eventos con prácticamente el mismo esfuerzo y tiempo.
* **Ejemplo mínimo:** Un flujo que recibe notificaciones de pedidos y actualiza una planilla de seguimiento las 24 horas sin que nadie copie y pegue filas a mano.

### Retorno de Inversión (ROI) y Criterios de Priorización
* **Definición:** Métrica que permite evaluar si conviene invertir tiempo y recursos en automatizar un proceso comparado con el ahorro operativo que genera.
* **Por qué importa:** No todo lo que se puede automatizar vale la pena automatizarse; calcular el ROI evita construir flujos complejos para tareas que ocurren una vez al año y permite priorizar procesos frecuentes y repetitivos ("fruta madura").
* **Ejemplo mínimo:** Si clasificar correos lleva 10 horas semanales a mano y automatizarlo reduce esa tarea a cero, el ahorro mensual de horas supera ampliamente el costo de mantener una instancia de n8n.
[Calculadora de ROI](https://roi-calculator-zeta-three.vercel.app/)


### n8n e Instancias (Cloud vs. Self-hosted)
* **Definición:** n8n es una plataforma de orquestación de workflows que conecta servicios mediante bloques visuales. Una instancia es tu copia de n8n en ejecución, que puede correr en la nube (n8n Cloud) o en tu propia computadora/servidor (Self-hosted o Desktop).
* **Por qué importa:** Elegir correctamente dónde alojar tu instancia define los costos fijos, el control sobre los datos y la disponibilidad 24/7 de tus flujos.
* **Ejemplo mínimo:** Usar una instancia local para pruebas y desarrollo sin costo de suscripción, o n8n Cloud cuando necesitás que un Webhook escuche eventos externos de forma permanente.

### Anatomía de un Workflow: Nodos Trigger, Nodos Action y Credenciales
* **Definición:** Un workflow es una colección de nodos interconectados. Los nodos Trigger (disparadores) inician el flujo al detectar un evento o cumplir un horario; los nodos Action (acciones) procesan o envían datos hacia aplicaciones externas utilizando credenciales (llaves de acceso guardadas de forma segura).
* **Por qué importa:** Sin un nodo Trigger el flujo nunca arranca de forma autónoma, y sin credenciales válidas los nodos de acción no tienen permiso para leer o escribir en servicios como Gmail o Google Sheets.
* **Ejemplo mínimo:** Un Webhook (Trigger) recibe los datos de un formulario y activa un nodo de Gmail (Action) autenticado mediante credenciales para enviar una confirmación.

### JSON como Lenguaje de Transporte entre Nodos
* **Definición:** JavaScript Object Notation (JSON) es el formato estándar estructurado en pares llave-valor en el que viajan los datos desde la salida de un nodo hacia la entrada del siguiente.
* **Por qué importa:** Todo el mapeo de variables en n8n depende de leer correctamente la estructura JSON que entrega cada paso; si una llave cambia de nombre o no existe, la cadena de datos se rompe.
* **Ejemplo mínimo:** Un trigger entrega `{"nombre": "Ana", "email": "ana@ejemplo.com"}` y el nodo siguiente toma `{{ $json.email }}` para enviarle un correo.

### Templates e Idempotencia
* **Definición:** Un template es un workflow prearmado que se importa y adapta para no empezar desde cero. La idempotencia es la propiedad que garantiza que un flujo pueda ejecutarse varias veces sin generar efectos secundarios indeseados, como duplicar registros o correos.
* **Por qué importa:** Reutilizar plantillas acelera el desarrollo, mientras que diseñar flujos idempotentes evita desastres operativos cuando un proceso se reintenta.
* **Ejemplo mínimo:** Importar un template de formulario a correo, reemplazar las credenciales propias y asegurarse de marcar los registros procesados para no volver a notificarlos.

## Relación entre conceptos y su lugar en el módulo
Este módulo conecta el Prompt Engineering visto en la Semana 1 con la ejecución real en una herramienta de automatización. Primero analizás la viabilidad del negocio mediante el ROI para decidir qué proceso atacar. Luego elegís tu instancia de n8n y diseñás la estructura del workflow: un Trigger enciende el motor, los datos viajan en formato JSON entre nodos y los nodos Action ejecutan las tareas usando credenciales. Finalmente, integrás el prompt diseñado en el Módulo 1 como el paso inteligente dentro de ese flujo para conceptualizar la Preentrega 1.

## Errores y confusiones frecuentes
* **Confundir nodos Action con nodos Trigger:** Intentar iniciar un flujo automático con un nodo común de Gmail o Google Sheets; solo los nodos Trigger tienen la capacidad de escuchar eventos externos o programados para arrancar la ejecución.
* **Automatizar sin evaluar el ROI:** Invertir horas diseñando un flujo complejo para una tarea poco frecuente o de bajo impacto operativo.
* **Dejar el Manual Trigger en producción:** Probar el flujo haciendo clic en "Test workflow" y olvidar reemplazar el disparador manual por un Webhook o Schedule Trigger antes de activarlo.
* **Mapear llaves JSON inexistentes:** Referenciar campos que fueron renombrados o descartados por un nodo intermedio, provocando valores `undefined` o errores de ejecución.

## Glosario breve
* **Workflow:** Conjunto de nodos conectados que forman una automatización completa.
* **Nodo:** Cada paso o unidad de procesamiento dentro de un workflow.
* **Trigger:** Nodo inicial que decide cuándo se dispara el workflow (Manual, Schedule o Webhook).
* **Action:** Nodo que ejecuta una operación con los datos recibidos (enviar mail, escribir fila); no inicia el flujo por sí solo.
* **Webhook:** Dirección URL que recibe datos enviados por otro sistema en tiempo real y dispara el workflow.
* **Credencial:** Permiso de autenticación guardado en n8n para conectarse de forma segura con servicios externos.
* **JSON:** Formato estructurado de intercambio de datos mediante pares llave-valor utilizado entre los nodos de n8n.
* **Instancia:** Instalación o entorno en ejecución de n8n, ya sea local (Desktop/Self-hosted) o en la nube (Cloud).
* **Template:** Workflow preconstruido que puede importarse y adaptarse a un caso propio.
* **Idempotencia:** Capacidad de un flujo de ejecutarse múltiples veces sin provocar duplicaciones ni efectos colaterales no deseados.

---

