# CURSO PROGRAMACIÓN — Currículo Maestro v1.0

**Estado:** oficial  
**Orientación profesional:** Software Developer generalista con especialización inicial Backend  
**Lenguaje principal inicial:** Python  
**Vehículo principal:** desarrollo web/backend  
**Objetivo:** fundamentos transferibles, no dependencia de un framework concreto.

---

## 1. Propósito del programa

El curso persigue formar a alguien capaz de:

> Analizar un problema, diseñar una solución razonable, implementarla, verificarla, depurarla, mantenerla, desplegarla y explicar sus decisiones técnicas.

El objetivo no es acumular tecnologías ni producir código rápidamente con ayuda de IA.

Al finalizar, el estudiante debe poder enfrentarse a una base de código o problema razonablemente desconocido y disponer de herramientas para avanzar de forma autónoma.

---

## 2. Perfil profesional objetivo

### Perfil principal

**Software Developer generalista — Backend-oriented**

Capaz de trabajar inicialmente en:

- aplicaciones backend;
- APIs;
- servicios web;
- herramientas internas;
- automatización;
- aplicaciones con persistencia;
- integración de sistemas;
- software de negocio.

Con fundamentos suficientemente generales para posteriormente desplazarse hacia:

- escritorio;
- sistemas;
- cloud;
- datos;
- videojuegos;
- otros stacks backend;
- otros lenguajes.

El backend es la primera especialización, no una identidad profesional cerrada.

---

## 3. Competencias de graduación

El programa evalúa nueve competencias troncales:

| Código | Competencia |
|---|---|
| C1 | Programación y resolución de problemas |
| C2 | Algoritmos y estructuras de datos |
| C3 | Diseño e ingeniería de software |
| C4 | Testing, debugging y calidad |
| C5 | Datos y persistencia |
| C6 | Web y backend |
| C7 | Sistemas y producción |
| C8 | Herramientas y autonomía profesional |
| C9 | Construcción y entrega de producto |

Escala académica:

- **0 — No evaluado**
- **1 — Nociones**
- **2 — Funcional con apoyo**
- **3 — Autónomo en situaciones habituales**
- **4 — Sólido y transferible**
- **5 — Dominio avanzado**

La graduación no requiere nivel 5 en todas las competencias. El objetivo general es alcanzar niveles 3–4 con evidencia real.

---

## 4. Arquitectura del currículo

### Etapa 0 — Diagnóstico y Rebase
Estado: completada.

### Etapa 1 — Fundamentos de programación y Computer Science

### Etapa 2 — Ingeniería de software

### Etapa 3 — Datos + fundamentos web

### Etapa 4 — Backend profesional

### Etapa 5 — Sistemas, entrega y producción

### Etapa 6 — Proyecto profesional + empleabilidad

### Eje transversal

- autonomía;
- algoritmos;
- documentación;
- Git;
- uso profesional de IA.

---

# 5. Etapa 1 — Fundamentos de programación y Computer Science

## Propósito

Transformar conocimientos prácticos fragmentados en una base formal, sólida y transferible.

Python se utilizará como medio para estudiar programación y Computer Science.

---

## 5.1 Modelo de ejecución y estado

Contenidos:

- expresiones y evaluación;
- variables y referencias;
- mutabilidad;
- identidad vs igualdad;
- scope;
- call stack;
- parámetros y valores de retorno;
- efectos secundarios;
- estado local y global;
- excepciones;
- gestión de recursos.

Profundidad esperada: alta.

---

## 5.2 Tipos y contratos

Contenidos:

- tipos fundamentales;
- colecciones;
- `None`;
- typing en Python;
- type hints;
- contratos de funciones;
- precondiciones;
- postcondiciones;
- invariantes;
- validación.

---

## 5.3 Funciones y descomposición

Contenidos:

- cohesión;
- responsabilidades;
- composición;
- separación entre cálculo y efectos;
- funciones puras;
- dependencias;
- reutilización;
- abstracción.

Pregunta central:

> ¿Dónde debería vivir esta responsabilidad?

---

## 5.4 Estructuras de datos

