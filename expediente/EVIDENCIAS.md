# Registro de evidencias

**Última actualización:** 2026-11-13  
**Estado:** línea base inicial tras Etapa 0

Este archivo registra evidencias concretas utilizadas para justificar el expediente académico.

No debe convertirse en un diario de sesiones.

Solo se añaden evidencias cuando aportan información relevante sobre una o varias competencias.

---

# E-001 — Diagnóstico 1: producción desde cero

**Fecha:** 2026-09  
**Competencias relacionadas:** C1, C3, C4

## Contexto

Evaluación orientada a comprobar capacidad para comenzar desde una hoja en blanco y construir lógica funcional sin depender de una solución proporcionada.

## Evidencia observada

- Buena capacidad para iniciar una solución desde cero.
- Buena descomposición básica del problema.
- Capacidad para producir lógica funcional.
- Comprensión suficiente del flujo general del programa.

## Carencias detectadas

- Algunos fallos de consistencia.
- Invariantes no siempre identificados explícitamente.
- Verificación todavía poco sistemática.
- Typing débil.

## Impacto académico

Apoya:

- C1 en nivel 3.
- C3 en nivel 2.
- Necesidad de reforzar contratos, invariantes y typing en Etapa 1.

---

# E-002 — Diagnóstico 2: lectura y debugging

**Fecha:** 2026-09  
**Competencias relacionadas:** C1, C4

## Contexto

Evaluación centrada en lectura causal de código existente, identificación de errores y comprensión de mutabilidad y efectos de estado.

## Evidencia observada

- Buena capacidad para seguir el flujo del código.
- Identificación correcta de bugs.
- Capacidad para corregir errores.
- Comprensión de mutabilidad.
- Comprensión de efectos producidos por estado compartido.

## Carencias detectadas

- Falta mejorar el diseño sistemático de tests de regresión.
- Falta formalizar un proceso de debugging reproducible.

## Impacto académico

Apoya:

- C1 en nivel 3.
- C4 en nivel 2 con fortaleza específica en debugging.

---

# E-003 — Diagnóstico 3: agregación de eventos

**Fecha:** 2026-09-28  
**Competencias relacionadas:** C1, C2

## Contexto

Problema algorítmico de procesamiento y agregación de datos.

## Evidencia observada

- Buena intuición para transformar datos.
- Capacidad para dividir el problema en operaciones comprensibles.
- Uso funcional de estructuras de datos básicas.

## Carencias detectadas

- Falta justificar explícitamente la elección de estructura según las operaciones necesarias.
- Falta analizar sistemáticamente el coste de la solución.

## Impacto académico

Refuerza la necesidad de formalizar estructuras de datos y complejidad en Etapa 1.

---

# E-004 — Diagnóstico 3: deduplicación preservando orden

**Fecha:** 2026-09-28  
**Competencias relacionadas:** C1, C2

## Contexto

Problema orientado a eliminar duplicados manteniendo el orden de aparición.

## Evidencia observada

- Capacidad para razonar sobre requisitos simultáneos.
- Comprensión práctica del uso combinado de estructuras.
- Buena intuición respecto a pertenencia y orden.

## Carencias detectadas

- Falta formalizar por qué ciertas estructuras ofrecen mejor coste que otras.
- Falta expresar el análisis en términos de complejidad temporal y espacial.

## Impacto académico

Apoya C2 en nivel 2.

---

# E-005 — Diagnóstico 3: búsqueda en lista ordenada

**Fecha:** 2026-09-28  
**Competencias relacionadas:** C1, C2

## Contexto

Problema de búsqueda sobre una colección ordenada.

## Evidencia observada

- Deducción autónoma de la estrategia fundamental de búsqueda binaria.
- Comprensión de la idea de descartar aproximadamente la mitad del espacio de búsqueda.
- Buena intuición algorítmica sin depender de memorización previa.

## Carencias detectadas

- La búsqueda binaria no había sido estudiada formalmente.
- Falta conectar la estrategia con O(log n).
- Falta trabajar invariantes del algoritmo.
- Falta mayor precisión al analizar costes.

## Impacto académico

Es una evidencia importante de potencial en razonamiento algorítmico.

No justifica todavía C2 nivel 3 porque falta formalización y transferencia sistemática.

---

