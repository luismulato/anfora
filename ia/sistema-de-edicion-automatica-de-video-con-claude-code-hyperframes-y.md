# Sistema de edición automática de video con Claude Code, Hyperframes y Remotion

**Fuente:** https://youtube.com/shorts/DOzqBgEKVj0?si=pG3m-SVNZU1Fs6Bj
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Xabi | Inteligencia Artificial](https://www.youtube.com/@Xabatz) — 117 mil suscriptores (Aprende inteligencia artificial y automatización con tutoriales de ChatGPT, Claude, Gemini y agentes de IA.Soy…)

## Resumen

Metodología paso a paso para construir un sistema de edición de video automatizado desde la aplicación de escritorio de Claude Code. Combina HyperFrames y Remotion para eliminar silencios y generar motion graphics programáticos mediante skills personalizadas e iterativas.

## Recursos clave mencionados

- Video analizado: <https://youtube.com/shorts/DOzqBgEKVj0?si=pG3m-SVNZU1Fs6Bj>
- Claude Code: <https://claude.com/product/claude-code>
- HyperFrames (HeyGen): <https://github.com/heygen-com/hyperframes>
- Remotion: <https://www.remotion.dev>
- Prompts utilizados en el flujo:
  - Espacio de trabajo: «Créame una carpeta que se llame Editor IA con tres carpetas: brutos, referencias y exportados. Y una de temporales que vacíes tú cuando acabes.»
  - Instalación de dependencias: «Quiero que edites mis vídeos. Descarga e instala todo lo que necesites para hacerlo, incluidos HyperFrames y Remotion. Y comprueba que funciona.»
  - Extracción y creación de skill de estilo: «De este me gustan los subtítulos y el ritmo. De este otro, las transiciones y los textos. Saca un estilo mezclando lo que te he dicho y guárdalo como una skill.»
  - Edición y previsualización: «Edita este vídeo con mi skill. Aquí tienes el guion. Quita silencios y tomas repetidas. Pero primero, enséñame unos fotogramas de cómo va a quedar.» → «Ahora hazme una preview de quince segundos.»
- Iteración continua: «Apúntalo en mi skill»

## Hallazgos

- **Estructura de carpetas del espacio de trabajo:** Organizar el proyecto (Editor IA) en cuatro directorios principales: brutos (grabaciones originales), referencias (videos modelo), exportados (renders finales) y temporales (archivos intermedios descartables al finalizar).
- **Instalación delegada al agente:** Claude Code configura e instala autónomamente las dependencias necesarias (incluyendo HyperFrames y Remotion) para gestionar cortes, subtítulos, textos y animaciones mediante código.
- **Extracción híbrida de estilo como skill:** Analizar múltiples videos de referencia especificando qué atributo tomar de cada uno (subtítulos, ritmo, transiciones o textos) para sintetizar una skill reutilizable.
- **Optimización de consumo de tokens y mejora continua:** Validar primero fotogramas estáticos y una vista previa de 15 segundos antes del render completo, incorporando cada ajuste solicitado directamente a la skill mediante aprendizaje iterativo.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción al flujo:** Uso de Claude Code para automatizar la edición de video sin software externo de pago.
- **[00:00:16] Paso 1 — Espacio de trabajo:** Creación de la carpeta Editor IA y los subdirectorios brutos, referencias, exportados y temporales.
- **[00:00:37] Paso 2 — Instalación de herramientas:** Delegación a Claude para instalar y verificar HyperFrames y Remotion.
- **[00:01:02] Paso 3 — Definición de estilo:** Combinación de rasgos específicos de varios videos de referencia para consolidar una skill propia.
- **[00:01:28] Paso 4 — Edición iterativa y ahorro de tokens:** Revisión por fotogramas y preview de 15 segundos antes de exportar, actualizando la skill tras cada corrección.
