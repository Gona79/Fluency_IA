# Tarea: Proyecto de Investigación Asistida

> **Modo:** Aumento  
> **Tipo:** Investigación  
> **4D prioritarias:** Descripción (diálogo iterativo), Discernimiento (validación lógica y semántica), Delegación (separar síntesis de juicio)

## Contexto

Se necesita investigar el impacto de la automatización en los roles de analistas financieros para una presentación interna. El humano aporta el encuadre estratégico y el criterio sectorial; la IA aporta síntesis, estructuración y exploración de ángulos no considerados. El resultado es co-construido a través de un bucle Descripción-Discernimiento.

## Decisión de Delegación

| Tarea | Responsable |
|-------|------------|
| Definir pregunta de investigación y alcance | Humano |
| Síntesis de tendencias generales | IA |
| Identificación de ángulos no evidentes | IA |
| Validación de relevancia sectorial | Humano |
| Curación y estructuración final | Humano + IA |
| Juicio sobre qué incluir en la presentación | Humano |

## Ronda 1 — Exploración inicial

**Prompt:**
> Estoy preparando una presentación interna sobre el impacto de la automatización en el rol del analista financiero en empresas medianas (50-500 empleados).
>
> **Producto:** Un mapa de 4-5 áreas donde la automatización está transformando el trabajo del analista. Para cada área: descripción del cambio, lo que la IA reemplaza y lo que el analista retiene.
>
> **Proceso:** Pensá desde el trabajo diario concreto del analista (reportes, conciliaciones, forecasting, análisis ad hoc), no desde la tecnología. Primero el impacto, luego la herramienta.
>
> **Desempeño:** Formato en tabla. Sé sintético pero preciso. Si algún área es debatible o depende mucho del contexto, marcala con ⚠️.

**Resultado de la IA:**

| Área | Cambio | IA reemplaza | Analista retiene |
|------|--------|-------------|-----------------|
| Reportería periódica | Automatización completa de generación y distribución | Extracción, formateo, envío de reportes estándar | Diseño del reporte, interpretación de anomalías |
| Conciliaciones contables | Alta automatización en matching y detección de diferencias | Procesamiento manual de transacciones repetitivas | Resolución de casos complejos y decisión sobre ajustes |
| Forecasting ⚠️ | Automatización parcial; depende de la variabilidad del negocio | Modelos estadísticos de proyección base | Ajuste por contexto de negocio, eventos no históricos, juicio |
| Análisis ad hoc | La IA acelera el análisis exploratorio de datos | Consultas SQL repetitivas, visualizaciones iniciales | Definición de la pregunta correcta, interpretación estratégica |
| Presentación a dirección | IA genera primeras versiones de slides y narrativas | Armado de decks básicos | Narrativa estratégica, adaptación a audiencia, defensa del análisis |

⚠️ El forecasting varía mucho según industria y estabilidad del negocio. En sectores volátiles (retail estacional, exportaciones), el juicio humano sigue siendo central.

## Discernimiento — Ronda 1

- **Producto:** Las 5 áreas son relevantes y la tabla es clara. El marcador ⚠️ en forecasting es útil y honesto.
- **Proceso:** La IA siguió la instrucción de partir del trabajo concreto, no de la tecnología. El orden de las columnas es lógico.
- **Desempeño:** Sintético y preciso. Sin relleno.

**Ajuste identificado:** El área de "Presentación a dirección" es correcta pero puede generar resistencia en la audiencia (analistas que sienten que la IA "les hace el trabajo"). Pedir a la IA que reformule el framing.

---

## Ronda 2 — Refinamiento de un área sensible

**Prompt:**
> El área de "Presentación a dirección" puede generar resistencia. Reformulá esa fila poniendo el foco en cómo la IA libera tiempo para que el analista dedique más a la narrativa estratégica, en lugar de enfatizar lo que reemplaza. Mismo formato.

**Resultado ajustado:**

| Área | Cambio | IA libera al analista de... | Analista potencia... |
|------|--------|----------------------------|---------------------|
| Comunicación ejecutiva | La IA genera versiones iniciales de slides y resúmenes | Armado mecánico de decks, formateo de gráficos estándar | Narrativa estratégica, adaptación al interlocutor específico, defensa del análisis con contexto |

## Resultado Final

La tabla de la Ronda 1 se adoptó completa, con la reformulación de la fila de "Comunicación ejecutiva" de la Ronda 2. El framing del cambio pasó de "reemplazo" a "liberación de capacidad", más apropiado para la audiencia interna.

## Observaciones para reutilización

- El bucle D-D en investigación típicamente requiere al menos 2 rondas: exploración y refinamiento.
- La instrucción "pensá desde el trabajo concreto, no desde la tecnología" es transferible a cualquier análisis de impacto sectorial.
- Marcar áreas debatibles con un indicador visual (⚠️) es una buena práctica para que el humano sepa dónde profundizar.
