# Plugin oficial de OpenAI Codex para Claude Code (codex-plugin-cc)

**Fuente:** https://youtube.com/shorts/srvsnKCQYgQ?si=L1lWe5mAw3CBuwV0
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Xabi | Inteligencia Artificial](https://www.youtube.com/@Xabatz) — 117 mil suscriptores (Aprende inteligencia artificial y automatización con tutoriales de ChatGPT, Claude, Gemini y agentes de IA.Soy…)

## Resumen

OpenAI lanzó codex-plugin-cc, un plugin oficial que integra su agente de programación Codex dentro de Claude Code. Permite combinar ambos modelos en un mismo flujo donde Claude desarrolla y Codex audita lógica, casos borde y seguridad mediante comandos y hooks de bloqueo.

## Recursos clave mencionados

- Video original: <https://youtube.com/shorts/srvsnKCQYgQ?si=L1lWe5mAw3CBuwV0>
- Repositorio oficial en GitHub: https://github.com/openai/codex-plugin-cc (licencia Apache-2.0)
- Comandos slash del plugin en Claude Code:
  - /codex:review (ejecuta una revisión estándar de Codex sobre el trabajo actual)
  - /codex:adversarial-review (revisión escéptica orientada a detectar fallos y vulnerabilidades)
  - /codex:rescue (delega investigación o resolución de problemas a Codex)
  - /codex:status, /codex:result, /codex:cancel (gestión de trabajos activos o recientes)
  - /codex:setup --enable-review-gate (activa el hook de bloqueo automático)

## Hallazgos

- **Flujo colaborativo entre modelos rivales:** Claude Code genera la implementación inicial mientras Codex actúa como revisor independiente para detectar errores lógicos, casos borde omitidos y vulnerabilidades de seguridad (como inyecciones SQL o asignaciones erróneas = en lugar de ===).
- **Modo Review Gate (/codex:setup --enable-review-gate):** Utiliza un stop hook que ejecuta automáticamente una revisión de Codex sobre la respuesta de Claude; si detecta problemas, bloquea la finalización de la tarea hasta que Claude los corrija.
- **Advertencia de consumo de cuotas:** El bucle continuo de validación entre Claude y Codex en modo review gate puede agotar rápidamente los límites de uso de ambos planes si no se supervisa activamente la sesión.
