# ADR-0001 — Sistema académico persistente

**Estado:** Aceptado  
**Fecha:** 2026-09-30

---

## Contexto

El CURSO PROGRAMACIÓN necesita conservar de forma estable:

- el currículo maestro;
- el progreso académico;
- las competencias adquiridas;
- las evidencias;
- las evaluaciones;
- el punto exacto de reanudación;
- las decisiones estructurales.

Depender únicamente de la memoria conversacional de ChatGPT introduce demasiado riesgo de:

- pérdida de contexto;
- inconsistencias;
- cambios no trazables;
- confusión entre planificación y progreso;
- dificultad para auditar decisiones antiguas.

---

## Decisión

La fuente de verdad del sistema académico será:

> **Markdown + Git**

El sistema se organizará separando explícitamente:

1. currículo;
2. expediente académico;
3. estado operativo;
4. evaluaciones;
5. decisiones;
6. recursos.

---

## Estructura inicial

```text
curso_programacion_academico/
├── README.md
├── curriculum/
│   ├── CURRICULUM_MAESTRO.md
│   └── CHANGELOG_CURRICULAR.md
├── expediente/
│   ├── COMPETENCIAS.md
│   └── EVIDENCIAS.md
├── estado/
│   └── ESTADO_ACTUAL.md
├── evaluaciones/
│   └── README.md
├── decisiones/
│   └── ADR-0001-sistema-academico.md
└── recursos/
    └── README.md
```

---

## Responsabilidad de mantenimiento compartida

El mantenimiento del sistema académico no depende únicamente del estudiante.

Durante la ejecución del curso, ChatGPT debe identificar explícitamente cuándo un cambio académico requiere actualizar la persistencia externa.

Esto incluye, entre otros:

- apertura o cierre de etapas;
- cambios de nivel en competencias;
- nuevas evidencias relevantes;
- evaluaciones;
- cambios del punto exacto de reanudación;
- modificaciones curriculares;
- nuevas decisiones estructurales.

Cuando sea necesario actualizar el sistema, ChatGPT debe indicar:

- qué archivo o archivos modificar;
- qué información añadir, eliminar o cambiar;
- qué efecto académico tiene el cambio.

El repositorio Markdown + Git continúa siendo la fuente de verdad externa.