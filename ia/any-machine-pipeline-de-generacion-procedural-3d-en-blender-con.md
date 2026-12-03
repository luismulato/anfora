# Any Machine: pipeline de generación procedural 3D en Blender con Claude Code

**Fuente:** https://youtube.com/shorts/tizSIEpWQ8E?si=Peu7x59lsb1738z-
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Xabi | Inteligencia Artificial](https://www.youtube.com/@Xabatz) — 117 mil suscriptores (Aprende inteligencia artificial y automatización con tutoriales de ChatGPT, Claude, Gemini y agentes de IA.Soy…)

## Resumen

Any Machine es un flujo de código abierto que combina generación de vistas de referencia (vía FAL) y Claude Code para escribir scripts en Python que construyen, verifican visualmente, riggean y animan máquinas 3D complejas en Blender.

## Recursos clave mencionados

- Video original: <https://youtube.com/shorts/tizSIEpWQ8E?si=Peu7x59lsb1738z->
- Proyecto Any Machine (repositorio de código abierto enlazado en la descripción del video).
- Claude Code (agente de programación para generación de scripts Python en Blender).
- API de FAL (requerida para la generación inicial de planos y vistas de referencia).
- Blender (entorno de modelado 3D, rigging y animación).

## Hallazgos

- **Pipeline en tres etapas:** (1) generación de planos ortográficos, vistas en perspectiva y despiece con medidas y ejes mediante FAL; (2) construcción procedural en Blender escribiendo scripts de Python pieza por pieza con Claude Code; (3) autoverificación visual comparando renders con las referencias antes de aplicar huesos, animar y validar la exportación/importación.
- **Escalabilidad y reproducibilidad paramétrica:** permite ensamblar activos complejos (como un robot de 30 metros con 160 piezas, 104 huesos y 3 animaciones, además de helicópteros, botes salvavidas y robots de carga) reconstruibles automáticamente al modificar el script.
- **Supervisión humana y limitaciones actuales:** requiere aprobación manual en cada fase del flujo y presenta menor nivel de detalle en extremidades (manos y pies) respecto a los planos de referencia.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Caso de demostración:** Presentación de un robot 3D de 30 metros (160 piezas, 104 huesos y 3 animaciones) generado sin modelado manual.
- **[00:00:20] Etapa 1 - Planos y referencias:** Generación de vistas (frontal, lateral, trasera, superior, tres cuartos) y despiece con medidas y ejes en Any Machine.
- **[00:00:36] Etapa 2 - Modelado procedural en Python:** Uso de Claude Code para programar scripts de Python que ensamblan cada pieza en Blender.
- **[00:00:48] Etapa 3 - Autoverificación, rigging y animación:** Comparación de renders frente a referencias, segunda pasada de ajuste, añadido de huesos, animación y prueba de exportación/importación.
- **[00:01:00] Otros ejemplos, requisitos y límites:** Muestras adicionales (helicóptero, bote salvavidas, robot de carga), necesidad de clave de API de FAL, supervisión paso a paso y menor definición en manos y pies.
