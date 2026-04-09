# Tarea: Proyecto de Comunicación Colaborativa

> **Modo:** Aumento  
> **Tipo:** Comunicación  
> **4D prioritarias:** Descripción (diálogo iterativo y contexto), Discernimiento (validación semántica y de tono)

## Contexto

Se necesita redactar una nota de cambio organizacional para comunicar internamente la adopción de una nueva herramienta de gestión de proyectos. El humano aporta el conocimiento del contexto organizacional, la cultura del equipo y las resistencias anticipadas. La IA aporta estructura narrativa, claridad y variantes de tono. El resultado final es co-construido.

## Decisión de Delegación

| Tarea | Responsable |
|-------|------------|
| Definir mensajes clave y contexto cultural | Humano |
| Generar primer borrador estructurado | IA |
| Evaluar alineación con cultura organizacional | Humano |
| Ajustar tono e incorporar mensajes faltantes | IA (dirigida por humano) |
| Aprobación y distribución | Humano |

## Ronda 1 — Primer borrador

**Prompt:**
> Ayudame a escribir una nota interna para anunciar que el equipo de operaciones (20 personas) va a migrar de planillas de Excel a una herramienta de gestión de proyectos (Asana).
>
> **Producto:** Nota interna de 200-250 palabras. Estructura: contexto del cambio, beneficios concretos para el equipo, qué cambia en la práctica, próximos pasos con fechas.
>
> **Proceso:** Empezá por el "por qué" antes del "qué". Los beneficios deben estar en lenguaje del equipo (menos tiempo en actualizaciones manuales, visibilidad del trabajo de todos), no en lenguaje de software (no usar términos como "roadmap", "sprint", "kanban").
>
> **Desempeño:** Tono directo y honesto. Reconocé que todo cambio requiere adaptación. No vendas la herramienta, presentá el cambio.

**Resultado de la IA:**

---

**Para:** Equipo de Operaciones
**De:** [Nombre del líder]
**Asunto:** Cambio en la forma de gestionar nuestros proyectos

En las últimas semanas estuvimos revisando cómo organizamos el trabajo del equipo. Seguir el estado de cada proyecto en planillas compartidas nos está generando fricción: versiones desactualizadas, tiempo perdido en actualizaciones manuales y poca visibilidad para todos de qué está pasando con cada iniciativa.

A partir del **[fecha]**, vamos a usar Asana como herramienta central para gestionar proyectos y tareas del equipo. El cambio concreto en el día a día es que en lugar de actualizar la planilla, cada uno va a registrar el avance de sus tareas en la plataforma. Eso nos va a dar una vista compartida y actualizada del estado de todo sin necesidad de pedirla.

Sabemos que adaptarse a una nueva herramienta lleva tiempo y que el cambio puede generar dudas. No esperamos que todos sean expertos desde el primer día.

**Próximos pasos:**
- **[Fecha]:** Sesión de introducción a la herramienta (45 min, obligatoria)
- **[Fecha]:** Período de práctica en paralelo con las planillas actuales
- **[Fecha]:** Migración completa

Ante cualquier pregunta, escribanme directamente.

---

## Discernimiento — Ronda 1

- **Producto:** Estructura correcta (por qué → qué cambia → próximos pasos). 220 palabras, dentro del rango.
- **Proceso:** La IA respetó "empezar por el por qué" y evitó terminología de software. El lenguaje es del equipo.
- **Desempeño:** El reconocimiento de que "lleva tiempo adaptarse" es honesto y apropiado. Sin marketing de la herramienta.

**Ajuste identificado:** El período de práctica en paralelo no estaba en los datos originales pero es una buena idea — se adoptó. Falta agregar quién lidera la capacitación.

---

## Ronda 2 — Ajuste específico

**Prompt:**
> Bien. Agregá en el bloque de próximos pasos quién lidera cada instancia: la sesión de introducción la conduce Laura Méndez (IT), el soporte durante el período de práctica lo da el equipo de IT, y la aprobación final de migración la toma el líder del equipo. Mantené el tono y la extensión.

**Resultado ajustado (bloque de próximos pasos):**

- **[Fecha]:** Sesión de introducción a la herramienta — 45 min, obligatoria — a cargo de **Laura Méndez (IT)**
- **[Fecha - Fecha]:** Período de práctica en paralelo. Soporte disponible a través del **equipo de IT**
- **[Fecha]:** El equipo de IT y yo revisamos el estado. Si todo está en orden, migramos definitivamente

## Resultado Final

La nota de la Ronda 1 con el bloque de próximos pasos reemplazado por la versión de la Ronda 2. Las fechas se completaron manualmente antes del envío.

## Observaciones para reutilización

- Para comunicaciones de cambio, la instrucción "empezá por el por qué antes que el qué" mejora significativamente la recepción.
- Pedir que la IA evite terminología técnica del dominio es esencial cuando la audiencia no es especialista.
- El bucle D-D en comunicación suele requerir ajustes de atribución (quién hace qué) que el humano conoce y la IA no puede inferir.
