---
# Unique identifier linking EN/ES versions
content_id: "lead-magnets-kit-fable-5-2"

# Locale (must match filename)
locale: "es"

# SEO & Display
title: "Kit de las demos 3D de Claude Fable 5.2"
description: "Los prompts del tocadiscos y la grúa, una plantilla para tu producto y el código de las 6 demos 3D hechas con Fable 5.2, Opus 5.5 y Sonnet 5.5."

# Category and taxonomy
category: "prompts"
tags:
  - claude-fable
  - threejs
  - 3d
  - prompts
  - claude-code

# Metadata
difficulty: "beginner"
version: "1.0.0"
published: true
videoId: "te5jGNPVAQc"
landing: "video"
order: 20
lastUpdated: "2026-12-22"
author: "AIPaths Academy"
downloadSize: "1.7 MB"
estimatedSetupTime: "10 minutos"

# Prerequisites
prerequisites:
  - Python 3 y un navegador, para correr las demos
  - Una terminal con bash y curl, para bajar las texturas de Poly Haven (unos 68 MB)
  - Claude Code u otro agente de código, si querés armar la tuya con los prompts

# Files included
files:
  - path: kit-fable-5-2/LEEME.md
    description: Los prompts exactos, la plantilla para tu producto, lo que aprendí y cómo correr cada demo
  - path: kit-fable-5-2/demos/
    description: Las 6 demos (tocadiscos y grúa en Fable 5.2, Opus 5.5 y Sonnet 5.5), con los minutos y el costo de cada una
  - path: kit-fable-5-2/demos/fable-tocadiscos/bajar-assets.sh
    description: Hay uno en cada demo. Baja de Poly Haven las texturas y el cielo que usa, así el ZIP no pesa 68 MB de más
---

## Qué incluye

El mismo prompt en Claude Fable 5.2, Opus 5.5 y Sonnet 5.5 para armar dos demos 3D web con Three.js, todo con código: un tocadiscos Technics SL-1200 MK7 y una grúa con almeja.

| Qué | Para qué |
|---|---|
| `LEEME.md` | Los prompts exactos, la plantilla para tu producto, lo que aprendí y cómo correr cada demo |
| `demos/` | Las 6 demos (`fable-`, `opus-` y `sonnet-` tocadiscos y grúa), con minutos y costo de cada una |
| `bajar-assets.sh` | En cada demo: baja de Poly Haven las texturas y el cielo que usa, así el ZIP no pesa 68 MB de más |

## Cómo empezar

1. Descomprimí el ZIP y abrí `kit-fable-5-2/LEEME.md`.
2. Entrá a una demo, por ejemplo `demos/fable-tocadiscos/`, y corré `bash bajar-assets.sh` una sola vez.
3. Ahí mismo, corré `python3 -m http.server 8800` y abrí `http://localhost:8800` en el navegador. Con doble clic en el `index.html` no anda.
4. Para armar la tuya, copiá el prompt o la plantilla del LEEME en Claude Code, en una carpeta vacía.
