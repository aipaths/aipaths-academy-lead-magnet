# Claude + Blender

> 🎥 Viene del video **[Nunca usé Blender y Claude hizo esto](https://www.youtube.com/watch?v=vqjNmzj0COw)**.
> Los kits de los otros videos se bajan desde la página de cada video: [aipaths.academy/es/videos](https://www.aipaths.academy/es/videos?descarga=1&ref=lm-kit-claude-blender-leeme).

La skill del video: con ella Claude maneja un Blender abierto a través del MCP
`mcp-for-blender`. Sale de una sesión real de pruebas y guarda qué funcionó, qué se rompió
y por qué.

## Qué hay acá

| Archivo | Para qué |
|---|---|
| `LEEME.md` | este paso a paso |
| `skills/claude-blender/SKILL.md` | la skill: el chequeo de conexión, las reglas de oro y qué leer según lo que pidas |
| `skills/claude-blender/references/` | la instalación en Mac y sus trampas, los cuatro flujos (render de producto, física, logo 3D e intro, camera tracking), las trampas de la API de Blender 5.x y la plantilla de bitácora |
| `skills/claude-blender/scripts/` | 5 scripts: render en segundo plano, MP4 con hoja de contactos, fractura, tracking y anclaje |

## Lo que necesitás

- Claude Code (o cualquier agente de código que lea skills y use MCP)
- Blender, con el MCP `mcp-for-blender` conectado. Los dos son gratis
- `uv`, para correr el MCP (`uvx mcp-for-blender`), y FFmpeg, para armar los MP4

## Cómo empezar

1. Dejá la skill donde tu agente busca skills. Desde esta carpeta:

   ```bash
   mkdir -p ~/.claude/skills
   ln -s "$PWD/skills/claude-blender" ~/.claude/skills/claude-blender
   ```

   Con otro harness, la carpeta de skills es la que declare tu config (por ejemplo
   `~/.agents/skills`).
2. Instalá Blender y conectá el MCP con `skills/claude-blender/references/setup.md`. Está
   escrito para Mac y trae los problemas de conexión más comunes con su arreglo.
3. Con Blender abierto, pedile algo concreto a tu agente: «hacé un render de una taza con mi
   logo», «pasá mi logo a 3D», «que la taza se caiga y se rompa», «meté mi logo en este video
   que filmé».

Blender se actualiza con cada cosa que hace Claude: podés mirar en vivo.

## Licencia

MIT, la misma licencia del [Agents Pack](https://www.aipaths.academy/es/resources/012_agents-pack?ref=lm-kit-claude-blender-leeme).
