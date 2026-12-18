---
type: concepto
description: El texto se divide en bloques de hasta 400 caracteres para empezar a hablar pronto y poder parar.
aliases: [chunks]
updated: 2026-12-18
---

## Resumen
`chunks` parte el texto por final de frase (`.`, `!`, `?` o salto de línea) y agrupa frases hasta unos 400 caracteres.

## Por qué
- Se oye el primer bloque mientras se sintetiza el resto.
- Entre bloques se comprueba la señal de parada, así que Alt+S corta la lectura.

## Detalle
Una frase más larga que el límite no se divide: forma su propio bloque.

## Relacionado
[[docs/Arquitectura]], [[docs/Entidades/winsound]]

## Fuentes
`leer_seleccion.py` (`chunks`, `speak`, `play`)
