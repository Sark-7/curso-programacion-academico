# Estado actual

**Última actualización:** 2026-12-24

## Dónde estamos

- **Etapa 1 — Fundamentos de programación y Computer Science:** EN CURSO.
- Etapa 0 (Diagnóstico y Rebase): completada.
- **E01U06 — Algoritmos fundamentales: EN CURSO** (iniciada 2026-12-21). Diagnóstico aplicado cerrado. Hecho con soluciones propias: acumulación y deduplicación, búsqueda binaria con invariante, ordenación por inserción y merge sort, recursión, recorridos de árboles y grafos (anchura, profundidad, distancias) y una práctica integradora de pesadas (`sorted` con `key` incluido). Detalle en `HISTORICO_ESTADO.md`.
- **Punto de reanudación:** repaso de selección, quicksort y estabilidad; comprensiones y generadores; tabla "Reconocer qué necesitas" con enunciados nuevos; después, mini-examen cerrado sin IA para cerrar la unidad. Teoría de base: tema 1.6 del libro del Proyecto.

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
- Costes de operaciones auxiliares (p. ej. construir un set) y entradas con dimensiones independientes (n y m).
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