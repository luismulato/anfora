# Arquitectura de asistente de IA personal en 9 pasos

<img src="https://opengraph.githubassets.com/d1fe92fea83f5d97050d15b478e749d1e254adc33876c45f998b7a645844fd8c/NousResearch/hermes-agent" alt="Tarjeta oficial del repositorio NousResearch/hermes-agent en GitHub, el framework de agentes del paso 3" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://www.youtube.com/watch?v=-T89XdB-vzY
**Fecha archivado:** 2026-12-05
**Tipo:** Video de YouTube
**Canal:** [Anton - IA para todos](https://www.youtube.com/@antonspain_ia) — 3.94 mil suscriptores (Novedades de IA cada día; herramientas útiles explicadas fácil)

## Resumen

Arquitectura modular en nueve pasos para desplegar un asistente de IA personal sobre hardware local o en la nube, integrando modelos de lenguaje, frameworks de agentes, memoria persistente, skills personalizadas, canales de mensajería, síntesis de voz e interfaz.

## Recursos clave mencionados

- Video original: [YouTube](https://www.youtube.com/watch?v=-T89XdB-vzY)
- Modelos base: [Claude](https://claude.ai/), [GPT](https://chatgpt.com/), [Gemini](https://gemini.google.com/)
- Frameworks de agentes: [Hermes Agent (GitHub)](https://github.com/nousresearch/hermes-agent), [OpenClaw](https://openclaw.ai/) ([GitHub](https://github.com/openclaw))
- Memoria persistente: [Letta (GitHub)](https://github.com/letta-ai/letta)
- Síntesis de voz: [ElevenLabs](https://elevenlabs.io/)
- Desarrollo de interfaz: [Claude Code](https://claude.com/product/claude-code)
- Canales: [Telegram](https://telegram.org/), [WhatsApp](https://www.whatsapp.com/)

## Hallazgos

- Desacoplar el modelo de lenguaje del resto del sistema permite cambiar entre Claude, GPT o Gemini sin rehacer la arquitectura.
- El uso de frameworks de agentes (Hermes Agent, OpenClaw) transforma un LLM pasivo en un asistente capaz de ejecutar acciones.
- La combinación de contexto de negocio (PERFIL.md), memoria a largo plazo (Letta) y skills modulares (/presupuesto, /informe) permite automatizar flujos de trabajo reales.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Paso 1 - Infraestructura:** Elección de hardware (portátil viejo, Mac Mini o servidor en la nube).
- **[00:00:10] Paso 2 - Modelo base:** Selección flexible entre Claude, GPT o Gemini.
- **[00:00:15] Paso 3 - Agente:** Instalación de Hermes Agent u OpenClaw para dotar al modelo de capacidad de acción.
- **[00:00:22] Paso 4 - Contexto:** Definición de identidad y funcionamiento del negocio.
- **[00:00:26] Paso 5 - Herramientas:** Conexión con correo electrónico, calendario y navegador.
- **[00:00:31] Paso 6 - Memoria:** Implementación de memoria persistente con Letta.
- **[00:00:35] Paso 7 - Skills:** Creación de habilidades específicas como presupuestos e informes.
- **[00:00:40] Paso 8 - Canales y voz:** Integración con Telegram o WhatsApp y síntesis de voz con ElevenLabs.
- **[00:00:45] Paso 9 - Interfaz:** Desarrollo de interfaz personalizada con Claude Code conectada a la voz.
