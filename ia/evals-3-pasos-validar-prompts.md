# Método de evaluación (Evals) en 3 pasos para validar prompts de IA

<img src="https://hamel.dev/blog/posts/evals/images/diagram-cover.png" alt="Diagrama del ciclo virtuoso de evaluación de LLMs (tests unitarios, trazas, eval y curación, ingeniería de prompts) de Hamel Husain" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://youtube.com/shorts/4t7bUy83VYA?si=DlNnV9GoX7ZToxrd
**Fecha archivado:** 2026-12-04
**Tipo:** Video de YouTube
**Canal:** [Alex | Inteligencia Artificial](https://www.youtube.com/@alexgeg.ia19) — 505 suscriptores (Te enseño todo lo que necesitas saber para optimizar tu uso de la IA)

## Resumen

El recurso explica cómo implementar evaluaciones sistemáticas (*evals*) para validar la fiabilidad de *prompts* en ChatGPT, Gemini o Claude. Propone diseñar baterías de cinco casos de prueba, aplicar criterios binarios de aprobación y reevaluar en sesiones limpias tras cada iteración.

## Recursos clave mencionados

- **Video analizado:** [YouTube Short](https://youtube.com/shorts/4t7bUy83VYA?si=DlNnV9GoX7ZToxrd)
- **Prompt generador de exámenes (incluido en la descripción):** Plantilla para solicitar a un LLM 5 casos de prueba (incluido 1 ambiguo), resultados esperados, 3 criterios binarios (sí/no) y una tabla comparativa entre versiones o modelos.

## Hallazgos

- Un *prompt* que funciona en un único intento no garantiza consistencia; las evaluaciones (*evals*) permiten medir su tasa real de éxito.
- Incluir al menos un caso trampa o ambiguo dentro de un lote de cinco pruebas ayuda a detectar puntos de ruptura y alucinaciones.
- La calificación mediante preguntas binarias de sí o no (cumplimiento de formato, ausencia de invención) facilita el conteo objetivo de casos aprobados.
- Ejecutar las pruebas siempre en chats nuevos tras modificar el *prompt* evita que el historial contamine los resultados y permite comparar objetivamente distintos modelos (ChatGPT, Gemini, Claude).

## Temas abordados en el video (orden cronológico)

- **[00:00:06] Concepto de Evals:** Introducción a cómo las empresas de IA evalúan modelos con baterías de preguntas y cómo trasladarlo a *prompts* individuales.
- **[00:00:31] Paso 1 — Casos de prueba variados:** Prueba del *prompt* con cinco entradas distintas, incluyendo un caso raro o trampa.
- **[00:00:45] Paso 2 — Criterios binarios:** Corrección mediante preguntas de sí o no para contabilizar cuántos casos aprueban.
- **[00:00:58] Paso 3 — Reevaluación en chats nuevos:** Repetición del examen en sesiones limpias tras cada cambio para detectar regresiones o comparar modelos.
