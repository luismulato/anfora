# Arquitectura de agente de voz con IA para reservas por streaming

<img src="https://livekit.com/opengraph-image.png?opengraph-image.10qgazecccxaz.png" alt="Imagen oficial de LiveKit: framework open source para construir agentes de IA de voz, video y físicos" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://youtube.com/shorts/KzM5RLmvOaI?si=FuschiLGNcapEPgn
**Fecha archivado:** 2026-12-03
**Tipo:** Video de YouTube
**Canal:** [El Rincón Del Dev](https://www.youtube.com/@elrincondeldev) — 57.1 mil suscriptores (Hey! Mi nombre es Jose, aunque en las redes se me conoces más como El Rincón Del Dev, soy desarrollador web…)

## Resumen

El video detalla la arquitectura técnica para construir un agente de voz telefónico capaz de agendar citas. Combina transcripción, un LLM rápido con acceso a herramientas, síntesis de voz y comunicación por streaming orquestada con LiveKit.

## Recursos clave mencionados

- https://youtube.com/shorts/KzM5RLmvOaI?si=FuschiLGNcapEPgn
- Modelo de transcripción (STT): Deepgram
- Modelo de lenguaje (LLM): Qwen 3.8
- Síntesis de voz (TTS): ElevenLabs
- Framework de orquestación en tiempo real: LiveKit

## Hallazgos

- **Arquitectura en tres piezas:** El agente se divide en oído (STT para voz a texto), cerebro (LLM para decidir la respuesta) y boca (TTS para texto a voz).
- **Ejecución de acciones:** Para agendar citas, el LLM recibe acceso a un servicio externo que activa con los datos extraídos del usuario.
- **Interrupciones en tiempo real:** La operación por streaming permite que el usuario interrumpa al agente mientras habla, logrando una conversación natural.
- **Orquestación telefónica:** Un framework como LiveKit conecta toda la tubería de audio y lógica directamente a un número de teléfono.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Planteamiento:** Respuesta técnica a cómo construir un agente de IA para atender llamadas y dar citas.
- **[00:00:06] Componentes base:** Desglose en oído (Deepgram), cerebro (LLM rápido y económico) y boca (ElevenLabs).
- **[00:00:33] Flujo de procesamiento:** Transcripción de voz, generación de respuesta estructurada bajo reglas y retorno al usuario.
- **[00:00:45] Reserva de citas:** Integración de un servicio externo invocado por el LLM cuando detecta intención de reserva.
- **[00:00:52] Streaming y orquestación:** Uso de streaming para interrupciones instantáneas y LiveKit conectado a telefonía.

## Perfil del creador

- **Instagram:** [@elrincondeldev](https://www.instagram.com/elrincondeldev/) — José Ramón Montes

## Modelo de negocio y alternativas open source

- **Deepgram (STT - Transcripción):** De pago (API comercial). Alternativas open source recomendadas: **OpenAI Whisper / Faster-Whisper** (licencia MIT) y **Vosk / Sherpa-ONNX** (motores ligeros para streaming).
- **Qwen (LLM - Cerebro):** Open-weights / Open source (ejecutable localmente con Ollama, vLLM o LM Studio).
- **ElevenLabs (TTS - Síntesis de voz):** De pago (API comercial). Alternativas open source recomendadas: **Kokoro-82M** (licencia Apache-2.0) y **Qwen3-TTS** (licencia Apache-2.0).
- **LiveKit (Orquestación en tiempo real):** Open source (licencia Apache-2.0, autoalojable con Docker o vía LiveKit Cloud).
