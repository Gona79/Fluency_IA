# Tarea: Proyecto Creativo — Diseño de Taller de Formación

> **Modo:** Aumento  
> **Tipo:** Creativo  
> **4D prioritarias:** Descripción (diálogo iterativo, guía de proceso creativo), Discernimiento (validación de coherencia pedagógica y tono)

## Contexto

Se necesita diseñar un taller de 90 minutos para introducir a un equipo de ventas al uso de IA en su trabajo diario. El humano aporta el conocimiento del equipo, su nivel de resistencia al cambio y los objetivos de negocio. La IA aporta estructura pedagógica, variedad de dinámicas y coherencia del arco narrativo del taller. El diseño requiere múltiples rondas de co-creación.

## Decisión de Delegación

| Tarea | Responsable |
|-------|------------|
| Definir objetivo y audiencia del taller | Humano |
| Proponer estructura pedagógica y dinámicas | IA |
| Evaluar viabilidad con el equipo real | Humano |
| Desarrollar contenido de cada bloque | IA + Humano |
| Ajustar tono y ejemplos al contexto del equipo | Humano |
| Diseño visual y presentación final | Humano |

## Ronda 1 — Estructura del taller

**Prompt:**
> Estoy diseñando un taller de 90 minutos para un equipo de ventas de 15 personas. El objetivo es que salgan con al menos un caso de uso concreto de IA aplicado a su trabajo diario y pierdan el miedo a empezar.
>
> **Producto:** Una agenda del taller con bloques, duración, objetivo de cada bloque y tipo de dinámica (exposición, ejercicio grupal, individual, plenario). Sin contenido de diapositivas todavía.
>
> **Proceso:** Pensá el arco emocional del taller: el equipo llega con escepticismo y tiene que irse con una experiencia positiva concreta. La estructura debe contemplar ese arco. Priorizá práctica sobre teoría: máximo 30% de tiempo expositivo.
>
> **Desempeño:** Proponé, pero también decime si hay algo que no me conviene hacer con esta audiencia. Quiero tu criterio, no solo ejecución.

**Resultado de la IA:**

**Agenda — Taller: IA en el día a día del equipo de ventas**
Duración: 90 minutos | Participantes: 15 | Modalidad: presencial

| Bloque | Duración | Objetivo | Dinámica |
|--------|----------|----------|----------|
| Apertura: "¿Qué ya hacés con IA sin saberlo?" | 10 min | Bajar la guardia. Que descubran que ya tienen experiencia. | Encuesta rápida anónima + plenario |
| Marco conceptual mínimo | 15 min | Dar un vocabulario común sin abrumar | Exposición dialogada (preguntas frecuentes reales) |
| Ejercicio 1: "El correo difícil" | 20 min | Primera experiencia exitosa con IA en un contexto propio | Individual con dispositivo propio |
| Reflexión y discusión | 10 min | Compartir qué funcionó y qué no | Plenario en grupos de 3 |
| Ejercicio 2: "Tu caso de uso" | 25 min | Identificar y prototipar un uso concreto para su rol | Parejas + plenario final |
| Cierre y compromisos | 10 min | Salir con un paso concreto para la semana | Individual escrito + compartido |

> **Nota de criterio:** No recomendaría hacer una demo del facilitador al inicio — en audiencias escépticas tiende a generar distancia ("eso lo hacés vos, yo no sé"). Es mejor que la primera experiencia sea de ellos. El Ejercicio 1 cumple esa función.

## Discernimiento — Ronda 1

- **Producto:** La estructura respeta el límite de 30% expositivo (25 min de 90). Los bloques tienen objetivo claro y dinámica diferenciada.
- **Proceso:** El arco emocional está bien pensado: apertura que desarma → experiencia propia → reflexión → caso propio → compromiso.
- **Desempeño:** La nota sobre la demo del facilitador es exactamente el tipo de criterio pedido y es correcta — se adopta.

