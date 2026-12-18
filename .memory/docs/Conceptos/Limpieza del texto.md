---
type: concepto
description: Qué hace clean() con el texto antes de sintetizarlo.
aliases: [clean, markdown]
updated: 2026-12-18
---

## Resumen
`clean` deja el texto como se quiere oír.

## Pasos, en orden
1. Los bloques de código con triple acento se sustituyen por «bloque de código».
2. Se eliminan `` ` ``, `*`, `_`, `#`, `>` y `|`.
3. Las URL pasan a «enlace».
4. Se aplica el respelling de [[docs/Pronunciación]].

## Relacionado
[[docs/Conceptos/Detección de idioma]]

## Fuentes
`leer_seleccion.py` (`clean`)
