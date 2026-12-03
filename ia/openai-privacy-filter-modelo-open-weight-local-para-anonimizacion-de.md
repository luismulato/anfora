# OpenAI Privacy Filter: Modelo open-weight local para anonimización de datos sensibles (PII)

**Fuente:** http://www.youtube.com/watch?v=YvCsBX7zvnA
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Alan Daitch](https://www.youtube.com/@AlanDaitch) — 105 mil suscriptores (💡 Aprende Inteligencia Artificial SIN HUMO. Desde hace más de dos décadas, soy fanático de la tecnología, habi…)

## Resumen

OpenAI Privacy Filter es un modelo open-weight gratuito ejecutable localmente que detecta y enmascara información personal identificable (PII) en texto no estructurado mediante etiquetas estándar, permitiendo sanitizar documentos confidenciales antes de procesarlos con inteligencia artificial.

## Recursos clave mencionados

- [Video original en YouTube](http://www.youtube.com/watch?v=YvCsBX7zvnA)
- Anuncio oficial: Introducing OpenAI Privacy Filter (publicado el 22 de abril de 2026)

## Hallazgos

- **Enmascaramiento local de PII:** El modelo (open-weight) opera de forma local sin que los datos salgan del equipo, reemplazando nombres (<PRIVATE\_PERSON>), direcciones (<PRIVATE\_ADDRESS>), correos (<PRIVATE\_EMAIL>), números de cuenta (<ACCOUNT\_NUMBER>) y contraseñas (<SECRET>) en una sola pasada.
- **Rendimiento y tasa de detección:** En hardware estándar el procesamiento toma aproximadamente 4 minutos por página y alcanza alrededor del 95 % de detección efectiva.
- **Limitaciones y personalización:** Puede omitir identificadores específicos locales o contextuales (como alias bancarios o diagnósticos médicos), aunque permite añadir reglas personalizadas para patrones internos de empresa (por ejemplo, formatos de legajo).

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Planteamiento del problema:** Dificultad de usar herramientas de IA con archivos que contienen información confidencial.
- **[00:00:06] Funcionamiento de OpenAI Privacy Filter:** Presentación del modelo gratuito y local que detecta PII y la sustituye por etiquetas de privacidad.
- **[00:00:18] Tiempos de ejecución y precisión:** Estimación de \~4 minutos por página en equipos estándar y tasa de eliminación del 95 %, señalando omisiones como alias bancarios y diagnósticos médicos.
- **[00:00:34] Reglas personalizadas e instalación:** Posibilidad de agregar reglas para datos específicos de empresa y recomendación de delegar la instalación técnica en un agente de IA.
