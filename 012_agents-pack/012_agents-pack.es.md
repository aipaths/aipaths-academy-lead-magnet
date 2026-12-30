---
# Unique identifier linking EN/ES versions
content_id: "lead-magnets-agents-pack"

# Locale (must match filename)
locale: "es"

# SEO & Display
title: "Agents Pack: 8 Agentes, 23 Skills y 114 Prompts"
description: "Agentes especialistas, skills y una librería de prompts en markdown plano. Andan en Claude Code, Codex, Cursor, OpenClaw o el harness que uses."

# Category and taxonomy
category: "ai-agents"
tags:
  - ai-agents
  - claude-code
  - skills
  - prompts
  - automation

# Metadata
difficulty: "intermediate"
version: "2.1.0"
published: true
coverImage: "/images/resources/012_agents-pack/thumb.png"
order: 12
lastUpdated: "2026-12-30"
author: "AIPaths Academy"
downloadSize: "276 KB"
estimatedSetupTime: "5 minutos"

# Prerequisites
prerequisites:
  - Un agente de código, el que uses (Claude Code, Codex, Cursor, OpenClaw, Gemini CLI)
  - Nada más, es todo markdown plano (la skill de Blender necesita Blender con el MCP mcp-for-blender; las de motion graphics y edición de video, Node y FFmpeg; la cola de tareas, una cuenta de Linear)

# Files included
files:
  - path: pack/agentes/claude-code/
    description: Los 8 especialistas en formato Claude Code, listos para copiar
  - path: pack/agentes/portable/
    description: Los mismos 8 en formato agents.md, más el pipeline de 3 y el template
  - path: pack/skills/
    description: 23 skills, 12 para trabajar con código (el editor de video, Claude + Blender y la cola de tareas sobre Linear con su SETUP) y 11 de uso diario para quien no programa
  - path: pack/prompts/
    description: 114 prompts por dominio, más el método para escribir los tuyos
  - path: pack/README.md
    description: Guía de instalación y recorrido por el pack
---

