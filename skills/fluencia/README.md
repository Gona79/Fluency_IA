# Skill `/fluencia` — Documentación y Reconstrucción

Skill operativa del Marco de Fluidez en IA para Claude Code. Aplica las 4D competencias sobre cualquier tarea en el modo de interacción correcto.

---

## Estructura en el repositorio

```
Fluency_IA/
├── .claude-plugin/
│   └── plugin.json       ← metadatos del plugin
└── skills/
    └── fluencia/
        ├── SKILL.md      ← skill ejecutable
        └── README.md     ← este archivo
```

---

## Instalación

### Opción A — Desde el repositorio clonado (sesión actual)

```bash
git clone https://github.com/Gona79/Fluency_IA.git
cd Fluency_IA
claude --plugin-dir ./
```

### Opción B — Instalación permanente (global)

```bash
git clone https://github.com/Gona79/Fluency_IA.git
cp -r Fluency_IA/skills/fluencia ~/.claude/skills/fluencia
```

A partir de ese momento `/fluencia` está disponible en cualquier proyecto.

### Opción C — Uso directo (dentro del repo clonado)

La versión local ya está en `.claude/commands/fluencia.md`. Funciona sin ningún paso adicional al abrir Claude Code en la carpeta del repo.

---

## Uso

```
/fluencia [descripción de la tarea]
```

**Ejemplos:**

```
/fluencia redactar el informe mensual de avance para el cliente
/fluencia explorar opciones de arquitectura para el módulo de pagos
/fluencia crear una política de uso de IA para mi equipo
/fluencia traducir este documento al inglés en tono formal
```

---

## Árbol de Decisión: Selección de Modo

El Paso 1 de la skill determina el nivel de autonomía usando este árbol:

```
¿El resultado está completamente definido antes de empezar?
│
├── SÍ → ¿Puede verificarse de inmediato sin criterio experto?
│         │
│         ├── SÍ ──────────────────────────► AUTOMATIZACIÓN
│         │         Tarea acotada, formato conocido,
│         │         output verificable. Control total.
│         │
│         └── NO ──────────────────────────► AUMENTO
│                   El resultado está claro pero
│                   requiere juicio durante el proceso.
│
└── NO → ¿El objetivo es claro aunque el camino sea abierto?
          │
          ├── SÍ → ¿Puedo definir límites y criterios de éxito?
          │         │
          │         ├── SÍ ───────────────► AGENCIA
          │         │         Objetivo general, autonomía
          │         │         guiada, humano decide al final.
          │         │
          │         └── NO ───────────────► AUMENTO
          │                   Iterar hasta clarificar
          │                   el alcance con la IA.
          │
          └── NO ──────────────────────────► Clarificar primero
                    La tarea no está lista para
                    delegarse.
```

**Regla de oro:** ante la duda entre dos modos, elegir el de menor autonomía.

---

## Qué produce la skill

| Paso | Acción | Output |
|------|--------|--------|
| **1. Modo** | Aplica el árbol de decisión | Modo elegido + justificación |
| **2. Delegación** | Verifica que la tarea esté lista | Alerta si algo no está claro |
| **3. Descripción** | Define Producto / Proceso / Desempeño | Las 3 dimensiones antes de ejecutar |
| **4. Ejecución** | Realiza la tarea | El resultado concreto |
| **5. Discernimiento** | Evalúa el output | Puntos que requieren revisión humana |
| **6. Diligencia** | Señala responsabilidades | Privacidad, divulgación, autoría |

---

## Reconstrucción de la skill

Si `SKILL.md` necesita rehacerse, requiere tres componentes:

**1. Frontmatter:**
```yaml
---
description: [bajo 250 caracteres, comenzar con el caso de uso]
argument-hint: [descripción de la tarea]
---
```

**2. Secuencia de pasos:**
```
Modo → Delegación → Descripción (3D) → Ejecución → Discernimiento (3D) → Diligencia
```

**3. Árbol de decisión del Paso 1** — componente más crítico. Sin él la skill no puede seleccionar el modo correcto. Usar el árbol documentado arriba.
