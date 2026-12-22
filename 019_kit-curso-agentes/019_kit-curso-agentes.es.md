---
# Unique identifier linking EN/ES versions
content_id: "lead-magnets-kit-curso-agentes"

# Locale (must match filename)
locale: "es"

# SEO & Display
title: "Kit del curso de agentes de IA: tu asistente personal"
description: "La carpeta del asistente personal del curso, vacía y lista para llenar: instrucciones, 4 skills, herramientas de Google y los pasos para conectarlo."

# Category and taxonomy
category: "ai-agents"
tags:
  - ai-agents
  - personal-assistant
  - claude-code
  - codex
  - gemini
  - google-workspace

# Metadata
difficulty: "beginner"
version: "1.0.0"
published: true
videoId: "QFufRiy2VJA"
landing: "video"
order: 19
lastUpdated: "2026-12-22"
author: "AIPaths Academy"
downloadSize: "26 KB"
estimatedSetupTime: "30 minutos"

# Prerequisites
prerequisites:
  - Un agente, el que uses (Claude Code, Codex, Antigravity o Gemini CLI)
  - Para conectar Google con credenciales, Node 22.18 o más nuevo y una cuenta de Google (con conectores o plugins no hace falta Node)
  - Para el tablero, una cuenta de Linear u otro tablero con MCP

# Files included
files:
  - path: kit-curso-agentes/LEEME.md
    description: Cómo arrancar y qué es cada archivo de la carpeta
  - path: kit-curso-agentes/AGENTS.md
    description: El onboarding, con quién sos, cómo escribís y qué nunca hace el agente. CLAUDE.md y GEMINI.md apuntan a este
  - path: kit-curso-agentes/.agents/skills/
    description: 4 skills propias de la plantilla, para follow-up, carga de facturas, agenda y brief diario
  - path: kit-curso-agentes/herramientas/
    description: Gmail, Calendar y Sheets por la API de Google, sin dependencias. Deja borradores y no manda, salvo que lo habilites
  - path: kit-curso-agentes/PASO-A-PASO-CONECTORES.md
    description: Conectar Google desde la herramienta, sin armar nada. Para que funcione en cualquier IA está PASO-A-PASO-GOOGLE.md
  - path: kit-curso-agentes/PASO-A-PASO-TABLERO.md
    description: Conectar un tablero de tareas por MCP, con Linear de ejemplo
---

## Qué incluye

La carpeta del asistente personal del curso, vacía y lista para llenar con tus clientes y tus facturas. Funciona con Claude Code, Codex y Gemini, y las instrucciones están en un solo lugar.

| Qué | Para qué |
|---|---|
| `LEEME.md` | Cómo arrancar y qué es cada archivo de la carpeta |
| `AGENTS.md` | El onboarding: quién sos, cómo escribís y qué nunca hace el agente. `CLAUDE.md` y `GEMINI.md` apuntan a este |
| `.agents/skills/` | 4 skills propias de la plantilla: follow-up, carga de facturas, agenda y brief diario |
| `herramientas/` | Gmail, Calendar y Sheets por la API de Google, sin dependencias. Deja borradores y no manda, salvo que lo habilites |
| `PASO-A-PASO-CONECTORES.md` | Conectar Google desde la herramienta, sin armar nada |
| `PASO-A-PASO-GOOGLE.md` | Crear tu propia llave de Google para que funcione en cualquier IA |
| `PASO-A-PASO-TABLERO.md` | Conectar un tablero de tareas por MCP, con Linear de ejemplo |

No trae los datos inventados del video: arranca vacía para que cargues los tuyos.

## Cómo empezar

1. Descomprimí el ZIP, copiá la carpeta `kit-curso-agentes/` donde quieras y abrila con tu agente.
2. Completá `AGENTS.md` (lo que está entre corchetes) y `clientes.csv`, y poné tus PDF en `facturas/`.
3. Probá: «armame un follow-up para un cliente», «cargá las facturas».
4. Para que haga cosas en Google, seguí `PASO-A-PASO-CONECTORES.md`. Para el tablero, `PASO-A-PASO-TABLERO.md`.

Las carpetas que empiezan con punto, como `.agents`, están ocultas: en Mac se ven con `Cmd + Shift + .`.
