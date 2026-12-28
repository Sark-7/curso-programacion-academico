# Histórico de estado

Archivo de consulta. **No se lee al empezar un chat**; solo se abre si hace falta recuperar el detalle de una unidad cerrada.

Contiene el contenido íntegro de `ESTADO_ACTUAL.md` hasta el 2026-11-13, antes de condensarlo en una página. Las unidades nuevas se añaden al final, al cerrarlas.

---


**Última actualización:** 2026-11-13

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

Etapa 1 → Unidad 6: algoritmos fundamentales (`E01U06`), pendiente de iniciar. E01U05 está cerrada.

### Cierre de E01U01 — Modelo de ejecución, estado y referencias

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

### Cierre de E01U02 — Tipos y contratos

**E01U02 — Tipos y contratos: CERRADA.**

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
- validación estructural, validación de tipo y validación de reglas de negocio;
- normalización de datos y diferencia frente a conversión y validación;
- orden razonable de tratamiento de entrada: estructura, conversión/tipo, normalización cuando proceda y reglas de negocio;
- criterio de no "corregir" silenciosamente valores inválidos cuando eso cambia su significado;
- uso conceptual de `TypeError` para tipos incompatibles y `ValueError` para valores inválidos;
- principio de *fail fast*;
- uso de *guard clauses* para cortar pronto casos inválidos y simplificar el flujo válido;
- diferencia entre contrato declarado/documentado y contrato realmente comprobado en runtime;
- diferencia entre `isinstance()` y `type(x) is ...` cuando importa aceptar familias de tipos o exigir el tipo exacto;
- coherencia entre firma, documentación y comportamiento efectivo de una función.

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
- distingue normalización, conversión, validación estructural, validación de tipo y validación de negocio;
- comprende el uso de *guard clauses* y *fail fast*;
- comprende que documentar o anotar un contrato no implica hacerlo cumplir en runtime;
- distingue `TypeError` y `ValueError` a nivel conceptual;
- comprende la necesidad de mantener coherentes firma, documentación y comportamiento real.

Puntos a reforzar:

- mantener el modelo preciso de que el tipo pertenece al objeto y no al nombre;
- seguir consolidando la diferencia entre anotación, conversión y validación para evitar confusiones de escritura;
- mantener precisión al expresar precondiciones como condiciones válidas, aunque el código compruebe normalmente el caso inválido;
- cuidar los operadores de frontera (`<` frente a `<=`, `>` frente a `>=`) según si el valor límite debe estar permitido;
- seguir practicando la separación de responsabilidades entre límites externos y dominio.

### Cierre de E01U03 — Funciones y descomposición

**Estado: CERRADA — 2026-11-11.**

Se evaluó un caso integrado de compra (validación, cálculo, persistencia, PDF, correo y logs) y se distinguió entre implementar operaciones y coordinarlas. El estudiante identificó que una función de orquestación puede delegar también la validación y los cálculos, y justificó la extracción de una regla compartida `calcular_total()`.

En un fallo de correo posterior a la confirmación de una compra, distinguió correctamente el éxito del proceso de negocio del fallo de notificación; atribuyó al orquestador las decisiones del flujo y a la operación de correo los detalles de envío.

Evaluación final autónoma: diseñó `registro_usuario()` como orquestadora y funciones para comprobar email, generar hash, guardar usuario y enviar bienvenida. Justificó la posible separación de validación de formato y consulta de existencia del email, así como el orden de comprobación para evitar consultas innecesarias. Se corrigió el matiz de que la decisión de separar no depende solamente del tamaño del proyecto, sino de responsabilidades, dependencias y claridad.

**Conclusión:** comprensión suficiente y criterio de diseño demostrado; no procede prolongar la unidad con ejercicios redundantes. No se registra evidencia de implementación nueva, porque la evaluación fue conceptual.

### Cierre de E01U04 — Estructuras de datos

**Estado: CERRADA — 2026-11-13.**

Contenidos trabajados:

