---
# Unique identifier linking EN/ES versions
content_id: "lead-magnets-kit-motion-graphics"

# Locale (must match filename)
locale: "es"

# SEO & Display
title: "Kit de motion graphics con código"
description: "La skill que dirige, el paso a paso y el proyecto real de una intro de 20 s, para hacer motion graphics con tu agente y sin editor de video."

# Category and taxonomy
category: "ai-agents"
tags:
  - motion-graphics
  - claude-code
  - hyperframes
  - skills
  - video-editing

# Metadata
difficulty: "intermediate"
version: "1.0.0"
published: true
videoId: "i1Dd23eaMGs"
landing: "video"
order: 15
lastUpdated: "2026-12-22"
author: "AIPaths Academy"
downloadSize: "1.3 MB"
estimatedSetupTime: "15 minutos"

# Prerequisites
prerequisites:
  - Claude Code, o cualquier agente de código que lea skills
  - Node 22.18 o más nuevo y FFmpeg instalados

# Files included
files:
  - path: kit-motion-graphics/LEEME.md
    description: El paso a paso, de instalar HyperFrames al render
  - path: kit-motion-graphics/skills/motion-director/
    description: La skill que dirige, con reglas antes de animar, escenas en paralelo y revisión por hoja de contactos
  - path: kit-motion-graphics/CLAUDE.md
    description: Las instrucciones para tu agente, listas para sumar a tu proyecto
  - path: kit-motion-graphics/plantillas/
    description: Brief y storyboard para llenar antes de pedir nada
  - path: kit-motion-graphics/ejemplo-intro-aipaths/
    description: El proyecto completo de la intro de 20 s, con escenas, reglas visuales, voz en off y música generada con código

# Folders of another resource added to this ZIP
include:
  - from: 012_agents-pack/pack/skills/motion-director
    to: kit-motion-graphics/skills/motion-director
---

## Qué incluye

Lo del video, para hacerlo vos. El agente escribe HTML que sabe cómo se ve cada instante, un navegador saca una captura por frame y FFmpeg las une. Sin editor de video y sin costo extra fuera de tu suscripción al modelo.

| Qué | Para qué |
|---|---|
| `LEEME.md` | El paso a paso, de instalar HyperFrames al render |
| `skills/motion-director/` | La skill que dirige: reglas antes de animar, escenas en paralelo, revisión por hoja de contactos |
| `CLAUDE.md` | Las instrucciones para tu agente, listas para sumar a tu proyecto |
| `plantillas/` | Brief y storyboard para llenar antes de pedir nada |
| `ejemplo-intro-aipaths/` | El proyecto completo de la intro de 20 s: escenas, reglas visuales y música generada con código |

## Cómo empezar

1. Descomprimí el ZIP y abrí `kit-motion-graphics/LEEME.md`.
2. Instalá HyperFrames y la skill `motion-director`: es el paso 1 del LEEME.
3. Corré el ejemplo adentro de `ejemplo-intro-aipaths/`: `npm run setup`, `npm run dev` y `npm run render`.
4. Para el tuyo, llená `BRIEF.md` y pedile a tu agente «armá el motion».