**Los kits de los videos ya no vienen adentro del pack.** Cada uno se baja desde la página de su video: [ver los videos con descarga](https://www.aipaths.academy/es/videos?descarga=1&ref=resource-agents-pack-kits).

## Qué Incluye

- **8 agentes especialistas** — en formato Claude Code y en formato portable (*agents.md*), que leen Codex, Cursor, OpenClaw y otros 30 clientes
- **Un pipeline de 3 agentes** con cola propia: planner, dev y reviewer
- **23 skills**: doce para trabajar con código (nueve andan solas y tres arman una cola de tareas compartida sobre Linear) y once de uso diario, para quien no programa
- **114 prompts** organizados por dominio, con el método para escribir los tuyos
- **Un template vacío** para armar tu propio agente desde cero
- **La skill de Claude + Blender**: renders de producto, física, logo 3D y tracking sobre video real

## Los 8 Especialistas

| Agente | Qué hace |
|---|---|
| `code-reviewer` | Revisa un diff antes de mergear. Agnóstico de stack |
| `git-commit-guardian` | Revisa el diff antes de que salga del repo: secretos, basura, mensaje |
| `codebase-cleanup-auditor` | Cataloga lo que sobra en el repo, sin borrar nada |
| `dependency-auditor` | Triagea dependencias y dice qué actualizar primero |
| `docs-writer` | Escribe docs leyendo el código, no el README viejo |
| `nextjs-security-auditor` | Audita una app Next.js en 8 categorías críticas |
| `supabase-db-manager` | Esquema, migraciones y políticas RLS sobre Postgres |
| `playwright-browser-tester` | Abre una URL en Chromium y reporta lo evidente |

Los ocho son especialistas **on-demand**: no corren solos ni poolean una cola. Los invocás vos, o los invoca tu agente principal cuando el trabajo cae en su dominio.

## El Pipeline de 3

Aparte de los especialistas, hay tres agentes que cierran el circuito de punta a punta sobre las skills de cola:

```text
idea → @planner → Todo → @dev → In Review → @reviewer → Done
```

| Agente | Qué aporta |
|---|---|
| `planner` | Interroga la idea hasta que la tarea sea ejecutable sin preguntas |
| `dev` | Ejecuta, deja evidencia verificable y aprende el codebase sesión a sesión |
| `reviewer` | Verifica de verdad: aprueba, o rebota con el motivo concreto |

## Las 23 Skills

Doce son para trabajar con código y once son de uso diario, para quien no programa.

De las doce, nueve funcionan sin setup: `prompt-builder`, `onboarding-codebase`, `escribir-tests`, `preparar-pr`, `release`, `token-audit`, `motion-director`, `claude-blender` y `editor-de-video`.

Las otras tres arman una cola de tareas sobre Linear para que uno o varios agentes trabajen de una cola compartida sin pisarse: `task-intake`, `task-runner` y `task-review`. Necesitan cuenta de Linear y el MCP configurado; el paso a paso está en `skills/_cola-linear/SETUP.md`, con un script que crea los estados en un comando.

Lo que hace que esa cola no se rompa son dos piezas que casi nadie implementa: un **lock con lease** y un **reaper** que devuelve a la cola los leases huérfanos. Sin el reaper, una instancia que muere justo después de reclamar una tarea la deja invisible para todos los agentes, para siempre.

## Las 11 de Uso Diario, para Quien No Programa

Son sólo texto: no corren código y no hay nada que configurar. Cambian cómo te responde el asistente y cómo trabaja con vos.

| Skill | Cuándo sirve |
|---|---|
| `calibrar` | Convierte una corrección tuya en una regla escrita en la skill que corresponde |
| `wildcards` | Suma a cada tanda de opciones algunas que no siguen el patrón de siempre, marcadas |
| `la-voz-de-tu-empresa` | Aprende cómo escribe tu empresa, con una entrevista corta y tus textos reales |
| `que-no-suene-a-ia` | Le saca a un texto en español las señas de texto hecho por IA, o sólo las marca |
| `responde-corto` | Contesta corto y sin relleno, con los datos y los pasos exactos |
| `entrevistame-antes` | Pregunta por rondas cortas antes de empezar un trabajo que no está claro |
| `comprobar-antes-de-decir-listo` | Comprueba el trabajo antes de darlo por terminado y dice qué no comprobó |
| `que-verificar-antes-de-actuar` | Antes de pagar, firmar o publicar: qué verificar, y qué es dato y qué es inferencia |
| `cuestionario-para-otro` | Cuando el dato lo tiene otra persona: un cuestionario corto listo para mandarle |
| `pasar-la-charla` | Resume una charla larga para seguirla en un chat nuevo o pasársela a otra persona |
| `revisar-skill-antes-de-instalar` | Revisa una skill hecha por otra persona antes de instalarla: qué trae, si se conecta a internet y qué instala |

## La Skill de Claude + Blender

Claude maneja un Blender abierto a través del MCP `mcp-for-blender`. La skill sale de una sesión real de pruebas y guarda qué funcionó, qué se rompió y por qué.

![Render de producto: una taza con la marca, hecha desde cero con Claude en Blender](/images/resources/012_agents-pack/blender-taza.jpg)

![Logo 3D armado a partir de una imagen plana](/images/resources/012_agents-pack/blender-logo-3d.jpg)

| Flujo | Qué hace |
|---|---|
| Render de producto | Una taza, botella o caja con tu marca, construida con código |
| Física | Que algo se caiga o se rompa (fractura Voronoi) |
| Logo 3D e intro | Tu logo en 3D desde una imagen plana, y una intro animada |
| Camera tracking | Meter un objeto 3D en un video que filmaste con el celular |

Incluye la instalación en Mac y sus trampas, las reglas de oro, las trampas de la API de Blender 5.x, una plantilla de bitácora y 5 scripts (render en segundo plano, MP4 con hoja de contactos, fractura, tracking y anclaje).

## Los 114 Prompts

| Carpeta | Prompts | Qué cubre |
|---|---|---|
| `desarrollo/` | 39 | Generar código, debugging, testing y review |
| `negocio/` | 47 | Análisis de datos, research, planificación |
| `marketing/` | 28 | SEO y contenido, email, redes y ads |
| `automatizacion/` | — | Workflows de n8n |

Más `metodo.md` (cómo se escribe un prompt que funciona) y `constructor.md` (un wizard que te lo arma preguntando).

## Instalación Rápida

**Si usás Claude Code**, copiá los agentes y ya los tenés:

```bash
cp agentes/claude-code/*.md ~/.claude/agents/
```

**Si usás otro harness**, la carpeta `agentes/portable/` tiene los mismos ocho con el set de archivos del estándar *agents.md*.

**Las skills** van donde tu harness las busque: `~/.claude/skills`, `~/.agents/skills` o la carpeta que declare tu config.

**Los prompts** se leen y se copian. No necesitan instalación.

## La Idea de Fondo

Dos principios atraviesan todo el pack:

**Un archivo por vez.** Las skills y los agentes están partidos en tronco y ramas: lo que siempre se lee es corto, y el detalle se carga solo cuando hace falta. Cargar 2.900 líneas de prompts para usar uno es tirar contexto a la basura.

**Markdown plano, cero lock-in.** Nada acá depende de un modelo, un proveedor ni un harness. Cambiás de herramienta y esto viaja con vos.

## Idioma y Licencia

Todo el pack está en español. Los agentes y las skills son originales, bajo licencia MIT. Los prompts son una compilación de material publicado como gratuito por sus autores, traducido al español y con atribución al origen en `prompts/SOURCES.md`.

## Recursos Relacionados

- [Canal de YouTube](https://www.youtube.com/@aipaths)
- [Curso completo de agentes](https://www.aipaths.academy/es/openclaw-course)
