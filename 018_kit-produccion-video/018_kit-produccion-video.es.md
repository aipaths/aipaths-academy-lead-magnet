---
# Unique identifier linking EN/ES versions
content_id: "lead-magnets-kit-produccion-video"

# Locale (must match filename)
locale: "es"

# SEO & Display
title: "Kit de producción de video con agentes"
description: "El paso a paso de cada etapa de un video con agentes, la skill que edita, cuatro componentes de edición y los prompts de capítulos y descripción."

# Category and taxonomy
category: "ai-agents"
tags:
  - video-editing
  - youtube
  - ai-agents
  - claude-code
  - skills
  - hyperframes

# Metadata
difficulty: "intermediate"
version: "1.0.0"
published: true
videoId: "MNeqNsd5Os8"
landing: "video"
order: 18
lastUpdated: "2026-12-22"
author: "AIPaths Academy"
downloadSize: "56 KB"
estimatedSetupTime: "20 minutos"

# Prerequisites
prerequisites:
  - Claude Code, o cualquier agente de código que lea skills
  - FFmpeg y Node 22.18 o más nuevo
  - whisper.cpp, para el transcript con tiempos (corre local y gratis)
  - HyperFrames, para los componentes animados, y uv, para la transición (gratis los dos)

# Files included
files:
  - path: kit-produccion-video/LEEME.md
    description: El paso a paso por etapa y una tabla para medir tu flujo antes y después
  - path: kit-produccion-video/skills/editor-de-video/
    description: La skill que edita, con cada pieza en la palabra que la nombra, sonido, música, volumen final y revisión por clips
  - path: kit-produccion-video/componentes/
    description: Título de capítulo, tarjeta que carga valores, descripción de YouTube con capítulos y transición con desenfoque, cada uno con el sonido que lleva
  - path: kit-produccion-video/prompts/
    description: Capítulos, descripción, tags y comentario fijado a partir del transcript

# Folders of another resource added to this ZIP
include:
  - from: 012_agents-pack/pack/skills/editor-de-video
    to: kit-produccion-video/skills/editor-de-video
---

## Qué incluye

Cada etapa de un video con agentes, de la idea al análisis: qué hace solo el agente, qué hace con vos y qué sigue siendo tuyo (el script y grabar).

| Qué | Para qué |
|---|---|
| `LEEME.md` | El paso a paso por etapa y una tabla para medir tu flujo antes y después |
| `skills/editor-de-video/` | La skill que edita: cada pieza en la palabra que la nombra, sonido, música, volumen final y revisión por clips |
| `componentes/` | Título de capítulo, tarjeta que carga valores, descripción de YouTube con capítulos y transición con desenfoque, cada uno con el sonido que lleva |
| `prompts/` | Capítulos, descripción, tags y comentario fijado a partir del transcript |

## Cómo empezar

1. Descomprimí el ZIP y abrí `kit-produccion-video/LEEME.md`.
2. Medí tu flujo de hoy con la tabla del LEEME, etapa por etapa, para comparar después.
3. Dejá la carpeta `skills/editor-de-video/` donde tu agente busca skills (en Claude Code, `~/.claude/skills`).
4. Probá un componente: adentro de `componentes/titulo-capitulo/`, corré `npm run dev`.
5. Con el video editado, usá `prompts/capitulos-y-descripcion.md` para la publicación.
