# OpenJarvis: Framework de IA personal local de Stanford

**Fuente:** https://youtube.com/shorts/wX7NIlIvzjM?si=9w0sYTaXB0lWoRNu
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Lautaro Nievas](https://www.youtube.com/@nievaslautaro) — 2.23 K suscriptores (Soy Lautaro Nievas, fundador de Nievas Consulting.Estás en el canal donde te muestr cómo implementar inteligen…)

## Resumen

OpenJarvis es un framework de código abierto (Apache 2.0) desarrollado en Stanford para construir y ejecutar agentes de IA personales de forma local. Integra motores como Ollama y vLLM con memoria persistente y herramientas sin depender de suscripciones en la nube.

## Recursos clave mencionados

- Video analizado: <https://youtube.com/shorts/wX7NIlIvzjM?si=9w0sYTaXB0lWoRNu>
- Repositorio oficial en GitHub: <https://github.com/open-jarvis/OpenJarvis>
- Documentación y sitio oficial: <https://openjarvis.stanford.edu/>
- Instalación rápida (macOS / Linux / WSL2): curl -fsSL https://open-jarvis.github.io/OpenJarvis/install.sh | bash
- Instalación nativa en Windows: irm https://open-jarvis.github.io/OpenJarvis/install.ps1 | iex

## Hallazgos

- **Arquitectura local-first:** Permite ejecutar agentes autónomos en hardware propio (Apple Silicon, NVIDIA, AMD, CPUs) mediante motores como Ollama, vLLM, SGLang o llama.cpp, reservando las APIs en la nube solo como opción secundaria.
- **Cinco primitivas componibles:** Estructura los asistentes personales en Inteligencia (selección de modelos según hardware), Motor de inferencia, Agentes (8 tipos integrados bajo modos bajo demanda, programados o continuos), Herramientas/Memoria (incluyendo soporte para servidores MCP) y Aprendizaje continuo.
- **Automatización de flujos personales:** Soporta tareas programadas e integraciones con servicios como Gmail, Google Calendar y Google Drive para triaje de correos pendientes y generación de resúmenes diarios por voz o texto.
- **Despliegue asistido:** Puede clonarse e instalarse directamente desde agentes de terminal como Claude Code o mediante scripts de inicio rápido (./scripts/quickstart.sh) con interfaz web local y aplicación de escritorio.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Presentación de OpenJarvis:** Introducción al proyecto abierto lanzado en Stanford como alternativa local frente a asistentes comerciales como Siri.
- **[00:00:10] Instalación y configuración inicial:** Uso del repositorio en GitHub mediante Claude Code para automatizar la instalación y selección de voz.
- **[00:00:15] Integración con correo y calendario:** Conexión con Gmail y calendario para priorizar mensajes sin leer y detectar correos pendientes de respuesta.
- **[00:00:23] Ejecución local y licencia abierta:** Funcionamiento directo en la computadora del usuario bajo código abierto y sin costo de suscripción.
