# Estado actual

**Última actualización:** 2026-12-28

## Dónde estamos

- **Etapa 1 — Fundamentos de programación y Computer Science:** EN CURSO.
- Etapa 0 (Diagnóstico y Rebase): completada.
- E01U06 — Algoritmos fundamentales: **cerrada el 2026-12-28** (E-015 y E-016). Detalle en `HISTORICO_ESTADO.md`.
- **Unidad en curso: E01U07 — Resolución sistemática de problemas** (tema 1.7 del libro del Proyecto, método de siete pasos). **Punto de reanudación:** leer el tema 1.7 hasta "Paso 3" y aplicar los pasos 1 a 3 a un enunciado nuevo, con ejemplos y casos límite escritos antes del código.
- Criterio de ritmo acordado (2026-12-28): ponderar importancia frente a tiempo. Lo imprescindible se afianza en la unidad; lo que se pule con la práctica se anota como deuda y no se persigue desde la teoría.

## Unidades cerradas

| Unidad | Cierre | Evidencia |
|---|---|---|
| E01U01 Modelo de ejecución | — | — |
| E01U02 Tipos y contratos | — | — |
| E01U03 Funciones y descomposición | 2026-11-11 | evaluación conceptual |
| E01U04 Estructuras de datos | 2026-11-13 | E-013 |
| E01U05 Complejidad algorítmica | 2026-11-13 | E-014 |
| E01U06 Algoritmos fundamentales | 2026-12-28 | E-015, E-016 |

Detalle de cada cierre: `estado/HISTORICO_ESTADO.md`.

## Fortalezas

Lógica, debugging, lectura causal de código, descomposición, intuición algorítmica, experiencia previa con APIs y SQLite.

## Deudas abiertas (refuerzo espaciado)

- Operadores de frontera (`<` / `<=`) según el valor límite permitido.
- Costes de operaciones auxiliares (p. ej. construir un set) y entradas con dimensiones independientes (n y m). En E-015 trató cada acceso a un diccionario como O(k) por leer dos bucles seguidos como anidados; en E-016 los costes salieron bien. Queda ajustar la cota de memoria cuando hay varias variables (n, k, r): usar la más precisa. Hábito: mirar la sangría (seguidos se suman, anidados se multiplican).
- Precisión al expresar precondiciones como condiciones válidas.
- Precisión de expresiones y valores iniciales: precedencia de operadores, `0` tratado como "vacío" al buscar máximos (usar `is None`), erratas de nombres y tipos compuestos (`list[tuple[str, int]]`). Hábito acordado: paréntesis de más y releer nombres.
- Abstracción: se bloquea cuando se introducen varios conceptos nuevos a la vez. Método que funciona: traza a mano primero, código después, un concepto nuevo por paso y pistas únicas.
- Casos límite: ejecutar los ejemplos del enunciado antes de entregar (en E-016 falló uno ya declarado) y escribir la lista de casos pensados.
- Typing, testing sistemático, invariantes formales (le cuesta redactarlos aunque los aplica), diseño formal (pendientes de las etapas siguientes). Se pulen con la práctica, sin ejercicios específicos.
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