# Geolocalización de direcciones IP con GhostTrack

<img src="https://opengraph.githubassets.com/f5dcd189c6479e34c7019625cace151062a2a56d9537812bc3b62cf025b8bd38/HunxByts/GhostTrack" alt="Tarjeta oficial del repositorio HunxByts/GhostTrack en GitHub" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://youtube.com/shorts/4AwTrrUzEvg
**Fecha archivado:** 2026-12-05
**Tipo:** Video de YouTube
**Canal:** [Hackavis](https://www.youtube.com/@Hackavis) — 44.8 mil suscriptores (Descubre el intrigante mundo de la Ciberseguridad e Informática Forense.)

## Resumen

Demostración práctica de geolocalización de direcciones IP utilizando GhostTrack, una herramienta OSINT ejecutada en Python 3. Permite obtener ubicación aproximada, coordenadas y enlace a Google Maps a partir de la resolución DNS de un dominio.

## Recursos clave mencionados

- Video analizado: https://youtube.com/shorts/4AwTrrUzEvg
- Herramienta: GhostTrack (`python3 ghostrack.py`) — repo: https://github.com/HunxByts/GhostTrack
- Utilidad de red: `ping github.com` (para resolución DNS y obtención de IP)

## Hallazgos

- GhostTrack ofrece múltiples módulos OSINT desde una interfaz de consola: consulta de IP propia, rastreo de direcciones IP, rastreo de números telefónicos y búsqueda de nombres de usuario en redes sociales.
- El flujo para geolocalizar un dominio consiste en obtener su IP mediante resolución DNS (ping) e ingresarla en la opción 1 (*IP Tracker*) de la herramienta.
- La salida entrega la ciudad estimada, coordenadas geográficas (latitud y longitud) y un enlace directo a Google Maps con la ubicación aproximada.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción y ejecución:** Presentación de GhostTrack y ejecución mediante `python3 ghostrack.py`.
- **[00:00:10] Menú de opciones:** Repaso de funciones disponibles (IP propia, rastreo de teléfono, usuario en redes sociales y *IP Tracker*).
- **[00:00:24] Resolución DNS y prueba:** Uso de `ping github.com` en otra terminal para obtener la dirección IP del dominio.
- **[00:00:38] Resultados de geolocalización:** Ingreso de la IP en la opción 1, obtención de ubicación aproximada (Berlín), coordenadas y enlace a Google Maps.
