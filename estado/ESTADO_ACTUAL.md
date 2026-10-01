# Estado actual

**Última actualización:** 2026-09-30

---

## Etapa actual

**Etapa 1 — Fundamentos de programación y Computer Science**

**Estado:** EN CURSO

---

## Etapa anterior

**Etapa 0 — Diagnóstico y Rebase**

**Estado:** COMPLETADA

---

## Estado estructural

El currículo maestro v1.0 está definido.

El sistema académico persistente v1.0 está inicializado mediante:

- Markdown;
- Git;
- expediente por competencias;
- registro de evidencias;
- estado operativo separado;
- evaluaciones independientes;
- registro de decisiones estructurales.

La fuente de verdad externa del curso es el repositorio académico.

---

## Documentos inicializados

- `README.md`
- `curriculum/CURRICULUM_MAESTRO.md`
- `curriculum/CHANGELOG_CURRICULAR.md`
- `expediente/COMPETENCIAS.md`
- `expediente/EVIDENCIAS.md`
- `estado/ESTADO_ACTUAL.md`
- `evaluaciones/README.md`
- `decisiones/ADR-0001-sistema-academico.md`
- `recursos/README.md`

---

## Línea base relevante

### Fortalezas actuales

- lógica;
- debugging;
- lectura causal de código;
- descomposición básica;
- intuición algorítmica;
- experiencia práctica previa con APIs y SQLite.

### Áreas que requieren consolidación

- typing;
- testing sistemático;
- complejidad algorítmica;
- invariantes;
- diseño formal;
- estructuras de datos;
- SQL;
- modelado relacional;
- HTTP;
- diseño de APIs;
- Git;
- terminal;
- sistemas;
- producción;
- autonomía técnica.

---

## Criterio de ejecución

La Etapa 1 seguirá el currículo maestro sin rediseñarlo continuamente.

La velocidad será adaptativa:

> el mapa no cambia; la velocidad sí.

Los contenidos familiares podrán recorrerse más rápido si existe evidencia suficiente.

Los contenidos débiles se trabajarán con mayor profundidad.

---

## Punto exacto de reanudación

Etapa 1 → Unidad 1: modelo de ejecución, estado y referencias.

Bloques ya trabajados:

- referencias a objetos;
- mutabilidad y reasignación;
- identidad vs igualdad;
- shallow copy;
- paso de argumentos;
- objetos mutables e inmutables;
- comportamiento de `+=`;
- tuplas con objetos mutables;
- scope;
- LEGB;
- `global`;
- `nonlocal`;
- call stack;
- frames de ejecución;
- llamadas anidadas;
- parámetros y valores de retorno;
- recursión básica y desenrollado de la pila;
- efectos secundarios;
- mutación de argumentos frente a reasignación local;
- introducción a funciones puras.
- estado local vs estado global;
- dependencias explícitas e implícitas;
- estado compartido;
- funciones puras;
- cambio de estado mediante reasignación;
- excepciones y propagación por el call stack;
- `try`, `except`, `else` y `finally`;
- `raise` y relanzado de excepciones.
- captura de excepciones en el nivel adecuado;
- manejo de excepciones en capas superiores;
- propagación tras no capturar;
- relanzado con `raise`;
- transformación de errores para añadir contexto;
- continuación del flujo tras una excepción manejada.

Próximo punto:

**Distinguir entre manejar, transformar y relanzar excepciones, y cerrar el bloque de excepciones antes de pasar a gestión de recursos.**