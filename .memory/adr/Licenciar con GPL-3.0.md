---
type: decision
status: aceptada
fecha: 2026-12-18
description: El repo pasa a GPL-3.0 para ser compatible con piper-tts, que también es GPL-3.0.
aliases: [licencia]
sustituye: "[[adr/Licenciar con PolyForm Noncommercial]]"
sustituida_por:
updated: 2026-12-18
---

## Contexto
La licencia PolyForm Noncommercial podía chocar con la GPL-3.0 de `piper-tts`, que el script importa.

## Decisión
Licenciar con GPL-3.0 (`LICENSE`, texto oficial).

## Alternativas
- PolyForm Noncommercial: prohíbe el uso comercial, pero es incompatible con la GPL si se distribuye junto a Piper.
- MIT: tampoco es adecuada para código que depende de una librería GPL.

## Consecuencias
Se permite el uso comercial, con la obligación de publicar el código de las obras derivadas bajo GPL-3.0. Ya no se puede impedir el uso comercial.

## Fuentes
https://www.gnu.org/licenses/gpl-3.0.html
