# OpenJarvis: framework local-first para agentes de IA personales

<img src="https://repository-images.githubusercontent.com/1158198234/5addf8a6-a517-457d-b5d5-9db286303fcc" alt="Logo oficial de OpenJarvis (imagen social del repositorio open-jarvis/OpenJarvis en GitHub)" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://github.com/open-jarvis/openjarvis
**Fecha archivado:** 2026-12-05
**Tipo:** Repositorio / Documentación

## Resumen

Framework de código abierto (Apache 2.0) desarrollado en Stanford SAIL dentro de la iniciativa *Intelligence Per Watt*. Permite construir y ejecutar agentes de IA personales localmente por defecto, integrando múltiples motores de inferencia, memoria persistente y servidores MCP sin depender de la nube.

## Recursos clave mencionados

- Repositorio oficial: [open-jarvis/OpenJarvis](https://github.com/open-jarvis/openjarvis)
- Sitio del proyecto: [openjarvis.stanford.edu](https://openjarvis.stanford.edu/)
- Documentación completa: [open-jarvis.github.io/OpenJarvis](https://open-jarvis.github.io/OpenJarvis/)
- Instalación rápida (macOS/Linux): `curl -fsSL https://open-jarvis.github.io/OpenJarvis/install.sh | bash`

## Hallazgos

- **Arquitectura en cinco primitivas:** separa de forma modular *Intelligence* (selección de modelos), *Engine* (motores de inferencia), *Agents* (8 agentes integrados), *Tools & Memory* (herramientas, recuperación y estado local) y *Learning* (mejora continua mediante trazas de interacción).
- **Compatibilidad de motores y hardware:** soporta más de 10 backends (Ollama, vLLM, SGLang, llama.cpp, MLX, Exo, LiteLLM y APIs en la nube), detectando automáticamente la GPU/NPU y VRAM disponible para recomendar la configuración óptima.
- **Agentes y flujos automatizados:** incluye modos de ejecución bajo demanda, programados (cron) y continuos para tareas como resúmenes matutinos (*morning-digest*), investigación profunda (*deep-research*) sobre documentos locales indexados y asistencia de código (*code-assistant*).
- **Ecosistema abierto y MCP:** expone una API compatible con OpenAI, soporta servidores MCP externos y permite importar *skills* bajo el estándar abierto `agentskills.io`.

## Notas relacionadas

- [OpenJarvis: Framework de IA personal local de Stanford](openjarvis-framework-de-ia-personal-local-de-stanford.md) (short de Lautaro Nievas, 2026-11-30)
- [OpenJarvis: asistente de IA local y de código abierto de Stanford](openjarvis-asistente-ia-local-stanford.md) (short de Lautaro Nievas, 2026-12-04)
