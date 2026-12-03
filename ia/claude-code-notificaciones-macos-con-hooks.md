# Claude Code: notificaciones nativas de macOS al terminar una tarea

**Fuente:** Nota propia (how-to)
**Fecha archivado:** 2026-11-24
**Tipo:** How-to / Nota propia

## Resumen

Para que Claude Code avise con una notificación nativa de macOS cuando termina una tarea o queda esperando permiso o input, se usan **hooks** en `~/.claude/settings.json` (globales a todos los proyectos), no una skill. Cada hook llama a `osascript` y el título incluye el nombre de la carpeta del proyecto para distinguir ventanas.

## Cómo se hace

Dos hooks, cada uno con su mensaje y sonido:

| Hook | Cuándo salta | Mensaje | Sonido |
|---|---|---|---|
| `Stop` | Claude terminó la tarea | "Terminó la tarea" | Hero |
| `Notification` | Claude espera permiso o input | "Claude te está esperando" | Glass |

Estructura en `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      { "hooks": [ { "type": "command", "command": "<comando Stop>" } ] }
    ],
    "Notification": [
      { "hooks": [ { "type": "command", "command": "<comando Notification>" } ] }
    ]
  }
}
```

Comando del hook `Stop` (el de `Notification` es igual, cambiando mensaje y sonido):

```bash
d=$(jq -r '.cwd // ""'); p=$(basename "${d:-Claude}"); osascript -e 'on run argv' -e 'display notification (item 1 of argv) with title (item 2 of argv) sound name "Hero"' -e 'end run' "Terminó la tarea" "Claude Code · $p" 2>/dev/null || true
```

Qué hace cada parte:

- `jq -r '.cwd'` lee el JSON que Claude Code manda por stdin al hook y saca el directorio de trabajo.
- `basename` deja solo el nombre de la carpeta, que se usa en el título: `Claude Code · <proyecto>`.
- Los textos se pasan a `osascript` como argumentos (`argv`) y no interpolados dentro del script AppleScript. Así un nombre de carpeta con comillas u otros caracteres raros no rompe el comando.
- `|| true` evita que una falla de la notificación rompa el hook.

Requiere `jq` instalado (`brew install jq`).

## Permisos de macOS

`osascript` no aparece en los ajustes: macOS atribuye la notificación a **Script Editor**.

1. Ajustes del Sistema → Notificaciones → **Script Editor** → Permitir notificaciones.
2. Revisar que no esté activo Concentración / No molestar.
3. Si Script Editor no figura en la lista, correr una vez `osascript -e 'display notification "test"'` para que macOS lo registre.

## Recursos clave mencionados

- Hooks de Claude Code (`Stop`, `Notification`) en `settings.json`.
- `agentPushNotifEnabled`: ajuste distinto, es la notificación push al celular, no la nativa de macOS.
- Se puede pedir a Claude con la skill `update-config`: "cuando Claude termine, mostrame una notificación".
