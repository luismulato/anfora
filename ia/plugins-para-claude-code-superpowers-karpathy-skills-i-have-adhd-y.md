# Plugins para Claude Code: Superpowers, Karpathy Skills, i-have-adhd y Claude Octopus

**Fuente:** https://youtube.com/shorts/ieo2lGtPML8?si=uNDFtnkMM6Ee-J2T
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [revolutia](https://www.youtube.com/@revolutia-ia) — 34.3 mil suscriptores

## Resumen

Compilación de cuatro plugins y configuraciones para Claude Code (Superpowers, andrej-karpathy-skills, i-have-adhd y claude-octopus) orientados a estructurar especificaciones técnicas, simplificar código, mejorar la legibilidad de respuestas y validar decisiones entre múltiples modelos de IA.

## Recursos clave mencionados

- Video original: <https://youtube.com/shorts/ieo2lGtPML8?si=uNDFtnkMM6Ee-J2T>
- Superpowers: Framework de skills agénticas y metodología de desarrollo con pruebas previas (TDD).
- Andrej Karpathy Skills: multica-ai/andrej-karpathy-skills — Archivo único CLAUDE.md con 4 reglas de simplicidad (instalable vía /plugin marketplace add forrestchang/andrej-karpathy-skills).
- i-have-adhd: Plugin de formato de salida directa (/i-have-adhd) para evitar respuestas extensas o dispersas.
- Claude Octopus: nyldn/claude-octopus — Orquestador de debate multi-modelo (/octo:debate, /octo:council), instalable vía /plugin marketplace add https://github.com/nyldn/plugins.git y /plugin install octo@nyldn-plugins.

## Hallazgos

- **Planificación y TDD con Superpowers:** Evita que Claude Code genere código de inmediato; primero define y valida una especificación con el usuario y distribuye tareas entre subagentes que escriben las pruebas antes de implementar, permitiendo ejecuciones prolongadas sin desviarse del plan.
- **Simplicidad quirúrgica con Karpathy Skills:** Implementa mediante un archivo CLAUDE.md cuatro directrices basadas en observaciones de Andrej Karpathy para evitar código inflado: pensar antes de programar, priorizar la simplicidad, hacer cambios quirúrgicos únicamente en lo solicitado y verificar la ejecución hasta demostrar que funciona.
- **Concisión en las salidas con i-have-adhd:** Modifica el estilo de respuesta de Claude Code para presentar la información central de forma directa sin enterrar el resultado entre explicaciones secundarias.
- **Consenso multi-modelo con Claude Octopus:** Envía una misma tarea o decisión arquitectónica (ej. monorepo vs. microservicios) a hasta 12 modelos distintos (como Codex, Copilot, Qwen, Ollama, Perplexity, OpenRouter, Cursor CLI, Grok o Kimi Code) y expone los puntos de desacuerdo antes de publicar cambios.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción:** Presentación de cuatro plugins recomendados antes de iniciar proyectos con Claude Code.
- **[00:00:04] Plugin 1 — Superpowers:** Creación de especificaciones aprobadas por el usuario y delegación en subagentes orientados a pruebas.
- **[00:00:21] Plugin 2 — Karpathy Skills:** Archivo CLAUDE.md con cuatro reglas para reducir la complejidad y el exceso de líneas de código.
- **[00:00:36] Plugin 3 — i-have-adhd:** Ajuste de formato para evitar que Claude oculte lo importante en respuestas largas.
- **[00:00:39] Plugin 4 — Claude Octopus:** Evaluación comparativa entre hasta 12 modelos de IA para detectar divergencias antes de desplegar.
