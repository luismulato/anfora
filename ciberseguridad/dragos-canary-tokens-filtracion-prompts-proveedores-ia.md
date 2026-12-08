# Dragos: Canary Tokens y filtración de prompts en proveedores de IA

<img src="https://dragos.brightspotcdn.com/dims4/default/41c5c4a/2147483647/strip/true/crop/1307x735+309+0/resize/1440x810!/format/webp/quality/90/?url=https%3A%2F%2Fdragos-production-dragos.s3.us-west-2.amazonaws.com%2Fbrightspot%2Fd4%2Fb6%2Fb4dbcbe348a8b3506fb99c5419e7%2Fxot-hero.webp" alt="Rack de servidores en blanco y negro, imagen del informe de Dragos sobre canary tokens en la cadena de suministro de IA" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://youtube.com/shorts/pmbh4MQqnhw?si=5TIbjdJ0ltBzvGum
**Fecha archivado:** 2026-12-08
**Tipo:** Video de YouTube
**Canal:** [Fazt](https://www.youtube.com/@FaztTech) — 695 mil suscriptores (Fazt es un canal en donde podrás encontrar una variedad de videos de programación, desarrollo Web y muchos…)

## Resumen

Investigación de Dragos mediante dos millones de prompts con canary tokens (claves AWS y URLs únicas) detectó atacantes robando datos en tres proveedores de inferencia de IA, evidenciando que las banderas de Zero Data Retention solo protegen el primer salto.

## Recursos clave mencionados

- **Video original (Fazt):** https://youtube.com/shorts/pmbh4MQqnhw?si=5TIbjdJ0ltBzvGum
- **Investigación oficial de Dragos:** https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens
- **Gestores de secretos recomendados:** 1Password, Doppler, HashiCorp Vault

## Hallazgos

- Dragos envió cerca de 2 millones de prompts con claves de AWS funcionales (asociadas a cuentas vacías con registro completo) y enlaces únicos para rastrear filtraciones en la cadena de suministro de IA.
- Se identificaron atacantes activos dentro de tres empresas proveedoras de inferencia de modelos de IA, con intrusiones que databan desde julio de 2026 sin conocimiento de los proveedores.
- Las banderas de privacidad como *Zero Data Retention* (ZDR) no impidieron el robo, ya que solo aplican al primer salto del enrutamiento y no protegen frente a servidores comprometidos o reenvíos intermedios.
- OpenRouter retiró a tres proveedores de su plataforma y revocó la etiqueta ZDR de 125 endpoints tras la publicación del informe.
- **Mitigación:** Nunca pegar claves, contraseñas ni datos sensibles en prompts; utilizar archivos locales fuera del historial del chat, variables de entorno o gestores de secretos (1Password, Doppler, Vault) para auditar y revocar accesos.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Experimento de Dragos:** Envío de casi 2 millones de prompts con claves trampa de AWS y enlaces únicos.
- **[00:00:28] Hallazgo de intrusiones:** Detección de atacantes robando datos dentro de tres proveedores de modelos de IA desde julio.
- **[00:00:43] Falla de Zero Data Retention:** Prompts marcados como cero retención fueron leídos igualmente por atacantes en los servidores del proveedor.
- **[00:01:02] Respuesta de OpenRouter:** Expulsión de tres proveedores y eliminación de la etiqueta de privacidad en 125 modelos.
- **[00:01:12] Buenas prácticas de seguridad:** Uso de archivos locales, variables de entorno y gestores de secretos (1Password, Doppler, Vault) en lugar de pegar claves en el chat.
