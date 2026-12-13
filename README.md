# Hook de borrados para Claude Code

Antes de que Claude Code ejecute un comando que **borra o pisa datos**, otro agente lo revisa y decide. No pregunta a
la persona: aprueba o rechaza. Si la revisión falla o tarda demasiado, **no se ejecuta**.

## Archivos

| Archivo | Para qué |
|---|---|
| `confirmar-borrados.py` | El hook: detecta el borrado y lanza el revisor |
| `probar_confirmar_borrados.py` | Batería de casos de detección (no ejecuta ningún borrado) |
| `REGLA.md` | La regla escrita, para pegarla en `~/.claude/CLAUDE.md` |

## Requisitos

- `python3` (solo librería estándar).
- El comando `claude` en el `PATH`, con sesión iniciada. Cada revisión consume tokens y tarda unos 10 a 30 segundos.
- Probado en WSL/Linux. **En Windows nativo no está probado** (allí el intérprete suele llamarse `python`).

## Instalación para todos los proyectos

1. Copiar los dos guiones, desde esta carpeta:

   ```bash
   mkdir -p ~/.claude/hooks
   cp -i confirmar-borrados.py probar_confirmar_borrados.py ~/.claude/hooks/
   ```

2. Añadir esto a `~/.claude/settings.json`. Si ya existe `hooks.PreToolUse`, se **agrega** este elemento a la lista,
   sin pisar los que haya:

   ```json
   {
     "hooks": {
       "PreToolUse": [
         {
           "matcher": "Bash|PowerShell|Monitor|ExitWorktree|mcp__asistente-sysadmin-sre__(execute_command|insert_command|propose_plan)|mcp__.*__(delete\\w*|db_write)",
           "hooks": [
             { "type": "command", "command": "python3 \"$HOME/.claude/hooks/confirmar-borrados.py\"", "timeout": 330 }
           ]
         }
       ]
     }
   }
   ```

3. Pegar el contenido de `REGLA.md` en `~/.claude/CLAUDE.md`, ajustando lo que sea propio de otro equipo.
4. Reiniciar Claude Code y comprobar:

   ```bash
   python3 -I ~/.claude/hooks/probar_confirmar_borrados.py
   ```

   Debe decir que todos los casos son correctos.

## Instalación en un solo proyecto

Igual, pero con los guiones en `.claude/hooks/` del repositorio, el bloque en `.claude/settings.json`, el comando
`python3 "$CLAUDE_PROJECT_DIR/.claude/hooks/confirmar-borrados.py"` y la regla en el `CLAUDE.md` del proyecto.

## Ajustes

| Dónde | Qué controla |
|---|---|
| `ESPERA_REVISOR` | Segundos máximos de revisión. Debe ser **menor** que `timeout` de `settings.json` |
| `ENCARGO` | Con qué criterios aprueba o rechaza el revisor |
| `BORRAN`, `git_borra`, `docker_borra`, `SQL` | Qué se considera borrado |
| `matcher` de `settings.json` | Qué herramientas pasan por el hook |

Después de cambiar algo, ejecutar la batería.

## Límites

- Es una red por patrones, **no una garantía**: no ve lo que hagan por dentro `make`, `npm run` u otros programas.
- No cubre las herramientas de escribir y editar archivos (`Write`, `Edit`).
- Solo actúa dentro de Claude Code: no protege comandos que se escriban a mano en una terminal.
- Las copias instaladas no se actualizan solas: si se cambia una, hay que copiarla de nuevo.
