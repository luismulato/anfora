# Paperclip: orquestación local de agentes de IA

<img src="https://opengraph.githubassets.com/40895051495661a2f0aa4072a44cc7bcdd5875eec0f70411bc4e66e07e10f6a6/paperclipai/paperclip" alt="Tarjeta del repositorio paperclipai/paperclip en GitHub: «The open-source app everyone uses to manage agents at work»" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://youtube.com/shorts/eIdHwlBq4wM
**Fecha archivado:** 2026-12-07
**Tipo:** Video de YouTube
**Canal:** [Andrea Eskailet](https://www.youtube.com/@andrea.eskailet) — 15.5 k suscriptores (Hola, soy Andrea.)

## Resumen

Paperclip es una herramienta de código abierto de ejecución local que permite crear y coordinar equipos jerárquicos de agentes de IA (usando modelos como Claude, Codex o DeepSeek). Ofrece supervisión humana sobre contrataciones y tareas, aunque exige aislamiento estricto por riesgos de seguridad y control de costos.

## Recursos clave mencionados

- Video analizado: https://youtube.com/shorts/eIdHwlBq4wM?si=KLiy9PdjMbBFBPTH
- **Paperclip:** software open-source (más de 119.000 estrellas en GitHub al 3 de diciembre de 2026).
- **Modelos integrables:** Claude, Codex y DeepSeek.

## Hallazgos

- **Arquitectura multi-agente:** Un agente coordinador ("jefe") propone la incorporación de sub-agentes especializados (atención al cliente, marketing, presupuestos, producción, envíos) operando con distintos modelos de IA.
- **Costos y límites de presupuesto:** El software es gratuito, pero consume saldo de API o suscripciones del usuario. El control de presupuesto solo contabiliza dólares de API; bajo suscripción marca cero y no detiene al agente.
- **Configuración por defecto:** La aprobación manual de nuevos agentes ("fichajes") viene desactivada de serie y debe habilitarse manualmente.
- **Seguridad y aislamiento:** Claude se ejecuta por defecto sin solicitar permisos y acumuló 12 avisos de seguridad en el año (5 críticos). Se recomienda ejecutar Paperclip en un entorno aislado, sin acceso a correo personal, credenciales ni datos de clientes.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Presentación de Paperclip:** Funcionamiento local, código abierto y estructura de equipo de agentes por roles.
- **[00:00:31] Costos y límites:** Diferencia entre consumo por API y suscripción en el control de presupuesto.
- **[00:00:42] Seguridad:** Permisos por defecto, historial de vulnerabilidades y recomendación de ejecución aislada.
