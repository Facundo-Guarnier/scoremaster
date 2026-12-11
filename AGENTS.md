# Agent Context — scoremaster

Score keeper for Argentine card games (Truco, Escoba, Generala...).

**Stack:** React + Vite + TypeScript
**Owner:** Personal

> ⚠️ Full methodology ⊥ installed here yet. Template: `guarnold-hub/base-proyectos/`.
> Until then, this file + `README.md` are the whole context of this repo.

## Hard rules (non-negotiable)

- **⊥ `git push` to `main`.** To `dev` only if the owner asks. The owner pushes on their own: ⊥ remind them; `git fetch` before claiming ahead/behind.
- El PR de `dev` a `main` se abre solo cuando el owner pide el merge y lo siguiente es mergearlo. Un PR abierto corre GitHub Actions en cada push a `dev` y los minutos son limitados: un PR que queda esperando los gasta sin motivo. No se abre «para ir adelantando» ni «para que quede listo». La autorización del owner vale solo para ese PR.
- Branches: `main` = stable/prod · `dev` = daily work (default). ⊥ commit straight to `main`.
- **Done = all 3, actually run (⊥ assumed):** build clean · lint clean (where configured) · tests green (where they exist).
  Fails → report the real output. ⊥ `--no-verify` to dodge a hook.
- Non-trivial change → plan first. Touches DB, permissions, several files, or changes behavior → always.
- Verification agents (gap/contradiction hunting) are token-expensive → normal review: just run it. **Ask the owner only before a big or costly sweep** (many agents, Ultracode, a large workflow).
- Autonomy: finish until it's right; ⊥ "shall I continue?", ⊥ asking permission for the basics; ask only real decisions.

## Context

- Lives in `D:/Repositorios_GitHub/personal/scoremaster` — a container of independent repos.
  The `AGENTS.md` at that root explains the whole setup.
- Owner's generic rules: `D:/Repositorios_GitHub/guarnold-hub/.claude/memory/` → start at `MEMORY.md`.
  Path ⊥ exists (other machine / external dev) → skip it, this file stands alone.
- What this project does → `README.md` here.

## Convenciones del proyecto

- **Qué es:** anotador de puntaje para juegos de cartas argentinos (Truco, Escoba, Generala...). Diseño Mobile-First y responsive.
- **Reutilización sobre creación:** antes de crear un componente, buscar uno parecido y adaptarlo por props.
- **Mobile-First:** clases base para móvil; breakpoints de Tailwind para pantallas grandes.
- **Feedback al usuario** claro en acciones clave; errores con mensajes claros.
- Comunicar en el chat, no con comandos de terminal (`Write-Host`, `echo`).

## Tareas → GuarNote

Proyecto en GuarNote: ScoreMaster
`project_id`: `4d9ba6b6-2d38-487a-a9bc-d161d2be73de`

Las tareas, los pendientes y su estado viven en GuarNote y se leen y escriben con su MCP (`mcp__guarnote__*`). No se crean `TODO.md` de pendientes ni archivos en `.agents/tasks/` (los que haya son historial de solo lectura).

Cómo se usa:
1. El `project_id` de arriba se pasa en **cada** llamada (`list_tasks`, `get_task`, `create_task`, `update_task`, `add_task_comment`). El token cubre toda la cuenta: sin `project_id` la llamada falla. Si el id no sirve, `list_projects` y buscar el título exacto.
2. Los estados son `planning`, `todo`, `doing`, `qa`, `done` y `canceled`. `in_progress`, `partial` y `blocked` no son estados: son el prefijo del comentario que se agrega en cada transición.
3. El número lo asigna la base. `#2026-0123` es `task_number: 123`.

Quién carga: la sesión principal. Un subagente no carga tareas por su cuenta: devuelve los pendientes en su informe. Solo lo hace si el pedido se lo indica y trae el `project_id`.

Si el MCP no responde: anotar en `.borrador-guarnote.md` (excluido en `.git/info/exclude`), seguir trabajando y avisar al owner. Cuando vuelve, se cargan las tareas y se borra el archivo.

Al cerrar un trabajo, los pendientes importantes se cargan con `create_task` sin preguntar y se avisan los números.

Formato, estados y flujo completos: `docs/guides/tareas-en-guarnote.md` (si el repo no la tiene, está en `base-proyectos/docs/guides/` del hub).

## Learnings

Learning specific to THIS repo → document it HERE, versioned with the code.
Useful in ANY project → belongs in the hub, ⊥ here.