Contenidos:

- listas;
- tuplas;
- sets;
- diccionarios;
- stacks;
- queues;
- estructuras enlazadas como concepto;
- árboles básicos;
- grafos básicos.

Se deberá comprender:

- qué operaciones permiten;
- cuánto cuestan;
- cuándo elegirlas.

---

## 5.5 Complejidad

Contenidos:

- coste temporal;
- coste espacial;
- O(1);
- O(log n);
- O(n);
- O(n log n);
- O(n²);
- loops anidados;
- búsqueda;
- operaciones sobre colecciones.

Objetivo:

> comprender cómo escala una solución.

---

## 5.6 Algoritmos fundamentales

Contenidos:

- búsqueda lineal;
- búsqueda binaria;
- ordenación;
- acumulación;
- filtrado;
- transformación;
- deduplicación;
- recursión;
- divide and conquer como concepto;
- recorridos básicos de árboles y grafos.

El curso no se convertirá en preparación intensiva de entrevistas algorítmicas.

---

## 5.7 Resolución sistemática de problemas

Proceso de trabajo:

1. comprender;
2. modelar;
3. elegir estructuras;
4. establecer invariantes;
5. implementar;
6. verificar;
7. analizar coste.

---

## Evaluación de salida — Etapa 1

El estudiante deberá resolver problemas nuevos donde tenga que:

- diseñar desde cero;
- justificar estructuras;
- calcular complejidad aproximada;
- mantener invariantes;
- detectar casos límite;
- depurar errores;
- utilizar typing razonablemente.

Parte de la evaluación será en modo cerrado.

---

## Proyecto de consolidación — Etapa 1

Aplicación pequeña no web con suficiente lógica interna para exigir:

- varias entidades o conceptos;
- reglas;
- persistencia sencilla opcional;
- algoritmos;
- separación modular;
- manejo de errores.

---

# 6. Etapa 2 — Ingeniería de software

## Propósito

Pasar de:

> saber programar una solución

a:

> saber estructurar software que pueda evolucionar.

---

## 6.1 Diseño modular

Contenidos:

- módulos;
- paquetes;
- límites;
- interfaces;
- contratos;
- dependencias;
- acoplamiento;
- cohesión.

---

## 6.2 Programación orientada a objetos

Contenidos:

- objetos;
- estado;
- comportamiento;
- encapsulación;
- composición;
- herencia;
- polimorfismo;
- abstracciones;
- ABC;
- protocolos cuando tengan sentido.

Criterio general:

> composición antes que jerarquías artificiales.

---

## 6.3 Principios de diseño

Contenidos:

- separación de responsabilidades;
- dependency inversion;
- encapsulación;
- information hiding;
- DRY;
- YAGNI;
- KISS;
- SOLID con criterio crítico.

El objetivo no es memorizar siglas, sino reconocer cuándo un principio mejora o empeora el diseño.

---

## 6.4 Refactoring

Contenidos:

- nombres;
- extracción;
- reducción de duplicación;
- simplificación;
- eliminación de responsabilidades mezcladas;
- deuda técnica;
- refactor seguro.

---

## 6.5 Testing

Fundamentos:

- objetivo de una prueba;
- comportamiento vs implementación;
- arrange / act / assert;
- casos normales;
- límites;
- particiones;
- errores;
- efectos secundarios.

Niveles:

- unit tests;
- integration tests;
- end-to-end como concepto;
- regresión.

Diseño para testabilidad:

- estado global;
- aislamiento;
- dependencias;
- fixtures;
- doubles;
- mocks cuando sean necesarios.

Criterio:

> probar lo que tenga valor, no una función por obligación.

---

## 6.6 Debugging sistemático

Contenidos:

- reproducción;
- hipótesis;
- reducción;
- observación;
- instrumentación;
- debugger;
- logs;
- aislamiento;
- regresión.

---

## 6.7 Gestión de errores

Contenidos:

- errores recuperables;
- excepciones;
- errores de dominio;
- validación;
- propagación;
- traducción entre capas;
- mensajes útiles.

---

## 6.8 Git

