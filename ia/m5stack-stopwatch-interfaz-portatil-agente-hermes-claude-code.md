# M5Stack Stopwatch como interfaz portátil para agente Hermes con Claude Code

**Fuente:** http://www.youtube.com/watch?v=kC4Ojx1rPSw
**Fecha archivado:** 2026-12-21
**Tipo:** Video de YouTube
**Canal:** [Spencer Ryan](https://www.youtube.com/@thespenceryan) — 74 mil suscriptores

## Resumen

Documentación sobre el desarrollo de un firmware y plugin para conectar un M5Stack Stopwatch (ESP32-S3) a un agente local Hermes. Mediante Claude Code, implementa comunicación por Wi-Fi local, respaldo Bluetooth LE y acceso remoto vía Tailscale.

## Recursos clave mencionados

- Video original: http://www.youtube.com/watch?v=kC4Ojx1rPSw
- Hardware: M5Stack Stopwatch (basado en chip ESP32-S3 con Wi-Fi, Bluetooth, sensor de movimiento y pantalla AMOLED circular), adquirido en DigiKey.
- Agente y modelos base: Agente local Hermes operando con Qwen 3.8 27b (tareas simples) y GPT OSS 120b (tareas complejas).
- Herramientas de desarrollo y red: Claude Code y Tailscale (mencionado como Tail Tiny en el firmware).
- Prompts utilizados en Claude Code:
  - Inicial (Wi-Fi local): "Build a Hermes plugin and ESP32 firmware so I can chat with my Hermes agent from a little pet on my esp32's screen over local Wi-Fi. Keep it simple and walk me through it."
  - Respaldo Bluetooth LE: "Add Bluetooth as a backup. If the pet can't reach Hermes over Wi-Fi, have it switch to Bluetooth LE with my PC automatically, and switch back to Wi-Fi when it's available again."
  - Acceso remoto con Tailscale: "Add Tailscale so the pet can reach Hermes from any Wi-Fi, not just my home network. Put it behind an on/off switch in the pet's settings and keep my local Wi-Fi setup working as before."

## Hallazgos

- Un dispositivo comercial listo para usar basado en ESP32-S3 (como el M5Stack Stopwatch) permite reemplazar su firmware básico para actuar como terminal interactiva de un agente de IA local.
- Claude Code posibilita iterar de forma incremental tanto el plugin del servidor (Hermes) como el firmware embebido sin requerir experiencia previa en desarrollo de hardware.
- La arquitectura de conectividad implementa tres capas de redundancia: Wi-Fi local por defecto, conmutación automática a Bluetooth LE hacia la PC ante pérdida de conexión Wi-Fi, y un interruptor opcional de Tailscale para acceso remoto desde cualquier red.
- El flujo de trabajo promueve solicitar explicaciones conceptuales al asistente de código durante la implementación y depuración.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción al dispositivo:** Presentación del dispositivo portátil conectado a un cerebro de IA local.
- **[00:00:06] Selección de hardware:** Elección del M5Stack Stopwatch (ESP32-S3) adquirido en DigiKey para evitar tiempos de espera y contar con hardware listo para firmware personalizado.
- **[00:00:28] Firmware base con Claude Code:** Uso de un prompt simple para reemplazar el firmware de cronómetro por la interfaz conectada al agente Hermes vía Wi-Fi local.
- **[00:00:40] Redundancia Bluetooth LE:** Incorporación de conexión Bluetooth automática como respaldo cuando no hay Wi-Fi local disponible.
- **[00:00:45] Acceso remoto con Tailscale:** Integración de Tailscale en el firmware para comunicarse con Hermes desde cualquier red Wi-Fi.
- **[00:00:55] Desarrollo iterativo y aprendizaje:** Enfoque de programación asistida solicitando explicaciones técnicas durante el proceso.
