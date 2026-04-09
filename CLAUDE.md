# CLAUDE.md

Este archivo proporciona orientación a Claude Code (claude.ai/code) cuando trabaja en este repositorio.

## Instrucciones generales

- Responder siempre en **español**, incluyendo cualquier archivo o documento generado.
- Todo contenido nuevo debe ser **sumativo y agnóstico**: agregar conceptos sin referencias a ejemplos particulares del curso de origen.

## Naturaleza del proyecto

Marco educativo basado únicamente en documentación — no hay código ejecutable, sistema de compilación ni paquetes. Todo el contenido son archivos Markdown y PDF en español.

## Qué es este proyecto

El **Marco de Fluencia en IA** entrena a profesionales para colaborar eficazmente con IA a través de cuatro competencias (el "Marco 4D") aplicadas en tres modos de interacción.

### Las 4 Competencias (`Competencias_4D/`)

| Carpeta | Competencia | Núcleo conceptual | Estado |
|---------|-------------|-------------------|--------|
| `01_Delegacion` | Delegación | Decidir qué delegar a la IA y qué retener para el juicio humano. 6 técnicas de prompting. | Completo |
| `02_Descripcion` | Descripción | 3 pilares: Producto / Proceso / Desempeño. Descripción como práctica iterativa. Biblioteca personal. | Completo |
| `03_Discernimiento` | Discernimiento | Evaluar el output de la IA en las mismas 3 dimensiones. Bucle Descripción-Discernimiento. Integración del criterio humano. | Completo |
| `04_Diligencia` | Diligencia | Creación / Transparencia / Implementación. Declaración de diligencia debida. Política de IA personal. | Completo |

### Ceremonias (`Tareas/`)

Las ceremonias son la implementación del framework sobre tareas reales: documentan el procedimiento completo (delegación, descripción, resultado de la IA, discernimiento y ajustes). Se organizan por modo de interacción:

| Carpeta | Modo | Ceremonias disponibles |
|---------|------|------------------------|
| `01_Automatizacion` | Baja autonomía — tareas específicas y verificables | `redaccion_correo.md`, `planificacion_reunion.md` |
| `02_Aumento` | Co-creación iterativa — bucle Descripción-Discernimiento | `proyecto_comunicacion.md`, `proyecto_investigacion.md`, `proyecto_creativo.md`, `proyecto_aprendizaje.md` |
| `03_Agencia` | Alta autonomía — la IA opera con objetivos generales | `politica_ia_personal.md`, `plan_dominio_ia.md` |

## Estructura de archivos por competencia

```
Competencias_4D/0N_<Nombre>/
├── README.md                    # Documentación conceptual (pilares, ceremonias, reflexión crítica)
├── 1.X_<Nombre>_Summary.pdf     # Resumen slide (del curso original)
└── 1.X_<Nombre>_Summary_16x9.pdf
```

> Las carpetas `Ceremonias/` están referenciadas en algunos READMEs como estructura planificada pero no han sido creadas aún.

## Formato de las ceremonias (`Tareas/`)

Cada archivo `nombreTarea.md` sigue esta estructura:
1. Encabezado con modo, tipo de proyecto y 4D prioritarias
2. Contexto del escenario
3. Tabla de decisión de delegación
4. Ronda(s) de interacción: prompt completo con las 3 dimensiones marcadas + respuesta de la IA completada
5. Discernimiento aplicado (producto / proceso / desempeño)
6. Ajustes realizados y resultado final
7. Observaciones para reutilización

## Materiales de referencia (`Docs/`)

| Archivo | Contenido |
|---------|-----------|
| `1.2_AI_Fluency_Summary_16x9.pdf` | Resumen general del marco en formato presentación |
| `1.2_AI_Fluency_Summary_One-Pager.pdf` | Referencia condensada en una página |
| `AI_Fluency_vocabulary_cheat_sheet.pdf` | Glosario de términos |
| `DD1_Handout__Overview_of_Generative_AI.pdf` — | Fundamentos de IA generativa |

## Arquitectura conceptual clave

La matriz 4D × 3 modos documenta cómo cada competencia se aplica de forma distinta según el nivel de autonomía de la interacción. Ver tabla "Síntesis de Aplicación Operativa" en el `README.md` raíz.

**Relación entre Descripción y Discernimiento:** No son competencias secuenciales sino un bucle: Describir → Discernir → Retroalimentar → Ajustar → Iterar. Los ejemplos de `02_Aumento/` ilustran este ciclo con múltiples rondas.

**Responsabilidad final:** Principio transversal que aparece en Discernimiento (el criterio humano es el paso final del bucle) y en Diligencia (la autoría del resultado pertenece al humano). No redundar al agregar contenido nuevo.

## Skill operativa

Se invoca con `/fluencia [tarea]`. Aplica el framework completo (modo → delegación → descripción → ejecución → discernimiento → diligencia) en ~350 tokens de overhead.

Archivos del plugin:
- `.claude-plugin/plugin.json` — metadatos
- `skills/fluencia/SKILL.md` — skill ejecutable
- `skills/fluencia/README.md` — árbol de decisión, manual e instrucciones de instalación
- `.claude/commands/fluencia.md` — versión local para uso directo sin instalar

## Estado del proyecto

Completo. La carpeta `Tareas/` es la sección de ceremonias del framework — no hay directorios pendientes de crear.