**Ajuste identificado:** El Ejercicio 1 ("El correo difícil") es buena idea pero necesita más especificidad. ¿Qué correo? ¿Con qué herramienta? El equipo de ventas no va a saber cómo empezar si no hay una consigna más concreta.

---

## Ronda 2 — Desarrollo del Ejercicio 1

**Prompt:**
> Bien. Desarrollá la consigna completa del Ejercicio 1 "El correo difícil". El equipo de ventas trabaja con clientes del sector industrial. Tienen acceso a Claude desde sus computadoras.
>
> **Producto:** Una consigna de 1 página (para imprimir o proyectar) con: contexto del ejercicio, instrucciones paso a paso, y una tabla de discernimiento rápido para que evalúen el resultado.
>
> **Proceso:** El ejercicio tiene que poder hacerlo alguien que nunca usó IA. Incluí el prompt de ejemplo que van a usar como punto de partida — que puedan copiarlo y modificarlo.
>
> **Desempeño:** Lenguaje simple, sin jerga técnica. Que parezca una actividad de trabajo, no un tutorial de software.

**Resultado de la IA:**

---

**Ejercicio 1: El correo difícil**
*Tiempo: 20 minutos | Individual*

**La situación**
Tenés un cliente que no respondió tu última propuesta hace 10 días. Querés volver a contactarlo sin sonar insistente ni genérico. Ese correo que cuesta escribir — hoy lo hacemos con IA.

**Paso a paso**

1. Abrí Claude en tu computadora
2. Copiá este prompt y completá los espacios marcados con [ ]:

> *"Ayudame a redactar un correo de seguimiento para un cliente del sector [industria del cliente, ej: manufactura metalmecánica] al que le mandé una propuesta hace 10 días y no tuve respuesta. Quiero retomar el contacto sin sonar insistente. El tono debe ser profesional y directo. El correo no debe superar 100 palabras. Cerrá con una pregunta concreta para avanzar."*

3. Leé el resultado. Si algo no te convence, decile a Claude exactamente qué cambiar.
4. Cuando estés conforme, copiá el texto en tu correo (no lo enviés todavía).

**¿Cómo estuvo?**

| Pregunta | Tu evaluación |
|----------|--------------|
| ¿El tono representa cómo querés sonar con ese cliente? | Sí / No / Parcialmente |
| ¿Hay algo que suena genérico o que no aplica a tu caso? | Sí / No |
| ¿Cambiarías algo antes de enviarlo? ¿Qué? | |

---

## Discernimiento — Ronda 2

- **Producto:** La consigna entra en 1 página, tiene los 3 componentes pedidos y la tabla de discernimiento es simple y accionable.
- **Proceso:** El prompt de ejemplo tiene marcadores de posición claros y produce un output verificable (menos de 100 palabras, pregunta concreta de cierre).
- **Desempeño:** Sin jerga técnica. "Ese correo que cuesta escribir — hoy lo hacemos con IA" es un buen gancho para la audiencia escéptica.

**Ajuste aplicado:** Se agregó manualmente "no lo enviés todavía" al paso 4 — la IA no lo incluyó y es importante para que el ejercicio sea una práctica segura.

## Resultado Final

La agenda de la Ronda 1 se adoptó íntegra. La consigna del Ejercicio 1 de la Ronda 2 se adoptó con el ajuste del "no lo enviés todavía". El Ejercicio 2 ("Tu caso de uso") se desarrolló en una Ronda 3 no documentada aquí, siguiendo la misma metodología.

## Observaciones para reutilización

- El criterio de "arco emocional" es una instrucción de proceso transferible a cualquier diseño de taller de formación.
- Pedir a la IA que incluya el prompt de ejemplo dentro de la consigna elimina la fricción de arranque para audiencias sin experiencia.
- La tabla de discernimiento rápido al final de un ejercicio entrena la competencia sin nombrarla — los participantes evalúan sin saber que están practicando Discernimiento.
