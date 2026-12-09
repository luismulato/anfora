# Auditoría de seguridad multiagente de Cloudflare con Claude Code

**Fuente:** https://youtube.com/shorts/tqlIyKwCOXk?si=FurRZBsT4tBpZfGn
**Fecha archivado:** 2026-12-08
**Tipo:** Video de YouTube
**Canal:** [Andrea Eskailet](https://www.youtube.com/@andrea.eskailet) — 15.6 mil suscriptores (Hola, soy Andrea. Construyo contigo. Soy quien está detrás de Eskailet)

## Resumen

Herramienta gratuita y de código abierto de Cloudflare que orquesta un equipo de agentes en Claude para auditar aplicaciones. Mapea la superficie de ataque, busca vulnerabilidades específicas y valida cada hallazgo mediante agentes independientes para generar un informe verificado.

## Recursos clave mencionados

- Video original: [Auditoría de seguridad de Cloudflare](https://youtube.com/shorts/tqlIyKwCOXk?si=FurRZBsT4tBpZfGn)
- Herramienta open source de auditoría de seguridad de Cloudflare (integración con Claude / Claude Code)

## Hallazgos

- **Arquitectura multiagente en cuatro fases:** primero mapea los puntos de entrada de la aplicación, luego despliega agentes especializados ("cazadores") para probar fallos de autenticación, fugas de datos entre clientes (IDOR) e inyección en chatbots.
- **Validación cruzada:** cada vulnerabilidad detectada pasa a un agente nuevo e independiente cuyo único objetivo es intentar refutarla, separando en el informe final lo que está demostrado de lo que requiere comprobación adicional.
- **Efectividad práctica:** en una prueba sobre una app de reservas con 7 fallos intencionales, detectó 6 en 12 minutos, descartó el séptimo con justificación técnica y descubrió una vulnerabilidad crítica no prevista (exposición de datos de citas mediante modificación de parámetros en la URL).
- **Recomendación de uso:** ejecutar múltiples pasadas de auditoría, ya que según las pruebas de Cloudflare una sola ejecución detecta aproximadamente la mitad de los fallos totales.