Contenidos:

- working tree;
- staging;
- commit;
- historial;
- branches;
- merge;
- rebase conceptual;
- conflictos;
- diff;
- revert;
- reset;
- stash;
- `.gitignore`;
- buenas prácticas de commits;
- pull requests;
- code review;
- workflows colaborativos.

---

## Evaluación de salida — Etapa 2

Modificar o ampliar un proyecto existente evaluando:

- comprensión de arquitectura;
- diseño del cambio;
- regresiones;
- calidad de cambios;
- selección de tests;
- historial Git;
- justificación técnica.

---

# 7. Etapa 3 — Datos + fundamentos web

## Propósito

Unir dos pilares del backend:

> persistencia + comunicación.

---

# 7A. Datos y bases de datos

## 7A.1 Modelo relacional

Contenidos:

- tablas;
- filas;
- columnas;
- dominios;
- claves primarias;
- claves foráneas;
- restricciones;
- relaciones;
- cardinalidad.

---

## 7A.2 SQL

Contenidos:

- SELECT;
- WHERE;
- ORDER BY;
- GROUP BY;
- agregaciones;
- JOIN;
- INSERT;
- UPDATE;
- DELETE;
- subqueries cuando procedan;
- índices;
- coste de consultas;
- query plans a nivel introductorio.

---

## 7A.3 Diseño de datos

Contenidos:

- modelado;
- redundancia;
- normalización;
- integridad;
- constraints;
- decisiones de esquema.

---

## 7A.4 Transacciones

Contenidos:

- atomicidad;
- commit;
- rollback;
- consistencia;
- aislamiento como concepto;
- concurrencia básica.

---

## 7A.5 Python + SQL

Orden de aprendizaje:

1. SQL explícito;
2. acceso desde aplicación;
3. repositorios;
4. mapping;
5. ORM.

No se utilizará ORM para ocultar SQL antes de comprenderlo.

---

# 7B. Fundamentos web

## 7B.1 Internet y redes mínimas

Contenidos:

- cliente/servidor;
- IP;
- puertos;
- DNS;
- TCP;
- sockets como concepto;
- TLS;
- HTTP.

---

## 7B.2 HTTP

Contenidos:

- request;
- response;
- métodos;
- headers;
- body;
- status codes;
- content types;
- caching básico;
- cookies;
- idempotencia;
- autenticación como concepto.

---

## 7B.3 JSON y serialización

Contenidos:

- representación;
- encoding;
- contratos;
- diferencias entre objeto del lenguaje y dato serializado.

---

## 7B.4 Fundamentos frontend suficientes

Contenidos:

- HTML;
- formularios;
- CSS básico;
- JavaScript;
- DOM;
- fetch;
- async;
- navegador;
- DevTools.

Objetivo: comprender el sistema completo, no formar un frontend specialist.

---

## Evaluación de salida — Etapa 3

Construir un sistema cliente-servidor pequeño y ser capaz de explicar el recorrido completo:

> interacción del usuario → navegador → HTTP → backend → SQL → respuesta.

---

# 8. Etapa 4 — Backend profesional

## Propósito

Primera especialización técnica fuerte del programa.

---

## 8.1 Diseño de APIs

Contenidos:

- recursos;
- endpoints;
- contratos;
- DTO/schemas;
- validación;
- errores;
- versionado;
- paginación;
- filtering;
- sorting;
- idempotencia;
- documentación.

---

## 8.2 Arquitectura backend

Contenidos:

- presentación;
- aplicación;
- dominio;
- infraestructura;
- dependencias;
- repositorios;
- servicios;
- casos de uso.

No se impondrá una arquitectura pesada cuando el problema no la necesite.

---

## 8.3 FastAPI

Contenidos:

- routing;
- Pydantic;
- dependencias;
- middleware;
- lifecycle;
- configuración;
- testing;
- OpenAPI.

FastAPI será una herramienta, no el objetivo académico.

---

## 8.4 Persistencia profesional

Motor relacional recomendado inicialmente: PostgreSQL.

Contenidos:

