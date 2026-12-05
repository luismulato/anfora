# 5 pasos para construir tu primer agente de IA

<img src="https://fsfutihlsnwjarxfxvhm.supabase.co/storage/v1/object/public/media/portadas/mi-primer-agente-de-ia.jpg" alt="Imagen de portada: guía 'Mi primer agente de IA completo' de Luis René, con los 5 pasos (proceso, cerebro, instrucciones, herramientas, rutina) alrededor del agente" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://www.youtube.com/watch?v=iK7s4qTcJJA
**Fecha archivado:** 2026-12-05
**Tipo:** Video de YouTube
**Canal:** [Luis René](https://www.youtube.com/@luis-rene-ia) — 19.7 mil suscriptores (🤖 | IA entendible para todos ⚡️ | Herramientas que aumentan tu productividad)

## Resumen

Método de cinco pasos para crear un agente de IA para un negocio: definir un proceso con principio y fin, darle contexto del negocio, fijarle reglas, conectarle herramientas (Canva, Higgsfield, Meta Ads) y volverlo una rutina supervisada. Con varios agentes, uno de ellos puede coordinar a los demás.

## Recursos clave mencionados

- **Enlace analizado:** https://www.youtube.com/watch?v=iK7s4qTcJJA
- **Guía "Mi primer agente de IA completo"** (Luis René, PDF gratis, pide correo): https://luisrene.com/primeragente → redirige a https://luisrene.com/guia/mi-primer-agente-de-ia. Trae los 5 pasos, 7 skills de ejemplo, 4 plantillas para copiar y pegar y ejemplos para servicios, tiendas en línea y negocios físicos.
- **Canva** (diseño): https://www.canva.com
- **Higgsfield** (generación de imágenes y video con IA; en el audio se oye "Hix.ai"): https://higgsfield.ai
- **Meta Ads** (campañas en Facebook e Instagram): https://www.facebook.com/business/ads
- **Otras guías del autor:** https://luisrene.com/recursos

### Cómo conectar esas herramientas a un agente (investigación complementaria, no está en el video)

Las tres tienen un servidor MCP oficial y hospedado, con login OAuth y sin API key. En Claude (web o Desktop) se agregan en Settings → Connectors → *Add custom connector* con la URL del servidor.

- **Canva AI Connector:** `https://mcp.canva.com/mcp`. Página oficial: https://www.canva.com/ai-connector/. En Claude Code: `claude mcp add --transport http canva https://mcp.canva.com/mcp`. Aparte existe el Dev MCP server, que sirve para desarrollar apps de Canva: https://www.canva.dev/docs/apps/dev-mcp-server/
- **Higgsfield MCP:** `https://mcp.higgsfield.ai/mcp`. Pide un plan pago y cada llamada gasta créditos del plan. Guía oficial: https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent. Para Claude Code, Higgsfield recomienda su CLI y sus skills: https://higgsfield.ai/cli
- **Meta Ads MCP** (beta abierta desde el 29/04/2026, 29 herramientas, también de escritura): `https://mcp.facebook.com/ads`. En Claude Code: `claude mcp add --transport http meta-ads https://mcp.facebook.com/ads`. Algunas guías piden además `--client-id` con el App ID de Meta. Conviene configurar las reglas del servidor (Integraciones → Ads MCP server) para limitar presupuesto y acciones antes de darle permisos de escritura.

## Hallazgos

- **Procesos, no puestos:** un encargo amplio ("encárgate del marketing") no le da al agente un punto de partida. Funciona mejor un flujo con principio y fin, por ejemplo la campaña del mes: revisar los anuncios de la competencia, escribir variantes de texto, generar imágenes o videos para cada una y dejarlas listas para revisar.
- **Cerebro = contexto del negocio:** logotipo, colores, fotos de producto, y los anuncios que funcionaron y los que no.
- **Instrucciones = límites:** reglas como no prometer descuentos que no existen, no tocar una campaña sin permiso y darle prioridad al producto estrella.
- **Rutina supervisada:** primero se valida que haga el proceso igual que una persona. Recién después se programa (diario, semanal o a demanda) y el humano solo supervisa.
- **Agente coordinador:** con varios procesos automatizados, un agente "jefe" sincroniza a los demás (campañas, ventas, inventario).

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción:** cómo crear el primer agente.
- **[00:00:06] Paso 1, proceso:** pensar en procesos y no en puestos, con el ejemplo de la campaña publicitaria del mes.
- **[00:00:28] Paso 2, cerebro:** la información del negocio que necesita el agente.
- **[00:00:37] Paso 3, instrucciones:** reglas para que no se salga del carril.
- **[00:00:47] Paso 4, herramientas:** acceso a Canva, la carpeta de fotos, Higgsfield y Meta Ads.
- **[00:01:03] Paso 5, rutina:** validar el proceso, programarlo y supervisarlo.
- **[00:01:15] Nivel avanzado:** un agente jefe que coordina a los demás.
- **[00:01:27] Guía descargable:** plantillas y ejemplos para negocios físicos, en línea y B2B.
