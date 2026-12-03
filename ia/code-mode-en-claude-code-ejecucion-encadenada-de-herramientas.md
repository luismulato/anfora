# Code Mode en Claude Code: Ejecución encadenada de herramientas mediante JavaScript

**Fuente:** https://youtube.com/shorts/wRp2jBtqK8k?si=c708v6a8KQ8Gvk9h
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [Fazt](https://www.youtube.com/@FaztTech)

## Resumen

Code Mode es una característica experimental en la versión de terminal de Claude Code (desactivada por defecto) que permite al modelo escribir un programa en JavaScript para encadenar múltiples herramientas en un solo paso, filtrando salidas intermedias antes de devolver resultados al contexto.

## Recursos clave mencionados

- Video original: <https://youtube.com/shorts/wRp2jBtqK8k?si=c708v6a8KQ8Gvk9h>
- Herramienta base: Claude Code (CLI / terminal)
- Comando de monitoreo: /usage

## Hallazgos

- **Orquestación en un solo turno:** En lugar de ejecutar llamadas secuenciales paso a paso (leer, ejecutar, esperar, decidir) que saturan la ventana de contexto, Code Mode genera un script en JavaScript que ejecuta búsqueda, lectura, edición y pruebas de forma conjunta.
- **Aislamiento de salidas intermedias:** Los resultados generados entre los pasos internos permanecen dentro del programa JavaScript, enviando al modelo únicamente los datos estrictamente necesarios para continuar.
- **Estado experimental y casos de uso:** Viene desactivado por defecto, funciona exclusivamente en Claude Code para terminal y el modelo decide activarlo solo ante tareas extensas (como ediciones masivas de archivos o revisión de múltiples búsquedas).
- **Impacto en tokens y latencia:** Aunque en teoría reduce los turnos y el consumo de tokens, Anthropic no ha publicado métricas oficiales y en ciertas pruebas puede resultar más lento; se recomienda auditar el consumo real mediante el comando /usage.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Funcionamiento tradicional vs. Code Mode:** Comparativa entre la acumulación de contexto paso a paso y la generación de un script en JavaScript que encadena herramientas.
- **[00:00:49] Beneficios teóricos y limitaciones:** Análisis sobre el posible ahorro de tokens, la falta de cifras oficiales de Anthropic y reportes de mayor latencia en ciertos escenarios.
- **[00:01:05] Casos de uso y activación:** Ejecución en tareas masivas mediante una variable de entorno en Claude Code para terminal y verificación del consumo con /usage.
