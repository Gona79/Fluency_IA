# Tarea: Proyecto de Aprendizaje — Exploración de Nuevo Dominio

> **Modo:** Aumento  
> **Tipo:** Aprendizaje  
> **4D prioritarias:** Descripción (definir nivel de partida y objetivo de aprendizaje), Discernimiento (evaluar sin experiencia previa en el dominio)

## Contexto

El profesional necesita aprender sobre un dominio en el que no es experto para tomar una decisión, contribuir a un proyecto o ampliar su capacidad de trabajo. La IA actúa como tutor adaptativo: ajusta la profundidad según el nivel del aprendiz, propone estructura, genera ejemplos y señala lo que requiere verificación externa. El desafío del Discernimiento en este modo es especial: el humano no puede evaluar desde el conocimiento experto, sino desde la coherencia lógica, la completitud percibida y las preguntas que le genera el aprendizaje.

## Decisión de Delegación

| Tarea | Responsable |
|-------|------------|
| Definir el tema, el objetivo y el nivel de partida | Humano |
| Estructurar el recorrido de aprendizaje | IA |
| Explicar conceptos con ejemplos adaptados | IA |
| Señalar qué requiere verificación externa | IA |
| Evaluar si la comprensión es suficiente para el objetivo | Humano |
| Decidir cuándo profundizar y cuándo avanzar | Humano |

## Ronda 1 — Definición del recorrido

**Prompt:**
> Necesito aprender sobre diseño de experiencia de usuario (UX) para poder contribuir a la revisión de una aplicación interna. No soy diseñadora ni desarrolladora: soy analista de procesos. Tengo 3 horas disponibles para aprender lo suficiente para participar con criterio en las reuniones de revisión.
>
> **Producto:** Un plan de aprendizaje en 4-5 bloques con: tema, tiempo estimado, objetivo concreto de comprensión (no "entender X" sino "poder hacer Y con ese conocimiento"), y qué preguntas debería poder responder al final de cada bloque.
>
> **Proceso:** Adaptá el recorrido a alguien con pensamiento de procesos: usá analogías con flujos de trabajo, no con código ni diseño visual.
>
> **Desempeño:** Decime explícitamente qué conceptos de UX son debatidos o tienen enfoques múltiples, para que no los tome como verdad absoluta. Quiero saber dónde hay consenso y dónde hay perspectivas en tensión.

**Resultado de la IA:**

**Plan de aprendizaje — UX para analista de procesos**
Objetivo: Participar con criterio en revisiones de UX de una aplicación interna
Tiempo total: 3 horas

| Bloque | Tema | Tiempo | Podré... | Preguntas clave |
|--------|------|--------|----------|-----------------|
| 1 | Qué es UX y por qué importa (más allá de "que se vea bien") | 30 min | Distinguir un problema de UX de un problema de funcionalidad o de proceso | ¿Qué hace que una interfaz sea "mala" para el usuario? ¿Qué diferencia UX de UI? |
| 2 | Cómo piensa un diseñador UX: el usuario como punto de partida | 40 min | Identificar quién es el usuario de la app y qué tarea intenta completar | ¿Quiénes usan esta app? ¿Qué necesitan hacer? ¿Dónde se frustran? |
| 3 | Los principios básicos de usabilidad (los que tienen consenso) | 40 min | Señalar problemas concretos en una interfaz usando vocabulario compartido | ¿Es esto fácil de encontrar? ¿Es claro qué hace este botón? ¿Qué pasa si el usuario se equivoca? |
| 4 | Cómo se evalúa UX: métodos y sus limitaciones | 35 min | Entender qué tipo de evidencia respalda una decisión de diseño | ¿Esto viene de datos de uso o de una opinión? ¿Cuántos usuarios se probó? |
| 5 | Cómo participar en una revisión de UX sin ser diseñadora | 35 min | Formular observaciones y preguntas que aporten sin invadir el rol del diseñador | ¿Cómo digo "esto no me parece bien" de forma que sea útil? |

> **Zonas de tensión y debate en UX:**
> - *Consistencia vs. innovación:* Hay escuelas que priorizan seguir patrones conocidos (el usuario ya sabe cómo funciona), y otras que valoran la diferenciación. No hay respuesta única.
> - *Datos vs. intuición del diseñador:* Cuánto peso darle a métricas de uso vs. al criterio experto es un debate real en los equipos de producto.
> - *Simplicidad vs. funcionalidad:* Reducir opciones mejora la experiencia para usuarios nuevos pero puede frustrar a usuarios avanzados. Depende del perfil de uso.

## Discernimiento — Ronda 1

- **Producto:** El plan tiene 5 bloques, cada uno con objetivo formulado en "podré hacer", no en "entenderé". Suma 3 horas exactas.
- **Proceso:** Las analogías con procesos están implícitas (flujos, tareas, evidencia de datos) pero no son explícitas. Se puede pedir más.
- **Desempeño:** La sección de zonas de tensión fue proactiva — la IA la incluyó sin que se la pidiera explícitamente (aunque estaba en el prompt). Útil y honesta.

