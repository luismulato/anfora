# Qwen4-35B-A3B: modelo abierto MoE de Alibaba para ejecución local

<img src="https://cdn-thumbnails.huggingface.co/social-thumbnails/models/Qwen/Qwen4-35B-A3B.png" alt="Tarjeta del modelo Qwen/Qwen4-35B-A3B en Hugging Face" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://youtube.com/shorts/txYHam4_WHA
**Fecha archivado:** 2026-12-07
**Tipo:** Video de YouTube
**Canal:** [Fazt](https://www.youtube.com/@FaztTech) — 695 mil suscriptores (Fazt es un canal en donde podrás encontrar una variedad de videos de programación, desarrollo Web y muchos…)

## Resumen

Alibaba liberó Qwen4-35B-A3B, un modelo multimodal abierto con arquitectura Mixture of Experts (MoE) de 35 mil millones de parámetros (3 mil millones activos por token). Soporta 1 millón de tokens de contexto, licencia Apache 2.0 y ejecución local offline.

## Recursos clave mencionados

- **Video original en YouTube:** https://youtube.com/shorts/txYHam4_WHA?si=1SZ3c_sLmELUJzqf
- **Anuncio oficial de Qwen:** https://x.com/Alibaba_Qwen/status/2128672205282435077
- **Modelo en Hugging Face:** https://huggingface.co/Qwen/Qwen4-35B-A3B
- **Versión GGUF (Unsloth):** https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF

## Hallazgos

- **Arquitectura MoE eficiente:** Posee 35B parámetros totales, pero activa solo ~3B por palabra generada, logrando velocidades altas y un rendimiento equiparable a modelos tres veces más grandes.
- **Capacidades y licencia:** Procesa texto, imágenes y video, admite una ventana de contexto de 1 millón de tokens y utiliza licencia Apache 2.0 apta para proyectos comerciales.
- **Requisitos de hardware:** Cuantizado a 4 bits ocupa entre 20 GB y 35 GB; el entorno ideal requiere una GPU de 24 GB de VRAM, aunque puede repartirse entre VRAM y RAM en tarjetas de 12 GB (como una RTX 3060).

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Presentación de Qwen4-35B-A3B:** Lanzamiento del primer modelo abierto de nueva generación de Alibaba, con capacidades multimodales y uso comercial gratuito.
- **[00:00:21] Arquitectura Mixture of Experts (MoE):** Explicación de cómo activa solo 3B de sus 35B parámetros por token para optimizar velocidad y rendimiento.
- **[00:00:41] Requisitos de hardware:** Detalles sobre la cuantización a 4 bits, ejecución en GPUs de 24 GB y distribución entre VRAM y RAM en tarjetas de 12 GB.
