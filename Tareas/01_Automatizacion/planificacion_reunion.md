# Tarea: Planificación de Agenda de Reunión

> **Modo:** Automatización  
> **Tipo:** Comunicación / Organización  
> **4D prioritarias:** Delegación (tarea acotada y verificable), Descripción (especificidad del formato)

## Contexto

Se necesita preparar la agenda para una reunión de revisión de avance de proyecto. Los datos clave (participantes, objetivo, tiempo disponible, temas) son conocidos. La IA genera el documento estructurado; el humano verifica completitud y ajusta prioridades si corresponde.

## Decisión de Delegación

| Tarea | Responsable |
|-------|------------|
| Generar la agenda estructurada | IA |
| Proveer datos de la reunión | Humano |
| Validar tiempos y orden de temas | Humano |
| Distribuir la agenda al equipo | Humano |

## Descripción Aplicada

**Prompt:**
> Generá una agenda para una reunión de revisión de avance de 60 minutos.
>
> **Producto:** Documento en formato tabla con columnas: Bloque, Duración, Responsable, Objetivo del bloque. Al final, una sección de "Materiales requeridos" en lista.
>
> **Proceso:** Distribuí el tiempo priorizando la revisión de bloqueos (25 min), luego el estado general del proyecto (20 min), y dejá los últimos 15 min para decisiones y próximos pasos. Incluí 5 minutos de apertura/cierre distribuidos donde corresponda.
>
> **Desempeño:** Lenguaje directo y funcional. Sin introducciones. Solo el documento.
>
> Datos: Proyecto de migración de base de datos. Participantes: equipo técnico (4 personas) + líder de proyecto. Bloqueos conocidos: acceso a entorno de staging y dependencia con proveedor externo.

## Resultado de la IA

---

**Agenda — Revisión de Avance: Migración de Base de Datos**
Duración total: 60 minutos

| Bloque | Duración | Responsable | Objetivo |
|--------|----------|-------------|----------|
| Apertura y contexto | 5 min | Líder de proyecto | Alinear al equipo en el objetivo de la reunión y estado actual |
| Estado general del proyecto | 20 min | Equipo técnico | Revisar avance por área: datos migrados, validaciones, pendientes |
| Revisión de bloqueos | 25 min | Equipo técnico + Líder | Analizar bloqueo de acceso a staging y dependencia con proveedor; definir acciones de desbloqueo |
| Decisiones y próximos pasos | 10 min | Líder de proyecto | Acordar responsables, fechas y criterios de seguimiento |

**Materiales requeridos:**
- Reporte de avance actualizado (semana en curso)
- Estado del ticket con el proveedor externo
- Acceso al tablero del proyecto durante la reunión

---

## Discernimiento Aplicado

- **Producto:** La tabla tiene las 4 columnas solicitadas. El bloque de materiales está en lista. Los 60 minutos están correctamente distribuidos.
- **Proceso:** Los tiempos respetan la priorización indicada (bloqueos > estado > decisiones). La IA absorbió los 5 minutos de apertura dentro de los bloques de forma razonable.
- **Desempeño:** Sin introducciones, solo el documento. Cumple la instrucción de desempeño al pie de la letra.

**Ajuste aplicado:** Se fusionaron los 10 min de "decisiones" con el tiempo de cierre (la IA los separaba en 2 filas). Versión simplificada adoptada.

## Observaciones para reutilización

- Cambiar la distribución de tiempos en el prompt para reuniones con otro foco.
- Para reuniones sin bloqueos activos, reemplazar ese bloque por "Demo o revisión de entregable".
- Agregar columna "Notas" si la agenda también funcionará como acta.