- listas: orden, acceso indexado, mutación, inserción y eliminación, referencias y copia superficial;
- tuplas: inmutabilidad y combinación con listas;
- conjuntos: unicidad, pertenencia, unión, intersección, diferencia y subconjuntos;
- diccionarios: consulta por clave, actualización, `get()`, `items()` y criterios de elección;
- pilas LIFO con `list` y colas FIFO con `collections.deque`;
- listas enlazadas simples: nodos, referencias, recorrido e inserción/eliminación conceptual;
- árboles: jerarquía y recorridos DFS/BFS;
- grafos: conexiones dirigidas/no dirigidas, listas de adyacencia y caminos mínimos en grafos sin pesos.

Práctica integradora: diseñó un gestor de tareas con `dict` para consulta por ID y dos `deque` para atender primero la prioridad alta y conservar FIFO dentro de cada prioridad. Implementó `registrar_tarea()` y `atender_tarea()`, corrigió errores puntuales con retroalimentación y comprobó mediante ejecución el orden 102 → 103 → 101, dejando vacías todas las estructuras.

**Comprensión observada:** selecciona y combina estructuras según las operaciones necesarias; reconoce costes básicos de accesos y desplazamientos; utiliza LIFO/FIFO; razona sobre enlaces entre nodos y sobre recorridos y conexiones elementales.

**Límites y refuerzo futuro:** práctica acompañada, no evaluación cerrada sin IA; árboles y grafos a nivel introductorio; profundizar en análisis sistemático de complejidad, costes y justificación técnica en E01U05. Evidencia asociada: `expediente/EVIDENCIAS.md`, E-013. El código de la práctica se ejecutó fuera del repositorio y no se archivó como ejercicio independiente.

**Conclusión:** objetivos esenciales de E01U04 suficientemente consolidados; no procede añadir ejercicios redundantes. El currículo maestro no requiere cambios.

### Cierre de E01U05 — Complejidad algorítmica

**Estado: CERRADA — 2026-11-13.**

Contenidos trabajados: costes temporal y espacial; O(1), O(log n), O(n), O(n log n), O(n²) y O(nm); mejor y peor caso; operaciones de listas, sets y diccionarios; costes ocultos; deduplicación; búsqueda binaria y necesidad de orden previo; combinaciones de bucles y trabajo interno variable; comparación de algoritmos con restricciones de memoria.

Práctica significativa: diseñó y depuró una ordenación por inserción *in-place* con índices, inicialmente con `pop`/`insert`, y la mejoró con intercambios adyacentes O(1) y salida anticipada. Justificó la mejora del peor caso temporal de O(n³) en su variante original a O(n²), espacio O(1).

Evaluación integradora conversacional de tres ejercicios: (1) agregación por diccionario y listas, tiempo esperado O(n), espacio O(n); (2) extracción de posiciones pares y ordenación, O(n log n) temporal y O(n) espacial; (3) coincidencias entre listas de tamaños n y m, planteamiento original O(nm) temporal y O(n) espacial, optimización mediante set. En el tercero omitió inicialmente O(m) de construcción del set y el espacio O(m) correspondiente, y después comprendió la diferencia entre tamaños independientes y constantes. Se corrigieron también interpretaciones apresuradas de bucles anidados y distinciones entre costes promedio y peor caso.

**Comprensión observada:** análisis razonado de crecimiento, selección de estructuras, trade-offs tiempo/memoria, deduplicación preservando orden, corrección de código y transferencia de conceptos a situaciones nuevas. **Límite:** evaluación dialogada con retroalimentación, no examen independiente sin IA ni certificación de dominio formal completo. Mantener refuerzo espaciado de costes de operaciones internas y de entradas con dimensiones independientes.

**Evidencia asociada:** `expediente/EVIDENCIAS.md`, E-014. **Conclusión:** objetivos esenciales alcanzados, sin necesidad de prolongar la unidad; currículo maestro sin cambios.

### Sesión E01U06 — Algoritmos fundamentales (2026-12-21 a 2026-12-24)

**Estado: EN CURSO.**

Trabajado con soluciones propias:

