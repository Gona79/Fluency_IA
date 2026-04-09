# Tarea: Redacción de Correo Post-Reunión

> **Modo:** Automatización  
> **Tipo:** Comunicación  
> **4D prioritarias:** Descripción (producto y proceso), Discernimiento (verificación de output)

## Contexto

Tras una reunión de kickoff, se necesita enviar un correo al equipo resumiendo los acuerdos alcanzados. La tarea es estructurada, el formato es conocido y el resultado puede verificarse de inmediato: es un caso ideal de automatización.

## Decisión de Delegación

| Tarea | Responsable |
|-------|------------|
| Redactar el borrador del correo | IA |
| Proveer los datos de la reunión | Humano |
| Revisar tono y precisión factual | Humano |
| Decisión de envío | Humano |

## Descripción Aplicada

**Prompt:**
> Redactá un correo de agradecimiento para enviar al equipo tras la reunión de kickoff del proyecto de automatización de reportes.
>
> **Producto:** Correo formal pero cercano, máximo 150 palabras, en español rioplatense, cierre con nombre "Gonzalo".
>
> **Proceso:** Estructura en tres bloques: agradecimiento inicial, resumen de los tres acuerdos clave, próximos pasos. Sin viñetas en el cuerpo principal.
>
> **Desempeño:** Tono colaborativo y motivador. Evitar lenguaje corporativo frío. Que se sienta escrito por una persona, no por un sistema.
>
> Acuerdos de la reunión: (1) fecha de entrega del módulo: 30 de mayo, (2) responsable de QA: Martina López, (3) próxima revisión de avance: 15 de mayo.

## Resultado de la IA

---

Equipo,

Gracias por el tiempo y la energía que pusieron en el kickoff de hoy. Fue una sesión muy productiva y salimos con un camino claro.

Dejamos acordado lo siguiente: la entrega del módulo de reportes tiene fecha límite el **30 de mayo**, el proceso de QA estará liderado por **Martina López**, y nos juntamos nuevamente el **15 de mayo** para revisar el avance.

Este proyecto arranca con muy buen pie. Si antes de la próxima reunión surge alguna duda o necesitan ajustar algo, escribanme sin problema.

¡Gracias a todos!

Gonzalo

---

## Discernimiento Aplicado

- **Producto:** Cumple extensión (~100 palabras), los tres acuerdos están presentes y en el orden solicitado. El formato es limpio.
- **Proceso:** La estructura (agradecimiento → acuerdos → próximos pasos) es coherente y sin bloques sobrantes.
- **Desempeño:** El tono es cercano sin ser informal. La frase "salimos con un camino claro" agrega valor narrativo no pedido explícitamente pero apropiado.

**Ajuste aplicado:** Ninguno. El borrador se usó directamente.

## Observaciones para reutilización

- Este prompt funciona para cualquier correo post-reunión cambiando los datos del bloque de acuerdos.
- Para reuniones con más de 5 acuerdos, agregar instrucción de formato en lista.
- Si el equipo es externo, ajustar "Desempeño" hacia un tono más formal.
