# Model-based Reflex Agents

## Conceptual

**Model-based reflex agents** mantienen un modelo interno del entorno además de reaccionar a percepciones actuales. Este modelo les permite rastrear aspectos no directamente observables y deducir información sobre el estado actual, funcionando efectivamente en entornos parcialmente observables. A diferencia de los simple reflex agents, sus reglas condición-acción se aplican tanto a la percepción actual como al estado interno almacenado. No requieren memoria histórica completa, pero su modelo simplificado del mundo les proporciona suficiente contexto para tomar decisiones más informadas basadas en la situación presente.

**Componentes técnicos:**
- **State tracker**: Mantiene información sobre el estado actual del entorno basado en el modelo del mundo y la historia de sensores
- **World model**: Contiene dos tipos de conocimiento:
  - Cómo evoluciona el entorno independientemente del agente
  - Cómo las acciones del agente afectan el entorno
- **Reasoning component**: Usa el modelo del mundo y el estado actual para determinar acciones apropiadas mediante reglas condición-acción

## Práctico

**Analogía:** Robot de limpieza doméstico que no solo detecta suciedad en su ubicación inmediata, sino que también registra internamente las áreas que ya ha limpiado. Si acaba de limpiar bajo la mesa de la cocina, el sistema interno registra ese hecho. Al continuar moviéndose, referencia su información almacenada para decidir si debe volver a la cocina o enfocarse en una nueva habitación. Implementación técnica: reglas if-then que se aplican a `percepción_actual + estado_interno_almacenado`, por ejemplo "Si `area_limpia[cocina] == true` Y `habitaciones_pendientes.length > 0`, entonces `explorar_nueva_habitacion()`; Si `area_limpia[cocina] == false`, entonces `limpiar(cocina)`".

**Ejemplos reales:**
- **Aspiradora automática**: Rastrea habitaciones ya limpiadas y áreas donde detectó mucha suciedad en pasadas ejecuciones para priorizar rutas
- **Robot de línea de producción**: Recuerda si un componente falló una prueba particular en la estación anterior para enrutarlo a reparación
- **Sistemas de control de tráfico**: Almacenan datos sobre flujos recientes para decidir cuánto tiempo mantener una señal verde activa, no solo basándose en entrada de sensores en tiempo real
- **Sistemas de seguridad domésticos inteligentes**: Utilizan modelos de actividad típica del hogar para diferenciar entre ocurrencias rutinarias y riesgos de seguridad potenciales
- **Sistemas de control de calidad**: Monitorean procesos de manufactura modelando operaciones estándar para identificar anomalías
- **Herramientas de monitoreo de redes**: Rastrean estado de la red y patrones de tráfico para identificar problemas o anomalías potenciales

**Ejemplos en Fundraising/Venture Capital:**
- **Sistema de seguimiento personalizado por VC**: Mantiene un modelo interno de interacciones previas con cada inversionista (emails abiertos, documentos descargados, reuniones programadas) y adapta automáticamente el tipo de seguimiento según el historial: si ya descargó el pitch deck, envía métricas actualizadas; si tuvo una reunión, envía next steps
- **Agente de personalización de pitch**: Recuerda qué aspectos del negocio generaron más interés en cada VC basado en preguntas previas y ajusta el orden/tono del pitch deck en presentaciones futuras con ese mismo inversionista
- **Sistema de priorización de leads**: Mantiene modelo interno de qué VCs han mostrado interés (abrieron emails, visitaron web, respondieron) y qué industrias/etapas prefieren, combinando esta información con la detección actual de actividad para priorizar cuáles inversionistas requieren seguimiento inmediato

**Cuándo usar:** Ideal para entornos parcialmente observables donde los datos de sensores solos no proporcionan una imagen completa del estado actual. Adecuado para escenarios que requieren cierto grado de conciencia situacional y adaptación a condiciones cambiantes, mientras aún reaccionan rápidamente a datos inmediatos. Limitado para tareas que requieren memoria histórica completa o planificación compleja a largo plazo.

