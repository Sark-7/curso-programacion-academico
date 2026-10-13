# Estado actual

**Última actualización:** 2026-10-13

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
- diferencia entre ausencia de resultado mediante `None` y señalización mediante excepciones;
- relación entre `None` y contratos de funciones;
- typing y type hints;
- diferencia entre anotación de tipo y validación en runtime;
- anotaciones de parámetros y retorno;
- `str | None` y `Optional`;
- diferencia entre parámetro opcional y valor que puede ser `None`;
- typing de colecciones: `list`, `dict`, `tuple` y `set`;
- lectura de tipos anidados;
- `tuple[int, ...]`;
- contratos basados en capacidades: `Iterable`, `Sequence`, `MutableSequence` y `Sized`;
- precondiciones;
- postcondiciones;
- invariantes;
- diferencia entre una condición inválida comprobada en un `if` y la precondición positiva que expresa el contrato;
- formulación de postcondiciones fuertes que describen el efecto exacto de una operación;
- invariantes como propiedades que deben mantenerse durante toda la vida válida de un objeto;
- invariantes que relacionan varias propiedades de un mismo objeto;
- derivación de precondiciones a partir de invariantes;
- validación antes de modificar estado;
- riesgo de dejar un objeto en estado parcial o inválido si se modifica antes de validar;
- principio de validar antes de mutar cuando sea posible;
- preservación de invariantes incluso cuando una operación falla;
- responsabilidad del constructor de impedir la creación de objetos en estados inválidos;
- responsabilidad de los métodos de preservar los invariantes establecidos por el objeto;
- diferencia entre contrato específico de un método y contrato global del objeto;
- diseño de operaciones que modifican estado a partir de precondiciones, postcondiciones e invariantes;
- validación explícita de precondiciones mediante excepciones;
- diferencia entre problemas de tipo, problemas de formato de entrada y violaciones de reglas de negocio;
- separación entre conversión de datos externos y validación de reglas del dominio;
- validación en límites externos como formularios, APIs o archivos;
- validación de reglas de negocio dentro de la lógica de dominio;
- criterio de evitar validaciones redundantes cuando una capa anterior ya garantiza una condición, salvo que el contexto justifique una defensa adicional;
- diferencia entre anotación, conversión y validación;
- `isinstance()` como herramienta de comprobación de tipos en runtime;
- particularidad de `bool` como subtipo de `int` y necesidad de tenerlo en cuenta cuando se validan valores numéricos.

Comprensión observada:

- distingue correctamente referencia, objeto, valor y tipo;
- comprende que una reasignación no modifica el tipo del objeto anterior;
- distingue igualdad de valores de igualdad de tipos;
- comprende `type()` frente a `isinstance()`;
- comprende que `None` tiene tipo propio;
- distingue cuándo `None` pertenece al resultado normal de una operación y cuándo una excepción expresa mejor un incumplimiento;
- comprende que los type hints no fuerzan tipos en runtime;
- distingue anotación de tipo, conversión y validación efectiva;
- comprende que un tipo correcto no implica que el valor sea válido para el dominio;
- identifica correctamente precondiciones, postcondiciones e invariantes en operaciones sencillas;
- formula postcondiciones fuertes usando el estado anterior y el estado resultante;
- comprende que una operación fallida no debe dejar el objeto modificado parcialmente;
- comprende que el constructor debe establecer un estado inicial válido;
- deriva precondiciones a partir de invariantes en distintos dominios;
- distingue validaciones de formato o conversión de las reglas propias del dominio;
- identifica correctamente qué validaciones corresponden a una capa externa y cuáles corresponden a la lógica de negocio.

Puntos a reforzar:

- mantener el modelo preciso de que el tipo pertenece al objeto y no al nombre;
- seguir consolidando la diferencia entre anotación, conversión y validación para evitar confusiones de escritura;
- mantener precisión al expresar precondiciones como condiciones válidas, aunque el código compruebe normalmente el caso inválido;
- cuidar los operadores de frontera (`<` frente a `<=`, `>` frente a `>=`) según si el valor límite debe estar permitido;
- seguir practicando la separación de responsabilidades entre límites externos y dominio.

### Próximo punto

**Continuar E01U02 desde validación.**

Punto exacto de reanudación:

Consolidar la diferencia entre:

```python
edad: int                   # anotación
edad = int(texto)           # conversión

if edad < 0 or edad > 130:  # validación de regla de negocio
    raise ValueError