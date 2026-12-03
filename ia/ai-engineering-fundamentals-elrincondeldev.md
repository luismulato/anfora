# AI Engineering Fundamentals (elrincondeldev)

**Fuente:** https://github.com/elrincondeldev/AI-Engineering-Fundamentals
**Fecha archivado:** 2026-11-30
**Tipo:** Repositorio de GitHub / Curso técnico

## Resumen

Curso práctico, gratuito y bilingüe (\~85 horas, 10 módulos y proyecto final) diseñado para aprender ingeniería de LLMs, RAG y agentes ejecutables offline en CPU mediante un modelo determinista simulado, Ollama o endpoints compatibles con OpenAI.

## Recursos clave mencionados

- Repositorio principal: <https://github.com/elrincondeldev/AI-Engineering-Fundamentals>
- Documentación en español: README.es.md y CONTRIBUTING.es.md
- Directorios del curso: modules/, capstone/, datasets/, docs/, templates/, tools/
- Ejecución local opcional: [Ollama](https://ollama.com) o endpoints compatibles con OpenAI (mediante variable de entorno)
- Licencia: MIT

## Hallazgos

- **Ejecución offline y determinista:** Todos los laboratorios funcionan sin GPU ni claves de API en CPU mediante un modelo simulado determinista, permitiendo cambiar a Ollama o APIs compatibles con OpenAI mediante una variable de entorno.
- Currículo progresivo en 4 proyectos (10 módulos + capstone):
  - **Módulos 01–03 (LLM Playground):** Comparación de modelos y parámetros en CLI, presupuestos de tokens, seguimiento de costos, trazas y anonimización de datos personales.
  - **Módulos 04–06 (Chatbot de soporte RAG):** Respuestas con citas desde un centro de ayuda, abstención ante incertidumbre, mitigación de prompt injection y reporte de evaluación.
  - **Módulos 07–08 (Agente Ask-the-Web):** Agente ReAct / ReWOO con herramientas y MCP que investiga capturas web offline citando fuentes.
  - **Módulos 09–10 (Agente Deep-Research):** Planificación, búsqueda, lectura y redacción de reportes citados con razonamiento en tiempo de inferencia optimizado para modelos locales.
- **Pedagogía de simulación laboral:** El estudiante asume el rol de ingeniero de IA en Hearthwise (empresa ficticia de domótica en Valencia), resolviendo tickets asignados por perfiles técnicos (managers, SRE, seguridad, soporte, producto y ciencia de datos).
- **Estructura estandarizada por lección:** Cada módulo incluye narrativa, objetivos, predicción inicial, explicación con diagramas y código, laboratorio con Definition of Done, rúbrica, preguntas de entrevista, quiz con repetición espaciada y cheatsheet.
