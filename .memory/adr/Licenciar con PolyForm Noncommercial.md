---
type: decision
status: sustituida
fecha: 2026-12-18
description: El repo se publica con PolyForm Noncommercial 1.0.0: uso personal sí, comercial no.
aliases: [licencia]
sustituye:
sustituida_por: "[[adr/Licenciar con GPL-3.0]]"
updated: 2026-12-18
---

## Contexto
El repo es público y se quiere permitir el uso personal y impedir el comercial. Sin licencia, nadie podría reutilizar el código.

## Decisión
Licenciar con PolyForm Noncommercial 1.0.0 (fichero `LICENSE`, texto oficial).

## Alternativas
- MIT o GPL-3.0: permiten el uso comercial, que se quiere evitar.
- Sin licencia: el código se ve pero no se puede reutilizar.

## Consecuencias
No es una licencia de código abierto según la OSI. `piper-tts` es GPL-3.0 y el script lo importa: la restricción comercial puede chocar con la GPL si se distribuye el código junto a Piper. Pendiente de revisar con asesoría legal si se distribuye.

## Fuentes
https://polyformproject.org/licenses/noncommercial/1.0.0