- conexiones;
- pools;
- migrations;
- ORM;
- queries;
- transacciones;
- integridad;
- performance básica.

---

## 8.5 Autenticación y autorización

Contenidos:

- identidad;
- credenciales;
- hashing;
- salts;
- sesiones;
- tokens;
- JWT con criterio;
- roles;
- permissions;
- authorization;
- secretos.

---

## 8.6 Seguridad web

Fundamentos:

- injection;
- XSS;
- CSRF;
- CORS;
- autenticación rota;
- autorización rota;
- password storage;
- secret management;
- input validation;
- dependency risk.

---

## 8.7 Integraciones

Contenidos:

- APIs externas;
- timeouts;
- retries;
- rate limits;
- errores parciales;
- webhooks;
- jobs;
- email;
- almacenamiento de archivos.

---

## 8.8 Asincronía

Contenidos:

- sync vs async;
- event loop;
- I/O;
- concurrencia;
- `async/await`;
- cuándo ayuda;
- cuándo no.

---

## 8.9 Background processing

Introducción a:

- jobs;
- queues;
- workers;
- scheduling.

La tecnología concreta se decidirá en el momento oportuno.

---

## Evaluación de salida — Etapa 4

Proyecto backend de complejidad media con:

- API;
- base de datos real;
- autenticación;
- autorización;
- validación;
- arquitectura;
- migraciones;
- testing seleccionado;
- documentación;
- integración externa o proceso en background.

Debe poder utilizarse como proyecto de portfolio.

---

# 9. Etapa 5 — Sistemas, entrega y producción

## Propósito

Comprender y operar el entorno donde vive el software.

---

## 9.1 Linux y sistema operativo

Contenidos:

- procesos;
- threads;
- memoria;
- filesystem;
- paths;
- permisos;
- señales;
- environment;
- stdin;
- stdout;
- stderr.

---

## 9.2 Shell

Contenidos:

- navegación;
- pipes;
- redirects;
- variables;
- procesos;
- búsqueda;
- herramientas CLI.

---

## 9.3 Networking

Contenidos:

- TCP/IP;
- conexiones;
- puertos;
- DNS;
- HTTP/TLS;
- proxies;
- reverse proxies;
- firewalls a nivel conceptual.

---

## 9.4 Docker

Contenidos:

- imagen;
- container;
- filesystem;
- volumes;
- network;
- Dockerfile;
- Compose;
- lifecycle.

---

## 9.5 Configuración y secretos

Contenidos:

- entornos;
- configuración;
- `.env`;
- secrets;
- separación dev/test/prod.

---

## 9.6 CI/CD

Contenidos:

- pipeline;
- lint;
- tests;
- build;
- deployment;
- gates.

---

## 9.7 Deployment

Contenidos:

- servidor;
- aplicación;
- reverse proxy;
- dominio;
- HTTPS;
- database;
- backups;
- migrations.

---

## 9.8 Observabilidad

Contenidos:

- logs;
- métricas;
- tracing como concepto;
- health checks;
- monitoring;
- alerting.

---

## 9.9 Rendimiento

Contenidos:

- medir antes de optimizar;
- profiling;
- CPU;
- memoria;
- I/O;
- queries;
- caching.

---

## Evaluación de salida — Etapa 5

Desplegar y operar un sistema real, demostrando capacidad para:

- diagnosticar fallos de arranque;
- leer logs;
- corregir configuración;
- gestionar migraciones;
- analizar incidencias;
- proteger o restaurar datos;
- explicar el recorrido de una petición.

---

# 10. Etapa 6 — Proyecto profesional + empleabilidad

## Propósito

Integrar todo el programa en un proyecto profesional completo.

---

## 10.1 Proyecto principal

Debe demostrar:

- análisis de requisitos;
- modelado;
- arquitectura;
- backend;
- datos;
- seguridad;
- testing;
- Git;
- documentación;
- deployment;
- mantenimiento.

La aplicación de gestión de citas para una clínica dental es una candidata prioritaria, aunque la elección final podrá revisarse si existe una alternativa con mayor valor pedagógico o profesional.

---

## 10.2 Ciclo del proyecto

