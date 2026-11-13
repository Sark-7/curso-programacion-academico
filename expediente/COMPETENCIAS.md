# Expediente de competencias

**Última actualización:** 2026-11-13  
**Estado:** línea base inicial tras Etapa 0

---

## Escala de niveles

- **0 — No evaluado**
- **1 — Nociones**
- **2 — Funcional con apoyo**
- **3 — Autónomo en situaciones habituales**
- **4 — Sólido y transferible**
- **5 — Dominio avanzado**

Los niveles deben modificarse únicamente cuando exista evidencia suficiente.

No se aumenta nivel por haber visto un tema o completar una unidad.

---

# C1 — Programación y resolución de problemas

**Nivel actual:** 3

## Fortalezas observadas

- Buena capacidad para construir programas pequeños desde cero.
- Buena descomposición básica de problemas.
- Comprensión funcional de variables, control de flujo, funciones y estructuras de datos.
- Buena lectura causal del código.
- Capacidad para detectar y corregir errores.
- Razonamiento autónomo razonable ante problemas nuevos.

## Carencias observadas

- Typing todavía poco consolidado.
- Algunos problemas de consistencia e invariantes.
- Verificación todavía poco sistemática.
- Parte del conocimiento procede de práctica fragmentada y necesita formalización.

## Para alcanzar nivel 4

Debe demostrar de forma consistente capacidad para:

- modelar problemas nuevos;
- establecer contratos e invariantes;
- justificar decisiones de diseño básicas;
- mantener claridad y consistencia en programas de mayor tamaño;
- utilizar tipos y validación de forma deliberada;
- verificar sistemáticamente el comportamiento.

---

# C2 — Algoritmos y estructuras de datos

**Nivel actual:** 2

## Fortalezas observadas

- Buena intuición algorítmica.
- Capacidad para desarrollar soluciones propias.
- Deducción autónoma de la idea de búsqueda binaria sin estudio formal previo.
- Uso funcional de listas, diccionarios y sets.
- E01U05: análisis de tiempo/espacio y selección consciente de estructuras, deduplicación y ordenación por inserción in-place (E-014).

## Carencias observadas

- Elección de estructuras y complejidad ya practicadas en E01U04–E01U05, pero falta transferencia autónoma sostenida a algoritmos nuevos.
- Falta trabajar invariantes algorítmicos y casos límite con mayor sistematicidad.
- Árboles y grafos se han introducido conceptualmente; faltan aplicaciones más profundas.
- Reforzar costes completos de operaciones auxiliares, análisis de dimensiones independientes y supuestos de coste promedio.

## Para alcanzar nivel 3

Debe demostrar capacidad para:

- elegir estructuras de datos de forma consciente;
- estimar complejidad de algoritmos habituales;
- reconocer O(1), O(log n), O(n), O(n log n) y O(n²);
- aplicar algoritmos fundamentales;
- razonar sobre invariantes y casos límite;
- explicar los costes de una solución.

---

# C3 — Diseño e ingeniería de software

**Nivel actual:** 2

## Fortalezas observadas

- Buena intuición para separar responsabilidades básicas.
- Experiencia previa con módulos, repositorios, contratos y casos de uso.
- Capacidad para realizar refactors útiles.
- Comprensión inicial del desacoplamiento entre interfaz y persistencia.

## Carencias observadas

- Parte del diseño aprendido todavía no está completamente interiorizado.
- Falta un marco sistemático para cohesión, acoplamiento y dependencias.
- Principios de diseño todavía no suficientemente consolidados.
- Falta mayor capacidad para justificar trade-offs.
- Riesgo de aplicar estructuras aprendidas sin evaluar si el problema realmente las necesita.

## Para alcanzar nivel 3

Debe demostrar capacidad para:

- separar responsabilidades deliberadamente;
- diseñar módulos con límites claros;
- reconocer acoplamiento innecesario;
- elegir entre funciones, objetos y abstracciones con criterio;
- realizar refactors seguros;
- justificar decisiones estructurales.

---

# C4 — Testing, debugging y calidad

**Nivel actual:** 2

## Fortalezas observadas

- Buena capacidad de debugging causal.
- Detecta errores y puede corregirlos.
- Comprende mutabilidad y efectos de estado.
- Ha utilizado tests previamente.
- Puede validar manualmente flujos completos.

## Carencias observadas

- Testing sistemático todavía débil.
- Tendencia inicial a pensar en probar líneas o implementación en vez de comportamiento.
- Falta criterio consolidado para elegir casos de prueba.
- Falta reforzar aislamiento, regresiones y estado compartido.
- Falta distinguir con mayor naturalidad unit, integration y end-to-end.
- Necesita mejorar la relación coste/beneficio de las pruebas.

## Para alcanzar nivel 3

Debe demostrar capacidad para:

- seleccionar pruebas basadas en riesgo y comportamiento;
- identificar casos normales, límites y errores;
- evitar interferencia entre tests;
- detectar y crear pruebas de regresión;
- depurar mediante hipótesis y reducción sistemática;
- decidir cuándo no merece la pena escribir una prueba.

---

# C5 — Datos y persistencia

**Nivel actual:** 2

## Fortalezas observadas

- Experiencia práctica con SQLite.
- Puede crear tablas y ejecutar CRUD.
- Ha trabajado con persistencia desde Python.
- Conoce `commit`, consultas y reconstrucción de objetos desde filas.
- Ha utilizado repositorios para aislar persistencia.

## Carencias observadas

- No se considera dominio de bases de datos relacionales.
- Falta modelado formal de datos.
- Relaciones y cardinalidad requieren consolidación.
- Normalización todavía pendiente.
- Índices y planes de consulta prácticamente pendientes.
- Transacciones y concurrencia requieren formación estructurada.
- ORM todavía no debe sustituir la comprensión de SQL.

