---
type: referencia
description: Flujo de leer_seleccion.py desde el atajo hasta el audio.
aliases: [flujo]
updated: 2026-12-17
---

## Resumen
Un solo script: atajo global → copia la selección → limpia el texto → sintetiza por frases → reproduce.

## Flujo
1. `keyboard` registra Alt+S (leer o parar) y Alt+Q (salir).
2. `get_selection` guarda el portapapeles, lo vacía, espera a que se suelten las teclas, envía Ctrl+C y lo restaura.
3. `clean` quita markdown y URLs y aplica [[docs/Pronunciación]].
4. `voice_for` detecta el idioma con `langdetect` y elige la voz; si falta, usa la de `es`.
5. `chunks` trocea en bloques de hasta 400 caracteres para empezar pronto y poder parar.
6. `speak` sintetiza cada bloque a un WAV temporal y `winsound` lo reproduce en un hilo aparte.

## Detalles
- El Ctrl+C simulado llega también a la consola: `SIGINT` se ignora durante la copia.
- Se precarga la voz por defecto y se hace una síntesis corta para calentar onnxruntime.

## Relacionado
[[adr/Sintetizar la voz en local con Piper]]

## Fuentes
`leer_seleccion.py`