1. problema;
2. stakeholders;
3. requisitos;
4. scope;
5. diseño;
6. riesgos;
7. arquitectura;
8. implementación incremental;
9. pruebas;
10. deployment;
11. observabilidad;
12. documentación;
13. mantenimiento;
14. retrospectiva.

---

## 10.3 Empleabilidad

Contenidos:

- CV técnico;
- GitHub;
- portfolio;
- README;
- explicación de proyectos;
- entrevistas;
- debugging en directo;
- algoritmos básicos de entrevista;
- system design junior;
- lectura de ofertas;
- evaluación de stacks;
- comunicación técnica;
- inglés técnico progresivo.

---

# 11. Eje transversal

## 11.1 Algoritmos

Práctica periódica orientada a razonamiento y estructuras.

No debe secuestrar el resto del currículo.

---

## 11.2 Git

Todo proyecto significativo utilizará Git.

---

## 11.3 Documentación

La documentación oficial será progresivamente la primera fuente.

Capacidades esperadas:

- localizar APIs;
- navegar referencias;
- distinguir tutorial de documentación;
- interpretar ejemplos;
- experimentar.

---

## 11.4 Autonomía

La dificultad de las tareas evolucionará:

> ejercicio definido → problema parcialmente definido → requisito → producto.

---

## 11.5 Comunicación técnica

El estudiante deberá poder explicar:

- qué hizo;
- por qué;
- alternativas;
- limitaciones;
- errores;
- decisiones.

---

# 12. Política de IA

## Modo A — Cerrado

IA no permitida.

La documentación también podrá restringirse.

Uso:

- fundamentos;
- evaluación conceptual;
- algoritmos;
- medición de memoria y comprensión.

Objetivo:

> verificar qué sabe el estudiante sin asistencia.

---

## Modo B — Profesional

Documentación permitida.

La IA no puede diseñar ni resolver la tarea.

Puede utilizarse posteriormente para revisión si se autoriza.

Objetivo:

> simular desarrollo profesional autónomo.

---

## Modo C — IA permitida

La IA puede utilizarse activamente.

Se evaluará:

- qué se delegó;
- qué se verificó;
- qué errores introdujo;
- cómo se auditó;
- si se comprende el código generado.

Objetivo:

> desarrollar competencia real en ingeniería asistida por IA.

---

# 13. Escalera oficial de ayuda

Ante un bloqueo:

1. pregunta de enfoque;
2. dirección conceptual;
3. documentación a consultar;
4. pista técnica;
5. explicación del concepto;
6. solución mínima.

No se saltará directamente a la solución salvo necesidad real.

---

# 14. Política de ejercicios

Cada ejercicio tendrá uno de estos objetivos:

### Adquisición
Aprender algo nuevo.

### Práctica
Consolidar conocimientos.

### Integración
Combinar varias capacidades.

### Evaluación
Medir dominio.

El nivel de ayuda dependerá del tipo de ejercicio.

---

# 15. Política de proyectos

## Microproyectos

Objetivo: practicar una capacidad concreta.

## Proyectos de consolidación

Objetivo: cerrar una etapa o conjunto de competencias.

## Proyecto profesional

Objetivo: integrar el programa completo.

No se construirán múltiples CRUD idénticos sin aportar problemas nuevos.

---

# 16. Consolidación y recuperación

No se considerará aprendido algo simplemente porque haya funcionado una vez.

Se utilizarán:

- ejercicios espaciados;
- modificaciones de proyectos anteriores;
- debugging;
- preguntas conceptuales;
- implementación desde cero;
- code review;
- evaluaciones acumulativas.

Ante una carencia se decidirá entre:

- corregir ahora;
- abrir refuerzo corto;
- registrar deuda y continuar.

---

# 17. Recursos externos

Prioridad:

1. documentación oficial;
2. libros técnicos;
3. cursos especializados;
4. artículos técnicos fiables;
5. vídeos;
6. contenido informal.

Los vídeos no serán la columna vertebral del programa.

---

# 18. Prerrequisitos entre etapas

El avance no será exclusivamente cronológico.