# E-006 — Diagnóstico 4 parcial: diseño y responsabilidades

**Fecha:** 2026-09-30  
**Competencias relacionadas:** C3, C4

## Contexto

Análisis de una función de registro de pedidos que mezclaba validación, cálculo, creación de datos, estado global y presentación.

## Evidencia observada

El estudiante identificó correctamente responsabilidades como:

- validación del cliente;
- validación de productos;
- cálculo del total;
- aplicación de descuento;
- creación del pedido;
- modificación de la colección de pedidos;
- salida por consola.

Ante crecimiento de la aplicación, identificó la conveniencia de separar:

- validaciones;
- generación del pedido;
- presentación.

Tras aclarar el escenario de base de datos y email, reconoció correctamente que persistencia y notificación deberían separarse en responsabilidades distintas.

## Carencias detectadas

- La separación de responsabilidades todavía aparece más como intuición que como marco formal.
- Testing mostró una carencia clara de criterio para seleccionar comportamientos relevantes.
- Tendencia a asociar inicialmente testing con probar líneas individuales.

## Impacto académico

Apoya C3 en nivel 2.

Refuerza la decisión de reconstruir testing desde fundamentos dentro de Etapa 2.

---

# E-007 — Experiencia previa: FastAPI + SQLite

**Fecha:** 2026-07  
**Competencias relacionadas:** C5, C6, C9

## Contexto

Proyecto con API y persistencia SQLite.

## Evidencia observada

Se implementaron operaciones CRUD persistentes:

- GET de colección;
- GET por identificador;
- POST;
- PUT;
- DELETE.

También se trabajó con:

- SQLite;
- commits;
- conversión entre filas y objetos;
- validación;
- errores HTTP;
- Pydantic;
- separación entre acceso a datos y endpoints.

## Carencias detectadas

- El proyecto demuestra experiencia funcional, no dominio formal de bases de datos.
- Falta mayor profundidad en SQL, modelado relacional y transacciones.
- Falta separar claramente conocimiento de FastAPI de fundamentos generales de backend.

## Impacto académico

Apoya:

- C5 nivel 2.
- C6 nivel 2.
- C9 nivel 2.

---

# E-008 — Experiencia previa: comunicación frontend–API

**Fecha:** 2026-08-04  
**Competencias relacionadas:** C6, C9

## Contexto

Miniaplicación con FastAPI, HTML y JavaScript.

## Evidencia observada

Comprensión funcional de:

- GET;
- POST;
- JSON;
- `fetch()`;
- Promise;
- `async/await`;
- `Response`;
- `respuesta.ok`;
- `respuesta.status`;
- `respuesta.json()`;
- `JSON.stringify()`;
- DOM;
- Pydantic;
- errores 404;
- errores 422;
- errores de conexión.

También se distinguió correctamente entre:

- objeto JavaScript;
- texto JSON;
- diccionario Python;
- modelo Pydantic.

## Carencias detectadas

- HTTP todavía necesita formalización conceptual.
- Falta profundizar en diseño de APIs y contratos.
- La experiencia frontend es suficiente como base, pero no constituye dominio.

## Impacto académico

Apoya C6 nivel 2.

---

# E-009 — Experiencia previa: repositorios y persistencia desacoplada

**Fecha:** 2026-07-30  
**Competencias relacionadas:** C3, C5

## Contexto

Proyecto de clínica con contrato abstracto para repositorios y dos implementaciones: memoria y SQLite.

## Evidencia observada

Se trabajó con:

- abstracción de repositorios;
- implementación en memoria;
- implementación SQLite;
- casos de uso dependientes de contrato;
- persistencia;
- actualización;
- eliminación;
- reconstrucción de entidades desde filas;
- validación manual de persistencia tras reinicio.

Se comprendió la dirección de dependencias:

- composición en el punto de entrada;
- casos de uso dependientes de una abstracción;
- infraestructura concreta fuera del núcleo de aplicación.

## Carencias detectadas

- Falta consolidar cuándo estas abstracciones son necesarias y cuándo serían sobreingeniería.
- Falta mayor formalización de dependency inversion y diseño modular.

## Impacto académico

Apoya:

- C3 nivel 2.
- C5 nivel 2.

---

# E-010 — Experiencia previa: hashing y autenticación inicial

