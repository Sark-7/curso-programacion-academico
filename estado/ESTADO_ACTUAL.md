# Estado actual

**Última actualización:** 2026-12-27

## Dónde estamos

- **Etapa 1 — Fundamentos de programación y Computer Science:** EN CURSO.
- Etapa 0 (Diagnóstico y Rebase): completada.
- **E01U06 — Algoritmos fundamentales: EN CURSO** (iniciada 2026-12-21). Diagnóstico aplicado cerrado. Hecho con soluciones propias: acumulación y deduplicación, búsqueda binaria con invariante, ordenación por inserción y merge sort, recursión, recorridos de árboles y grafos (anchura, profundidad, distancias) y una práctica integradora de pesadas (`sorted` con `key` incluido). Detalle en `HISTORICO_ESTADO.md`.
- Repasados también (2026-12-26): selección, quicksort, estabilidad, comprensiones, generadores y "Reconocer qué necesitas". **Mini-examen cerrado parcial hecho (2026-12-27, E-015):** código bien en búsqueda binaria y ordenación con clave, costes de tiempo mal en los tres ejercicios y ejercicio de grafo en blanco. La unidad **no se cierra todavía**.
- **Ruta de salida de E01U06 (unas 2 h en total):**
  1. Costes (45 min): tabla de costes de dict, set y búsqueda binaria; rehacer a mano los costes del examen; tres enunciados nuevos solo de coste.
  2. Grafos (40 min): rehacer `alcanzables` partiendo de la anchura con vistos y probar con los tres ejemplos.
  3. Segundo mini-examen cerrado (40 min): un ejercicio de costes, uno de grafo o árbol y uno de búsqueda u ordenación con fronteras.
  4. **Criterio de cierre:** costes correctos en 2 de 3, grafo resuelto sin pistas y código correcto con corrección propia como mucho. Después, texto de evidencias y competencias y paso a E01U07.
- Teoría de base: tema 1.6 del libro del Proyecto.

## Unidades cerradas

| Unidad | Cierre | Evidencia |
|---|---|---|
| E01U01 Modelo de ejecución | — | — |
| E01U02 Tipos y contratos | — | — |
| E01U03 Funciones y descomposición | 2026-11-11 | evaluación conceptual |
| E01U04 Estructuras de datos | 2026-11-13 | E-013 |
| E01U05 Complejidad algorítmica | 2026-11-13 | E-014 |

Detalle de cada cierre: `estado/HISTORICO_ESTADO.md`.

## Fortalezas

Lógica, debugging, lectura causal de código, descomposición, intuición algorítmica, experiencia previa con APIs y SQLite.

## Deudas abiertas (refuerzo espaciado)

- Operadores de frontera (`<` / `<=`) según el valor límite permitido.
- Costes de operaciones auxiliares (p. ej. construir un set) y entradas con dimensiones independientes (n y m). **Reforzada en E-015:** trata cada acceso a un diccionario como O(k) en lugar de O(1) de media y no reconoce el O(log n) de la búsqueda binaria al calcular costes en frío.
- Precisión al expresar precondiciones como condiciones válidas.
- Precisión de expresiones y valores iniciales: precedencia de operadores, `0` tratado como "vacío" al buscar máximos (usar `is None`), erratas de nombres y tipos compuestos (`list[tuple[str, int]]`). Hábito acordado: paréntesis de más y releer nombres.
- Abstracción: se bloquea cuando se introducen varios conceptos nuevos a la vez. Método que funciona: traza a mano primero, código después, un concepto nuevo por paso y pistas únicas.
- Typing, testing sistemático, invariantes formales, diseño formal (pendientes de las etapas siguientes).
- Aún no hay evaluación **cerrada sin IA**: todas las evidencias son acompañadas.

## Criterio de ejecución

El mapa no cambia; la velocidad sí. Contenido familiar, más rápido si hay evidencia; contenido débil, con más profundidad. Si una unidad se alarga más de lo previsto, se registra la deuda y se continúa.

## Ritmo

Objetivo: 15-20 h/semana de media, sin fecha límite ("cuanto antes, sin prisas"). Noviembre-diciembre de 2026 más flojo.

## Pendiente de decisión (chat Jefatura)

- Durante la navidad tanto el trabajo como las fiestas van a complicar un ritmo, lo que se pueda
- Mini-examen cerrado sin IA al cerrar E01U06.
- Plazos orientativos por etapa, con revisión mensual (horas reales frente a previstas).
- Sustituir las menciones a ChatGPT en `README.md` y ADR-0001 por "el asistente de IA".

## Regla de mantenimiento

Este archivo ocupa **una página**. Al cerrar una sesión se actualiza "Dónde estamos". Al cerrar una unidad, su detalle pasa a `HISTORICO_ESTADO.md` y aquí queda una línea en la tabla.