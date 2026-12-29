# Contexto del agente — scoremaster

Anotador de puntaje para juegos de cartas argentinos: Truco, Escoba, Generala, Mosca y Canasta (ver `README.md`).

**Stack:** React 19 + Vite 6 + TypeScript 5.8 + `react-router-dom` 7; Tailwind por CDN (`index.html`) y `@material/material-color-utilities` para el tema (versiones de `package.json`)
**Dueño:** personal

> Del flujo de la plantilla (`guarnold-hub/base-proyectos/`) están instalados el bloque común y las skills; el resto (`SPEC.md`, `plans/`) todavía no. Este archivo y `README.md` son el contexto del repo.

## Estructura y comandos

- Código en `src/`: `pages/` (Home, Menu, GameSetup, Game, History, Contact), `components/` (un contador y un diálogo por juego, más `common/` y `layout/`), `context/` (estado de la partida y tema), `types/game.ts` y `utils/`.
- `npm run dev` · `npm run typecheck` · `npm run build` · `npm run preview`. No hay linter ni tests configurados: «listo» = typecheck y build pasan.
- El PR a `main` corre gitleaks, typecheck y build (`.github/workflows/`), y solo se mergea con «Listo para main» en verde; un push a `dev` no corre nada.

<!-- flujo-comun:inicio -->
## Flujo de trabajo común

Este bloque es idéntico en todos los repos del owner: se copia literal desde la plantilla del hub y `tools/verificar-agentes.mjs` lo compara. Lo propio de cada proyecto va fuera de él.

### Git

- Los commits van en `dev`, con staging explícito (`git add <archivo>`, nunca `git add -A` ni `git add .`) y solo cuando la tarea está completa y verificada.
- `main` es producción: entra solo por PR desde `dev`, con todos los tests en verde, y el merge lo autoriza el owner para ese PR puntual. Nunca un commit ni un push directo a `main`, ni un merge con algo en rojo, salteado o sin correr. Si una protección traba, se arregla la causa: no se afloja.
- Con la tarea completa y verificada, el agente commitea y pushea a `dev` (o a la rama de trabajo que corresponda) sin esperar que se lo pidan; nunca a `main`.
- El PR se abre solo cuando el owner pide el merge y lo siguiente es mergearlo: no se abre «para ir adelantando».
- Un push a `dev` no corre nada en GitHub Actions: los minutos son limitados y ningún workflow se dispara con un push a una rama que no sea `main`. El CI corre en el PR a `main`, y cada push con el PR abierto lo repite entero. Por eso todo se prueba en la PC antes de abrirlo, y las correcciones se juntan en un solo push.
- Antes de commitear se verifica en qué rama está el checkout, y antes de afirmar que un repo está al día o atrasado se hace `git fetch`.
- Nunca `--no-verify` para esquivar un hook.

### Supabase

- **Producción** se lee por el MCP de solo lectura y un agente nunca escribe en ella: los cambios llegan por el despliegue (CI al mergear a `main`).
- **Desarrollo y tests** corren contra la base local, en el Docker del server, con `supa <cmd>` (mismos argumentos que `supabase`; usarlo no requiere permiso).
- Nunca `supabase start`, `npx supabase <cmd>`, `docker exec` local ni Docker Desktop. En CI sí se usa `supabase`: ahí Docker es el del runner.
- Si el repo todavía no tiene el MCP configurado, no se toca prod y las migraciones quedan como archivo.

### Tareas

- Las tareas viven en GuarNote, por el MCP `guarnote`, con el `project_id` del repo en cada llamada (sección «Tareas → GuarNote»). Las carga la sesión principal; un subagente devuelve los pendientes en su informe.
- Si el MCP falla, se anota en `.borrador-guarnote.md`, se sigue trabajando y se avisa al owner.

### Estilo de trabajo

- Se termina el trabajo sin pedir permiso para lo básico: nada de «¿sigo?».
- Las decisiones reales se le preguntan al owner como opción múltiple en el chat, con la opción recomendada primero.
- Se cuestiona el pedido antes de ejecutarlo cuando hay un problema, una contradicción con lo ya decidido o una alternativa claramente mejor.
- Plan primero para todo cambio no trivial: toca la base, permisos, varios archivos o cambia comportamiento.
- Se reportan salidas reales de lo ejecutado, nunca «debería andar».

### Listo

Una tarea está lista cuando compila, el lint pasa (donde esté configurado) y los tests pasan (donde existan), los tres ejecutados de verdad. Si algo falla, se reporta la salida real.

### Diseño

Cada app tiene su propio diseño, definido en `docs/diseno.md` del repo. No se impone uno común ni se toca la estética sin que el owner lo pida.
<!-- flujo-comun:fin -->

Detalle de la forma de trabajo, en el hub (repo hermano `guarnold-hub`; si no está en esta máquina, alcanzan las reglas de este archivo): `guarnold-hub/base-proyectos/docs/reglas-de-trabajo.md`, `guarnold-hub/base-proyectos/docs/guides/tareas-en-guarnote.md`, `guarnold-hub/base-proyectos/docs/principles/trabajo-con-varios-agentes.md` y `guarnold-hub/docs/docker-en-el-server.md`.

## Reglas duras

- **Agentes de verificación** (buscar huecos o contradicciones): una revisión normal se lanza sin preguntar; preguntar al owner solo antes de un barrido grande o caro (muchos agentes, Ultracode, workflow grande).

## Idioma

Todo lo propio del repo, en español.

## Contexto

- Vive en `D:/Repositorios_GitHub/personal/scoremaster`, dentro de un contenedor de repos independientes; el `AGENTS.md` de esa raíz explica el conjunto.
- Reglas genéricas del owner: `guarnold-hub/.claude/memory/MEMORY.md` (índice; se abre solo el tema que la tarea necesita). Si el hub no está en esta máquina, este archivo alcanza solo.
- Qué hace el proyecto: `README.md`.
- Diseño de la app: `docs/diseno.md` (no se toca la estética sin que el owner lo pida).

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

Formato, estados y flujo completos: `guarnold-hub/base-proyectos/docs/guides/tareas-en-guarnote.md` (solo en el hub).

## Memoria

Lo útil solo en este repo se anota en este archivo, versionado con el código. Lo útil en cualquier proyecto va al hub.
