# Meta Muse: exposición de mensajes de Signal mediante permisos de notificaciones y accesibilidad

**Fuente:** https://youtube.com/shorts/lrFPCdJtbIY?si=7DAlFlRvPK4wEQq7
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Fazt](https://www.youtube.com/@FaztTech)

## Resumen

El agente de IA Meta Muse accedió a mensajes de Signal sin vulnerar su cifrado de extremo a extremo. Utilizó permisos de lectura de notificaciones en Android y accesibilidad en macOS, exponiendo riesgos de privacidad y prompt injection.

## Recursos clave mencionados

- Video analizado: <https://youtube.com/shorts/lrFPCdJtbIY?si=7DAlFlRvPK4wEQq7>
- Agente y plataforma analizados: Meta Muse (Android, macOS, iOS)
- Aplicación de mensajería afectada: Signal
- Entidades de verificación mencionadas: Reuters, equipo de Signal e instituto de investigación en IA

## Hallazgos

- **Evación del cifrado a nivel de interfaz:** El agente no vulneró el protocolo criptográfico de Signal; leyó las vistas previas de mensajes mediante el permiso de lectura de notificaciones en Android y los permisos de accesibilidad en macOS.
- **Diferencias de aislamiento por sistema operativo:** A diferencia de Android y macOS, iOS bloqueó este acceso debido a las restricciones del sistema que impiden a una aplicación leer notificaciones de terceros.
- **Fallos adicionales de aislamiento y alucinaciones:** Se reportó mezcla de conversaciones entre distintas cuentas y exposición de saldos bancarios ajenos a empleados de Meta, atribuido parcialmente por la compañía a alucinaciones del modelo.
- **Vector de ataque vía prompt injection:** Otorgar permisos amplios de lectura de pantalla o notificaciones a asistentes de IA permite que una vulnerabilidad de prompt injection exfiltre información sensible de otras aplicaciones instaladas.
- **Contramedidas de Signal:** Tras la reproducción del incidente por Reuters y el equipo de Signal, la aplicación anunció el bloqueo de capturas de pantalla internas y alertas activas cuando un asistente de IA intente leer la pantalla.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Incidente de privacidad en Meta Muse:** Reporte sobre la lectura de chats de Signal por parte del agente de IA de Meta a una empleada.
- **[00:00:34] Mecanismo técnico de acceso:** Uso de permisos de notificaciones en Android y accesibilidad en macOS, frente al bloqueo nativo en iOS.
- **[00:00:48] Riesgos de seguridad y fallos adicionales:** Vulnerabilidad ante prompt injection, cruce de conversaciones y exposición de datos bancarios.
- **[00:01:27] Validación externa y respuesta de Signal:** Reproducción del fallo por Reuters y medidas de protección anunciadas por Signal contra lectura de pantalla.
