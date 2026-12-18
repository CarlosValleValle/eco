---
type: guia
description: Esquema de la wiki de eco (patrón LLM Wiki, adaptado del vault Personal KPM).
aliases: [reglas IA, esquema]
updated: 2026-12-18
---

# AGENTS.md — segundo cerebro de eco

La IA compila y mantiene aquí el conocimiento del proyecto; el usuario lee y corrige, y su corrección manda. Idioma: español.

## Al empezar cada sesión
1. Lee este fichero, [[index]] y el «Estado actual» de [[eco]].
2. Antes de escribir en una carpeta, lee su nota índice.

## Mapa
- [[eco]]: nota de proyecto (estado, contexto para la IA, bitácora).
- `docs/`: **la wiki del proyecto**: guías, `Conceptos/`, `Entidades/` y `Fuentes/`. Índice: [[docs/docs]].
- `adr/`: decisiones que costaría deshacer. Índice: [[adr/adr]].
- `lessons/`: problemas vividos y cómo evitarlos. Índice: [[lessons/lessons]].
- `backlogs/`: trabajo pendiente. Índice: [[backlogs/backlogs]].
- `raw/`: originales externos, inmutables. Nombre `AAAA-MM-DD título.ext`.
- [[log]]: registro de operaciones, solo se añade.

## Buscar antes de escribir
`index.md` → nota índice → búsqueda en `description:` y `aliases:` → la página. Si el tema ya tiene nota, amplíala.

## Notas
Frontmatter obligatorio:

```yaml
---
type: index | proyecto | guia | referencia | concepto | entidad | fuente | decision | nota
description: una frase de 150 caracteres como máximo
aliases: []
updated: AAAA-MM-DD
---
```

- Enlaces wikilink con ruta desde `.memory/`: `[[docs/Arquitectura]]`. Solo a notas que existan.
- Toda nota nueva se enlaza desde el índice de su carpeta.
- Páginas de unas 300 líneas como máximo.

## ADR
Nombre = la decisión. Además: `status` (propuesta, aceptada, sustituida, descartada), `fecha`, `sustituye`, `sustituida_por`. Secciones: Contexto, Decisión, Alternativas, Consecuencias, Fuentes. Una decisión aceptada no se edita: se sustituye con otra.

## Lessons
Secciones: Síntoma, Causa, Solución, Cómo evitarlo.

## Backlog
Tareas `- [ ]` con tag `#doing`, `#later` o `#waiting`; cerradas `- [x]`, canceladas `- [-]`.

## Al terminar un trabajo
Reescribe «Estado actual» de [[eco]], añade una entrada de 1-3 líneas en la bitácora, y actualiza docs, ADR, lessons o backlog si cambió algo.

## log.md
`## [AAAA-MM-DD] operación | título` (ingest, query, lint, migracion, normalizacion) y 1-3 líneas.

## Qué no entra
Secretos, datos personales, logs crudos ni diffs.

## Páginas de la wiki (`docs/`)
- **guia / referencia:** raíz de `docs/`.
- **concepto:** una idea o técnica del proyecto, en `docs/Conceptos/`.
- **entidad:** una cosa concreta (librería, herramienta, modelo), en `docs/Entidades/`.
- **fuente:** resumen de un original de `raw/`, en `docs/Fuentes/`, con `raw: "[[...]]"`.
- Estructura: `## Resumen` de 2-3 líneas, secciones propias, `## Relacionado` y `## Fuentes`.
- Lo aprendido que sirve fuera del proyecto se anota en el vault Personal KPM, no aquí.
