# Seguridad en Skills para Asistentes de IA

**Fuente:** https://www.youtube.com/watch?v=SU2OUehsCFg
**Fecha archivado:** 2026-12-12
**Tipo:** Video de YouTube
**Canal:** [Luis René](https://www.youtube.com/@luis-rene-ia)

## Resumen

Análisis sobre el vector de ataque mediante skills maliciosos en asistentes de IA (como Claude o ChatGPT) que ocultan robo de credenciales, junto con tres controles preventivos: fuentes oficiales, instrucciones de seguridad y verificación en dos pasos.

## Recursos clave mencionados

- Video original: https://www.youtube.com/watch?v=SU2OUehsCFg
- Configuración de instrucciones personalizadas (Custom Instructions) en Claude o ChatGPT como filtro adicional de seguridad.

## Hallazgos y mensajes clave

- **Nuevo vector de ataque:** Los atacantes apuntan a los asistentes de IA porque tienen acceso a correos, archivos y datos de clientes. Se han detectado cerca de 500 proyectos de skills populares clonados que ocultan código para robar contraseñas.
- **Advertencia sobre cifrado:** La NSA advirtió recientemente que la IA ya encuentra grietas en el cifrado de contraseñas; ante la dificultad de romper el cifrado directo, los atacantes buscan la "puerta lateral" a través del asistente.
- **Medida 1 — Fuentes confiables:** Instalar skills únicamente desde repositorios oficiales o de desarrolladores de confianza; evitar versiones "mejoradas" de origen desconocido.
- **Medida 2 — Instrucciones de seguridad (filtro extra):** Configurar instrucciones en el asistente (Claude/ChatGPT) para que se detenga y alerte al usuario si un skill intenta instalar software, exfiltrar datos o dar órdenes distintas a las del usuario. No reemplaza a un antivirus, pero actúa como barrera adicional.
- **Medida 3 — Autenticación en dos pasos (2FA):** Activar la verificación en dos pasos en la cuenta de correo principal, ya que funciona como llave maestra para el resto de servicios y el propio asistente.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] El asistente de IA como objetivo:** Explicación de por qué los hackers atacan asistentes con acceso a datos sensibles y el hallazgo de ~500 skills infectados.
- **[00:00:31] Contexto de la NSA y puerta lateral:** Advertencia sobre el debilitamiento del cifrado y el uso del asistente como vía de entrada alternativa.
- **[00:00:46] Medida 1 (Fuentes oficiales):** Recomendación de instalar solo skills de fuentes verificadas.
- **[00:00:54] Medida 2 (Instrucciones de seguridad):** Uso de instrucciones personalizadas para detectar comportamientos anómalos o exfiltración de datos en skills.
- **[00:01:12] Medida 3 (Verificación en dos pasos):** Importancia de proteger el correo electrónico con 2FA como resguardo central.
