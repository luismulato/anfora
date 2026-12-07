# Kiri: runtime de contenedores en Rust compatible con Docker

<img src="https://runkiri.com/assets/og-image.png?v=3" alt="Portada oficial de Kiri: «The modern container runtime»" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://youtube.com/shorts/7ToUP3dxIS4
**Fecha archivado:** 2026-12-07
**Tipo:** Video de YouTube
**Canal:** [GitRepo ES](https://www.youtube.com/@gitrepo_es) — 350 suscriptores (Repos útiles de GitHub, explicados en español en menos de un minuto.Cada día te muestro herramientas gratis…)

## Resumen

Kiri es un runtime de contenedores de código abierto escrito en Rust que reemplaza a Docker Desktop. Arranca contenedores en unos 2,5 ms, hiberna su máquina virtual tras 60 segundos de inactividad y expone puertos locales mediante `kiri share`.

## Recursos clave mencionados

- Video analizado: https://youtube.com/shorts/7ToUP3dxIS4?si=2mhDNEED9OhloiNT
- Repositorio oficial en GitHub (licencia Apache 2.0): https://github.com/libracoder/kiri
- Descargas oficiales: https://runkiri.com/releases
- Instalación en macOS (Homebrew): `brew install --cask libracoder/kiri/kiri`

## Hallazgos

- Escrito en Rust, ejecuta imágenes de Docker y mantiene compatibilidad directa con la CLI de `docker`, `Compose` y `buildx`.
- Inicia y finaliza contenedores en ~2,5 ms a través de la API de Docker (unas 80 veces más rápido que Docker Desktop) con un daemon de ~15 MB.
- La máquina virtual Linux se suspende automáticamente tras 60 segundos sin uso para reducir el consumo de recursos.
- Incluye dominios locales (`*.kiri.local` con HTTPS), soporte para Kubernetes de un solo nodo y exposición de puertos locales a internet mediante `kiri share` (alternativa gratuita a ngrok).
- Disponible para macOS (14 o posterior, Apple Silicon e Intel), Windows (10 y 11 con WSL 2) y Linux.
