# Asistente de voz local con Claude Code, ElevenLabs y MCP

**Fuente:** https://youtube.com/shorts/hfCO145LgbM?si=y2ojwUth4mNB9F_4
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [revolutia](https://www.youtube.com/@revolutia-ia) — 34.3 mil suscriptores

## Resumen

Procedimiento para desplegar un asistente personal de voz open source ("Jarvis") en local utilizando Claude Code para clonar e instalar un repositorio de GitHub, síntesis de voz mediante la API de ElevenLabs e integración con herramientas personales vía servidores MCP.

## Recursos clave mencionados

- Video analizado: <https://youtube.com/shorts/hfCO145LgbM?si=y2ojwUth4mNB9F_4>
- Repositorio de GitHub: <https://github.com/Julian-Ivanov/jarvis-voice-assistant> (jarvis-voice-assistant por Julian Ivanov)
- CLI de desarrollo agéntico: Claude Code (claude)
- API de síntesis de voz: ElevenLabs
- Protocolo de integración: Model Context Protocol (MCP) para Google Calendar y Gmail (\~/.claude.json)

## Hallazgos

- **Despliegue automatizado con Claude Code:** El repositorio de GitHub se clona, configura y despliega indicando directamente a Claude Code la instrucción de instalación a partir de la URL del proyecto (git clone https://github.com/Julian-Ivanov/jarvis-voice-assistant.git y configuración automática del entorno y puente).
- **Síntesis de voz personalizada:** La capa auditiva del asistente se configura vinculando una clave de API de ElevenLabs y seleccionando una voz específica a través de Claude Code.
- **Conexión de herramientas vía MCP:** El asistente accede a calendario, bandeja de entrada e información financiera conectando servidores MCP en la configuración de Claude (\~/.claude.json) y reiniciando el puente del asistente (jarvis bridge), permitiendo ejecutar acciones y generar resúmenes diarios sin abrir aplicaciones manualmente.
- **Control y soberanía del código:** Al basarse en una arquitectura open source ejecutada localmente, el usuario mantiene la propiedad de la implementación sin depender de cambios tarifarios de terceros.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción y concepto:** Presentación del despliegue local y gratuito de un asistente personal tipo Jarvis.
- **[00:00:09] Instalación mediante Claude Code:** Copia del enlace del repositorio de GitHub (https://github.com/Julian-Ivanov/jarvis-voice-assistant) en Claude Code para descarga e instalación automática de dependencias.
- **[00:00:19] Integración de voz con ElevenLabs:** Configuración de la API key de ElevenLabs y selección de voz mediante instrucciones en lenguaje natural.
- **[00:00:24] Conexión de herramientas y flujo diario:** Vinculación de Google Calendar y Gmail mediante servidores MCP en \~/.claude.json para recibir reportes y ejecutar tareas directamente.
- **[00:00:35] Ventajas open source:** Propiedad del código y ausencia de bloqueos o aumentos de precio por suscripción.
