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
- **Guía "Mi primer agente de IA completo"** (Luis René, PDF gratis, pide correo): https://luisrene.com/primeragente → redirige a https://luisrene.com/guia/mi-primer-agente-de-ia. Trae los 5 pasos, 7 skills de ejemplo, 4 plantillas para copiar y pegar y ejemplos para servicios, tiendas en línea y negocios físicos. PDF de 12 páginas, resumido al final de esta nota. Más guías del autor en https://luisrene.com/recursos
- **Canva** (diseño): https://www.canva.com
- **Higgsfield** (generación de imágenes y video con IA; en el audio se oye "Hix.ai"): https://higgsfield.ai
- **Meta Ads** (campañas en Facebook e Instagram): https://www.facebook.com/business/ads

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

## La guía en detalle ("Mi primer agente de IA completo", PDF)

Resumen de la guía que acompaña al video. La premisa es que un agente no es una app sino un proceso bien armado. Toda la guía usa un mismo ejemplo: un agente que arma la campaña de anuncios del mes.

### Los 5 pasos, más un extra y un nivel pro

- **Paso 1, procesos y no puestos (el más importante):** convertir un puesto en un proceso con principio y fin. Por ejemplo, "lleva mis finanzas" pasa a ser "cada lunes dime quién me debe". La plantilla "Mi proceso" pide cuatro datos: nombre del proceso, cuándo empieza, qué pasos tiene y cuándo termina (en el ejemplo, cuando el dueño lo aprueba).
- **Paso 2, el cerebro:** lo que le enseñarías a alguien nuevo en su primer día, ordenado en cuatro bloques. Marca (logo, colores, tono con los clientes), productos (fotos, precios, producto estrella), historial (anuncios que funcionaron y los que no) y cliente (quién compra y sus dudas más comunes). Va todo en una carpeta "Cerebro" que se actualiza cuando algo cambia. Advertencia: nunca subirle contraseñas, datos bancarios ni datos de clientes que no necesite.
- **Paso 3, las instrucciones:** tres listas, qué le toca, qué nunca hace y qué va primero. La plantilla tiene seis campos: rol, trabajo con su frecuencia, qué hace siempre, qué no hace nunca, prioridad y qué hacer si tiene dudas (preguntar antes de seguir).
- **Paso 4, las herramientas:** acceso solo a lo que el proceso necesita, con un nivel de permiso por herramienta. Canva y Higgsfield para crear, la carpeta de fotos solo para leer y Meta Ads solo para revisar. Nunca darle la cuenta principal.
- **Paso 5, la rutina:** acá el asistente pasa a ser agente, porque trabaja sin que le escribas. Se hace con él la primera vez, se corrige lo que no gusta, se repite hasta que salga bien y recién entonces se programa y se supervisa. Frecuencias de ejemplo: diaria (pedidos atrasados, dudas de clientes), semanal (cotizaciones, pedidos a proveedores) o mensual (campaña de anuncios).
- **Extra, el skill:** el manual paso a paso que el agente sigue igual cada vez. Lleva cuándo corre, qué usa, los pasos numerados y una lista de cosas a evitar. Atajo: hacer el proceso una vez con la IA y al final pedirle que lo escriba como skill con la plantilla. Cada corrección se suma a la lista de cosas a evitar, así el skill mejora con el uso.
- **Nivel pro, el jefe:** un agente que coordina a los de marketing, ventas e inventario. Ejemplo: si marketing quiere anunciar algo que se va a agotar, el jefe avisa antes de gastar.

### El semáforo de permisos

| Libre | Con revisión | Solo con tu sí |
|---|---|---|
| Leer, revisar, investigar | Crear borradores y diseños | Publicar, gastar, borrar |

### Revisión semanal del agente

¿Entregó a tiempo? ¿Respetó sus reglas? Si corregiste algo dos veces, convertilo en regla.

### Skills de ejemplo por tipo de negocio

Todos terminan igual: dejan el trabajo listo y la última palabra es del dueño.

| Tipo de negocio | Skill | Cuándo corre | Qué hace |
|---|---|---|---|
| Servicios a empresas | Seguimiento a cotizaciones | Cada lunes | Busca cotizaciones sin respuesta hace más de 5 días y deja seguimientos personalizados en borradores, del monto mayor al menor |
| Servicios a empresas | Propuesta después de una reunión | Al terminar cada reunión | Cruza las notas de la reunión con propuestas pasadas parecidas y arma alcance, tiempos y precio para revisar |
| Tiendas en línea | Pedidos atrasados | Diario, 9:00 | Detecta pedidos sin enviar en 48 h, revisa si es tema de inventario o de paquetería y redacta el aviso a cada cliente |
| Tiendas en línea | Producto nuevo | Al dar de alta un producto | Escribe la descripción, crea 3 imágenes con fotos reales, los textos para redes y 3 anuncios para revisar |
| Negocios físicos | Pedido a proveedores | Cada jueves | Cruza inventario y ventas de la semana, calcula qué se va a acabar y arma el pedido por proveedor marcando aumentos |
| Negocios físicos | Promo para el día flojo | Cada lunes | Encuentra el día de menos ventas, propone 2 promos que cuiden el margen y prepara el diseño y el texto para redes |

### Checklist final

Elegir un proceso con principio y fin. Juntar su cerebro en una carpeta. Escribir sus instrucciones. Conectar solo lo que necesita. Escribir su skill. Programarlo cuando ya salió bien varias veces.
