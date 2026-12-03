# Arquitectura de Skills en agentes de IA y gestión en 6 niveles

**Fuente:** http://www.youtube.com/watch?v=cx1hHeb-OMk
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Xavier Mitjana](https://www.youtube.com/@XavierMitjana) — 24.9 mil suscriptores (Este canal pretende hacer la inteligencia artificial para la creación de contenido accesible y práctica. En él…)

## Resumen

El video explica por qué el enfoque de Anthropic migró de construir múltiples agentes especializados hacia un único agente generalista equipado con Skills (SKILL.md). Detalla la arquitectura en tres capas y una metodología de seis niveles para crear, modularizar, importar y depurar habilidades.

## Recursos clave mencionados

- Video analizado: <http://www.youtube.com/watch?v=cx1hHeb-OMk>
- Estándar y estructura: Carpetas con archivo SKILL.md (metadatos de nombre/descripción + instrucciones en lenguaje natural, ejemplos, plantillas o scripts).
- Herramientas y funciones de Anthropic: Claude Code, Cowork, Skill Creator (skill integrada para generar nuevas skills) y función nativa de grabación de pantalla en Claude (+ > grabar una skill).
- Repositorios y directorios: Directorio oficial de Anthropic (Notion, Figma, Atlassian) y skills.sh (Vercel).

## Hallazgos

- **Agente único vs. múltiples agentes:** Los modelos actuales tienen capacidad de razonamiento suficiente; lo que necesitan es contexto operativo ("oficio"). En lugar de mantener agentes aislados por tarea, se utiliza un agente base al que se le instalan Skills específicas.
- **Carga progresiva de contexto (3 capas):** La arquitectura se divide en núcleo (modelo), arnés (instrucciones de sistema y CLAUDE.md) y capa externa (Skills). Al iniciar, el agente solo lee el nombre y la descripción de cada skill, cargando las instrucciones completas únicamente bajo demanda para evitar la saturación de contexto.
- Metodología de creación y gestión en 6 niveles:
  - **Nivel 1 (Generación asistida):** Usar Skill Creator adjuntando ejemplos reales (ej. propuestas previas) para capturar estructura y tono.
  - **Nivel 2 (Aprendizaje iterativo):** Ejecutar una tarea en sesión con el agente, aplicar correcciones puntuales y pedirle al finalizar que encapsule la sesión y las reglas aprendidas en una skill.
  - **Nivel 3 (Captura visual/pantalla):** Grabar el flujo de trabajo en pantalla narrando los pasos para que el agente genere la skill de automatización sin conectores previos.
  - **Nivel 4 (Modularización de contexto):** Separar skills de conocimiento transversal (datos de clientes, identidad visual/diseño, glosario/definiciones) para combinarlas como bloques reutilizables.
  - **Nivel 5 (Ecosistema abierto):** Reutilizar e importar skills de terceros compatibles con el estándar abierto (desde el directorio de Anthropic o skills.sh), previa auditoría de seguridad del código incluido.
  - **Nivel 6 (Depuración y hobbling):** Revisar y eliminar periódicamente instrucciones procedimentales obsoletas (recomendación de Boris Cherny cada 6 meses). Los modelos más capaces sufren hobbling (limitación de rendimiento) cuando se les imponen pasos rígidos que ya resuelven mejor de forma autónoma, debiendo conservarse solo el contexto privado del negocio.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Cambio de paradigma en Anthropic:** Transición de múltiples agentes especializados hacia un agente generalista con Skills (caso Claude Code y Cowork).
- **[00:02:37] Estructura de una Skill y arquitectura en 3 capas:** Anatomía de SKILL.md y mecanismo de carga diferida por descripción para optimizar la ventana de contexto.
- **[00:06:11] Niveles 0 y 1 (Esquemas y Skill Creator):** Riesgos de redactar skills manualmente desde cero y uso de Skill Creator con ejemplos propios.
- **[00:07:38] Nivel 2 (Creación desde sesiones corregidas):** Conversión de flujos de trabajo reales y correcciones iterativas en reglas persistentes.
- **[00:09:01] Nivel 3 (Grabación de pantalla):** Captura de procesos visuales paso a paso mediante grabación nativa en Claude o herramientas externas como OBS Studio.
- **[00:10:22] Nivel 4 (Skills modulares de contexto):** Separación de datos, diseño y definiciones corporativas para evitar duplicidad de instrucciones.
- **[00:11:59] Nivel 5 (Estándar abierto y directorios):** Portabilidad entre herramientas (Cursor, Codex, Claude) y búsqueda segura en el directorio de Anthropic y skills.sh.
- **[00:13:41] Nivel 6 (Poda de skills y hobbling):** Criterio de Boris Cherny para eliminar pasos redundantes cada 6 meses y mantener únicamente el contexto propietario.
