# Simple Reflex Agents

## Conceptual

**Simple reflex agents** seleccionan acciones exclusivamente basándose en la percepción actual del entorno, sin memoria, representación interna de estados pasados ni capacidad de predicción. Operan mediante reglas predefinidas de tipo "si-condición-entonces-acción" que mapean percepciones inmediatas a acciones directas. Son eficientes en entornos completamente observables y predecibles, pero limitados en tareas que requieren memoria o planificación.

**Componentes técnicos:**
- **Sensores**: Capturan percepciones actuales del entorno (temperatura, movimiento, luz, etc.)
- **Reglas condición-acción**: Conjunto predefinido que mapea percepciones específicas a acciones
- **Actuadores**: Ejecutan las acciones determinadas por las reglas

## Práctico

**Analogía:** Robot de limpieza doméstico con un sensor básico que detecta suciedad. Cuando el sensor confirma que el suelo está sucio, limpia ese área específica. No recuerda dónde ha estado ni anticipa futuras áreas sucias; su comportamiento depende únicamente de la lectura actual del sensor. Implementación técnica: conjunto de reglas if-then como "Si `sensor.dirty == true`, entonces `limpiar()`; Si `sensor.dirty == false`, entonces `avanzar()`".

**Ejemplos reales:**
- **Termostato doméstico**: Enciende/apaga calefacción según temperatura actual, sin historial
- **Línea de manufactura**: Mecanismo de clasificación que rechaza productos defectuosos al detectar desviación inmediata
- **Sistemas de riego agrícola**: Se activan/desactivan basándose únicamente en lectura actual de sensor de humedad
- **Semáforos adaptativos**: Cambian señal según detección de flujo de tráfico en tiempo real
- **Sensores de seguridad industrial**: Apagan maquinaria inmediatamente al detectar obstrucción
- **Auto-respondedores de email**: Envían mensaje predefinido al detectar palabra clave o remitente específico

**Ejemplos en Fundraising/Venture Capital:**
- **Sistema de seguimiento automático**: Envía email de seguimiento inmediatamente cuando detecta que un VC ha abierto el email del pitch deck, sin considerar interacciones previas
- **Alerta de visitante importante**: Notifica al emprendedor en tiempo real cuando detecta que un inversionista conocido visita la página web de la startup, basándose únicamente en la detección actual
- **Respuesta automática en reuniones**: Sistema que detecta palabras clave específicas durante un pitch (ej: "term sheet", "due diligence") y envía automáticamente documentos relevantes sin considerar contexto previo de la conversación

**Cuándo usar:** Ideal para entornos transparentes, predecibles y completamente observables donde el rango de acciones posibles es limitado. Inadecuado para tareas que requieren memoria histórica, aprendizaje o estrategias de largo plazo.

