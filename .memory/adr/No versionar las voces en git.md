---
type: decision
status: aceptada
fecha: 2026-12-16
description: Los modelos y muestras de voces/ quedan fuera del repositorio.
aliases: []
sustituye:
sustituida_por:
updated: 2026-12-17
---

## Contexto
Los modelos suman unos 300 MB y GitHub rechaza ficheros de más de 100 MB.

## Decisión
Ignorar `voces/*.onnx`, `*.onnx.json` y `*.wav`, y documentar la descarga en `README.md`.

## Alternativas
Git LFS: añade cuota y configuración para ficheros que se pueden volver a descargar.

## Consecuencias
Repo ligero. Tras clonar hay que descargar las voces.

## Fuentes
`.gitignore`
