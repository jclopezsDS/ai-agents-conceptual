# Utility-based Agents

## Conceptual

**Utility-based agents** toman decisiones basándose en una medida interna de rendimiento o satisfacción (función de utilidad), asignando valores cuantitativos a varios resultados posibles, no solo al objetivo final. Mientras goal-based agents buscan alcanzar un estado objetivo específico, utility-based agents pueden distinguir entre diferentes caminos que alcanzan el objetivo basándose en cuánto optimizan la función de utilidad. Esto permite toma de decisiones más matizada balanceando múltiples objetivos simultáneamente (ej: minimizar tiempo, conservar batería, maximizar área limpiada). El agente evalúa diferentes opciones calculando qué acción es probable que produzca la mayor utilidad general, considerando tradeoffs entre objetivos en competencia. Requiere definir y cuantificar una función de utilidad apropiada, pero resulta particularmente útil en entornos complejos o inciertos donde múltiples objetivos deben balancearse.

**Componentes técnicos:**
- **Utility function**: Función matemática que mapea estados a valores numéricos, representando la deseabilidad de cada estado
- **State evaluation**: Métodos para evaluar estados actuales y potenciales futuros en términos de su utilidad
- **Decision mechanism**: Procesos para seleccionar acciones que se espera maximicen la utilidad
- **Environment model**: Comprensión de cómo las acciones afectan el entorno y las utilidades resultantes

## Práctico

**Analogía:** Robot de limpieza doméstico que no solo detecta suciedad, modela su entorno, establece objetivos y aprende de experiencia, sino que también hace elecciones basándose en una medida interna de rendimiento. El robot podría apuntar a minimizar tiempo de limpieza, conservar batería, y maximizar área total limpiada. En cualquier momento, evalúa diferentes opciones calculando qué acción es probable que produzca mayor utilidad general. Si detecta un área de alto tráfico que normalmente está más sucia, limpiarla primero podría producir mayor utilidad que enfocarse en áreas menos sucias, especialmente cuando considera niveles de batería y restricciones de tiempo. Implementación técnica: si el robot debe elegir entre dos rutas—una que termina rápido pero usa más batería y otra que toma más tiempo pero conserva energía—calcula la utilidad respectiva para cada opción y toma una decisión en consecuencia, usando la función de utilidad que pondera múltiples factores simultáneamente.

**Ejemplos reales:**
- **Drones de entrega**: Necesitan maximizar throughput de paquetes mientras minimizan consumo de combustible y riesgos de vuelo, evaluando utilidad de diferentes rutas y estrategias de entrega
- **Bots de trading financiero**: Buscan maximizar ganancias mientras consideran tolerancia al riesgo y volatilidad del mercado, asignando valores de utilidad a diferentes estrategias de inversión
- **Sistemas de asignación de recursos**: Balancean uso de máquinas, consumo energético y objetivos de producción, optimizando distribución de recursos para maximizar utilidad general
- **Gestión inteligente de edificios**: Optimizan entre comodidad, eficiencia energética y costos de mantenimiento, evaluando tradeoffs para diferentes configuraciones de sistemas
- **Sistemas de scheduling**: Balancean prioridades de tareas, deadlines y restricciones de recursos, seleccionando secuencias que maximizan utilidad considerando múltiples objetivos simultáneos

**Ejemplos en Fundraising/Venture Capital:**
- **Sistema de evaluación de term sheets con múltiples criterios**: Evalúa diferentes ofertas de term sheets asignando valores de utilidad a múltiples factores simultáneamente (valoración, dilución, términos de control, acceso a network del VC, stage fit, expertise en industria). En lugar de solo maximizar valoración, el sistema calcula utilidad general de cada opción considerando cómo cada factor afecta objetivos de largo plazo de la startup, eligiendo la oferta que maximiza utilidad general incluso si no tiene la valoración más alta
- **Agente de optimización de asignación de tiempo durante fundraising**: Optimiza cómo el emprendedor asigna tiempo durante fundraising balanceando múltiples objetivos: maximizar probabilidad de cierre, minimizar tiempo fuera de operaciones del día a día, maximizar calidad de relationships con VCs estratégicos, y mantener momentum con múltiples prospects. Calcula utilidad esperada de cada acción posible (pitch meeting, follow-up email, networking event, operaciones) considerando impacto en cada objetivo, seleccionando asignación que maximiza utilidad general del emprendedor
- **Sistema de evaluación de tradeoffs en timing de ronda**: Evalúa cuándo lanzar una ronda considerando múltiples factores simultáneamente: maximizar valoración esperada, minimizar dilución, evitar crunch de cash, optimizar condiciones de mercado, y hit milestones que aumenten leverage. Calcula utilidad esperada de lanzar ahora vs. esperar 3 meses para alcanzar milestone específico, considerando cómo cada factor contribuye a objetivos generales de la startup, no solo uno solo

**Cuándo usar:** Ideal para entornos complejos o inciertos donde múltiples objetivos deben balancearse, escenarios que requieren equilibrio entre objetivos en competencia, y situaciones donde diferentes caminos hacia el objetivo tienen valores distintos que deben evaluarse. Adecuado cuando necesitas tomar decisiones considerando tradeoffs explícitos entre múltiples criterios de valor. Limitado cuando objetivos simples y claros son suficientes (goal-based puede ser más simple y eficiente), cuando es difícil cuantificar una función de utilidad apropiada, y cuando recursos computacionales son limitados para evaluar múltiples utilidades simultáneamente.

