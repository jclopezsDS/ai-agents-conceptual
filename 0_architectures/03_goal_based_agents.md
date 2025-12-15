# Goal-based Agents

## Conceptual

**Goal-based agents** evalúan acciones futuras para alcanzar objetivos específicos explícitos, yendo más allá de los model-based agents al incorporar un estado objetivo definido. Utilizan planificación y algoritmos de búsqueda para identificar secuencias de acciones que los acercan a la meta. Evalúan diferentes acciones posibles contra qué tan efectivamente avanzan hacia el objetivo deseado. Requieren objetivos claros y bien definidos, y resultados de acciones predecibles. A diferencia de los reflex agents que se basan en reglas predefinidas o modelos del mundo, estos agentes desarrollan planes de acción para alcanzar sus objetivos deseados.

**Componentes técnicos:**
- **Goal state**: Descripción clara de lo que el agente busca lograr
- **Planning mechanism**: Capacidad de buscar a través de posibles secuencias de acciones que podrían llevar al objetivo
- **State evaluation**: Métodos para evaluar si estados futuros potenciales se acercan o alejan del objetivo
- **Action selection**: Proceso de elegir acciones basadas en su contribución predicha hacia alcanzar el objetivo
- **World model**: Comprensión de cómo las acciones cambian el entorno, usado para planificación

## Práctico

**Analogía:** Robot de limpieza doméstico que no solo detecta suciedad y recuerda habitaciones limpiadas, sino que planifica acciones para completar toda la casa para cierta hora. Si el robot percibe que tiene suficiente batería para limpiar dos habitaciones más antes de recargar, evalúa si esas dos habitaciones lo ayudarán a terminar la tarea más rápido o si debería volver primero a su base de carga. Implementación técnica: el agente evalúa múltiples secuencias de acciones posibles (limpiar habitación A, luego B; recargar primero, luego limpiar; etc.) y selecciona la secuencia que maximiza la probabilidad de alcanzar el objetivo "casa completamente limpia antes de las 6 PM".

**Ejemplos reales:**
- **Dron de entrega**: Elige rutas que minimizan tiempo de viaje al destino final, no solo evitando obstáculos al vuelo, sino planificando la trayectoria óptima considerando vientos, restricciones de espacio aéreo y múltiples entregas
- **Auto autónomo**: Navega carreteras anticipando tráfico y ajustando su ruta para asegurar que llega de forma segura y a tiempo, evaluando diferentes rutas alternativas contra el objetivo de llegada
- **Robots industriales**: Siguen secuencias específicas para ensamblar productos, planificando el orden de operaciones que minimiza tiempo total de ensamblaje
- **Sistemas de almacén automatizados**: Planifican caminos óptimos para recuperar items, considerando ubicación de múltiples items, tráfico de otros robots y restricciones de tiempo
- **Sistemas de calefacción inteligentes**: Planifican ajustes de temperatura para alcanzar niveles de confort deseados eficientemente, considerando patrones de uso, aislamiento y costo energético

**Ejemplos en Fundraising/Venture Capital:**
- **Sistema de planificación de secuencia óptima de pitches**: Planifica el orden y timing de pitches con diferentes VCs para alcanzar meta de recaudación (ej: $2M en 3 meses). Evalúa qué VCs priorizar según probabilidad histórica de cierre, tiempo promedio hasta decisión, y tamaño de cheque típico, ajustando la secuencia dinámicamente cuando un VC muestra interés o rechazo
- **Agente de optimización de timing de rondas**: Optimiza cuándo iniciar una ronda considerando milestones alcanzados, burn rate actual, condiciones de mercado y objetivos de valoración. Evalúa diferentes escenarios (lanzar ahora vs. esperar 3 meses para hit milestone) y selecciona el timing que maximiza probabilidad de alcanzar valoración objetivo
- **Sistema de planificación de estrategia post-reunión**: Planifica secuencia óptima de acciones de seguimiento después de una reunión con VC evaluando qué combinación de acciones (enviar métricas actualizadas, introducir co-inversor estratégico, ajustar términos de term sheet, programar follow-up meeting) maximiza probabilidad de cerrar la inversión dentro del timeline objetivo

**Cuándo usar:** Ideal para tareas con objetivos claros y bien definidos, resultados de acciones predecibles, y situaciones que requieren planificación y toma de decisiones más allá de eventos inmediatos o recientes. Adecuado cuando necesitas balancear observaciones de corto plazo con objetivos de largo plazo. Limitado en entornos completamente impredecibles, objetivos ambiguos o cambiantes, y cuando la planificación es computacionalmente costosa para el contexto.

