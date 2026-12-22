---
# Unique identifier linking EN/ES versions
content_id: "lead-magnets-kit-claude-blender"

# Locale (must match filename)
locale: "es"

# SEO & Display
title: "Kit de Claude + Blender"
description: "La skill para que Claude maneje Blender: renders de producto, física, logo 3D y tracking sobre video real, con la instalación en Mac y 5 scripts."

# Category and taxonomy
category: "ai-agents"
tags:
  - blender
  - claude-code
  - skills
  - mcp
  - 3d

# Metadata
difficulty: "intermediate"
version: "1.0.0"
published: true
videoId: "vqjNmzj0COw"
landing: "video"
order: 17
lastUpdated: "2026-12-22"
author: "AIPaths Academy"
downloadSize: "27 KB"
estimatedSetupTime: "20 minutos"

# Prerequisites
prerequisites:
  - Claude Code, o cualquier agente de código que lea skills y use MCP
  - Blender con el MCP mcp-for-blender conectado (los dos son gratis)
  - uv, para correr el MCP, y FFmpeg, para armar los MP4

# Files included
files:
  - path: kit-claude-blender/LEEME.md
    description: Qué necesitás y cómo dejar la skill lista en tu agente
  - path: kit-claude-blender/skills/claude-blender/SKILL.md
    description: La skill, con el chequeo de conexión, las reglas de oro y qué leer según lo que pidas
  - path: kit-claude-blender/skills/claude-blender/references/
    description: La instalación en Mac y sus trampas, los cuatro flujos, las trampas de la API de Blender 5.x y la plantilla de bitácora
  - path: kit-claude-blender/skills/claude-blender/scripts/
    description: 5 scripts para render en segundo plano, MP4 con hoja de contactos, fractura, tracking y anclaje

# Folders of another resource added to this ZIP
include:
  - from: 012_agents-pack/pack/skills/claude-blender
    to: kit-claude-blender/skills/claude-blender
---

## Qué incluye

La skill del video: con ella Claude maneja un Blender abierto a través del MCP `mcp-for-blender`. Sale de una sesión real de pruebas y guarda qué funcionó, qué se rompió y por qué.

| Flujo | Qué hace |
|---|---|
| Render de producto | Una taza, botella o caja con tu marca, construida con código |
| Física | Que algo se caiga o se rompa (fractura Voronoi) |
| Logo 3D e intro | Tu logo en 3D desde una imagen plana, y una intro animada |
| Camera tracking | Meter un objeto 3D en un video que filmaste con el celular |

Trae la instalación en Mac y sus trampas, las reglas de oro, las trampas de la API de Blender 5.x, una plantilla de bitácora y 5 scripts (render en segundo plano, MP4 con hoja de contactos, fractura, tracking y anclaje).

## Cómo empezar

1. Descomprimí el ZIP y abrí `kit-claude-blender/LEEME.md`.
2. Dejá la carpeta `skills/claude-blender/` donde tu agente busca skills (en Claude Code, `~/.claude/skills`).
3. Instalá Blender y conectá el MCP con `skills/claude-blender/references/setup.md`.
4. Con Blender abierto, pedile algo concreto a tu agente: «hacé un render de una taza con mi logo».
