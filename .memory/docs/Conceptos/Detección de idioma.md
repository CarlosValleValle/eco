---
type: concepto
description: langdetect elige la voz según el idioma del texto; si no hay voz, se usa la española.
aliases: [Deteccion de idioma, idioma]
updated: 2026-12-18
---

## Resumen
`voice_for` detecta el idioma y busca su voz en `VOICES`. Si la detección falla o falta el modelo, usa `es_MX-claude-high` y lo avisa por consola.

## Idiomas configurados
es, en, ca y pt. Ver estado de descarga en [[docs/Instalación]].

## Límites
La detección corre sobre el texto ya limpiado y con respelling español: [[backlogs/La pronunciación española se aplica a todos los idiomas]]. Los textos cortos se detectan mal.

## Relacionado
[[docs/Entidades/langdetect]], [[docs/Conceptos/Limpieza del texto]]

## Fuentes
`leer_seleccion.py` (`voice_for`, `VOICES`)