**Fecha:** 2026-08  
**Competencias relacionadas:** C6

## Contexto

Inicio de trabajo con identidad, usuarios y almacenamiento seguro de contraseñas.

## Evidencia observada

Se trabajó con:

- entidad Usuario;
- email;
- password hash;
- roles;
- repositorio de usuarios;
- búsqueda por email;
- hashing con Argon2 mediante `pwdlib`.

Se comprendió que la contraseña original no debe persistirse.

## Carencias detectadas

- Autenticación todavía incompleta.
- Autorización pendiente de consolidación.
- Seguridad web general todavía en fase inicial.

## Impacto académico

No aumenta C6 por sí sola, pero demuestra una base práctica útil para Etapa 4.

---

# E-011 — Experiencia previa: herramientas de datos con pandas

**Fecha:** 2026-07  
**Competencias relacionadas:** C1, C5, C9

## Contexto

Desarrollo de pequeñas herramientas de análisis de CSV y Excel.

## Evidencia observada

Se trabajó con:

- lectura de CSV;
- lectura de Excel;
- pandas;
- análisis de vacíos;
- duplicados;
- generación de reportes;
- JSON;
- CSV;
- separación entre lógica reutilizable y orquestación;
- manejo de errores;
- README;
- Git.

## Carencias detectadas

- Este trabajo no sustituye formación formal en datos relacionales.
- Pandas se considera una herramienta complementaria, no una especialización principal.

## Impacto académico

Apoya experiencia general de construcción y entrega de pequeñas herramientas.

---

# E-012 — Decisión de cierre del diagnóstico

**Fecha:** 2026-09-30  
**Competencias relacionadas:** todas

## Contexto

Se decidió no continuar midiendo exhaustivamente SQL, HTTP, Git, terminal, documentación y otras áreas dentro de la Etapa 0.

## Decisión

Se asume explícitamente que existen carencias relevantes en:

- testing;
- APIs;
- bases de datos;
- typing;
- complejidad;
- invariantes;
- sistemas;
- producción;
- autonomía profesional.

El estudiante dispone de nociones y experiencia previa en varias de estas áreas, pero no se considerarán dominadas.

## Consecuencia académica

El nuevo currículo deberá:

- avanzar más rápido cuando exista evidencia de familiaridad real;
- profundizar cuando aparezcan lagunas;
- no asumir dominio por exposición previa;
- detectar y corregir carencias durante la ejecución normal del programa.

Esta decisión cierra formalmente la Etapa 0.

---

# E-013 — E01U04: aplicación integrada de estructuras de datos

**Fecha:** 2026-11-13  
**Competencias relacionadas:** C1, C2, C3, C4

## Contexto

Práctica integradora guiada al cierre de E01U04: diseño e implementación en Python de un gestor de tareas con identificadores únicos, prioridades alta/baja y atención FIFO dentro de cada prioridad. Se trabajó en conversación con retroalimentación y una prueba ejecutada por el estudiante fuera del repositorio académico; no fue una evaluación cerrada sin ayuda.

## Evidencia observada

- Tras revisar los requisitos, eligió un diccionario para recuperar tareas por identificador y dos colas `deque` para el orden de atención por prioridad.
- Propuso atender primero las tareas de prioridad alta y preservar FIFO dentro de cada prioridad; decidió almacenar solo identificadores en las colas, evitando duplicar los datos completos.
- Implementó `registrar_tarea()` con rechazo de identificadores duplicados y prioridades inválidas, y `atender_tarea()` para extraer de la cola adecuada, eliminar del diccionario y devolver los datos de la tarea.
- Tras correcciones, predijo el orden 102 → 103 → 101 y aportó resultados de ejecución coincidentes, con diccionario y colas vacíos al terminar.
- En la unidad, justificó la elección de listas, tuplas, sets y diccionarios según operaciones; aplicó LIFO/FIFO; explicó referencias de listas enlazadas y resolvió ejercicios introductorios de árboles, grafos dirigidos y caminos mínimos.

## Carencias detectadas