**Ajuste identificado:** El Bloque 2 habla del "usuario de la app" en abstracto. Antes de seguir necesito que la IA me ayude a pensar en el usuario específico de la aplicación que voy a revisar.

---

## Ronda 2 — Profundización adaptada al contexto real

**Prompt:**
> Antes de avanzar con el Bloque 2, ayudame a aplicarlo a mi caso real. La app que voy a revisar es un sistema interno de gestión de solicitudes de mantenimiento. Lo usan técnicos de planta (poca experiencia digital, trabajan con guantes) y supervisores de turno (buscan información rápida entre tareas). Tengo una reunión de revisión en 4 días.
>
> **Producto:** Para cada tipo de usuario (técnico y supervisor), una descripción de: quién es, qué tarea crítica intenta completar en la app, y qué contexto físico o de tiempo lo condiciona.
>
> **Proceso:** Partí de lo que te dije, pero completá los vacíos con suposiciones razonables. Marcá explícitamente qué es inferencia tuya y qué debería confirmarse con los usuarios reales o con el equipo de producto.
>
> **Desempeño:** Usá el formato de "ficha de usuario" como se haría en un equipo de UX. Quiero aprender el formato mientras aprendo el contenido.

**Resultado de la IA:**

---

**Ficha de usuario — Sistema de gestión de solicitudes de mantenimiento**

**Usuario 1: Técnico de planta**

| Campo | Descripción |
|-------|-------------|
| Perfil | Operario con experiencia técnica en el área de planta; baja experiencia con sistemas digitales. Trabaja en entorno industrial. |
| Tarea crítica en la app | Registrar una solicitud de mantenimiento cuando detecta una falla — rápido, sin errores, desde el lugar de la falla. |
| Contexto físico | Con guantes puestos o sucios; posiblemente con ruido, mala iluminación o conectividad limitada. Usa el celular o tablet de la empresa. |
| Condicionante de tiempo | Quiere terminar el registro en menos de 2 minutos para volver a su tarea. |
| Frustración típica ⚠️ *inferencia* | Formularios largos, campos obligatorios que no sabe cómo completar, o errores que lo obligan a empezar de nuevo. |
| A confirmar con el equipo | ¿Usa el sistema desde el celular o desde una terminal fija? ¿Hay sectores sin señal donde necesite trabajar offline? |

**Usuario 2: Supervisor de turno**

| Campo | Descripción |
|-------|-------------|
| Perfil | Profesional técnico con experiencia en gestión; mayor familiaridad digital que el técnico. Gestiona varios equipos simultáneamente. |
| Tarea crítica en la app | Consultar el estado de las solicitudes abiertas para priorizar recursos o escalar urgencias. |
| Contexto físico | En movimiento entre sectores; usa celular propio o de la empresa. |
| Condicionante de tiempo | Necesita información de estado en segundos, sin navegar por submenús. |
| Frustración típica ⚠️ *inferencia* | Vistas con demasiada información irrelevante; no poder filtrar rápido por urgencia o sector. |
| A confirmar con el equipo | ¿Cuántas solicitudes activas maneja típicamente por turno? ¿Qué decide en base a esta información? |

---

## Discernimiento — Ronda 2

- **Producto:** Las fichas tienen el formato real de UX (lo aprendí mientras leía). Los "a confirmar" son útiles para la reunión.
- **Proceso:** La IA marcó explícitamente qué es inferencia (⚠️) y qué debe verificarse — cumplió la instrucción de ser transparente sobre sus límites.
- **Desempeño:** El formato de ficha es el correcto para el contexto. Las inferencias son razonables para el sector industrial.

**Ajuste aplicado:** Ninguno al documento. Se anotó llevar las preguntas del campo "A confirmar" a la reunión de revisión.

## Resultado Final

El plan de aprendizaje de la Ronda 1 se usó como guía de estudio para los 4 días previos a la reunión. Las fichas de usuario de la Ronda 2 se llevaron impresas a la reunión como referencia propia. El vocabulario del Bloque 3 (usabilidad) permitió formular observaciones concretas durante la revisión.

## Observaciones para reutilización

- El objetivo de aprendizaje debe formularse en "podré hacer Y" — le da a la IA una instrucción de proceso que mejora la utilidad del resultado.
- Pedir que la IA marque inferencias vs. hechos confirmados es especialmente importante cuando el humano no puede validar por sí mismo (dominio nuevo).
- Aplicar el aprendizaje al caso real desde el Bloque 2 (en lugar de terminar todo el plan y luego aplicar) acelera la relevancia y mejora la retención.
- El Discernimiento en aprendizaje de nuevo dominio se apoya en: coherencia lógica, completitud percibida, y las preguntas que genera — no en el conocimiento experto previo.
