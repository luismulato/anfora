# Nod de n8n Labs: Agente personal autónomo local y de código abierto

**Fuente:** http://www.youtube.com/watch?v=G-hGFjnrUdI
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Julio Barroeta | IA & Ciber](https://www.youtube.com/@julio.tomoko) — 4.12 K suscriptores (Soy Julio Barroeta. Hace unos años desarrollé un software capaz de localizar a una persona usando sólo su núme…)

## Resumen

Nod es un agente personal autónomo gratuito y de código abierto (Apache 2.0) lanzado por n8n Labs que opera en un entorno aislado local con navegador propio, ejecutando tareas web y de correo mediante proveedores LLM elegibles por el usuario.

## Recursos clave mencionados

- [Video original en YouTube](http://www.youtube.com/watch?v=G-hGFjnrUdI)
- [Sitio oficial de Nod (n8n Labs)](https://nod.n8n.io)
- [Repositorio oficial en GitHub (n8n-io/nod)](https://github.com/n8n-io/nod)
- [Anuncio oficial en el blog de n8n](https://blog.n8n.io/meet-nod/)
- Instalación desde código fuente (macOS/Linux con Node.js 24.21+, pnpm y Docker):

git clone https://github.com/n8n-io/nod.git && cd nod && corepack enable && pnpm start

## Hallazgos

- Arquitectura local y aislamiento de credenciales: Nod se ejecuta dentro de una máquina virtual/sandbox privada en el equipo local (macOS 14+, Windows 11 o Linux). Almacena memoria, sesiones y credenciales en una bóveda cifrada (Vault) que inyecta usuarios y tarjetas en formularios sin exponer los secretos al modelo LLM.
- Controles de autorización y costos: Requiere confirmación explícita antes de enviar correos, eliminar datos o ejecutar pagos (la aprobación financiera debe realizarse desde la app de escritorio/web, no desde Telegram). Aunque el software es gratuito, los tokens de API tienen costo directo (aproximadamente $5.50 USD en la sesión demostrada usando Anthropic Sonnet), mitigado por límites mensuales y alertas a partir de $5 USD por tarea.
- Automatización web, correo e integración con n8n: Capaz de navegar sitios sin API oficial para comparar precios con envío incluido, cancelar suscripciones de prueba (como Canva Pro), gestionar cobros de facturas pendientes vía Gmail/Telegram y generar flujos de trabajo recurrentes directamente en una instancia conectada de n8n.
- Limitaciones operativas actuales: Al correr en local, detiene su ejecución si el portátil entra en suspensión (requiere equipo encendido 24/7 como un Mac Mini o servidor para disponibilidad continua), delega CAPTCHAs al usuario tras tres intentos fallidos y cuenta con integración no oficial en WhatsApp.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Introducción a Nod y casos de uso:** Presentación del agente open-source de n8n Labs frente a alternativas en la nube como Claude Duet y ChatGPT Dots.
- **[00:01:30] Arquitectura y modelo de costos:** Funcionamiento en entorno aislado local, elección de modelos (locales, suscripción ChatGPT Plus/Pro o claves API) y licencia Apache 2.0.
- **[00:03:50] Instalación y configuración inicial:** Descarga para macOS, conexión con Gmail y configuración de clave API de Anthropic con límite de gasto.
- **[00:06:16] Bóveda de seguridad (Vault) y compra comparativa:** Almacenamiento seguro de credenciales y tarjetas, y prueba de compra de 20 kg de café evaluando costos de envío entre proveedores.
- **[00:11:27] Cancelación de suscripciones:** Baja automatizada de una prueba gratuita de Canva Pro antes del cobro.
- **[00:13:15] Integración con Telegram y seguimiento de facturas:** Conexión de bot de Telegram y verificación automática de pagos pendientes en Gmail con envío de correo de confirmación.
- **[00:16:44] Conexión con instancias n8n:** Creación automática de un flujo de trabajo en n8n para registrar confirmaciones de pedidos desde Gmail cada 5 minutos.
- **[00:18:19] Evaluación técnica y limitaciones:** Análisis de disponibilidad (suspensión del equipo), resolución de CAPTCHAs, seguridad en pagos, costos de API y riesgos de conexión con WhatsApp.