- La elección inicial de lista de diccionarios no aprovechaba la búsqueda por ID; ajustó el diseño tras preguntar por el requisito de acceso directo.
- En la primera implementación utilizó `is` para comparar cadenas y omitió el registro en el diccionario. Ambos problemas se corrigieron con retroalimentación.
- En `atender_tarea()` utilizó inicialmente `tareas.pop("tarea_id")` en lugar de la variable sin comillas; se corrigió antes de la prueba.
- El conocimiento de árboles y grafos es introductorio; la práctica no demuestra todavía autonomía completa en diseño algorítmico ni análisis sistemático de complejidad.
- La ejecución se verificó mediante resultados proporcionados por el estudiante, sin código incorporado al repositorio.

## Impacto académico

Apoya el cierre de E01U04 por comprensión y aplicación funcional de estructuras de datos, con un grado de autonomía parcial y retroalimentación explícita. Aporta evidencia a C1, C2 y C3 y de corrección de errores a C4; no implica por sí sola promoción de nivel competencial. El estudio formal de costes queda para E01U05.

---

# E-014 — E01U05: análisis de complejidad y optimización

**Fecha:** 2026-11-13  
**Competencias relacionadas:** C1, C2, C4

## Contexto

Unidad de complejidad algorítmica evaluada mediante diálogo técnico, resolución de ejercicios nuevos y refactorización de un algoritmo de ordenación. No fue una evaluación completamente cerrada sin IA.

## Evidencia observada

- Reconoció y justificó costes temporales O(1), O(log n), O(n), O(n log n), O(n²) y O(nm) y espacios O(1)/O(n), distinguiendo el tamaño de distintas entradas.
- Analizó búsquedas, bucles consecutivos y anidados y costes de operaciones internas; comprendió el coste acumulado de bucles cuyo trabajo interior crece o decrece.
- Utilizó un `set` junto a una lista para deduplicar preservando orden, corrigió autónomamente un error de registro en el conjunto y justificó complejidad esperada O(n).
- Diseñó una variante de inserción in-place para ordenar listas, corrigió problemas de índices y terminación, sustituyó `pop`/`insert` por intercambios adyacentes O(1) y añadió corte anticipado; identificó costes y restricciones de memoria.
- En evaluación integradora: acertó O(n) tiempo y espacio para agregación con diccionario/listas; O(n log n) temporal y O(n) espacial para filtrado y ordenación; y O(nm) temporal, O(n) espacial para búsqueda de coincidencias entre dos listas. Propuso convertir la lista de bloqueados en set para acelerar consultas conservando orden y repeticiones del resultado.

## Carencias o matices detectados

- En un ejercicio con `range(i)` variable dedujo inicialmente la complejidad por el bucle exterior sin sumar el trabajo interior; corrigió el análisis tras recorrido guiado.
- En la evaluación de coincidencias, inicialmente llamó O(n) al tiempo de la versión optimizada sin incluir O(m) de construcción del set y no contabilizó de entrada su memoria auxiliar O(m); asimiló O(n+m) y el caso de m fijo.
- Requiere seguir distinguiendo el coste promedio de hashing del peor caso patológico; análisis matemático formal y condiciones de amortización todavía introductorios.
- La evidencia combina razonamiento autónomo y corrección con asistencia; no implica autonomía total en algoritmos desconocidos.

## Impacto académico

Justifica el cierre de E01U05 por comprensión suficiente y transferible a problemas habituales, con refuerzo puntual pendiente. Fortalece C2 y C1 y aporta evidencia de debugging a C4, pero no promueve automáticamente el nivel de C2; se mantendrá en 2 hasta observar aplicación autónoma sostenida de algoritmos fundamentales, invariantes y casos límite en E01U06/E01U07.

---

# E-015 — E01U06: mini-examen cerrado parcial de algoritmos fundamentales

**Fecha:** 2026-12-27  
**Competencias relacionadas:** C1, C2, C4

## Contexto

Mini-examen de cuatro ejercicios al final de la sesión de E01U06, sin libro ni pistas del asistente y con ejecución de Python permitida. No es una evaluación independiente sin IA: el asistente propuso y corrigió las pruebas, y el estudiante pudo repetir las entregas tras recibir los resultados.

## Evidencia observada

