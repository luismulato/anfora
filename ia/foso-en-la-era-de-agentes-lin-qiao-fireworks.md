# Construir un foso en la era de los agentes de IA (Lin Qiao, Fireworks AI)

<img src="https://cdn.sanity.io/images/pv37i0yn/horizon/899fcf63d80829771ad528d647686f3d7265fe23-1200x720.png" alt="Imagen de portada: tarjeta oficial de Fireworks AI" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://www.youtube.com/watch?v=A3Z23N3yanI
**Fecha archivado:** 2026-12-09
**Tipo:** Video de YouTube
**Canal:** [Startup Grind](https://www.youtube.com/@StartupGrind) — 86K suscriptores (canal oficial de Startup Grind, comunidad global de fundadores)

## Resumen

Lin Qiao (CEO de Fireworks AI) sostiene que envolver una API de modelo no es un foso. El foso es el volante de datos: activar los datos privados del producto, ajustar un modelo propio que aprende con el uso y lo vuelve propiedad intelectual.

## Recursos clave mencionados

- Video original: <https://www.youtube.com/watch?v=A3Z23N3yanI>
- Fireworks AI (entrenamiento e inferencia de modelos abiertos): <https://fireworks.ai/>
- Programa para startups de Fireworks: <https://fireworks.ai/startups>
- Casos citados: Cursor (modelo Composer 2), Uber (agentes de alta de conductores y análisis interno), Shopify Sidekick, Cognition, Jasper, Hedy Health.

## Hallazgos

- **Envolver una API no es un foso:** las empresas que despegan no tratan el modelo como una caja negra; diseñan modelo y producto juntos.
- **El dato público es una fracción chica:** los modelos base se entrenan con internet y datos etiquetados; la mayoría del dato del mundo está encerrado en aplicaciones y empresas. Activarlo es "la próxima capa de inteligencia".
- **Volante de datos como foso:** el producto captura la intención real del usuario, ese dato ajusta un modelo propio, el modelo mejora el producto, el producto genera más dato. El modelo resultante es propiedad intelectual de la empresa.
- **Tres fases con necesidades distintas:** construir (acceso al mejor modelo, cerrado o abierto, en todas las modalidades), personalizar (ajuste con datos propios en tres niveles de control: API de bajo nivel, API simplificada para equipos de ML y un agente que automatiza el entrenamiento) y escalar (15+ nubes, 30+ regiones, más de 25 billones de tokens por día).
- **Evidencia de que el ajuste propio rinde:** Composer 2 de Cursor supera a Opus 4.6 en Terminal Bench; el patrón se repite fuera del código (Jasper en contenidos, Hedy Health en salud).
- **Eficiencia de costo:** un modelo propio servido con inferencia optimizada sale de 5 a 10 veces más barato que la API general, lo que permite escalar con margen.
- **Ajuste producto-mercado no es negocio durable:** el foso llega cuando el producto deja de ser fácil de replicar.

## Temas abordados en el video (orden cronológico)

- **[00:00:04] 2026, el año de los agentes:** agentes de código, documentos, ventas, contratación y atención al cliente en muchas industrias.
- **[00:01:09] Casos reales:** Cursor (del autocompletado a su modelo Composer 2), Uber (alta de conductores en minutos, agentes internos de análisis), Shopify Sidekick.
- **[00:02:47] Principio de diseño:** no tratar el modelo como commodity ni ser un envoltorio de API.
- **[00:03:20] Por qué:** los datos privados quedan fuera de los modelos base; activarlos y dejar que el modelo aprenda con el producto es el volante de datos, el foso.
- **[00:04:27] Fase de construcción:** acceso a modelos cerrados y abiertos, todas las modalidades; más de 10.000 empresas construyen sobre Fireworks.
- **[00:05:34] Volante de datos:** misma idea que la analítica de producto, pero el dato se convierte en inteligencia del modelo.
- **[00:07:10] Tres niveles de personalización:** API de bajo nivel (Cursor, Cognition), API simplificada para equipos de ML y agente de entrenamiento automático (Uber, Vercel y otros).
- **[00:08:21] Resultados:** Composer 2 frente a Opus 4.6 en Terminal Bench; Cognition; el enfoque se generaliza más allá del código.
- **[00:09:25] Escalar sin cargar con la infraestructura:** nubes, regiones, resiliencia y tráfico como "impuesto" que absorbe el proveedor.
- **[00:10:31] Escala de Fireworks:** más de 25 billones de tokens diarios.
- **[00:11:02] Programa para startups:** modelos abiertos, plataforma de entrenamiento e inferencia; costo 5-10 veces menor que la API; "tu propio foso, tu propio control".
