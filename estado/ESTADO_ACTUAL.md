# Estado actual

**Última actualización:** 2026-10-08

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

Etapa 1 → Unidad 2: tipos y contratos (`E01U02`).

### Unidad anterior

**E01U01 — Modelo de ejecución, estado y referencias: CERRADA.**

Se trabajaron:

- variables y referencias a objetos;
- mutabilidad y reasignación;
- identidad vs igualdad;
- shallow copy;
- paso de argumentos;
- mutables e inmutables;
- comportamiento de `+=`;
- tuplas con objetos mutables;
- scope y LEGB;
- `global` y `nonlocal`;
- call stack y frames de ejecución;
- llamadas anidadas;
- parámetros y valores de retorno;
- recursión básica y desenrollado de la pila;
- efectos secundarios;
- mutación de argumentos frente a reasignación local;
- estado local y global;
- dependencias explícitas e implícitas;
- estado compartido;
- funciones puras;
- excepciones y propagación por el call stack;
- `try`, `except`, `else` y `finally`;
- `raise`;
- relanzado;
- captura en el nivel adecuado;
- transformación de errores;
- continuación del flujo tras una excepción manejada;
- gestión de recursos;
- `open` / `close`;
- liberación de recursos mediante `finally`;
- `with`;
- context managers.

### Unidad actual

**E01U02 — Tipos y contratos: EN CURSO.**

Bloques trabajados:

- modelo de tipos en Python;
- el tipo pertenece al objeto y no al nombre/variable;
- tipado dinámico;
- tipos fundamentales: `int`, `float`, `bool`, `str` y `NoneType`;
- diferencia entre igualdad de valores y tipo;
- diferencia conceptual entre `type()` e `isinstance()`;
- relación particular entre `bool` e `int`;
- `None` como objeto y como posible resultado normal;
- diferencia inicial entre ausencia de resultado mediante `None` y señalización mediante excepciones;
- introducción conceptual a la relación entre `None` y contratos de funciones.
- typing y type hints;
- diferencia entre anotación de tipo y validación en runtime;
- anotaciones de parámetros y retorno;
- `str | None` y `Optional`;
- diferencia entre parámetro opcional y valor que puede ser `None`;
- typing de colecciones: `list`, `dict`, `tuple` y `set`;
- lectura de tipos anidados;
- `tuple[int, ...]`;
- contratos basados en capacidades: `Iterable`, `Sequence`, `MutableSequence` y `Sized`;
- introducción a precondiciones;
- introducción a postcondiciones;
- introducción a invariantes.

Comprensión observada:

- distingue correctamente referencia, objeto, valor y tipo;
- comprende que una reasignación no modifica el tipo del objeto anterior;
- distingue igualdad de valores de igualdad de tipos;
- comprende a nivel inicial `type()` frente a `isinstance()`;
- comprende que `None` tiene tipo propio;
- empieza a distinguir cuándo `None` pertenece al resultado normal de una operación y cuándo una excepción expresa mejor un incumplimiento.

Punto a reforzar:

- evitar expresar que una variable «tiene» o «cambia de» tipo; mantener el modelo preciso de nombre que referencia objetos tipados;
- consolidar el criterio para decidir entre `None` y excepciones según el contrato de la operación.

### Próximo punto

**Continuar con validación explícita de precondiciones en runtime y conectar validación, postcondiciones e invariantes con funciones reales.**

Punto exacto de reanudación:

Analizar esta función:

```python
def retirar(saldo: float, cantidad: float) -> float:
    if cantidad <= 0:
        raise ValueError("La cantidad debe ser positiva")

    if cantidad > saldo:
        raise ValueError("Saldo insuficiente")

    return saldo - cantidad