# Agents Pack

Tres cosas listas para usar con cualquier agente de código (Claude Code, Codex, Cursor,
OpenClaw, Gemini CLI…): **agentes especialistas**, **skills** y una **librería de prompts**.

Todo es markdown plano. No hay nada que instalar, nada que compilar, ningún runtime atado.

**Los kits de los videos ya no vienen acá adentro.** Cada uno se baja desde la página de su
video: [aipaths.academy/es/videos](https://www.aipaths.academy/es/videos?descarga=1&ref=lm-agents-pack-readme).

```
agentes/     8 especialistas + un pipeline de 3 + el template para armar el tuyo
skills/      23 skills (12 para programar, 11 de uso diario) + una cola de tareas lista para montar
prompts/     114 prompts por dominio + el método para escribir los tuyos
```

## Empezar

**Si usás Claude Code** — copiá los agentes y ya los tenés:

```bash
cp agentes/claude-code/*.md ~/.claude/agents/
```

**Si usás otro harness** — `agentes/portable/` tiene los mismos ocho con el set de
archivos del estándar *agents.md*, que leen Codex, Cursor, OpenClaw y +30 clientes, más
los cuatro agentes de cola y el template.

**Las skills** van donde tu harness las busque (`~/.claude/skills`, `~/.agents/skills`,
o la carpeta que declare tu config).

**Los prompts** se leen y se copian. No necesitan instalación.

## Qué hay adentro

### `agentes/` — 8 especialistas + pipeline de 3 + template

| Agente | Qué hace |
|---|---|
| `code-reviewer` | revisa un diff antes de mergear. Agnóstico de stack |
| `git-commit-guardian` | revisa el diff antes de que salga del repo: secretos, basura, mensaje |
| `codebase-cleanup-auditor` | cataloga lo que sobra en el repo — sin borrar nada |
| `dependency-auditor` | triagea dependencias y dice qué actualizar primero |
| `docs-writer` | escribe docs leyendo el código, no el README viejo |
| `nextjs-security-auditor` | audita una app Next.js en 8 categorías críticas |
| `supabase-db-manager` | esquema, migraciones y políticas RLS sobre Postgres/Supabase |
| `playwright-browser-tester` | abre una URL en Chromium y reporta lo evidente |

Los ocho son **especialistas on-demand**: no corren solos ni poolean una cola. Los invocás
vos, o los invoca tu agente principal cuando el trabajo cae en su dominio.

Además hay un **pipeline de tres agentes** con cola propia, que cierra el circuito de
punta a punta sobre las skills de cola:

```
idea → @planner → Todo → @dev → In Review → @reviewer → Done
```

| Agente | Qué aporta |
|---|---|
| `planner` | interroga la idea hasta que la tarea sea ejecutable sin preguntas |
| `dev` | ejecuta, deja evidencia verificable, y aprende el codebase sesión a sesión |
| `reviewer` | verifica de verdad: aprueba, o rebota con el motivo concreto |

Más `director-generico` (el molde para armar uno de otra área) y `agentes/_template/`,
el esqueleto vacío con los comentarios de qué va en cada archivo.

### `skills/` — 23 skills

Doce son para trabajar con código y once son de uso diario, para quien no programa.

De las doce, nueve andan solas:

| Skill | Cuándo dispara |
|---|---|
| `prompt-builder` | escribir, mejorar o buscar un prompt |
| `onboarding-codebase` | entender un repo que no conocés, sin leerlo entero |
| `escribir-tests` | tests que atrapen bugs, no que suban el coverage |
| `preparar-pr` | dejar un PR listo para que alguien lo revise sin sufrir |
| `release` | preparar y publicar un release, con rama según entorno |
| `token-audit` | tu agente gasta demasiado y hay que reducir contexto |
| `motion-director` | dirigir un motion graphics hecho con código, de brief a render |
| `claude-blender` | manejar Blender desde Claude: renders, física, logo 3D, tracking |
| `editor-de-video` | editar un video con el agente: piezas en la palabra justa, sonido, música, volumen y revisión por clips |

Y tres arman una **cola de tareas** sobre Linear, para que uno o varios agentes trabajen
de una cola compartida sin pisarse:

| Skill | Cuándo dispara |
|---|---|
| `task-intake` | cargar tareas nuevas, ya etiquetadas por rol |
| `task-runner` | tomar la próxima tarea disponible y trabajarla |
| `task-review` | verificar lo que quedó en review: aprobar o devolver |

Las tres necesitan setup (cuenta de Linear + 9 estados + el MCP). Está todo en
`skills/_cola-linear/SETUP.md`, con un script que crea los estados en un comando.

Lo que hace que esa cola no se rompa son dos piezas que casi nadie implementa: un **lock
con lease** (claim → jitter → re-lectura, gana el claim más viejo) y un **reaper** que
devuelve a la cola los leases huérfanos. Sin el reaper, una instancia que muere justo
después de reclamar deja esa tarea invisible para todos los agentes, para siempre.

Las otras once son **de uso diario, para quien no programa**: son sólo texto, no corren
código y no hay nada que configurar.

| Skill | Cuándo dispara |
|---|---|
| `calibrar` | convertir una corrección tuya en una regla escrita en la skill que corresponde |
| `wildcards` | sumar a cada tanda de opciones algunas que no siguen el patrón de siempre, marcadas |
| `la-voz-de-tu-empresa` | enseñarle cómo escribe tu empresa, con una entrevista corta y tus textos reales |
| `que-no-suene-a-ia` | sacarle a un texto en español las señas de texto hecho por IA, o sólo marcarlas |
| `responde-corto` | que conteste corto y sin relleno, con los datos y los pasos exactos |
| `entrevistame-antes` | que pregunte por rondas cortas antes de empezar un trabajo que no está claro |
| `comprobar-antes-de-decir-listo` | que compruebe el trabajo antes de darlo por terminado y diga qué no comprobó |
| `que-verificar-antes-de-actuar` | vas a pagar, firmar o publicar: qué verificar antes, y qué es dato y qué es inferencia |
| `cuestionario-para-otro` | el dato lo tiene otra persona: un cuestionario corto listo para mandarle |
| `pasar-la-charla` | resumir una charla larga para seguirla en un chat nuevo o pasársela a otra persona |
| `revisar-skill-antes-de-instalar` | revisar una skill hecha por otra persona antes de instalarla: qué trae, si se conecta a internet y qué instala |

### `prompts/` — 114 prompts

Organizados por dominio, una carpeta cada uno, con su README adentro:

| Carpeta | Prompts | Qué cubre |
|---|---|---|
| `desarrollo/` | 39 | generar código, debugging, testing y review |
| `negocio/` | 47 | análisis de datos, research, planificación |
| `marketing/` | 28 | SEO y contenido, email, redes y ads |
| `automatizacion/` | — | workflows de n8n |

Más dos archivos en la raíz: `metodo.md` (cómo se escribe un prompt que funciona) y
`constructor.md` (un wizard que te lo arma preguntando).

## La idea de fondo

Dos principios atraviesan todo el pack:

**Un archivo por vez.** Las skills y los agentes están partidos en tronco + ramas: lo que
siempre se lee es corto, y el detalle se carga solo cuando hace falta. Cargar 2.900 líneas
de prompts para usar uno es tirar contexto a la basura.

**Markdown plano, cero lock-in.** Nada acá depende de un modelo, un proveedor ni un
harness. Cambiás de herramienta y esto viaja con vos.

## Idioma

Todo el pack está en español. Los cinco agentes originales y la librería de prompts
venían en inglés y se tradujeron, placeholders incluidos; el resto se escribió en
español directamente.

## Procedencia

Los agentes y las skills son originales. Los prompts son una compilación de material
publicado como gratuito por sus autores, traducido al español y con atribución al
origen: ver `prompts/SOURCES.md`.

## Licencia

MIT para el material original de este pack (agentes, skills, `prompts/metodo.md`).
Los prompts compilados conservan la atribución a su fuente; ver `prompts/SOURCES.md`.
