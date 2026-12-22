---
# Unique identifier linking EN/ES versions
content_id: "lead-magnets-kit-editar-con-claude-code"

# Locale (must match filename)
locale: "es"

# SEO & Display
title: "Kit para editar videos con Claude Code"
description: "Los 8 prompts del video, 30 efectos de sonido medidos, 3 pistas de música sin copyright y la skill de base para editar de a una capa por vez."

# Category and taxonomy
category: "prompts"
tags:
  - video-editing
  - claude-code
  - prompts
  - sound-effects
  - music
  - skills

# Metadata
difficulty: "intermediate"
version: "1.0.0"
published: true
videoId: "fTer-i0qa50"
landing: "video"
order: 22
lastUpdated: "2026-12-22"
author: "AIPaths Academy"
downloadSize: "13.5 MB"
estimatedSetupTime: "10 minutos"

# Prerequisites
prerequisites:
  - Claude Code, o cualquier agente de código que lea skills
  - FFmpeg, para cortar, medir y mezclar
  - Opcional y gratis, HyperFrames para las animaciones (pide Node 22.18 o más nuevo) y ACE-Step para generar más música

# Files included
files:
  - path: kit-editar-con-claude-code/LEEME.md
    description: El orden de uso, capa por capa, y cómo instalar la skill
  - path: kit-editar-con-claude-code/prompts.md
    description: Los 8 prompts del video en orden (cortar, imagen, texto, sonido, página de revisión, registro de correcciones y revisor), cada uno con cuándo usarlo
  - path: kit-editar-con-claude-code/efectos-de-sonido/
    description: 10 pops, 10 whooshes y 10 risers en WAV, con la tabla de mediciones y el código que los generó. Dominio público
  - path: kit-editar-con-claude-code/musica/
    description: 3 pistas lo-fi de 80 s, sin voz, generadas con ACE-Step y parejas de volumen, y cómo generar las tuyas. Dominio público
  - path: kit-editar-con-claude-code/skills/editor-de-video/
    description: La skill de base, con las cuatro capas, el catálogo de recursos, el revisor sin contexto y el registro de correcciones

# Folders of another resource added to this ZIP
include:
  - from: 012_agents-pack/pack/skills/editor-de-video
    to: kit-editar-con-claude-code/skills/editor-de-video
---

## Qué incluye

Lo que prometo al final del video: los prompts, los efectos de sonido, la música sin copyright y la skill de base con las cuatro capas, para que Claude Code edite un video de a una capa por vez. No necesitás un editor de video: sólo Claude Code y ffmpeg.

| Qué | Para qué |
|---|---|
| `LEEME.md` | El orden de uso, capa por capa, y cómo instalar la skill |
| `prompts.md` | Los 8 prompts del video en orden (cortar, imagen, texto, sonido, página de revisión, registro de correcciones y revisor), cada uno con cuándo usarlo |
| `efectos-de-sonido/` | 10 pops, 10 whooshes y 10 risers en WAV, con la tabla de mediciones y el código que los generó. Dominio público |
| `musica/` | 3 pistas lo-fi de 80 s, sin voz, generadas con ACE-Step y parejas de volumen, y cómo generar las tuyas. Dominio público |
| `skills/editor-de-video/` | La skill de base: las cuatro capas, el catálogo de recursos, el revisor sin contexto y el registro de correcciones |

## Cómo empezar

1. Descomprimí el ZIP y abrí `kit-editar-con-claude-code/LEEME.md`.
2. Instalá la skill `editor-de-video` con el comando del LEEME.
3. Abrí `prompts.md` y usá el prompt 1 para dejar una toma limpia. Mirá el resultado antes de seguir.
4. Seguí con las otras capas, de a una: imagen, texto y sonido, con los efectos de `efectos-de-sonido/` y la música de `musica/`.
