# Instrucciones para GitHub Copilot - ScoreMaster

Las reglas de este repo viven en `AGENTS.md`: leelo entero antes de empezar.

Lo que más se rompe:

- Las tareas viven en GuarNote, con el `project_id` que declara `AGENTS.md`, pasado en cada llamada. Esta herramienta no tiene el MCP `guarnote`: no carga tareas, devuelve los pendientes en su respuesta.
- Los commits van en `dev`; `main` solo entra por PR que autoriza el owner. El PR se abre solo cuando el owner pide el merge y lo siguiente es mergearlo.
- No se crean `TODO.md` de pendientes ni `.agents/tasks/`.

## Contexto del proyecto

Anotador de puntaje para juegos de cartas argentinos (Truco, Escoba, Generala...). **Stack:** React + Vite + TypeScript. Diseño Mobile-First y responsive.

## Reglas de código

- **Reutilización sobre creación:** antes de crear un componente, buscar uno parecido y adaptarlo por props.
- **Mobile-First:** clases base para móvil; breakpoints de Tailwind para pantallas grandes.
- **Feedback al usuario** claro en acciones clave; errores manejados con mensajes claros.
- **Comunicación:** informar en el chat, no con comandos de terminal, salvo la marca de finalización.

## Marca de finalización

Al terminar CADA respuesta, ejecutá:

```powershell
echo "✅ Fin de la respuesta"
```
