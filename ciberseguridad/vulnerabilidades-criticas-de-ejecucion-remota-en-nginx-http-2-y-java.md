# Vulnerabilidades críticas de ejecución remota en Nginx (HTTP/2) y Java

**Fuente:** https://youtube.com/shorts/AmpMH5wTuok?si=-0MEg_R3FyBah672
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [S4viSinFiltro](https://www.youtube.com/@S4viSinFiltro) — 485 mil suscriptores (Canal secundario donde exploramos el mundo de la ciberseguridad sin filtros.Aquí resolvemos máquinas de HackTh…)

## Resumen

Divulgación técnica sobre dos vulnerabilidades críticas de ejecución remota de código (RCE) sin autenticación en Nginx (módulo HTTP/2) y Java (procesamiento Base64), detallando vectores de explotación por corrupción de memoria y medidas inmediatas de mitigación.

## Recursos clave mencionados

- Video analizado: <https://youtube.com/shorts/AmpMH5wTuok?si=-0MEg_R3FyBah672>
- Software afectado: Servidor web Nginx (implementación HTTP/2) y entornos de ejecución Java (aplicaciones como Jira, Confluence y Jenkins).

## Hallazgos

- **Vulnerabilidad en Nginx (HTTP/2):** Un error de cálculo en el manejo de HTTP/2 permite escritura fuera de los límites de memoria (out-of-bounds write), logrando ejecución remota de código. El fallo permaneció latente durante 11 años y cuenta con prueba de concepto (PoC) pública que, encadenada con una vulnerabilidad de Linux, permite escalar privilegios a root.
- **Vulnerabilidad en Java (Java4Shell):** El procesamiento de cadenas en Base64 mal formadas provoca una escritura fuera de límites en memoria en procesadores Intel y AMD modernos, habilitando RCE sin credenciales en servicios como Jira, Confluence y Jenkins.
- **Medidas de mitigación:** Actualizar Nginx y reiniciar el servicio (o deshabilitar HTTP/2 temporalmente) y aplicar los parches oficiales de Java tanto en servidores anfitriones como dentro de contenedores.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Alcance e impacto:** Presentación de las dos vulnerabilidades críticas en Nginx y Java y su nivel de exposición en servidores web y entornos empresariales.
- **[00:00:25] Detalle técnico de Nginx:** Explicación del fallo de escritura en memoria en HTTP/2, prueba de concepto pública y escalada de privilegios a root.
- **[00:00:44] Detalle técnico de Java:** Análisis del vector de explotación mediante Base64 mal formado en procesadores Intel y AMD modernos.
- **[00:01:02] Mitigación y parcheo:** Recomendaciones de actualización, reinicio de servicios, desactivación temporal de HTTP/2 y parcheo en contenedores.
