# Diseño de la app

Cada app tiene su propio diseño y se define acá. No se impone uno común, y el agente no toca la
estética sin que el owner lo pida. Lo escrito abajo son hechos verificados en el código al 2026-12-13;
las decisiones del owner llevan su fecha.

## Material You

**Material You: no** (decisión del owner, 2026-12-31). Usa `@material/material-color-utilities` y nombres de tokens de Material 3, pero con diseño propio.

- **sí**: la skill `material-you` aplica sus recomendaciones de Material 3 (tema desde una semilla, componentes, patrones). Es el único caso en que se usa.
- **no**: manda el diseño propio de este repo, descrito abajo. La skill no se instala.

## Línea de diseño

Anotador de puntaje para juegos de cartas con tema generado desde un color semilla, con roles de color
y nombres de tokens de Material 3 (`primary`, `surface-container`, `on-surface`, `outline`…). Un botón
flotante en la pantalla de inicio cambia tema, modo y color.

## Tema y plataforma

| Aspecto | Decisión |
|---|---|
| Modo claro / oscuro | Tres modos: claro, oscuro y OLED (`ThemeMode`: `'light' | 'dark' | 'oled'`), con selector. Por defecto **claro** (`ThemeContext`, guardado en `localStorage` bajo `scoremaster_theme_config_v1`). No sigue al sistema. La clase `dark` se pone en `<html>` para oscuro y OLED |
| Mobile o desktop primero | **Mobile** (decisión del owner, 2027-01-01): se usa en la mesa mientras se juega |
| Paleta y tokens | Se generan en ejecución: `src/utils/themeUtils.ts` (`generateM3Theme`) usa `@material/material-color-utilities` para sacar el esquema desde la semilla y `applyThemeToDocument` escribe variables `--md-sys-color-*` en `<html>`. `index.html` las mapea a clases de Tailwind (`primary`, `on-primary`, `secondary`, `tertiary`, `error`, `background`, `surface`, `surface-container-*`, `outline`, `outline-variant`…) en la `tailwind.config` en línea |
| Color semilla | Por defecto `#3b82f6`; presets en `components/common/FloatingThemeToggle.tsx` (el que usa `AppLayout`, solo en la pantalla de inicio): `#3b82f6`, `#ef4444`, `#10b981`, `#8b5cf6`, `#f59e0b`, `#ec4899`; ahí mismo se elige claro, oscuro u OLED |
| Librería de componentes | Ninguna: componentes propios (un contador y un diálogo por juego, `common/`, `layout/`) con Tailwind. Iconos de `lucide-react`. Tailwind llega por el script CDN de `index.html` (con plugins `forms` y `typography`) |
| Navegación | Layout propio (`AppLayout`) con encabezado fijo (`sticky`) con título y botón de volver; `HashRouter` con rutas `/` (menú de juegos), `/setup/:type`, `/game/:type` e `/history` |

## Reglas propias

- Los colores de la UI salen de los tokens (`bg-background`, `text-on-background`, `bg-surface-container`…), no de colores fijos de Tailwind, porque el tema cambia en ejecución.
