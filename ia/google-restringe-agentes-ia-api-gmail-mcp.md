# Restricciones de Google a agentes de IA en la API de Gmail y uso de MCP

<img src="https://media.thenextweb.com/2026/11/google-logo-neon-sign-office-wall-sydney.jpg" alt="Logo de Google en neón, imagen de la nota de The Next Web sobre las nuevas reglas de Workspace para agentes de IA" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://youtube.com/shorts/3VMOZK0uzzg
**Fecha archivado:** 2026-12-05
**Tipo:** Video de YouTube
**Canal:** [David Zedan](https://www.youtube.com/@DavidZedan) — 31.1 mil suscriptores (Welcome to David Zedan—where we look past the tech headlines to see what's really happening under the hood.)

## Resumen

A partir del 1 de febrero, Google prohíbe que los agentes de IA llamen directamente a la API de Gmail, Drive y Calendar. Deberán conectarse mediante servidores MCP oficiales o la herramienta CLI de Google, con nuevos límites de uso y retención de datos.

## Recursos clave mencionados

- Video analizado: https://youtube.com/shorts/3VMOZK0uzzg
- Servidor MCP oficial de Gmail de Google (30 herramientas integradas)
- Herramienta de línea de comandos (CLI) oficial de Google

## Hallazgos

- **Bloqueo de API directa:** Desde el 1 de febrero, los agentes que llamen directamente a la API de Gmail quedarán limitados al nivel gratuito e infringirán los términos de servicio; las aplicaciones tradicionales no afectadas pueden seguir usando la API.
- **Migración a MCP:** El inicio de sesión debe marcarse como agente de IA y apuntar al servidor MCP de Gmail, que incluye 30 herramientas (búsqueda de hilos, envío, respuestas, etc.).
- **Cuotas y precios:** Cada proyecto recibe 5.000 solicitudes gratuitas diarias, con planes de pago disponibles a partir del 1 de abril.
- **Privacidad y retención:** Los agentes no pueden conservar memoria ni perfiles construidos con datos de Google por más de 30 días, y queda prohibido entrenar modelos con correos electrónicos bajo pena de desconexión inmediata.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Cambio de reglas para agentes:** Anuncio de la restricción de llamadas directas a la API de Gmail, Drive y Calendar desde el 1 de febrero y obligación de usar MCP o CLI.
- **[00:00:26] Configuración y cuotas:** Indicación de marcar el inicio de sesión como agente de IA hacia el servidor MCP de Gmail (30 herramientas) y límite de 5.000 solicitudes diarias gratuitas hasta los planes pagos de abril.
- **[00:00:44] Reglas de datos y sanciones:** Límite de 30 días para retención de memoria/perfiles, prohibición de entrenamiento con correos y desconexión inmediata ante incumplimientos.
