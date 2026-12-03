# Limpieza de dependencias de Node.js y Python con npkill

**Fuente:** https://youtube.com/shorts/svqzjw9UUhI?si=4VnZjRhCNEZE_Qfg
**Fecha archivado:** 2026-11-30
**Tipo:** Video de YouTube
**Canal:** [midudev](https://www.youtube.com/@midudev) — 449 mil suscriptores (Aprende y domina Inteligencia Artificial, Programación y Desarrollo Web forma práctica y directa.En este canal…)

## Resumen

Uso de la herramienta de línea de comandos npkill mediante npx para escanear el sistema de archivos, visualizar el espacio ocupado por dependencias de proyectos en Node.js y Python, y eliminar directorios en desuso de forma interactiva.

## Recursos clave mencionados

- Video analizado: <https://youtube.com/shorts/svqzjw9UUhI?si=4VnZjRhCNEZE_Qfg>
- Herramienta CLI: npkill
- Comando para Node.js (node\_modules): npx npkill@latest
- Comando para entornos de Python: npx npkill --profiles python

## Hallazgos

- **Escaneo y liberación interactiva:** Al ejecutar npx npkill@latest, la herramienta lista todos los proyectos locales junto con el tamaño de sus dependencias, permitiendo seleccionar y eliminar directorios inactivos presionando la barra espaciadora.
- **Detección predeterminada de Node.js:** Por defecto, npkill busca carpetas node\_modules en el árbol de directorios.
- **Soporte para Python mediante perfiles:** Para analizar y limpiar entornos y cachés de proyectos en Python, se debe especificar el parámetro --profiles python al ejecutar el comando.

## Temas abordados en el video (orden cronológico)

- **[00:00:00] Ejecución básica en Node.js:** Introducción a npx npkill@latest para listar proyectos y borrar carpetas node\_modules con la barra espaciadora.
- **[00:00:14] Soporte para Python:** Uso de la bandera --profiles python (npx npkill --profiles python) para detectar y eliminar dependencias de proyectos Python.
