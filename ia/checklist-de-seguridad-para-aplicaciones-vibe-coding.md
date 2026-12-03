# Checklist de Seguridad para Aplicaciones Vibe Coding

**Fuente:** https://youtube.com/shorts/1FZ2aWNzYvQ?si=-gRFgJOF7mz_Py38
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [revolutia](https://www.youtube.com/@revolutia-ia) — 34.3 mil suscriptores

## Resumen

Prompt estructurado dirigido a Claude para auditar y endurecer aplicaciones web creadas mediante vibe coding, cubriendo autenticación, protección de APIs, sanitización de entradas, gestión de secretos y verificación de dependencias vulnerables.

## Recursos clave mencionados

- [Video original en YouTube Shorts](https://youtube.com/shorts/1FZ2aWNzYvQ?si=-gRFgJOF7mz_Py38)
- Claude (modelo/asistente utilizado como destinatario del prompt de auditoría)

## Hallazgos

- **Protección de credenciales y secretos:** Extracción de claves API del frontend/navegador, revisión de variables de entorno, búsqueda de secretos filtrados en el historial de Git y revocación/rotación de claves comprometidas.
- **Autenticación y control de acceso:** Configuración de autenticación robusta, blindaje de rutas de administración, aseguramiento de cookies de sesión y expiración de enlaces de recuperación.
- **Defensa contra vulnerabilidades web:** Validación de formularios en el servidor, consultas parametrizadas, mitigación de XSS y CSRF, restricción de CORS, cabeceras de seguridad, forzado de HTTPS y rate limiting.
- **Integridad de datos y lógica de negocio:** Validación de precios y pagos exclusivamente en el servidor y restricción de tipo y tamaño en la carga de archivos.
- **Higiene en producción y dependencias:** Desactivación del modo de depuración en producción, eliminación de paquetes sin uso, actualización de dependencias vulnerables y detección de archivos expuestos.
- **Verificación post-remediación:** Ejecución de pruebas sobre las protecciones implementadas y generación de un reporte técnico con hallazgos y correcciones aplicadas.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Autenticación, secretos y base de datos:** Configuración de autenticación, extracción de claves API del navegador, protección de base de datos, forzado de HTTPS, hashing de contraseñas y validación en servidor.
- **[00:00:14] Vulnerabilidades web y cabeceras:** Mitigación de XSS, monitoreo de actividad sospechosa, blindaje de rutas administrativas, consultas parametrizadas, variables de entorno, rate limiting, CORS y cabeceras de seguridad.
- **[00:00:30] Sesiones, pagos y entorno de producción:** Protección de cookies, tokens CSRF, caducidad de enlaces de recuperación, límites de subida de archivos, verificación de pagos en backend y desactivación del modo debug.
- **[00:00:43] Auditoría de dependencias y cierre:** Actualización de paquetes vulnerables, limpieza de dependencias, búsqueda de secretos en historial de Git, rotación de claves, pruebas de seguridad e informe final.