- `primero_mayor_o_igual` (búsqueda binaria con límite inferior): correcto a la primera, con fronteras (`<=`, `medio + 1`, `medio - 1`), casos límite y un invariante parcial escrito por él mismo.
- `top_3_gasto` (acumulación por grupos y ordenación con clave compuesta): correcto a la primera, con desempate alfabético.
- `mas_frecuente` (conteo con diccionario): lógica correcta, aunque con un fallo inicial al no actualizar el máximo; lo corrigió por sí mismo tras trazar un caso que se le propuso.
- Durante la sesión resolvió con soluciones propias: mezcla de listas ordenadas, merge sort recursivo, recorridos en anchura y profundidad y distancias en grafos, y una práctica de acumulación por grupos con `sorted` y `key`.

## Carencias o matices detectados

- **Costes de tiempo incorrectos en los tres ejercicios entregados:** dio O(n·k) y O(n·k) para los de diccionario (debía ser O(n) y O(n + k log k)) y O(n log n) para la búsqueda binaria (debía ser O(log n)). Trata cada acceso a un diccionario como si recorriera las claves.
- El ejercicio de alcanzables en un grafo con ciclos se entregó en blanco, aunque había escrito antes la anchura con conjunto de vistos que lo resolvía.
- Errores recurrentes de precisión: valor inicial a `0` en máximos, condiciones sobre `0` como "vacío" y tipos compuestos mal escritos.
- La redacción de invariantes le resulta poco natural: los ve como evidentes.

## Impacto académico

Aporta evidencia a C1 y C2 (búsqueda, ordenación, recorridos) y a C4 (debugging con trazas). No justifica el cierre de E01U06: el análisis de costes y el ejercicio de grafos quedan pendientes de un segundo mini-examen cerrado. Mantiene C2 en nivel 2.

---

# E-016 — E01U06: algoritmos fundamentales (cierre)

**Fecha:** 2026-12-28  
**Competencias relacionadas:** C1, C2, C4

## Contexto

Cierre de la unidad tras repasar costes y grafos, con un segundo mini-examen cerrado de tres ejercicios: sin libro ni pistas, con ejecución de Python permitida y entrega conjunta. Supervisado por el asistente, que propuso las pruebas y los ejemplos; no es una evaluación independiente sin IA.

## Evidencia observada

- `distancia` (recorrido en anchura con distancias, `deque` y conjunto de vistos) resuelta sin pistas, devolviendo al encontrar el destino y con coste O(V + A) tiempo y O(V) memoria correctos.
- `ultimo_menor_o_igual` (búsqueda binaria con repetidos y lista vacía) correcta a la primera, con coste O(log n) y O(1).
- Costes de tiempo correctos en los tres ejercicios, con acceso a diccionarios y conjuntos tratado como O(1) de media y términos independientes (n, k, r) sin simplificar indebidamente. Reconoció por sí mismo que el fallo de E-015 fue de lectura de estructura (bucles seguidos leídos como anidados) y no de concepto.
- En el repaso previo escribió `alcanzables`, detectó que `deque(origen)` itera un `str` por letras y decidió proteger los nodos sin entrada con `.get(nodo, [])`.
- Corrigió por su cuenta, tras ejecutar un caso límite, el orden de las comprobaciones de `distancia` para el caso origen igual a destino con nodo sin entrada.

## Carencias o matices detectados

- Cota de memoria válida pero no ajustada en el primer ejercicio (O(n) en lugar de O(k)).
- Un caso límite declarado en el enunciado falló hasta ejecutarlo; no entregó la lista de casos límite pedida.
- Un nombre de variable (`distancia`) tapa el de la función.
- La redacción de invariantes sigue costándole, aunque los aplica correctamente en el código.

## Impacto académico

Justifica el cierre de E01U06 por comprensión suficiente y transferible a problemas habituales de búsqueda, ordenación, recursión y recorridos. Aporta evidencia a C1 y C2 y a C4 (depuración con casos límite). No modifica niveles: C2 se mantiene en 2 hasta observar el uso autónomo de estos algoritmos en E01U07 o en un proyecto sin supervisión.

---

# Criterio para nuevas evidencias

Una nueva evidencia debe registrar, como mínimo:

- identificador;
- fecha;
- contexto;
- competencias relacionadas;
- comportamiento demostrado;
- carencias detectadas si existen;
- impacto académico.

No registrar como evidencia:

- cada ejercicio pequeño;
- cada sesión;
- cada conversación;
- cada commit;
- cada respuesta correcta aislada.

El objetivo es mantener trazabilidad sin generar burocracia.