---
type: nota
description: Un .venv copiado falla porque guarda la ruta del Python original.
aliases: [venv roto]
updated: 2026-12-17
---

## Síntoma
`did not find executable at ...` (código 103).

## Causa
`.venv/pyvenv.cfg` guarda la ruta absoluta del intérprete del equipo donde se creó. Además, `python` en este equipo era solo el alias de la Microsoft Store.

## Solución
Instalar Python (`winget install --id Python.Python.3.13 -e`), borrar `.venv` y crearlo de nuevo.

## Cómo evitarlo
No copiar `.venv`; recrearlo desde `requirements.txt`.
