# Agente de IA en WhatsApp con Claude Code, OpenRouter y Cal.com

**Fuente:** https://www.youtube.com/shorts/ofpZiOvYMHI
**Fecha archivado:** 2026-11-16
**Tipo:** Video de YouTube
**Canal:** [revolutia](https://www.youtube.com/@revolutia-ia) — 33.9 mil suscriptores
**Carpeta sugerida:** ia/

## Resumen

Guía técnica en ocho pasos para implementar un agente de IA en WhatsApp mediante Claude Code, Meta Developers, OpenRouter y Cal.com, diferenciándolo de un chatbot tradicional al integrar memoria conversacional, datos de negocio, agendamiento y despliegue en VPS.

## Recursos clave mencionados

- [Video original en YouTube](https://www.youtube.com/shorts/ofpZiOvYMHI)
- Claude Code (modo Plan)
- Meta Developers (WhatsApp Business API y Webhooks)
- OpenRouter (API unificada para modelos Claude, GPT y Gemini)
- Cal.com (API/herramienta de gestión de agenda y citas)
- Servidor VPS (entorno de alojamiento continuo)

## Hallazgos

- **Diferencia funcional:** A diferencia de un chatbot estático, un agente mantiene historial conversacional, consulta reglas/precios reales del negocio y ejecuta acciones externas (agendamiento).
- **Arquitectura modular:** Utiliza Claude Code en modo plan para diseñar el flujo, Meta Developers para webhooks de entrada, OpenRouter como enrutador multimodelo y Cal.com para cierre de citas.
- **Gestión de estado y contexto:** Requiere persistir y reenviar el historial reciente en cada petición junto con la base de conocimiento del negocio para evitar alucinaciones.
- **Validación y producción:** Exige pruebas adversarias (mensajes atípicos o citas inválidas) antes de migrar el servicio desde un entorno local hacia un servidor VPS operativo 24/7.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción y alcance:** Diferenciación entre chatbot tradicional y agente de IA con capacidad de acción.
- **[00:00:04] Paso 1 - Planificación:** Definición de negocio, clientes y capacidades utilizando Claude Code en modo plan.
- **[00:00:16] Paso 2 - Integración WhatsApp:** Creación de aplicación en Meta Developers, alta de número de prueba y configuración de webhook.
- **[00:00:22] Paso 3 - Conexión LLM:** Integración con OpenRouter para acceder mediante una única API a modelos como Claude, GPT o Gemini.
- **[00:00:29] Paso 4 - Memoria conversacional:** Almacenamiento y envío del historial reciente junto con cada nuevo mensaje.
- **[00:00:35] Paso 5 - Contexto de negocio:** Inyección de servicios, precios, horarios y reglas de agendamiento para evitar respuestas inventadas.
- **[00:00:43] Paso 6 - Herramientas externas:** Conexión con Cal.com para consultar disponibilidad, ofrecer horarios y confirmar citas.
- **[00:00:57] Paso 7 - Pruebas de estrés:** Validación con casos borde, citas imposibles e intentos de manipulación antes de desplegar.
- **[00:01:05] Paso 8 - Despliegue en producción:** Migración del agente a un servidor VPS para operación continua independiente del equipo local.
