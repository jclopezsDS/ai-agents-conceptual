# Multi-Agent Systems (MAS)

## Conceptual

**Multi-Agent Systems (MAS)** consisten en múltiples agentes autónomos operando dentro de un entorno compartido, ya sea independientemente o colaborativamente, para lograr objetivos individuales o compartidos. Los agentes deben cooperar, coordinar o competir, y sus interacciones pueden tomar muchas formas: cooperación donde agentes comparten información para lograr objetivos colectivos más eficientemente, o competencia por recursos limitados que requiere negociación o estrategias de resolución de conflictos. Cada agente puede tener su propia arquitectura subyacente (reflex-based, model-based, goal-based, utility-based) mientras también se involucra en protocolos que les permiten comunicarse y actuar juntos. El desafío principal radica en diseñar agentes capaces no solo de tomar buenas decisiones individuales sino también de adaptarse a las decisiones de otros. Mejor para escenarios con reglas de interacción claras y comportamientos de agentes relativamente simples.

**Tipos de sistemas multi-agente:**
- **Cooperative systems**: Agentess comparten información y recursos para lograr objetivos comunes
- **Competitive systems**: Agentess compiten por recursos siguiendo reglas definidas
- **Mixed systems**: Combina comportamientos cooperativos y competitivos

**Componentes técnicos:**
- **Communication protocols**: Define cómo los agentes intercambian información
- **Interaction rules**: Especifica cómo los agentes pueden interactuar y qué acciones están permitidas
- **Resource management**: Métodos para manejar recursos compartidos entre agentes
- **Coordination mechanisms**: Sistemas para organizar actividades de agentes y prevenir conflictos

## Práctico

**Analogía:** Múltiples robots de limpieza especializados trabajando en el mismo hogar: uno especializado en aspirar pisos, otro en lavar ventanas, y un tercero en organizar items dispersos. Ocasionalmente deben coordinar para evitar colisiones o incluso pasar tareas entre ellos. Si el piso está particularmente sucio bajo una ventana, el robot que lava ventanas podría pausar su ruta para dejar que el robot aspirador termine primero. Este sistema de agentes independientes pero interactuantes, cada uno con sus propios objetivos o tareas asignadas, ejemplifica un Multi-Agent System. Implementación técnica: los agentes utilizan communication protocols para notificar su estado y posición, interaction rules para definir prioridades cuando hay conflictos (ej: ventana-robot cede paso al aspirador-robot), y coordination mechanisms para asignar tareas cuando un agente completa su trabajo y puede ayudar a otro.

**Ejemplos reales:**
- **Vehículos autónomos en carreteras**: Funcionan como MAS donde cada vehículo percibe su entorno, planea movimientos y se comunica (indirecta o directamente) para mantener seguridad y flujo de tráfico, adaptándose a decisiones de otros vehículos
- **Marketplaces online**: Bots de trading negocian precios o coordinan logística de envío, compitiendo por mejores deals pero también cooperando para cerrar transacciones exitosas
- **Gestión de almacenes**: Múltiples robots coordinan para mover y clasificar items, compartiendo información sobre ubicaciones y evitando conflictos en rutas
- **Manufactura básica**: Coordina tareas de ensamblaje simples entre múltiples máquinas, donde cada máquina es un agente que coordina con otras para completar productos
- **Sistemas de asignación de recursos**: Gestionan recursos compartidos como tiempo de procesamiento o espacio de almacenamiento, donde múltiples agentes compiten o cooperan según reglas definidas

**Ejemplos en Fundraising/Venture Capital:**
- **Sistema de agentes especializados coordinados durante fundraising**: Múltiples agentes especializados trabajan juntos durante el proceso de fundraising: un agente de investigación de VCs identifica inversionistas potenciales y sus preferencias, un agente de optimización de pitch adapta presentaciones basándose en feedback, un agente de seguimiento de relaciones gestiona timing y frecuencia de interacciones, y un agente de análisis de términos evalúa ofertas. Todos coordinan mediante communication protocols compartiendo información relevante (ej: si agente de investigación descubre que un VC valora métricas específicas, el agente de pitch ajusta la presentación automáticamente), maximizando probabilidad de cierre exitoso mediante especialización y coordinación
- **Sistema de agentes coordinando estrategia multi-frente de fundraising**: Múltiples agentes coordinan estrategia de fundraising en diferentes frentes simultáneamente: un agente maneja outreach y follow-ups con VCs, otro gestiona conversations y relationships con angel investors, otro monitorea oportunidades de grants y government funding, y otro rastrea strategic partnerships que podrían incluir inversión. Todos comparten información sobre progress, rejections, y interest levels mediante coordination mechanisms, ajustando estrategia dinámicamente (ej: si agente de VCs reporta bajo interés, agente de angels intensifica outreach) para optimizar asignación de tiempo del emprendedor y maximizar probabilidad de éxito en al menos un frente
- **Sistema de agentes con comportamiento mixto (cooperativo-competitivo)**: Agentess especializados compiten por tiempo limitado del emprendedor pero cooperan para objetivos compartidos: un agente de fundraising compite con un agente de operaciones y un agente de desarrollo de producto por bloques de tiempo del founder. Sin embargo, todos comparten información mediante communication protocols y coordinan mediante interaction rules para evitar conflicts críticos (ej: agente de fundraising evita programar pitches durante deadlines críticos de producto que el agente de desarrollo identifica). El sistema asegura que milestones importantes se alcancen en todas las áreas mientras cada agente persigue sus objetivos específicos, usando resource management para priorizar cuando hay conflictos inevitables

**Cuándo usar:** Ideal para escenarios con reglas de interacción claras, problemas que requieren especialización y coordinación, situaciones donde múltiples agentes pueden lograr objetivos más eficientemente que un solo agente, y entornos donde se necesita adaptación a decisiones de otros agentes. Adecuado cuando los beneficios de especialización y coordinación superan la complejidad adicional de gestión de múltiples agentes. Limitado en sistemas donde un agente único es suficiente, cuando la complejidad de coordinación supera los beneficios, y escenarios con reglas de interacción ambiguas o demasiado dinámicas donde los protocolos de comunicación son difíciles de definir.

