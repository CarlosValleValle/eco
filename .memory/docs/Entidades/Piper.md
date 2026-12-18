---
type: entidad
description: Piper, motor de texto a voz local que usa modelos ONNX.
aliases: [piper-tts]
tags: [tts, herramienta]
updated: 2026-12-18
---

## Resumen
Paquete `piper-tts` (1.9.1 instalado). Cada voz son dos ficheros en `voces/`: `.onnx` y `.onnx.json`. Se ejecuta con onnxruntime.

## En eco
- `PiperVoice.load` carga la voz y `synthesize_wav` escribe el WAV.
- Se precarga la voz por defecto y se hace una síntesis corta para calentar onnxruntime.
- Las voces multilocutor usan `speaker_id` (`SPEAKERS`).
- Licencia GPL-3.0.

## Relacionado
[[adr/Sintetizar la voz en local con Piper]], [[adr/No versionar las voces en git]]

## Fuentes
`leer_seleccion.py`, `requirements.txt`
