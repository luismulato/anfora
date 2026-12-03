# DeepSeek Harness: entorno agéntico de código abierto y conexión con APIs gratuitas

**Fuente:** https://youtube.com/shorts/Uw690V9aWrs?si=-CXaOPDr3jlXmEfY
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Martín Toledo | IA & Automatización ](https://www.youtube.com/@SoyMartinToledo) — 12.5 mil suscriptores (Para usar la IA no necesitas ser programador ni hablar en chino: va de trabajar mejor y vivir más tranquilo.So…)

## Resumen

DeepSeek Harness es una herramienta gratuita y abierta que funciona como alternativa a Claude Code en web y escritorio. Permite ejecutar múltiples agentes simultáneos mediante APIs gratuitas y reutilizar carpetas locales de skills portables entre distintas plataformas.

## Recursos clave mencionados

- Video analizado: <https://youtube.com/shorts/Uw690V9aWrs?si=-CXaOPDr3jlXmEfY>
- Repositorio oficial: <https://github.com/deepseek-ai/deepseek-harness>
- Sitio oficial y descarga de escritorio (macOS / Windows): <https://www.deepseek.com/en/harness/>
- Documentación técnica: <https://deepseek-harness.github.io/deepseek-harness/>
- Paquete npm: <https://www.npmjs.com/package/@deepseek-ai/dsh>
- Plugin oficial de monitoreo de contexto: <https://github.com/bowenliang123/dsh-context>
- Comandos de instalación y ejecución:
  - Ejecución directa vía npm: npx @deepseek-ai/dsh web
  - Instalación desde código fuente: git clone https://github.com/deepseek-ai/deepseek-harness.git && cd deepseek-harness && pnpm install && pnpm run build && pnpm dsh web
- Proveedores de modelos y API mencionados: DeepSeek, OpenCode, OpenRouter
- Herramientas compatibles con skills portables: Claude Code, Codex

## Hallazgos

- **Arquitectura modular y abierta:** DeepSeek Harness (lanzado el 13 de agosto según el video) ofrece interfaz web y de escritorio bajo un enfoque donde cada capacidad (modelos, herramientas, skills, sesiones, sandboxes, almacenamiento y UI) funciona como un plugin intercambiable sobre el núcleo Cordis.
- **Conexión con proveedores de API externos:** Permite configurar proveedores gratuitos o de terceros (como OpenRouter o OpenCode) para operar varios agentes en paralelo sin depender de una suscripción fija mensual.
- **Portabilidad de skills:** Las instrucciones y capacidades definidas en carpetas locales de skills pueden reutilizarse directamente entre DeepSeek Harness, Claude Code y Codex, evitando el bloqueo de proveedor (vendor lock-in).
- **Modos de operación:** Incluye ajustes preestablecidos (Standard mode, PTC mode, Minimal mode, Creator mode) y permite crear perfiles de agentes personalizados (como un consultor con acceso a archivos y bash).

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Presentación de DeepSeek Harness:** Lanzamiento como alternativa gratuita y abierta a Claude Code disponible en web y escritorio.
- **[00:00:19] Conexión de modelos gratuitos por API:** Configuración de múltiples agentes trabajando en paralelo mediante APIs externas sin costo.
- **[00:00:30] Agentes personalizados y skills portables:** Creación de un agente consultor con skills compartibles con Claude Code y Codex.
