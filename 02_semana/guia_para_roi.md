# Guía de Cálculo de ROI para Automatizaciones con IA (Módulo 2)

## 1. Fundamentos

El **ROI (Retorno de Inversión)** mide la rentabilidad de automatizar un proceso en relación con su costo de implementación y mantenimiento. En automatización, el retorno no se mide solo en dinero directo, sino también en **tiempo operativo recuperado** y **escalabilidad**.

### Fórmula base

**ROI = (Beneficio Neto / Costo de la Inversión) x 100**

- **Beneficio Neto:** ahorro acumulado (horas liberadas x valor por hora) menos los costos recurrentes de operación.
- **Costo de la Inversión:** horas de diseño, configuración y prueba del workflow, más licencias o infraestructura inicial.

### Umbrales de decisión

- **Punto de equilibrio (break-even):** momento en que el ahorro acumulado iguala el costo total de implementación.
- **Regla 80/20 (fruta madura):** priorizar el 20% de procesos de alta frecuencia y bajo juicio humano que generan el 80% del impacto.
- **Costo de oportunidad (ROI oculto):** el valor que se deja de generar mientras una persona hace tareas mecánicas (ej.: un vendedor copiando datos en lugar de cerrar ventas).

---

## 2. Metodología paso a paso

**Paso 1. Cuantificar el costo actual (línea base manual)**

- Medir cuántas veces ocurre la tarea por semana o mes (frecuencia) y cuántos minutos lleva cada vez (tiempo unitario).
- Multiplicar las horas mensuales por el valor de la hora del equipo.

**Paso 2. Estimar el costo de la automatización**

- **Inversión inicial (setup):** horas de configuración en n8n x costo de desarrollo.
- **Costo operativo mensual:** suscripción (n8n Cloud o servidor self-hosted) + consumo estimado de tokens del LLM.

**Paso 3. Calcular el beneficio**

- Ahorro bruto mensual = Costo manual mensual - Costo automatizado mensual
- Beneficio neto a 12 meses = (Ahorro bruto mensual x 12) - Inversión inicial

**Paso 4. Evaluar break-even y escalabilidad**

- Meses para break-even = Inversión inicial / Ahorro bruto mensual
- Probar qué pasa si el volumen se multiplica x5 o x10: en un flujo automatizado el costo operativo queda casi fijo, a diferencia del trabajo manual que crece en forma lineal.

---

## 3. Ejemplos resueltos

### Caso A: Clasificación de consultas (ejemplo Preentrega 1)

**Escenario:** una empresa recibe 150 consultas semanales (600 al mes) que una persona lee y clasifica a mano en Google Sheets.

**Datos de entrada:**

- Tiempo manual: 2 min por consulta = 5 h/semana = **20 h/mes**
- Valor hora administrativa: USD 15 = **costo manual USD 300/mes**
- Inversión inicial: 4 h de desarrollo a USD 25 = **USD 100** (pago único)
- Costo operativo: n8n Cloud (USD 20) + API del LLM (aprox. USD 5) = **USD 25/mes**

**Cálculo:**

- Ahorro bruto mensual = 300 - 25 = **USD 275/mes**
- Break-even = 100 / 275 = **0,36 meses** (menos de 11 días)
- Beneficio neto anual = (275 x 12) - 100 = **USD 3.200**
- ROI anual = 3.200 / (100 + 25 x 12) x 100 = 3.200 / 400 x 100 = **800%**

**Conclusión:** candidato ideal (fruta madura). Alta frecuencia, retorno inmediato y capacidad de escalar a 3.000 consultas mensuales sin sumar personal.

### Caso B: Comentarios en redes vs. conciliación bancaria (Regla 80/20)

| Variable | Comentarios en redes | Conciliación bancaria |
|---|---|---|
| Frecuencia | Diaria (30 veces/mes) | Mensual (1 vez/mes) |
| Tiempo manual | 15 h/mes (30 min/día) | 2 h/mes |
| Costo manual (USD 15/h) | USD 225/mes | USD 30/mes |
| Inversión de armado | USD 100 | USD 300 |
| Costo operativo | USD 25/mes | USD 25/mes |
| Ahorro bruto mensual | USD 200/mes | USD 5/mes |
| Break-even | 0,5 meses (15 días) | 60 meses (5 años) |
| Veredicto | Rentable (fruta madura) | No prioritario |

---

## 4. Plantilla para la Preentrega 1

La consigna no exige un cálculo financiero complejo, sino una **justificación de 2 a 3 líneas** que muestre frecuencia, ahorro de tiempo y escalabilidad. Estructura sugerida para la **Sección 1: Identificación y ROI**:

> **Proceso seleccionado:** [describir la tarea manual repetitiva, ej.: clasificación y derivación de consultas de clientes recibidas por correo].
>
> **Frecuencia y carga actual:** el proceso se ejecuta [diariamente / X veces por semana] y demanda aproximadamente [X horas semanales / Y horas mensuales] de lectura y carga manual.
>
> **Justificación del ROI:** automatizar este flujo con n8n y un nodo de IA reduce el tiempo manual a cero, con un ahorro estimado de [X horas / USD Y por mes] frente a un costo fijo mínimo de infraestructura y tokens. Al eliminar el trabajo repetitivo, el sistema escala ante picos de demanda sin sumar personal y libera al equipo para tareas de mayor valor (costo de oportunidad).

---

## 5. Errores frecuentes

- **Automatizar procesos de baja frecuencia:** invertir desarrollo en tareas mensuales o anuales donde el mantenimiento supera el tiempo ahorrado.
- **Ignorar el costo de oportunidad:** medir solo horas ahorradas sin considerar el valor que el equipo deja de producir.
- **Incoherencia entre ROI y trigger:** argumentar que el proceso ocurre cientos de veces al día pero diseñar el workflow con `Manual Trigger`, que obliga a ejecutarlo caso por caso.
