---
type: nota
description: Al redirigir la salida, Python la guarda en búfer y parece que el script no hace nada.
aliases: [buffer, sin salida]
updated: 2026-12-17
---

## Síntoma
Al lanzar el script con la salida canalizada y un límite de tiempo, no apareció ningún mensaje.

## Causa
Salida en búfer al no ser una consola.

## Solución
`python -u` (y `PYTHONIOENCODING=utf-8` para las tildes).

## Cómo evitarlo
Usar `-u` siempre que se lance en segundo plano.