## Para alcanzar nivel 3

Debe demostrar capacidad para:

- diseñar esquemas relacionales razonables;
- utilizar claves y restricciones correctamente;
- escribir SQL no trivial;
- comprender JOIN y agregaciones;
- razonar sobre integridad;
- utilizar transacciones correctamente;
- identificar problemas básicos de rendimiento.

---

# C6 — Web y backend

**Nivel actual:** 2

## Fortalezas observadas

- Ha construido APIs CRUD funcionales con FastAPI.
- Comprende de forma práctica métodos HTTP, URL, JSON y códigos de estado.
- Ha utilizado Pydantic.
- Ha conectado frontend y backend mediante `fetch`.
- Comprende la diferencia entre objeto JavaScript, JSON, diccionario Python y modelo Pydantic.
- Ha trabajado con errores 404 y 422.
- Tiene experiencia inicial con autenticación y hashing.

## Carencias observadas

- HTTP necesita formalización.
- El diseño de APIs todavía no es suficientemente sólido.
- Falta profundizar en contratos, idempotencia, paginación y versionado.
- Seguridad web todavía en nivel inicial.
- Autenticación y autorización no están consolidadas.
- Falta experiencia con backend en condiciones de producción.
- FastAPI no debe confundirse con conocimiento transferible de backend.

## Para alcanzar nivel 3

Debe demostrar capacidad para:

- diseñar APIs coherentes;
- explicar el ciclo completo request/response;
- utilizar correctamente códigos y métodos HTTP;
- diseñar validación y errores;
- integrar persistencia;
- implementar autenticación y autorización básicas;
- justificar decisiones independientemente del framework.

---

# C7 — Sistemas y producción

**Nivel actual:** 1

## Fortalezas observadas

- Uso operativo básico de terminal.
- Experiencia con entornos virtuales y dependencias.
- Ha resuelto problemas reales relacionados con rutas y entornos.

## Carencias observadas

- Sistemas operativos pendientes de estudio formal.
- Procesos, threads y memoria pendientes.
- Redes requieren mayor profundidad.
- Linux y shell todavía no dominados.
- Docker pendiente.
- CI/CD pendiente.
- Deployment prácticamente pendiente.
- Observabilidad pendiente.
- Configuración y secretos requieren formación estructurada.

## Para alcanzar nivel 2

Debe adquirir fundamentos funcionales de:

- Linux;
- procesos;
- filesystem;
- permisos;
- shell;
- networking;
- variables de entorno;
- Docker;
- despliegue básico;
- logs.

---

# C8 — Herramientas y autonomía profesional

**Nivel actual:** 2

## Fortalezas observadas

- Capacidad creciente para investigar.
- Utiliza documentación técnica cuando se le orienta.
- Experiencia práctica con Git.
- Buena capacidad para aprender mediante proyectos.
- Puede resolver algunos problemas de entorno y configuración.

## Carencias observadas

- La documentación oficial aún debe convertirse en fuente principal.
- Git necesita un modelo mental más sólido.
- Terminal necesita mayor fluidez.
- La investigación técnica debe ser más sistemática.
- Falta experiencia leyendo código y documentación desconocidos de forma autónoma.
- Uso de IA todavía debe formalizarse como competencia profesional auditable.

## Para alcanzar nivel 3

Debe demostrar capacidad para:

- investigar una tecnología nueva desde documentación oficial;
- formular preguntas técnicas precisas;
- usar Git con soltura en flujos habituales;
- trabajar con terminal sin depender continuamente de instrucciones;
- acotar problemas antes de pedir ayuda;
- utilizar IA con verificación y comprensión.

---

# C9 — Construcción y entrega de producto

**Nivel actual:** 2

## Fortalezas observadas

- Ha terminado pequeñas herramientas funcionales.
- Ha trabajado en aplicaciones con backend, persistencia y frontend.
- Ha realizado refactors y documentación.
- Tiene experiencia convirtiendo ejercicios en proyectos utilizables.

## Carencias observadas

- Falta completar ciclos profesionales de producto.
- Ingeniería de requisitos todavía débil.
- Falta experiencia con despliegue y operación real.
- Falta integrar seguridad, observabilidad y mantenimiento.
- Falta mayor exposición a decisiones de alcance y trade-offs de producto.

## Para alcanzar nivel 3

Debe demostrar capacidad para:

- definir requisitos;
- limitar alcance;
- diseñar una solución;
- implementar de forma incremental;
- documentar;
- probar;
- desplegar;
- mantener;
- explicar decisiones y limitaciones.

---

# Resumen de línea base

| Competencia | Nivel |
|---|---:|
| C1 — Programación y resolución de problemas | 3 |
| C2 — Algoritmos y estructuras de datos | 2 |
| C3 — Diseño e ingeniería de software | 2 |
| C4 — Testing, debugging y calidad | 2 |
| C5 — Datos y persistencia | 2 |
| C6 — Web y backend | 2 |
| C7 — Sistemas y producción | 1 |
| C8 — Herramientas y autonomía profesional | 2 |
| C9 — Construcción y entrega de producto | 2 |

---

# Criterio de actualización

Este expediente debe actualizarse únicamente cuando exista evidencia relevante, como:

- evaluación;
- proyecto;
- ejercicio significativo;
- debugging complejo;
- defensa técnica;
- modificación importante de software existente;
- desempeño autónomo repetido.

Una única respuesta correcta no implica necesariamente una subida de nivel.

Las subidas y bajadas deben poder justificarse mediante el registro de evidencias.