# Tarea: Política de IA Personal

> **Modo:** Agencia  
> **Tipo:** Diligencia / Desarrollo profesional  
> **4D prioritarias:** Diligencia (responsabilidad y transparencia), Delegación (definir límites de autonomía), Discernimiento (evaluar comportamiento del sistema)

## Contexto

El profesional, tras completar el marco de Fluidez en IA, colabora con la IA para desarrollar sus propias directrices de uso responsable. La IA actúa como socio de reflexión con alta autonomía para explorar ángulos éticos, proponer escenarios y estructurar el documento. El humano aporta su contexto profesional específico, sus valores y toma las decisiones finales sobre el contenido.

## Decisión de Delegación

| Tarea | Responsable |
|-------|------------|
| Proveer contexto profesional y valores personales | Humano |
| Proponer estructura y ejes de la política | IA |
| Explorar escenarios éticos no considerados | IA |
| Evaluar qué aplica al contexto propio | Humano |
| Redactar el documento final | IA (con dirección humana) |
| Validar y adoptar la política | Humano |

## Configuración del agente (Prompt inicial)

**Prompt:**
> Quiero desarrollar mi política personal de uso de IA para mi trabajo como coordinador de proyectos en una consultora de 80 personas. Trabajamos con clientes de sector financiero y salud, lo que implica manejo frecuente de información sensible.
>
> **Producto:** Un documento de política personal de 400-500 palabras, organizado en 5-6 secciones con título. Debe ser operativo: que pueda usarlo como referencia real, no como declaración de intenciones.
>
> **Proceso:** Antes de redactar, haceme 3-4 preguntas que te ayuden a personalizar la política. Luego proponé una estructura. Cuando yo apruebe la estructura, redactá el documento completo.
>
> **Desempeño:** Actuá como consultor de ética en IA: explorá ángulos que yo pueda no haber considerado, señalá tensiones o dilemas realistas. No valides todo lo que diga automáticamente.

## Diálogo de configuración

**IA (preguntas exploratorias):**
> Antes de proponer la estructura, necesito entender mejor tu contexto:
>
> 1. ¿Qué tipos de información de clientes manejás habitualmente con IA? (datos personales, reportes financieros, registros médicos, comunicaciones internas)
> 2. ¿Tu organización tiene alguna política corporativa de IA vigente, o esta política personal sería la referencia principal?
> 3. ¿Cuál es el escenario de uso de IA más frecuente en tu trabajo? (redacción, análisis de datos, preparación de presentaciones, otro)
> 4. ¿Hay alguna situación que ya hayas vivido donde te hayas preguntado si era apropiado usar IA? Describila brevemente si querés.

**Humano:**
> 1. Principalmente reportes de avance de proyectos (con nombres de clientes y métricas de negocio) y minutas de reunión. No trabajo directamente con datos de pacientes ni datos financieros crudos.
> 2. No hay política corporativa. Esta sería mi referencia personal.
> 3. Redacción (correos, informes, actas) y preparación de presentaciones.
> 4. Sí: una vez copié y pegué una minuta completa de una reunión con un cliente de salud para que la IA la resumiera. Después me di cuenta de que incluía nombres de directivos y datos de KPIs internos del cliente. No sé si eso fue apropiado.

**IA (reflexión + estructura propuesta):**
> Esa situación que describís es exactamente el tipo de dilema que una política personal debe ayudarte a resolver antes de que ocurra, no después.
>
> Un punto de tensión que me parece importante marcar: en tu caso, la información más sensible no son datos estructurados (registros médicos, números de cuenta) sino información contextual de negocio — nombres, métricas, dinámicas de clientes. Ese tipo de información suele subestimarse como "sensible" pero puede comprometer relaciones comerciales o confidencialidad contractual.
>
> **Estructura propuesta:**
> 1. Principios de uso (qué guía mis decisiones)
> 2. Información que no comparto con IA (límites claros)
> 3. Información que comparto con condiciones (con qué medidas)
> 4. Proceso de revisión para trabajo asistido por IA (control de calidad)
> 5. Divulgación del uso de IA (cuándo y cómo lo comunico)
> 6. Revisión periódica de esta política

**Humano:** Aprobado. Redactá.

## Resultado de la IA — Política Personal

---

**Política Personal de Uso de IA**
*Coordinación de Proyectos — Revisión: [fecha]*

**1. Principios de uso**
Uso la IA para ampliar mi capacidad de trabajo, no para delegar mi criterio profesional. Soy responsable de todo lo que produzco con asistencia de IA. Mi uso de IA debe ser transparente, verificable y compatible con las expectativas de mis clientes y mi organización.

**2. Información que no comparto con IA**
- Nombres de clientes, contactos o directivos en contextos que no sean comunicaciones ya públicas
- Métricas de negocio, KPIs o datos financieros de clientes, aunque estén anonimizados parcialmente
- Contenido de conversaciones confidenciales (negociaciones, conflictos, decisiones estratégicas)
- Cualquier información que esté protegida por acuerdo de confidencialidad vigente

**3. Información que comparto con condiciones**
- Minutas y reportes: solo después de remover nombres propios, nombres de clientes y datos cuantitativos específicos. Reemplazo por genéricos ("el cliente", "el indicador X").
- Borradores de comunicaciones internas: acepto compartir si no contienen datos de clientes ni decisiones aún no comunicadas.

**4. Proceso de revisión**
Antes de usar cualquier output de IA en mi trabajo aplico los tres tipos de discernimiento:
- *Producto:* ¿La información es factualmente correcta y completa?
- *Proceso:* ¿El razonamiento es sólido o hay saltos lógicos?
- *Desempeño:* ¿Respondió a lo que pedí o derivó en otra dirección?

Toda comunicación externa pasa por al menos una lectura mía completa antes del envío.

**5. Divulgación del uso de IA**
- Comunicaciones internas de rutina (correos, recordatorios): no requiero divulgación.
- Informes y presentaciones para clientes: incluyo nota de pie de página si la IA tuvo rol sustantivo en la redacción o análisis.
- Documentos estratégicos o propuestas comerciales: consulto con mi líder antes de usar IA y documento el nivel de asistencia.

**6. Revisión periódica**
Reviso esta política cada 6 meses o cuando: (a) adopto una nueva herramienta de IA, (b) comienzo a trabajar con un cliente nuevo, (c) ocurre un incidente donde esta política no fue suficientemente clara.

---

## Discernimiento Aplicado

- **Producto:** El documento es operativo y cubre los 6 ejes acordados. Los límites en la sección 2 son específicos y aplicables.
- **Proceso:** La IA identificó correctamente la tensión sobre "información contextual de negocio" antes de redactar — eso mejoró la calidad del resultado final.
- **Desempeño:** Las preguntas exploratorias fueron pertinentes. La IA señaló el dilema de la minuta sin validar automáticamente la acción pasada — cumplió la instrucción de "no validar todo".

**Ajuste aplicado:** La sección 3 ("información que comparto con condiciones") fue propuesta por la IA y no estaba en el plan original. Se adoptó porque resuelve el caso gris de la minuta anonimizada.

## Observaciones para reutilización

- Pedir preguntas exploratorias antes de redactar mejora significativamente la personalización en tareas de Agencia.
- La instrucción "señalá tensiones, no valides todo automáticamente" es clave para obtener valor real de la IA como socio de reflexión.
- La estructura en 6 secciones es transferible a otros contextos profesionales ajustando las categorías de información sensible.
