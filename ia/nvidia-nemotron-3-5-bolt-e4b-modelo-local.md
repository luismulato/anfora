# NVIDIA Nemotron 3.5 Bolt E4B 4GB: modelo local basado en Gemma 4

<img src="https://cdn-thumbnails.huggingface.co/social-thumbnails/models/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB.png" alt="Tarjeta del modelo nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB en Hugging Face" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://youtube.com/shorts/bQ3joOUQNlc
**Fecha archivado:** 2026-12-07
**Tipo:** Video de YouTube
**Canal:** [Anton - IA para todos](https://www.youtube.com/@antonspain_ia) — 4.82 K suscriptores (🤖 Novedades de IA cada día 🇪🇸🛠️ Herramientas útiles explicadas fácil)

## Resumen

NVIDIA lanzó Nemotron 3.5 Bolt E4B 4GB, un modelo de lenguaje compacto y gratuito basado en Gemma 4 de Google DeepMind. Con un peso aproximado de 6 GB y ejecución mediante LM Studio, permite procesar chats localmente sin conexión a internet ni envío de datos externos.

## Recursos clave mencionados

- [Video original en YouTube](https://youtube.com/shorts/bQ3joOUQNlc?si=Eb5iuJBQ5mUmVEEl)
- **Hugging Face:** `nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB` (archivo `Nemotron-3.5-Bolt-E4B-Q4_K_M.gguf` de 6,18 GB)
- **LM Studio:** Aplicación de escritorio para descargar y ejecutar el modelo localmente (`lmstudio.ai`)
- **Documentación oficial:** `research.nvidia.com/labs/nemotron/Nemotron-3.5-Bolt-E4B-4GB` y `jetson-ai-lab.com/models/nemotron-3-5-bolt-e4b-4gb`

## Hallazgos

- **Arquitectura eficiente:** Aunque posee 8.000 millones de parámetros totales, solo activa 4.000 millones de forma simultánea, logrando un peso de ~6 GB (cabe en un pendrive de 8 GB).
- **Base en Gemma 4:** El modelo utiliza `google/gemma-4-E4B` como arquitectura base, reentrenada mediante post-entrenamiento de Nemotron.
- **Requisitos y rendimiento:** Funciona con 4 GB de VRAM; en una GPU NVIDIA RTX 5070 alcanza más de 270 tokens por segundo.
- **Privacidad y licencia:** Opera 100 % offline, soporta hasta 64K tokens de contexto, entiende español y cuenta con licencia `OpenMDW-1.1` apta para uso comercial.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Presentación del modelo:** Introducción a NVIDIA Nemotron 3.5 Bolt, su peso de 6 GB y capacidad de ejecución sin internet.
- **[00:00:13] Arquitectura interna:** Revelación de que el modelo está basado en Gemma 4 de Google reentrenado por NVIDIA.
- **[00:00:21] Parámetros y rendimiento:** Explicación de sus 8B parámetros totales (4B activos), requisito de 4 GB de VRAM y velocidad superior a 270 tok/s en RTX 5070.
- **[00:00:36] Prueba local y licencia:** Instrucciones para descargarlo en LM Studio, soporte en español y disponibilidad gratuita para uso comercial.
