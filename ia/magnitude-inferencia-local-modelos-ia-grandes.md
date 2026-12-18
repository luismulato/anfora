# Magnitude: inferencia local de modelos de IA grandes

**Fuente:** https://youtube.com/shorts/FcZpHKOXvWQ?si=hCYMlNA0TgMn96Kd
**Fecha archivado:** 2026-12-18
**Tipo:** Video de YouTube
**Canal:** [Iván Vázquez | IA y Vibe Code](https://www.youtube.com/@ivanvazquez_dev)

## Resumen

Magnitude es un motor de inferencia open source que permite ejecutar modelos de IA de 35.000 millones de parámetros (como Qwen) en equipos convencionales, distribuyendo el modelo entre GPU, memoria RAM y disco SSD para conectarlo con agentes locales.

## Recursos clave mencionados

- Video analizado: https://youtube.com/shorts/FcZpHKOXvWQ?si=hCYMlNA0TgMn96Kd
- Repositorio oficial en GitHub: `magnitudedev/magnitude` (`magnitude.dev`)
- Modelos mencionados: Qwen (35B), DeepSeek, Gemma, Nemotron
- Agentes compatibles: Claude Code, Codex, Cline

## Hallazgos

- Permite ejecutar modelos que no caben enteros en la memoria RAM/VRAM repartiéndolos entre tarjeta gráfica, memoria RAM y disco SSD.
- La lectura desde disco es más lenta que desde memoria, por lo que el rendimiento depende del hardware del equipo.
- Para generar cada palabra solo utiliza alrededor del 5% del modelo.
- Analiza el hardware del ordenador, compara velocidad, inteligencia y memoria, y recomienda el modelo adecuado para el equipo.
- Se integra con un clic con Claude Code, Codex y Cline para que los agentes respondan con el modelo local descargado.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción a modelos grandes locales:** Uso gratuito de modelos de 35.000 millones de parámetros como Qwen en ordenadores convencionales.
- **[00:00:12] Presentación de Magnitude:** Proyecto de código abierto con más de 20.000 estrellas en GitHub que distribuye el modelo entre GPU, memoria y disco.
- **[00:00:33] Eficiencia y recomendación de hardware:** Uso aproximado del 5% del modelo por palabra y evaluación de velocidad, inteligencia y memoria según el equipo.
- **[00:00:41] Integración con agentes:** Conexión con un clic a Claude Code, Codex y Cline.