- diagnóstico aplicado de tres problemas: acumulación y filtrado (`kilos_de`, O(n)), búsqueda binaria y su coste (unas 20 comparaciones con 1.000.000 de elementos) e intersección de dos listas con y sin `set` (O(n·m) frente a O(n+m));
- búsqueda binaria implementada y corregida: detectó él mismo el bucle infinito y el falso negativo en los extremos, y fijó el invariante "posiciones aún candidatas";
- ejercicios de refuerzo: primer repetido (O(n), `set` creado dentro de la función) y segundo mayor distinto sin ordenar (arranque con `None`, `is None`);
- ordenación: reinventó la inserción desde cero y analizó su coste según el orden de entrada; escribió la mezcla de dos listas ordenadas (O(n+m), dos punteros) y un merge sort recursivo (O(n log n), memoria O(n), profundidad O(log n));
- recursión: suma recursiva, límite de pila (`RecursionError`) y regla de profundidad logarítmica frente a lineal;
- recorridos: anchura y profundidad en árboles con cola y pila (apuntar hijos al revés con `reversed`), anchura en grafo con conjunto de vistos y distancias desde un origen;
- práctica integradora con pesadas: totales por producto, producto con más kilos con empates y ranking con `sorted(..., key=..., reverse=True)`; coste `O(n + k log k)` con entradas independientes.

**Observaciones:** errores recurrentes de precisión (precedencia, `0` como vacío, tipos compuestos, nombres); se bloquea cuando se juntan varios conceptos nuevos, y funciona mejor con traza a mano antes del código. La inserción ya constaba en E-014: esta vez la redescubrió sin ayuda.

**Límites:** práctica acompañada, no evaluación cerrada sin IA. Pendiente de la unidad: selección, quicksort, estabilidad, comprensiones y generadores, "Reconocer qué necesitas" y mini-examen cerrado.

### Sesión E01U06 — repaso y mini-examen cerrado parcial (2026-12-26 a 2026-12-27)

**Estado: EN CURSO.**

Trabajado con soluciones propias: selección, estabilidad (selección no estable, inserción y su merge sort sí gracias a `<` en la mezcla), quicksort y el efecto del pivote, comprensiones y generadores, y los cuatro patrones de "Reconocer qué necesitas".

**Mini-examen cerrado parcial (E-015):** cuatro ejercicios sin libro ni pistas. Código correcto en `primero_mayor_o_igual` y `top_3_gasto`; `mas_frecuente` correcto tras corregir un fallo detectado en una traza; `alcanzables` en blanco. Los costes de tiempo de los tres entregados fueron incorrectos (O(n·k), O(n log n) y O(n·k) en lugar de O(n), O(log n) y O(n + k log k)).

**Conclusión:** comprensión sólida de búsqueda, ordenación, recursión y recorridos; carencia concreta en costes en frío y en la escritura de grafos sin apoyo. La unidad no se cierra. Ruta de salida en `ESTADO_ACTUAL.md`.

### Cierre de E01U06 (2026-12-28)

**Estado: CERRADA.**

Paso previo al cierre: repaso de costes con una tabla corta de referencia (dict y set O(1) de media, búsqueda binaria O(log n), slicing copia). El fallo de E-015 se debió a leer dos bucles seguidos como anidados, no a un hueco conceptual; hábito acordado: mirar la sangría. Después escribió `alcanzables` con `deque` y conjunto de vistos, corrigió por sí mismo `deque(origen)` (un `str` se itera por letras) y propuso proteger los nodos sin entrada con `.get(nodo, [])`.

**Segundo mini-examen cerrado (E-016):** sin libro ni pistas, con Python permitido. `distancia` (anchura con distancias) y `ultimo_menor_o_igual` (búsqueda binaria con repetidos) correctos; costes de tiempo y memoria bien en los tres ejercicios, con una cota de memoria válida pero no ajustada en el primero (O(n) frente a O(k)). Un caso límite declarado (origen igual a destino con nodo sin entrada) falló hasta ejecutarlo y lo corrigió él solo.

**Criterio de cierre cumplido:** costes correctos, grafo sin pistas y código correcto con una corrección propia. No es evaluación independiente sin IA. Niveles de competencias sin cambios.

**Criterio de ritmo acordado:** ponderar importancia frente a tiempo; lo que se pule con la práctica se anota como deuda y no se persigue desde la teoría.

### Próximo punto

**E01U07 — Resolución sistemática de problemas: EN CURSO.** Tema 1.7 del libro (siete pasos: comprender, modelar, elegir estructuras, invariantes, implementar, verificar, analizar coste). Empezar por los pasos 1 a 3 con un enunciado nuevo: ejemplos y casos límite por escrito antes de programar. Un concepto nuevo por paso, traza a mano antes del código.
