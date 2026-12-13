## Borrados: revisión obligatoria por otro agente

Motivo: un comando de borrado con un error de sintaxis, que nadie miró mientras corría, puede
destruir discos enteros. En WSL, por ejemplo, `rsync --delete` hacia `/` alcanza también los
discos de Windows montados en `/mnt`.

**Ningún borrado se ejecuta sin que antes lo analice otro agente**, independiente
del que lo propone. Vale para todos los proyectos, para tus
propias herramientas y para las terminales del usuario.

Cuenta como borrado todo lo que destruya o pise datos: `rm`, `rmdir`,
`find -delete`, `git rm`, `git clean`, `git reset --hard`, `git checkout`/`restore`
que descarte cambios, `git branch -D`, `git push --force`, `rsync --delete`,
`mv` o `>` sobre algo que ya existe, `Remove-Item`, `del`, `format`,
`DROP`/`TRUNCATE`/`DELETE`, `supabase db reset`, `docker ... rm`/`prune`, y los
guiones que hagan cualquiera de estas cosas.

1. **Antes**: lanza un agente nuevo y dale el comando o guion exacto, la carpeta
   desde la que se ejecutará, en qué máquina y qué se pretende borrar (y nada
   más). No le des tu conclusión. Debe comprobar, solo leyendo:
   - **la sintaxis, carácter por carácter**, para el intérprete concreto (bash,
     PowerShell, cmd, SQL): comillas, barras, espacios, separadores y opciones. Si se
     puede validar sin ejecutar (`bash -n`, `--dry-run`, `-WhatIf`, `git rm -n`), se hace;
   - **cuánto debe tardar** como máximo;
   - a qué rutas u objetos reales se expande (variables, comodines, `..`, espacios,
     comillas, enlaces simbólicos, puntos de montaje como `/mnt/c` y `/mnt/d`);
   - la lista y la cantidad de lo que desaparecería, y si coincide con lo pretendido;
   - qué pasa si una variable llega vacía o un `cd` falla;
   - cómo se recupera, o que no se puede.
2. **Veredicto**: si el agente no lo aprueba o tiene dudas, no se ejecuta. Si
   cambias una sola letra del comando, vuelve a revisarse.
3. **Sin confirmación humana** (para que el trabajo no quede esperando
   a una persona): lo aprobado se ejecuta; lo rechazado no, y no se rodea ni se
   reescribe para que pase: se anota, se sigue con otra cosa y se informa al final. Un
   borrado irreversible que el usuario no haya pedido no se hace. El hook
   `~/.claude/hooks/confirmar-borrados.py` lanza el revisor y aplica su veredicto; donde el
   hook no llegue (otra herramienta, otro equipo, algo que borre por dentro de un programa),
   lanza tú el agente revisor.
4. **Durante**: se ejecuta exactamente lo aprobado, **con un tiempo límite** y sin
   quedarse bloqueado esperando la respuesta. Si puede tardar más de unos segundos, se
   lanza en segundo plano y el agente vigilante mira **a los pocos segundos**, y
   después a intervalos cortos, qué está haciendo (proceso, salida, qué falta en
   disco).
   **Si supera el tiempo previsto o toca algo que no está en la lista, se detiene de
   inmediato** y se avisa al usuario; no se espera a que termine ni se reintenta.
5. **Después**: el agente compara el antes y el después para confirmar que no
   desapareció nada más.

Prohibido: borrar de forma recursiva con rutas sin resolver, y borrar en `/mnt/c`,
`/mnt/d`, la carpeta personal o la raíz sin que el usuario nombre esa ruta.

Única excepción: los temporales que el propio guion crea con `mktemp` y limpia al
terminar.

Si no puedes lanzar otro agente, no borres: díselo al usuario.
