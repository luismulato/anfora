# Cinco usos de un servidor NAS Synology DS925+ para desarrollo de software

<img src="https://www.synology.com/img/products/detail/DS925plus/img_og_image.jpg" alt="Dos NAS Synology DS925+ sobre un escritorio de trabajo junto a un monitor de edición" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://www.youtube.com/watch?v=KAAWaLzckxc
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [MoureDev by Brais Moure](https://www.youtube.com/@mouredev) — 1.03 M de suscriptores (Aprende programación e Inteligencia Artificial desde cero con mis cursos gratis en español…)

## Resumen

Implementación de flujos de trabajo de desarrollo e infraestructura local en un servidor NAS Synology DS925+ (4 bahías ampliables a 9, red 2.5 GbE y NVMe), integrando copias de seguridad, repositorios Git privados, bases de datos y contenedores Docker.

## Recursos clave mencionados

- **Video original:** https://www.youtube.com/watch?v=KAAWaLzckxc
- **Hardware analizado — Synology DS925+:** https://mouredev.link/ds925
- **Respaldo automático — Synology Hyper Backup:** https://www.synology.com/dsm/feature/hyper_backup
- **Forja Git autoalojada — Forgejo:** https://forgejo.org
- **Bases de datos — PostgreSQL y MongoDB:** https://www.postgresql.org | https://www.mongodb.com
- **Monitorización en Docker — Uptime Kuma:** https://github.com/louislam/uptime-kuma
- **Alojamiento web — Synology Web Station:** https://www.synology.com/dsm/feature/web_station

## Hallazgos

- **Respaldo continuo automatizado:** Mediante Synology Hyper Backup se programan copias incrementales periódicas de equipos de trabajo para recuperar proyectos completos en pocos clics ante borrados accidentales o fallos de hardware.
- **Control de versiones e infraestructura de datos local:** Permite alojar una instancia privada de Forgejo como alternativa autoalojada a GitHub, además de ejecutar instancias de PostgreSQL y MongoDB disponibles 24/7 en red local.
- **Orquestación de contenedores y publicación web:** El soporte nativo para Docker habilita servicios de observabilidad como Uptime Kuma con alertas móviles, mientras que Web Station facilita el despliegue directo de sitios web y portafolios.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Copias de seguridad automáticas:** Respaldo periódico del equipo de desarrollo mediante Hyper Backup para recuperación rápida de proyectos.
- **[00:00:13] Servidor Git privado:** Alojamiento local de repositorios personales mediante una instancia propia de Forgejo.
- **[00:00:18] Bases de datos de desarrollo 24/7:** Ejecución continua de PostgreSQL y MongoDB accesibles desde cualquier equipo.
- **[00:00:26] Contenedores Docker y monitorización:** Despliegue de Uptime Kuma para vigilar sitios web y APIs con notificaciones al móvil.
- **[00:00:33] Servidor web autoalojado:** Publicación directa de proyectos y portafolios mediante Synology Web Station.
- **[00:00:38] Especificaciones de hardware:** Presentación del Synology DS925+ con 4 bahías ampliables a 9, interfaz de red de 2.5 Gb y ranuras NVMe.
