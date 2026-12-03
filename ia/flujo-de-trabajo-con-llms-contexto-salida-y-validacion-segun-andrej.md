# Flujo de trabajo con LLMs: contexto, salida y validación según Andrej Karpathy

**Fuente:** https://youtu.be/hRCohhAxs7I?si=znGmtf8dEDPgorER
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Xavier Mitjana](https://www.youtube.com/@XavierMitjana) — 24.9 mil suscriptores (Este canal pretende hacer la inteligencia artificial para la creación de contenido accesible y práctica. En él…)

## Resumen

Análisis del método atribuido a Andrej Karpathy para optimizar el trabajo con modelos de lenguaje (ChatGPT, Gemini, Claude) mediante tres controles del usuario: enriquecimiento de entrada, formatos de salida estructurados y auditoría crítica contra alucinaciones.

## Recursos clave mencionados

- Video analizado: <https://youtu.be/hRCohhAxs7I?si=znGmtf8dEDPgorER>
- Norma aeronáutica ASD-STE100 (Simplified Technical English) para redacción técnica precisa.
- Estudio de la Universidad de Stanford sobre velocidad de dictado por voz frente a escritura en teclado.
- Estudio de Anthropic sobre sesgo de complacencia (sycophancy) en modelos entrenados con retroalimentación humana (RLHF).
- Hardware/software mencionado (patrocinio): Plaud Note Pro y Plaud NotePin S para transcripción de reuniones.

## Hallazgos

- **Enriquecimiento del contexto (Entrada):** El cuello de botella actual no es la capacidad del modelo, sino la falta de contexto. Se recomienda dictar instrucciones por voz (hasta tres veces más rápido que teclear según Stanford), solicitar al modelo que entreviste al usuario de a una pregunta con opciones antes de redactar, e inyectar transcripciones completas de reuniones instruyendo explícitamente marcar dudas sin inventar datos.
- **Escalera de formatos (Salida):** Para evitar muros de texto difíciles de procesar, se proponen cuatro niveles progresivos de consumo: redacción en lenguaje técnico sencillo inspirado en la norma ASD-STE100 (oraciones cortas, voz activa, sin perder precisión), diagramas de flujo con flechas, interfaces web interactivas con filtros/calculadoras y videos explicativos animados efímeros ("de usar y tirar").
- **Auditoría contra la complacencia (Filtro):** Los LLMs tienden a validar sus propias respuestas por sesgo de complacencia. Para mitigar errores camuflados en formatos atractivos, se debe abrir una sesión nueva sin historial previo, asignar un rol de revisor crítico que busque fallos con citas textuales —otorgándole permiso explícito para declarar que el texto es sólido si no halla errores— y verificar los datos críticos directamente en la fuente original.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción y modelo de la tubería:** Planteamiento de los tres puntos de control del usuario (entrada, salida y filtro) frente a la evolución de los modelos.
- **[00:02:56] Punto 1 — Entrada (Dictado por voz):** Comparativa entre prompts tecleados y dictados; aporte de matices y velocidad de captura según estudio de Stanford.
- **[00:05:11] Entrevista inversa:** Instrucción para que el LLM realice hasta cinco preguntas secuenciales con opciones antes de generar documentos complejos.
- **[00:07:35] Contexto de reuniones:** Integración de transcripciones completas (mención patrocinada a Plaud) y regla para evitar que el modelo rellene vacíos con suposiciones.
- **[00:10:24] Punto 2 — Salida (Escalón 1 - Lenguaje técnico):** Adaptación de la norma aeronáutica ASD-STE100 para obtener respuestas claras sin pérdida de datos críticos.
- **[00:13:08] Escalones 2, 3 y 4 de salida:** Uso de esquemas con flechas, aplicaciones web interactivas y videos animados efímeros para acelerar la comprensión.
- **[00:15:16] Punto 3 — Filtro y sesgo de complacencia:** Riesgos de confiar en formatos visualmente atractivos y explicación del sesgo de aprobación en LLMs.
- **[00:17:43] Protocolo de revisión crítica:** Uso de una conversación limpia con rol de auditor y verificación manual en la fuente original.
- **[00:19:55] Cierre:** Recapitulación de la metodología de tres etapas.
