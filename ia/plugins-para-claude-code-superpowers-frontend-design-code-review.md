# Plugins para Claude Code: superpowers, frontend-design, code-review, security-guidance, claude-mem y gstack

**Fuente:** https://youtube.com/shorts/Q6y3h1OXBIs?si=KWhUOO6icsFNubd8
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Anton - IA para todos](https://www.youtube.com/@antonspain_ia) — 3.1 K suscriptores (🤖 Novedades de IA cada día 🇪🇸🛠️ Herramientas útiles explicadas fácil📩 Colaboraciones: sparkedframes@gmail.com🔔…)

## Resumen

Compilación de seis plugins para Claude Code (superpowers, frontend-design, code-review, security-guidance, claude-mem y gstack) con sus repositorios oficiales y comandos de instalación para estructurar planificación, UI, revisión multi-agente, seguridad, memoria persistente y orquestación de ingeniería.

## Recursos clave mencionados

- Video original: <https://youtube.com/shorts/Q6y3h1OXBIs?si=KWhUOO6icsFNubd8>
- Marketplace oficial de Anthropic: <https://github.com/anthropics/claude-plugins-official>
- superpowers (obra/superpowers):
  - Repositorio: <https://github.com/obra/superpowers>
  - Instalación: /plugin install superpowers@claude-plugins-official
- frontend-design (Anthropic):
  - Repositorio: <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design>
  - Instalación: /plugin install frontend-design@claude-plugins-official
- code-review (Anthropic):
  - Repositorio: <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review>
  - Instalación y uso: /plugin install code-review@claude-plugins-official · /code-review
- security-guidance (Anthropic):
  - Repositorio: <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance>
  - Instalación: /plugin install security-guidance@claude-plugins-official
- claude-mem (thedotmack/claude-mem):
  - Repositorio: <https://github.com/thedotmack/claude-mem>
  - Instalación: /plugin marketplace add thedotmack/claude-mem seguido de /plugin install claude-mem
- gstack (garrytan/gstack):
  - Repositorio: <https://github.com/garrytan/gstack>
  - Instalación: git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git \~/.claude/skills/gstack && cd \~/.claude/skills/gstack && ./setup
  - Comandos principales: /plan-ceo-review, /plan-eng-review, /ship, /qa

## Hallazgos

- **Planificación y flujo estructurado (superpowers):** Incorpora skills como brainstorming, writing-plans, executing-plans, test-driven-development, systematic-debugging, subagent-driven-development y requesting-code-review para evitar que el agente programe sin plan previo.
- **Diseño de interfaces (frontend-design):** Plugin oficial que evita estéticas genéricas definiendo paletas de color y tipografías personalizadas antes de generar código de interfaz.
- **Revisión concurrente (code-review):** Lanza cuatro agentes en paralelo sobre un cambio o pull request para validar reglas del proyecto (CLAUDE.md), detectar fallos y auditar lógica y seguridad.
- **Prevención de vulnerabilidades (security-guidance):** Plugin oficial que supervisa más de 25 patrones de riesgo (inyección de comandos, uso de eval(), XSS, SSRF, deserialización insegura, inyección SQL, path traversal y exposición de secretos) antes de confirmar cambios.
- **Contexto persistente (claude-mem):** Almacena localmente en SQLite y ChromaDB y resume con IA lo realizado en cada sesión para restaurar estado, decisiones de arquitectura y reglas del proyecto al iniciar nuevas sesiones.
- **Orquestación de roles (gstack):** Agrupa más de 20 skills orientadas al ciclo completo de producto, permitiendo ejecutar revisiones desde perspectiva de producto (/plan-ceo-review), arquitectura técnica (/plan-eng-review), despliegue (/ship) y pruebas en navegador (/qa).

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción:** Planteamiento de convertir Claude Code en un equipo de trabajo mediante seis plugins.
- **[00:00:05] Superpowers:** Plugin de planificación, desarrollo guiado por pruebas y revisión automática del propio trabajo.
- **[00:00:15] Frontend Design:** Plugin oficial para generar interfaces web con diseño personalizado.
- **[00:00:24] Code Review:** Ejecución de cuatro agentes en paralelo para auditar código y reglas del proyecto.
- **[00:00:32] Security Guidance:** Plugin oficial para detectar vulnerabilidades de seguridad antes de subir código.
- **[00:00:38] Claude-mem:** Sistema de memoria persistente entre sesiones para conservar contexto del proyecto.
- **[00:00:44] gstack:** Paquete de más de 20 skills que simula roles de CEO, ingeniería, lanzamientos y control de calidad.