Una etapa se considera superada cuando las competencias necesarias alcanzan el umbral requerido.

No será necesario dominar todo al máximo para avanzar, pero tampoco se permitirá acumular lagunas estructurales graves.

---

# 19. Criterio de salida de una etapa

Una etapa no se cierra porque:

> se hayan terminado los temas.

Se cierra cuando existe evidencia suficiente de capacidad.

Fuentes habituales:

- ejercicios;
- evaluación;
- proyecto;
- defensa o explicación.

---

# 20. Gobernanza curricular

El currículo maestro no cambia por:

- una sesión mala;
- una sesión especialmente buena;
- una librería interesante;
- una moda tecnológica;
- un tutorial;
- aburrimiento;
- ganas de adelantar tecnología.

Puede cambiar por:

### A. Evidencia pedagógica
Secuencia incorrecta o prerrequisito ausente.

### B. Evidencia profesional
Cambio relevante y estructural del mercado o del perfil objetivo.

### C. Cambio deliberado de objetivo profesional
Cambio real de especialización.

### D. Problema curricular demostrado
Redundancia, hueco serio o profundidad inadecuada.

---

## Versionado

Cambios menores:

- v1.1
- v1.2
- etc.

Cambios estructurales:

- v2.0
- v3.0
- etc.

Cada modificación deberá registrar:

- qué cambió;
- por qué;
- evidencia;
- impacto.

---

# 21. Áreas fuera del tronco

No forman parte obligatoria del currículo inicial:

- desarrollo móvil;
- machine learning;
- data science;
- frontend avanzado;
- DevOps avanzado;
- ciberseguridad ofensiva;
- blockchain;
- embedded;
- gráficos;
- desarrollo profesional de videojuegos.

Podrán convertirse en ramas futuras.

---

# 22. Rama secundaria — Videojuegos

Cuando el tronco sea suficientemente sólido se podrá introducir:

- C#;
- Godot o Unity según convenga;
- game loop;
- estados;
- input;
- inventarios;
- escenas;
- física;
- persistencia;
- arquitectura de juegos;
- proyecto 2D pequeño.

---

# 23. Criterios de graduación

Para completar el programa se deberá demostrar:

## Construcción
Capacidad para desarrollar software no trivial desde cero.

## Comprensión
Capacidad para explicar su funcionamiento.

## Diseño
Capacidad para justificar decisiones y reconocer trade-offs.

## Calidad
Capacidad para probar, depurar y refactorizar.

## Datos
Capacidad para diseñar y operar persistencia correctamente.

## Backend
Capacidad para construir una API segura y mantenible.

## Sistemas
Comprensión suficiente del entorno donde ejecuta el software.

## Producción
Capacidad para desplegar y diagnosticar una aplicación.

## Autonomía
Capacidad para investigar tecnologías desconocidas.

## IA
Capacidad para utilizar IA sin delegar la comprensión.

## Profesionalidad
Capacidad para presentar y defender técnicamente el trabajo realizado.

---

# 24. Línea base tras Etapa 0

La Etapa 0 ha determinado que el estudiante no parte de cero.

Fortalezas observadas:

- lógica;
- debugging;
- lectura causal de código;
- descomposición básica;
- intuición algorítmica.

Áreas que necesitan consolidación:

- typing;
- testing sistemático;
- complejidad algorítmica;
- invariantes;
- diseño formal;
- SQL;
- HTTP;
- APIs;
- bases de datos;
- sistemas;
- producción.

La Etapa 1 será adaptativa dentro de un currículo fijo.

Principio:

> el mapa no cambia; la velocidad sí.

Los contenidos familiares podrán recorrerse más rápido si existe evidencia de dominio.

Los contenidos débiles se trabajarán con mayor profundidad.

---

# 25. Estado académico actual

**Etapa 0 — Diagnóstico y Rebase:** COMPLETADA

**Siguiente etapa:** Etapa 1 — Fundamentos de programación y Computer Science

Antes del inicio formal de la Etapa 1 se completa la inicialización del sistema académico persistente basado en Markdown + Git.